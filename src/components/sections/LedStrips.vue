<style scoped>
.table-led-strips tr > td {
	vertical-align: middle;
}
</style>

<template>
	<config-section :type="ConfigSectionType.LedStrips" title="LED Strips" url-title="Neopixel and DotStar LEDs"
					url="https://docs.duet3d.com/en/User_manual/Connecting_hardware/IO_Neopixel_DotStar">
		<template #append-title>
			<button class="btn btn-sm btn-primary" :disabled="!canAddLedStrip" @click.prevent="addLedStrip">
				<i class="bi-plus-circle"></i>
				Add LED Strip
			</button>
		</template>
		<template #body>
			<table v-if="hasLedStrips" class="table table-led-strips table-striped mb-0">
				<colgroup>
					<col style="width: auto;">
					<col style="width: 25%;">
					<col style="width: 25%;">
					<col style="width: 35%;">
					<col style="width: 15%;">
					<col style="width: auto;">
				</colgroup>
				<thead>
					<tr>
						<th class="text-center">
							Number
						</th>
						<th>
							Type
						</th>
						<th>
							Control Port
						</th>
						<th>
							Color Order
						</th>
						<th>
							Max LEDs
						</th>
						<th>
							<!-- Delete button -->
						</th>
					</tr>
				</thead>
				<tbody>
					<template v-for="(strip, index) in store.data.ledStrips">
						<tr v-if="strip">
							<td class="text-center">
								{{ index }}
							</td>
							<td>
								<select-input title="Type of this LED strip" :model-value="strip.type"
											  @update:model-value="setLedStripType(index, $event)"
											  :preset="getPresetLedStripValue(index, 'type')" :options="availableLedStripTypes" />
							</td>
							<td>
								<port-input title="Output port for this LED strip" :function="ConfigPortFunction.ledStrip"
											:index="index" />
							</td>
							<td>
								<select-input title="Order in which the colour channels are sent to this LED strip"
											  v-model="strip.colorOrder"
											  :preset="getPresetLedStripValue(index, 'colorOrder')"
											  :options="LedStripColorOrders" />
							</td>
							<td>
								<number-input title="Maximum number of LEDs on this strip (0 uses firmware default)"
											  :min="0" :step="1" v-model="strip.maxLeds"
											  :preset="getPresetLedStripValue(index, 'maxLeds')" />
							</td>
							<td>
								<button class="btn btn-sm btn-danger" @click.prevent="deleteLedStrip(index)">
									<i class="bi-trash"></i>
								</button>
							</td>
						</tr>
					</template>
				</tbody>
			</table>

			<div v-if="!hasLedStrips" class="alert alert-info mb-0">
				<i class="bi-info-circle"></i>
				No LED Strips
			</div>
		</template>
	</config-section>
</template>

<script lang="ts">
import type { SelectOption } from "@/components/inputs/SelectInput.vue";

const LedStripTypes: Array<SelectOption> = [
	{
		text: "DotStar",
		value: LedStripType.DotStar
	},
	{
		text: "NeoPixel (RGB)",
		value: LedStripType.NeoPixel_RGB
	},
	{
		text: "NeoPixel (RGBW)",
		value: LedStripType.NeoPixel_RGBW
	}
];

const LedStripColorOrders: Array<SelectOption> = [
	{ text: "BGR (DotStar default)", value: LedStripColorOrder.BGR },
	{ text: "BRG", value: LedStripColorOrder.BRG },
	{ text: "RGB", value: LedStripColorOrder.RGB },
	{ text: "RBG", value: LedStripColorOrder.RBG },
	{ text: "GBR", value: LedStripColorOrder.GBR },
	{ text: "GRB (NeoPixel default)", value: LedStripColorOrder.GRB }
];
</script>

<script setup lang="ts">
import { LedStrip, LedStripColorOrder, LedStripType } from "@duet3d/objectmodel";
import { computed } from "vue";

import ConfigSection from "@/components/ConfigSection.vue";
import NumberInput from "@/components/inputs/NumberInput.vue";
import PortInput from "@/components/inputs/PortInput.vue";
import SelectInput from "@/components/inputs/SelectInput.vue";

import { useStore } from "@/store";
import { PortType } from "@/store/BaseBoard";
import { ConfigPortFunction } from "@/store/model/ConfigPort";
import { ConfigSectionType } from "@/store/sections";

const store = useStore();

// LED strip management
const hasLedStrips = computed(() => store.data.ledStrips.some(strip => strip !== null));
const canAddLedStrip = computed(() => store.data.ledStrips.includes(null) || store.data.ledStrips.length < store.data.limits.ledStrips!);

// DotStar requires the dedicated LED port; only offer it when the configured boards actually have one
const availableLedStripTypes = computed(() => store.data.configTool.ports.some(port => port.capabilities.has(PortType.spi))
	? LedStripTypes
	: LedStripTypes.filter(option => option.value !== LedStripType.DotStar));

function setLedStripType(index: number, type: LedStripType) {
	store.data.ledStrips[index]!.type = type;
	if (type === LedStripType.DotStar) {
		// DotStar can only run on the dedicated LED port, so release any plain digital output left over from a NeoPixel selection
		for (const port of store.data.configTool.ports) {
			if (port.function === ConfigPortFunction.ledStrip && port.index === index && !port.capabilities.has(PortType.spi)) {
				port.function = null;
			}
		}
	}
}
function addLedStrip() {
	// Fill a gap of a loaded object model first, so the new strip gets the lowest free number
	const gap = store.data.ledStrips.indexOf(null);
	const index = (gap >= 0) ? gap : store.data.ledStrips.length;

	const strip = new LedStrip();
	if (store.preset.ledStrips.length > index) {
		strip.update(store.preset.ledStrips[index]);
	} else if (store.preset.ledStrips.length > 0) {
		strip.update(store.preset.ledStrips[0]);
	}
	if (strip.type === LedStripType.DotStar && !availableLedStripTypes.value.some(option => option.value === LedStripType.DotStar)) {
		// The default type is DotStar, but the configured boards have no port for it
		strip.type = LedStripType.NeoPixel_RGB;
	}

	if (gap >= 0) {
		store.data.ledStrips.splice(gap, 1, strip);
	} else {
		store.data.ledStrips.push(strip);
	}
}

function deleteLedStrip(index: number) {
	for (const port of store.data.configTool.ports) {
		if (port.function === ConfigPortFunction.ledStrip) {
			if (port.index === index) {
				port.function = null;
			}  else if (port.index > index) {
				port.index -= 1;
			}
		}
	}
	store.data.ledStrips.splice(index, 1);
	while (store.data.ledStrips.length > 0 && store.data.ledStrips[store.data.ledStrips.length - 1] === null) {
		store.data.ledStrips.pop();
	}
}

// LED strips
function getPresetLedStripValue<K extends keyof LedStrip>(index: number, key: K) {
	if (index < store.preset.ledStrips.length) {
		const presetStrip = store.preset.ledStrips[index];
		if (presetStrip !== null) {
			return presetStrip[key];
		}
	}
	return null;
}
</script>
