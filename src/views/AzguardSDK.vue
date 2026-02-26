<script setup>
/** Vendor */
import { computed, onBeforeUnmount, ref, watch } from 'vue';

/** Aztec wallet-sdk */
import { WalletManager } from '@aztec/wallet-sdk/manager';
import { Fr } from '@aztec/foundation/curves/bn254';

/** UI */
import JsonViewer from "@/components/ui/JsonViewer/JsonViewer.vue"
import Tooltip from '@/components/ui/Tooltip.vue'

const APP_ID = 'azguard-test-app';

/** wallet-sdk state */
let provider = null;   // WalletProvider (for disconnect)
let wallet = null;     // Wallet proxy (for method calls)
let unsubDisconnect;   // cleanup fn from provider.onDisconnect

const connected = ref(false);
const discovering = ref(false);
const accounts = ref([]);        // { address, alias }[]

const sender = ref()
const contract = ref("0x1b73a86b4d7d3c1854e61169c68d43dfb58b98f4f74e87cee0cfb80661e67a45")
const recipient = ref("0x0dd2b9cc44e652ed6eb21b48d52593be0f25d9bbdb7556fff96d4e717dbcb4ac")
const amount = ref("100")
const params = ref();
const result = ref();

const loading = ref();
const showSession = ref();

const providerInfo = computed(() => {
	if (!provider) return null;
	return {
		id: provider.id,
		name: provider.name,
		type: provider.type,
		metadata: provider.metadata,
	};
});

const getAddress = (account) => account?.address ?? account;

const buildPreviewParams = () => {
	const addr = getAddress(sender.value);
	return {
		steps: [
			{ method: "registerContract", args: [contract.value] },
			{ method: "simulateUtility", call: { contract: contract.value, method: "balance_of_private", args: [addr] } },
			{ method: "sendTx", actions: [{ contract: contract.value, method: "transfer", args: [recipient.value, amount.value] }] },
		]
	};
}

const selectSender = (account) => {
	sender.value = account;
}

const connect = async () => {
	try {
		loading.value = true;
		discovering.value = true;

		const chainInfo = { chainId: new Fr(0), version: new Fr(1) };

		const manager = WalletManager.configure({
			extensions: { enabled: true },
		});

		const discovery = manager.getAvailableWallets({
			chainInfo,
			appId: APP_ID,
		});

		// Take the first discovered wallet
		for await (const wp of discovery.wallets) {
			provider = wp;
			discovery.cancel();
			break;
		}

		if (!provider) {
			console.error("No wallet discovered");
			return;
		}

		discovering.value = false;

		// Establish secure channel (key exchange) and auto-confirm
		// Note: emoji verification is one-sided (extension popup doesn't show emojis),
		// so we skip it in this test dApp.
		const pending = await provider.establishSecureChannel(APP_ID);
		wallet = await pending.confirm();
		connected.value = true;

		// Listen for unexpected disconnect
		unsubDisconnect = provider.onDisconnect(() => {
			console.warn("Wallet disconnected unexpectedly");
			cleanup();
		});

		// Fetch accounts
		const accts = await wallet.getAccounts();
		accounts.value = accts.map(a => ({
			address: typeof a === 'object' && a.item ? a.item.toString() : (a.address ?? String(a)),
			alias: a.alias ?? '',
		}));
	}
	catch (error) {
		console.error("Failed to connect:", error);
	}
	finally {
		loading.value = false;
		discovering.value = false;
	}
}

const cleanup = () => {
	unsubDisconnect?.();
	unsubDisconnect = undefined;
	provider = null;
	wallet = null;
	connected.value = false;
	accounts.value = [];
	sender.value = undefined;
	result.value = undefined;
}

const disconnect = async () => {
	try {
		loading.value = true;
		if (provider && !provider.isDisconnected()) {
			await provider.disconnect();
		}
	}
	catch (error) {
		console.error("Failed to disconnect:", error);
	}
	finally {
		cleanup();
		loading.value = false;
	}
}

