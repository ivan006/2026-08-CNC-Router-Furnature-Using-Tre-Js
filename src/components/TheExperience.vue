<script setup lang="ts">
import { computed, reactive, ref } from "vue";
import { Shape, PCFSoftShadowMap, SRGBColorSpace, NoToneMapping } from "three";
import { STLExporter } from "three/examples/jsm/exporters/STLExporter.js";
import { TresCanvas } from "@tresjs/core";
import { OrbitControls, ContactShadows } from "@tresjs/cientos";

const chairGroup = ref();

function exportSTL() {
  if (!chairGroup.value) return;

  const exporter = new STLExporter();

  const stl = exporter.parse(chairGroup.value, {
    binary: true,
  });

  const blob = new Blob([stl], {
    type: "application/octet-stream",
  });

  const url = URL.createObjectURL(blob);
  const link = document.createElement("a");

  link.href = url;
  link.download = "parametric-chair.stl";
  link.click();

  URL.revokeObjectURL(url);
}

// All measurements are millimetres. Edit them in the panel beside the model.
const standardPreset = {
  backFootYv: 50,
  backrestAngle: 12,
  backRestHeightZv: 500,
  backRestShelfYv: 120,
  boardThickness: 18,
  chairWidthXv: 600,
  extraLayersXv: 0,
  feetSpanYv: 620,
  frontFootCrossSupportZv: 50,
  frontFootYv: 50,
  hipYv: 220,
  seatHeightZv: 450,
  seatYv: 500,
  sidePanelFeetArchHeightZv: 220,
  sidePanelTailArchHeightZv: 120,
  tailFootYv: 50,
  tailYv: 320,
};

// Start from the Standard preset, rather than duplicating its dimensions here.
const dims = reactive({ ...standardPreset });

const controls = [
  ["chairWidthXv", "Chair width"],
  ["extraLayersXv", "Extra support layers"],
  ["boardThickness", "Board thickness"],
  ["seatYv", "Seat depth"],
  ["seatHeightZv", "Seat height"],
  ["backRestHeightZv", "Backrest height"],
  ["backRestShelfYv", "Shelf depth"],
  ["hipYv", "Hip support"],
  ["feetSpanYv", "Feet span"],
  ["frontFootYv", "Front foot"],
  ["frontFootCrossSupportZv", "Front cross support"],
  ["backFootYv", "Back foot"],
  ["sidePanelFeetArchHeightZv", "Feet arch height"],
  ["tailYv", "Tail length"],
  ["tailFootYv", "Tail foot"],
  ["sidePanelTailArchHeightZv", "Tail arch height"],
  ["backrestAngle", "Backrest Angle"],
] as const;

const presets = [
  {
    name: "Standard",
    values: standardPreset,
  },
  {
    name: "Compact",
    values: {
      backFootYv: 40,
      backrestAngle: 12,
      backRestHeightZv: 420,
      backRestShelfYv: 100,
      boardThickness: 20,
      chairWidthXv: 480,
      extraLayersXv: 2,
      feetSpanYv: 520,
      frontFootCrossSupportZv: 50,
      frontFootYv: 40,
      hipYv: 150,
      seatHeightZv: 400,
      seatYv: 420,
      sidePanelFeetArchHeightZv: 170,
      sidePanelTailArchHeightZv: 90,
      tailFootYv: 40,
      tailYv: 220,
    },
  },
  {
    name: "Lounge",
    values: {
      backFootYv: 50,
      backrestAngle: 15,
      backRestHeightZv: 440,
      backRestShelfYv: 90,
      boardThickness: 20,
      chairWidthXv: 1650,
      extraLayersXv: 3,
      feetSpanYv: 320,
      frontFootCrossSupportZv: 50,
      frontFootYv: 70,
      hipYv: 170,
      seatHeightZv: 420,
      seatYv: 420,
      sidePanelFeetArchHeightZv: 280,
      sidePanelTailArchHeightZv: 280,
      tailFootYv: 70,
      tailYv: 210,
    },
  },
] as const;

function applyPreset(values: (typeof presets)[number]["values"]) {
  Object.assign(dims, values);
}

function sliderRange(key: keyof typeof dims) {
  if (key === "extraLayersXv") return { min: 0, max: 10, step: 1 };
  if (key === "boardThickness") return { min: 10, max: 150, step: 10 };
  if (key === "backrestAngle") return { min: 10, max: 20, step: 1 };
  return { min: 0, max: 1500, step: 10 };
}

const mm = 0.001;
const panelDepth = computed(() => dims.feetSpanYv * mm);
const seatDepth = computed(() => dims.seatYv * mm);
const seatHeight = computed(() => dims.seatHeightZv * mm);
const panelThickness = computed(() => dims.boardThickness * mm);
const feetArchHeight = computed(() => dims.sidePanelFeetArchHeightZv * mm);
const tailArchHeight = computed(() => dims.sidePanelTailArchHeightZv * mm);
const chairWidth = computed(() => dims.chairWidthXv * mm);
const frontCrossSupportHeight = computed(
  () => dims.frontFootCrossSupportZv * mm,
);
const backrestAngle = computed(() => (dims.backrestAngle * Math.PI) / 180);
const shelfDepth = computed(() => dims.backRestShelfYv * mm);
const frontFootDepth = computed(() => dims.frontFootYv * mm);
const backFootDepth = computed(() => dims.backFootYv * mm);
const tailDepth = computed(() => dims.tailYv * mm);
const tailFootDepth = computed(() =>
  Math.min(dims.tailFootYv * mm, tailDepth.value),
);
const hipDepth = computed(() => dims.hipYv * mm);
const backrestHeight = computed(() => dims.backRestHeightZv * mm);

