<script setup lang="ts">
import { computed, reactive } from "vue";
import { Shape, PCFSoftShadowMap, SRGBColorSpace, NoToneMapping } from "three";
import { TresCanvas } from "@tresjs/core";
import { OrbitControls, ContactShadows } from "@tresjs/cientos";

// All measurements are millimetres. Edit them in the panel beside the model.
const dims = reactive({
  backRestShelfYv: 120,
  frontFootYv: 50,
  backFootYv: 50,
  tailYv: 320,
  tailFootYv: 50,
  hipYv: 220,
  seatYv: 500,
  feetSpanYv: 620,
  boardThickness: 18,
  chairWidthXv: 600,
  backRestHeightZv: 500,
  seatHeightZv: 450,
  sidePanelFeetArchHeightZv: 220,
  sidePanelTailArchHeightZv: 120,
});

const controls = [
  ["backRestShelfYv", "Shelf depth"],
  ["frontFootYv", "Front foot"],
  ["backFootYv", "Back foot"],
  ["tailYv", "Tail length"],
  ["tailFootYv", "Tail foot"],
  ["hipYv", "Hip support"],
  ["seatYv", "Seat depth"],
  ["feetSpanYv", "Feet span"],
  ["boardThickness", "Board thickness"],
  ["chairWidthXv", "Chair width"],
  ["backRestHeightZv", "Backrest height"],
  ["seatHeightZv", "Seat height"],
  ["sidePanelFeetArchHeightZv", "Feet arch height"],
  ["sidePanelTailArchHeightZv", "Tail arch height"],
] as const;

const presets = [
  {
    name: "Standard",
    values: {
      backRestShelfYv: 120, frontFootYv: 50, backFootYv: 50, tailYv: 320,
      tailFootYv: 50, hipYv: 220, seatYv: 500, feetSpanYv: 620,
      boardThickness: 18, chairWidthXv: 600, backRestHeightZv: 500,
      seatHeightZv: 450, sidePanelFeetArchHeightZv: 220, sidePanelTailArchHeightZv: 120,
    },
  },
  {
    name: "Compact",
    values: {
      backRestShelfYv: 100, frontFootYv: 40, backFootYv: 40, tailYv: 220,
      tailFootYv: 40, hipYv: 150, seatYv: 420, feetSpanYv: 520,
      boardThickness: 18, chairWidthXv: 480, backRestHeightZv: 420,
      seatHeightZv: 400, sidePanelFeetArchHeightZv: 170, sidePanelTailArchHeightZv: 90,
    },
  },
  {
    name: "Lounge",
    values: {
      backRestShelfYv: 180, frontFootYv: 70, backFootYv: 70, tailYv: 400,
      tailFootYv: 70, hipYv: 300, seatYv: 620, feetSpanYv: 760,
      boardThickness: 24, chairWidthXv: 760, backRestHeightZv: 620,
      seatHeightZv: 360, sidePanelFeetArchHeightZv: 180, sidePanelTailArchHeightZv: 150,
    },
  },
] as const;

function applyPreset(values: typeof presets[number]["values"]) {
  Object.assign(dims, values);
}

function sliderRange(key: keyof typeof dims) {
  if (key === "boardThickness") return { min: 10, max: 100 };

  if (
    [
      "frontFootYv",
      "backFootYv",
      "tailYv",
      "tailFootYv",
      "hipYv",
      "sidePanelFeetArchHeightZv",
      "sidePanelTailArchHeightZv",
    ].includes(key)
  ) {
    return { min: 10, max: 500 };
  }

  return { min: 100, max: 1000 };
}

const backrestAngleDegrees = 12;
const mm = 0.001;
const panelDepth = computed(() => dims.feetSpanYv * mm);
const seatDepth = computed(() => dims.seatYv * mm);
const seatHeight = computed(() => dims.seatHeightZv * mm);
const panelThickness = computed(() => dims.boardThickness * mm);
const feetArchHeight = computed(() => dims.sidePanelFeetArchHeightZv * mm);
const tailArchHeight = computed(() => dims.sidePanelTailArchHeightZv * mm);
const chairWidth = computed(() => dims.chairWidthXv * mm);
const backrestAngle = (backrestAngleDegrees * Math.PI) / 180;
const shelfDepth = computed(() => dims.backRestShelfYv * mm);
const frontFootDepth = computed(() => dims.frontFootYv * mm);
const backFootDepth = computed(() => dims.backFootYv * mm);
const tailDepth = computed(() => dims.tailYv * mm);
const tailFootDepth = computed(() => Math.min(dims.tailFootYv * mm, tailDepth.value));
const hipDepth = computed(() => dims.hipYv * mm);
const backrestHeight = computed(() => dims.backRestHeightZv * mm);