const execute = async() => {
	if (!wallet) return;
	try {
		loading.value = true;
		const results = [];

		const addr = getAddress(sender.value);

		// Step 1: Register the token contract
		try {
			await wallet.registerContract({ address: contract.value });
			results.push({ step: "registerContract", status: "ok" });
		} catch (err) {
			results.push({ step: "registerContract", error: err.message });
		}

		// Step 2: Check balance
		try {
			const balanceResult = await wallet.simulateUtility(
				{ contractAddress: contract.value, functionName: "balance_of_private", args: [addr] },
				{ scope: addr },
			);
			results.push({ step: "balance_of_private", result: balanceResult });
		} catch (err) {
			results.push({ step: "balance_of_private", error: err.message });
		}

		// Step 3: Transfer
		try {
			const txResult = await wallet.sendTx(
				{
					calls: [{ contractAddress: contract.value, functionName: "transfer", args: [recipient.value, amount.value] }],
				},
				{ from: addr },
			);
			results.push({ step: "transfer", result: txResult });
		} catch (err) {
			results.push({ step: "transfer", error: err.message });
		}

		result.value = results;
	}
	catch (error) {
		console.error("Failed to execute:", error);
		result.value = error;
	}
	finally {
		loading.value = false;
	}
}

onBeforeUnmount(() => {
	if (provider && !provider.isDisconnected()) {
		provider.disconnect().catch(() => {});
	}
	cleanup();
});

watch(
	() => accounts.value,
	() => {
		if (accounts.value.length && !sender.value) {
			selectSender(accounts.value[0]);
		}
	},
);

watch(
	() => [
		sender.value,
		contract.value,
		recipient.value,
		amount.value,
	],
	() => {
		params.value = buildPreviewParams();
	},
	{ immediate: true },
);
</script>

<template>
	<Flex justify="center">
		<Flex direction="column" align="center" justify="center" gap="12" :class="$style.wrapper">
			<template v-if="discovering">
				<Text size="14" color="secondary">Discovering wallets...</Text>
			</template>
			<template v-else-if="!connected">
				<Flex direction="column" gap="12" :class="$style.section">
					<Flex
						@click="connect"
						align="center"
						justify="center"
						:class="[$style.button, $style.green, loading && $style.disabled]"
					>
						<Flex align="center" gap="6">
							<Text size="16" color="black">Connect</Text>
						</Flex>
					</Flex>
				</Flex>
			</template>
			<template v-else>
				<Flex justify="end" wide :style="{width: '450px'}">
					<JsonViewer v-if="showSession" @close="showSession = false" :data="providerInfo" :modal="true" />
					<Text @click="showSession = true" size="13" color="tertiary" :class="$style.session_info">View provider info</Text>
				</Flex>
				<Flex direction="column" gap="16" :class="$style.section_big">
					<Flex direction="column" align="start" gap="6" :class="$style.accounts" :style="{width: '100%'}">
						<Text size="14" color="primary">Select Account</Text>

						<Text
							v-for="account in accounts"
							@click="selectSender(account)"
							size="13"
							color="secondary"
							:class="[$style.account, account === sender && $style.account_selected]"
						>
							{{ getAddress(account).substring(0, 14) }} ... {{ getAddress(account).substring(58) }}
						</Text>
					</Flex>

					<Flex direction="column" align="start" gap="4" :style="{width: '100%'}">
						<Text size="14" color="primary">Token</Text>
						<input v-model="contract" :class="$style.input" />
					</Flex>

					<Flex direction="column" align="start" gap="4" :style="{width: '100%'}">
						<Text size="14" color="primary">Recipient</Text>
						<input v-model="recipient" :class="$style.input" />
					</Flex>

					<Flex direction="column" align="start" gap="4" :style="{width: '100%'}">
						<Text size="14" color="primary">Amount</Text>
						<input v-model="amount" :class="$style.input" />
					</Flex>

					<Flex direction="column" align="start" gap="4" :style="{width: '100%'}" wide>
						<Flex align="center" justify="between" wide>
							<Text size="14" color="primary">Params preview</Text>
							<Tooltip side="top" position="end">
								<Icon name="info" color="tertiary" />

								<template #content>
									<Flex :style="{width: '250px'}">
										<Text size="13" weight="500" color="primary">
											Preview of the wallet method calls that will be made.
										</Text>
									</Flex>
								</template>
							</Tooltip>

						</Flex>

						<Flex align="start" direction="column" justify="start" gap="12" :class="$style.json_viewer">
							<JsonViewer v-model:data="params" />
						</Flex>
					</Flex>
				</Flex>
				<Flex direction="column" gap="12" :class="$style.section">
					<Flex align="center" justify="between" gap="24" wide>
						<Flex
							@click="disconnect"
							align="center"
							justify="center"
							:class="[$style.button, $style.gray, loading && $style.disabled]"
						>
							<Flex align="center" gap="6">
								<Text size="16" color="black">Disconnect</Text>
							</Flex>
						</Flex>

						<Flex
							@click="execute"
							align="center"
							justify="center"
							:class="[$style.button, $style.green, loading && $style.disabled]"
						>
							<Flex align="center" gap="6">
								<Text size="16" color="black">Send</Text>
							</Flex>
						</Flex>
					</Flex>
				</Flex>
				<Flex v-if="result" direction="column" gap="12" :class="$style.section">
					<Flex direction="column" align="start" gap="4" >
						<Text size="14" color="secondary">Response</Text>
						<Text size="14" color="secondary">
							<pre>{{ JSON.stringify(result, undefined, 4) }}</pre>
						</Text>
					</Flex>
				</Flex>
			</template>
		</Flex>
	</Flex>