const backrestTopY = computed(
  () =>
    seatHeight.value +
    panelThickness.value +
    backrestHeight.value * Math.cos(backrestAngle.value),
);
const backrestTopZ = computed(
  () =>
    -seatDepth.value / 2 - backrestHeight.value * Math.sin(backrestAngle.value),
);
const chairCenterY = computed(() => backrestTopY.value / 2);
const chairCenterZ = computed(
  () => (backrestTopZ.value - shelfDepth.value + panelDepth.value / 2) / 2,
);
const frontLegKneeY = computed(() => (seatHeight.value * 3) / 4);
const frontFootFrontZ = computed(() => panelDepth.value / 2);
const seatFrontZ = computed(() => seatDepth.value / 2);
const frontLegAngle = computed(() =>
  Math.atan2(seatHeight.value, frontFootFrontZ.value - seatFrontZ.value),
);
const frontCrossSupportAngle = computed(() =>
  Math.atan2(seatFrontZ.value - frontFootFrontZ.value, seatHeight.value),
);
const frontLegKneeZ = computed(() => {
  const slope = Math.tan(frontLegAngle.value);
  if (Math.abs(slope) < Number.EPSILON) {
    return (
      (frontFootFrontZ.value + seatFrontZ.value) / 2 - frontFootDepth.value / 2
    );
  }
  const frontLegMidpointZ = frontFootFrontZ.value - frontLegKneeY.value / slope;
  return frontLegMidpointZ - frontFootDepth.value / 2;
});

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
  shape.lineTo(
    tailArchRearX - tailArchWidth * 0.2,
    tailArchHeight.value * 0.76,
  );
  shape.lineTo(tailArchCenterX + tailArchWidth * 0.12, tailArchHeight.value);
  shape.lineTo(tailArchCenterX - tailArchWidth * 0.12, tailArchHeight.value);
  shape.lineTo(
    backFootBackX + tailArchWidth * 0.2,
    tailArchHeight.value * 0.76,
  );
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

const extraPanelPositions = computed(() => {
  const count = Math.round(dims.extraLayersXv);
  return Array.from(
    { length: count },
    (_, index) =>
      -chairWidth.value / 2 +
      ((index + 1) * chairWidth.value) / (count + 1) -
      panelThickness.value / 2,
  );
});

const frontCrossSupports = computed(() => {
  const sectionCount = Math.round(dims.extraLayersXv) + 1;
  const sectionWidth = chairWidth.value / sectionCount;
  const clearWidth = Math.max(0, sectionWidth - panelThickness.value);

  return Array.from({ length: sectionCount }, (_, index) => ({
    x: -chairWidth.value / 2 + sectionWidth * (index + 0.5),
    width: clearWidth,
  }));
});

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
      <TresGroup ref="chairGroup">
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

        <!-- Optional structural layers distributed evenly between the side panels. -->
        <TresMesh
          v-for="(panelX, index) in extraPanelPositions"
          :key="index"
          :position="[panelX, 0, 0]"
          :rotation="[0, Math.PI / 2, 0]"
          cast-shadow
          receive-shadow
        >
          <TresExtrudeGeometry :args="[sidePanelShape, panelExtrusion]" />
          <TresMeshStandardMaterial color="#a9855f" />
        </TresMesh>

        <!-- One upright cross-support board at the front of each chair section. -->
        <TresMesh
          v-for="(support, index) in frontCrossSupports"
          :key="`front-support-${index}`"
          :position="[support.x, frontLegKneeY, frontLegKneeZ]"
          :rotation="[frontCrossSupportAngle, 0, 0]"
          cast-shadow
          receive-shadow
        >
          <TresBoxGeometry
            :args="[support.width, frontCrossSupportHeight, panelThickness]"
          />
          <TresMeshStandardMaterial color="#a9855f" />
        </TresMesh>

        <TresMesh
          :position="[0, seatHeight + panelThickness / 2, 0]"
          cast-shadow
          receive-shadow
        >
          <TresBoxGeometry :args="[chairWidth, panelThickness, seatDepth]" />
          <TresMeshStandardMaterial color="#c9a679" />
        </TresMesh>

        <TresMesh
          :position="[
            0,
            seatHeight +
              panelThickness +
              (backrestHeight / 2) * Math.cos(backrestAngle),
            -seatDepth / 2 - (backrestHeight / 2) * Math.sin(backrestAngle),
          ]"
          :rotation="[-backrestAngle, 0, 0]"
          cast-shadow
          receive-shadow
        >
          <TresBoxGeometry
            :args="[chairWidth, backrestHeight, panelThickness]"
          />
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
      </TresGroup>

      <ContactShadows :opacity="0.55" :scale="3" :blur="2" />
      <TresDirectionalLight
        :position="[2, 3, 2]"
        :intensity="1.2"
        cast-shadow
      />
      <TresAmbientLight :intensity="0.55" />
    </TresCanvas>

    <aside class="dimensions" aria-label="Chair dimensions">
      <button type="button" @click="exportSTL">Export STL</button>
      <h1>Chair dimensions</h1>
      <div class="presets" aria-label="Chair presets">
        <button
          v-for="preset in presets"
          :key="preset.name"
          type="button"
          @click="applyPreset(preset.values)"
        >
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
          :step="sliderRange(key).step"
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
  font:
    13px/1.2 system-ui,
    sans-serif;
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