const backrestTopY = computed(
  () => seatHeight.value + panelThickness.value + backrestHeight.value * Math.cos(backrestAngle),
);
const backrestTopZ = computed(
  () => -seatDepth.value / 2 - backrestHeight.value * Math.sin(backrestAngle),
);
const chairCenterY = computed(() => backrestTopY.value / 2);
const chairCenterZ = computed(
  () => (backrestTopZ.value - shelfDepth.value + panelDepth.value / 2) / 2,
);

// Rebuild the CNC-cut side profile whenever a dimension changes.
const sidePanelShape = computed(() => {
  const depth = panelDepth.value;
  const frontFootInnerX = -depth / 2 + frontFootDepth.value;
  const backFootInnerX = depth / 2 - backFootDepth.value;
  const backFootBackX = depth / 2;
  const backSupportBaseX = backFootBackX + tailDepth.value;
  const hipSupportX = seatDepth.value / 2 + hipDepth.value;
  const feetArchCenterX = (frontFootInnerX + backFootInnerX) / 2;
  const tailArchRearX = backSupportBaseX - tailFootDepth.value;
  const tailArchCenterX = (tailArchRearX + backFootBackX) / 2;
  const tailArchWidth = tailArchRearX - backFootBackX;
  const backrestTopPanelX = -backrestTopZ.value;
  const shelfBackPanelX = backrestTopPanelX + shelfDepth.value;

  const shape = new Shape();
  shape.moveTo(-depth / 2, 0);
  shape.lineTo(-seatDepth.value / 2, seatHeight.value);
  shape.lineTo(seatDepth.value / 2, seatHeight.value);
  shape.lineTo(backrestTopPanelX, backrestTopY.value);
  shape.lineTo(shelfBackPanelX, backrestTopY.value);
  shape.lineTo(hipSupportX, seatHeight.value);
  shape.lineTo(backSupportBaseX, 0);
  shape.lineTo(tailArchRearX, 0);
  shape.lineTo(tailArchRearX - tailArchWidth * 0.2, tailArchHeight.value * 0.76);
  shape.lineTo(tailArchCenterX + tailArchWidth * 0.12, tailArchHeight.value);
  shape.lineTo(tailArchCenterX - tailArchWidth * 0.12, tailArchHeight.value);
  shape.lineTo(backFootBackX + tailArchWidth * 0.2, tailArchHeight.value * 0.76);
  shape.lineTo(backFootBackX, 0);
  shape.lineTo(backFootInnerX, 0);
  shape.lineTo(
    backFootInnerX - (backFootInnerX - feetArchCenterX) * 0.45,
    feetArchHeight.value * 0.76,
  );
  shape.lineTo(feetArchCenterX + depth * 0.08, feetArchHeight.value);
  shape.lineTo(feetArchCenterX - depth * 0.08, feetArchHeight.value);
  shape.lineTo(
    frontFootInnerX + (feetArchCenterX - frontFootInnerX) * 0.45,
    feetArchHeight.value * 0.76,
  );
  shape.lineTo(frontFootInnerX, 0);
  shape.closePath();
  return shape;
});

const panelExtrusion = computed(() => ({
  depth: panelThickness.value,
  bevelEnabled: false,
}));

const gl = {
  clearColor: "#82dbc5",
  shadows: true,
  alpha: false,
  shadowMapType: PCFSoftShadowMap,
  outputColorSpace: SRGBColorSpace,
  toneMapping: NoToneMapping,
};
</script>