</template>

<style module>
.wrapper {
	max-width: 500px;
	width: 500px;

	justify-items: center;
	justify-content: center;

	height: auto;


	border-radius: 16px;
	background: linear-gradient(rgba(0, 0, 0, 40%), rgba(0, 0, 0, 0%));
	box-shadow: 0 0 0 2px var(--op-5);

	padding: 20px 8px 20px 8px;

	margin: 32px 16px;
}

.session_info {
	text-wrap: nowrap;
	cursor: pointer;

	&:hover {
		color: var(--txt-secondary);
	}
}

.section {
	width: 450px;
	max-height: 250px;

	overflow-y: auto;

	align-items: start;
	align-content: start;
	justify-items: start;
	justify-content: start;
}

.section_big {
	width: 450px;
	/* max-height: 500px; */

	overflow-y: auto;

	align-items: start;
	align-content: start;
	justify-items: start;
	justify-content: start;
}

.json_viewer {
	width: 450px;
	max-width: 450px;
	height: 250px;
	max-height: 250px;

	box-shadow: 0 0 0 1px var(--gray-5);
	border-radius: 8px;
}

.account {
	width: 100%;
	max-width: 100%;
	cursor: pointer;
}

.account_selected {
	color: var(--green);
}

.input {
	width: 100%;
	height: 30px;

	border: solid 1px var(--txt-support);
	/* box-shadow: 0 0 0 1px var(--txt-support); */
	border-radius: 4px;

	padding: 0 4px;

	background-color: var(--tooltip-background);
	/* background-color: var(--card-background); */

	font-size: 14px;
	font-family: "ClashGrotesk", "sans-serif";
	color: var(--txt-secondary);

	&:focus {
		color: var(--txt-primary);
	}
}

.input_big {
	width: 100%;
	height: 300px;

	padding: 0;

	/* background-color: var(--card-background); */
	background-color: var(--tooltip-background);

	font-size: 14px;
	font-family: "ClashGrotesk", "sans-serif";
	color: var(--txt-primary);
}

.button {
	width: 100%;
	height: 32px;

	border-radius: 8px;
	opacity: 0.8;
	cursor: pointer;

	transition: transform 0.1s ease;

	&:hover {
		box-shadow: 0 0 0 2px var(--op-5);
		opacity: 1;
	}

	&:active {
		transform: scale(0.99);
	}
}

.green {
	background: var(--green);
}

.gray {
	background: var(--op-30);
}

.disabled {
	opacity: 0.4;
	cursor: auto;
	pointer-events: none;

	&:hover {
		opacity: 0.4;
	}
}
</style>
