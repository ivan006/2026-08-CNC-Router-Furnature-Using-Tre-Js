<script setup lang="ts">
import { Shape, PCFSoftShadowMap, SRGBColorSpace, NoToneMapping } from "three";
import { TresCanvas } from "@tresjs/core";
import { OrbitControls, ContactShadows } from "@tresjs/cientos";

// All measurements are in millimetres, then converted to metres for Three.js.
const dims = {
  backRestShelfYv: 120,
  frontFootYv: 50,
  backFootYv: 100,
  tailYv: 320,
  tailFootYv: 100,
  hipYv: 220,
  seatYv: 500,
  feetSpanYv: 620,

  boardThickness: 18,

  chairWidthXv: 600,

  backRestHeightZv: 500,
  seatHeightZv: 450,
  sidePanelFeetArchHeightZv: 320,
  sidePanelTailArchHeightZv: 220,
};

const backrestAngleDegrees = 12;
const mm = 0.001;
const panelDepth = dims.feetSpanYv * mm;
const seatDepth = dims.seatYv * mm;
const seatHeight = dims.seatHeightZv * mm;
const panelThickness = dims.boardThickness * mm;
const archHeight = dims.sidePanelFeetArchHeightZv * mm;
const tailArchHeight = dims.sidePanelTailArchHeightZv * mm;
const chairWidth = dims.chairWidthXv * mm;
const backrestAngle = (backrestAngleDegrees * Math.PI) / 180;
const shelfDepth = dims.backRestShelfYv * mm;
const frontFootDepth = dims.frontFootYv * mm;
const backFootDepth = dims.backFootYv * mm;
const tailDepth = dims.tailYv * mm;
const tailFootDepth = Math.min(dims.tailFootYv * mm, tailDepth);
const hipDepth = dims.hipYv * mm;
const backrestHeight = dims.backRestHeightZv * mm;
const backrestTopY =
  seatHeight + panelThickness + backrestHeight * Math.cos(backrestAngle);
const backrestTopZ = -panelDepth / 2 - backrestHeight * Math.sin(backrestAngle);
const backrestTopPanelX = -backrestTopZ;
const shelfBackPanelX = -backrestTopZ + shelfDepth;
const chairCenterY = backrestTopY / 2;
const chairCenterZ = (backrestTopZ - shelfDepth + panelDepth / 2) / 2;
const frontFootInnerX = -panelDepth / 2 + frontFootDepth;
const backFootInnerX = panelDepth / 2 - backFootDepth;
const backFootBackX = panelDepth / 2;
const backSupportBaseX = backFootBackX + tailDepth;
const hipSupportX = backFootBackX + hipDepth;
const archCenterX = (frontFootInnerX + backFootInnerX) / 2;
const tailArchRearX = backSupportBaseX - tailFootDepth;
const tailArchCenterX = (tailArchRearX + backFootBackX) / 2;
const tailArchWidth = tailArchRearX - backFootBackX;

// One CNC-cut side profile. The lower edge rises into a four-face arch,
// leaving a front and rear foot. Its rear edge reaches the shelf's outer edge.
const sidePanelShape = new Shape();
sidePanelShape.moveTo(-panelDepth / 2, 0);
sidePanelShape.lineTo(-panelDepth / 2, seatHeight);
sidePanelShape.lineTo(panelDepth / 2, seatHeight);
sidePanelShape.lineTo(backrestTopPanelX, backrestTopY);
sidePanelShape.lineTo(shelfBackPanelX, backrestTopY);
// hipYv forms the rear-side support vertex behind the backrest at seat height.
sidePanelShape.lineTo(hipSupportX, seatHeight);
// tailYv is the ground-level run from the rear foot to this support edge.
sidePanelShape.lineTo(backSupportBaseX, 0);
// tailFootYv reserves solid material at the rear before the tail arch starts.
sidePanelShape.lineTo(tailArchRearX, 0);
// A separate four-face arch opens the tail from the rear foot.
sidePanelShape.lineTo(
  tailArchRearX - tailArchWidth * 0.2,
  tailArchHeight * 0.76,
);
sidePanelShape.lineTo(tailArchCenterX + tailArchWidth * 0.12, tailArchHeight);
sidePanelShape.lineTo(tailArchCenterX - tailArchWidth * 0.12, tailArchHeight);
sidePanelShape.lineTo(
  backFootBackX + tailArchWidth * 0.2,
  tailArchHeight * 0.76,
);
sidePanelShape.lineTo(backFootBackX, 0);
sidePanelShape.lineTo(backFootInnerX, 0);
sidePanelShape.lineTo(
  backFootInnerX - (backFootInnerX - archCenterX) * 0.45,
  archHeight * 0.76,
);
sidePanelShape.lineTo(archCenterX + panelDepth * 0.08, archHeight);
sidePanelShape.lineTo(archCenterX - panelDepth * 0.08, archHeight);
sidePanelShape.lineTo(
  frontFootInnerX + (archCenterX - frontFootInnerX) * 0.45,
  archHeight * 0.76,
);
sidePanelShape.lineTo(frontFootInnerX, 0);
sidePanelShape.closePath();

const panelExtrusion = {
  depth: panelThickness,
  bevelEnabled: false,
};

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
  <TresCanvas v-bind="gl">
    <TresPerspectiveCamera
      :position="[1.5, 1.2, 1.5]"
      :look-at="[0, chairCenterY, chairCenterZ]"
    />
    <OrbitControls :target="[0, chairCenterY, chairCenterZ]" />

    <!-- Mirrored pair of solid sheet side-leg panels. -->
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

    <!-- Seat panel: a flat sheet resting across the two side-leg panels. -->
    <TresMesh
      :position="[0, seatHeight + panelThickness / 2, 0]"
      cast-shadow
      receive-shadow
    >
      <TresBoxGeometry :args="[chairWidth, panelThickness, seatDepth]" />
      <TresMeshStandardMaterial color="#c9a679" />
    </TresMesh>

    <!-- Backrest panel, hinged at the rear of the seat and reclining backward. -->
    <TresMesh
      :position="[
        0,
        seatHeight +
          panelThickness +
          (backrestHeight / 2) * Math.cos(backrestAngle),
        -panelDepth / 2 - (backrestHeight / 2) * Math.sin(backrestAngle),
      ]"
      :rotation="[-backrestAngle, 0, 0]"
      cast-shadow
      receive-shadow
    >
      <TresBoxGeometry :args="[chairWidth, backrestHeight, panelThickness]" />
      <TresMeshStandardMaterial color="#c9a679" />
    </TresMesh>

    <!-- Shelf extending behind the top edge of the backrest. -->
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
</template>