<template>
  <div class="chair-designer">
    <TresCanvas v-bind="gl">
      <TresPerspectiveCamera
        :position="[1.5, 1.2, 1.5]"
        :look-at="[0, chairCenterY, chairCenterZ]"
      />
      <OrbitControls :target="[0, chairCenterY, chairCenterZ]" />

      <TresMesh
        :position="[-chairWidth / 2 - panelThickness / 2, 0, 0]"
        :rotation="[0, Math.PI / 2, 0]"
        cast-shadow
        receive-shadow
      >
        <TresExtrudeGeometry :args="[sidePanelShape, panelExtrusion]" />
        <TresMeshStandardMaterial color="#a9855f" />
      </TresMesh>

      <TresMesh
        :position="[chairWidth / 2 - panelThickness / 2, 0, 0]"
        :rotation="[0, Math.PI / 2, 0]"
        cast-shadow
        receive-shadow
      >
        <TresExtrudeGeometry :args="[sidePanelShape, panelExtrusion]" />
        <TresMeshStandardMaterial color="#a9855f" />
      </TresMesh>

      <TresMesh :position="[0, seatHeight + panelThickness / 2, 0]" cast-shadow receive-shadow>
        <TresBoxGeometry :args="[chairWidth, panelThickness, seatDepth]" />
        <TresMeshStandardMaterial color="#c9a679" />
      </TresMesh>

      <TresMesh
        :position="[
          0,
          seatHeight + panelThickness + (backrestHeight / 2) * Math.cos(backrestAngle),
          -seatDepth / 2 - (backrestHeight / 2) * Math.sin(backrestAngle),
        ]"
        :rotation="[-backrestAngle, 0, 0]"
        cast-shadow
        receive-shadow
      >
        <TresBoxGeometry :args="[chairWidth, backrestHeight, panelThickness]" />
        <TresMeshStandardMaterial color="#c9a679" />
      </TresMesh>

      <TresMesh
        :position="[0, backrestTopY, backrestTopZ - shelfDepth / 2]"
        cast-shadow
        receive-shadow
      >
        <TresBoxGeometry :args="[chairWidth, panelThickness, shelfDepth]" />
        <TresMeshStandardMaterial color="#c9a679" />
      </TresMesh>

      <ContactShadows :opacity="0.55" :scale="3" :blur="2" />
      <TresDirectionalLight :position="[2, 3, 2]" :intensity="1.2" cast-shadow />
      <TresAmbientLight :intensity="0.55" />
    </TresCanvas>

    <aside class="dimensions" aria-label="Chair dimensions">
      <h1>Chair dimensions</h1>
      <div class="presets" aria-label="Chair presets">
        <button v-for="preset in presets" :key="preset.name" type="button" @click="applyPreset(preset.values)">
          {{ preset.name }}
        </button>
      </div>
      <label v-for="[key, label] in controls" :key="key">
        <span>{{ label }}</span>
        <output>{{ dims[key] }} mm</output>
        <input
          v-model.number="dims[key]"
          type="range"
          :min="sliderRange(key).min"
          :max="sliderRange(key).max"
          step="10"
        />
      </label>
    </aside>
  </div>
</template>

<style scoped>
.chair-designer {
  position: relative;
  width: 100%;
  height: 100%;
}

.dimensions {
  position: absolute;
  top: 16px;
  right: 16px;
  z-index: 1;
  width: 210px;
  max-height: calc(100% - 32px);
  overflow-y: auto;
  padding: 14px;
  border-radius: 10px;
  background: rgb(23 30 27 / 88%);
  color: #f4f1e8;
  font: 13px/1.2 system-ui, sans-serif;
  box-shadow: 0 8px 24px rgb(0 0 0 / 25%);
}

h1 {
  margin: 0 0 12px;
  font-size: 16px;
}

.presets {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 5px;
  margin-bottom: 12px;
}

button {
  border: 1px solid #769382;
  border-radius: 4px;
  padding: 5px 2px;
  background: #d7e8dc;
  color: #172019;
  cursor: pointer;
  font: inherit;
}

button:hover {
  background: #82dbc5;
}

label {
  display: grid;
  grid-template-columns: 1fr auto;
  align-items: center;
  gap: 6px;
  margin: 7px 0;
}

input {
  grid-column: 1 / -1;
  width: 100%;
  box-sizing: border-box;
  accent-color: #82dbc5;
}

output {
  color: #bfc9c0;
}
</style>
