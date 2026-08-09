<script setup lang="ts">
import { Shape, PCFSoftShadowMap, SRGBColorSpace, NoToneMapping } from "three";
import { TresCanvas } from "@tresjs/core";
import { OrbitControls, ContactShadows } from "@tresjs/cientos";

// All measurements are in millimetres, then converted to metres for Three.js.
const dims = {
  chairWidth: 600,
  panelDepth: 620,
  seatHeight: 450,
  backSupportHeight: 500,
  backrestAngle: 12,
  shelfDepth: 160,
  boardThickness: 18,
  archHeight: 220,
};

const mm = 0.001;
const panelDepth = dims.panelDepth * mm;
const seatHeight = dims.seatHeight * mm;
const panelThickness = dims.boardThickness * mm;
const archHeight = dims.archHeight * mm;
const chairWidth = dims.chairWidth * mm;
const backrestAngle = (dims.backrestAngle * Math.PI) / 180;
const shelfDepth = dims.shelfDepth * mm;
const backrestHeight = dims.backSupportHeight * mm;
const backrestTopY = seatHeight + panelThickness + backrestHeight * Math.cos(backrestAngle);
const backrestTopZ = -panelDepth / 2 - backrestHeight * Math.sin(backrestAngle);
const backrestTopPanelX = -backrestTopZ;
const shelfBackPanelX = -backrestTopZ + shelfDepth;
const chairCenterY = backrestTopY / 2;
const chairCenterZ = (backrestTopZ - shelfDepth + panelDepth / 2) / 2;

// One CNC-cut side profile. The lower edge rises into a four-face arch,
// leaving a front and rear foot. Its rear edge reaches the shelf's outer edge.
const sidePanelShape = new Shape();
sidePanelShape.moveTo(-panelDepth / 2, 0);
sidePanelShape.lineTo(-panelDepth / 2, seatHeight);
sidePanelShape.lineTo(panelDepth / 2, seatHeight);
sidePanelShape.lineTo(backrestTopPanelX, backrestTopY);
sidePanelShape.lineTo(shelfBackPanelX, backrestTopY);
sidePanelShape.lineTo(shelfBackPanelX, 0);
sidePanelShape.lineTo(panelDepth * 0.34, 0);
sidePanelShape.lineTo(panelDepth * 0.25, archHeight * 0.76);
sidePanelShape.lineTo(panelDepth * 0.08, archHeight);
sidePanelShape.lineTo(-panelDepth * 0.08, archHeight);
sidePanelShape.lineTo(-panelDepth * 0.25, archHeight * 0.76);
sidePanelShape.lineTo(-panelDepth * 0.34, 0);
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
    <TresPerspectiveCamera :position="[1.5, 1.2, 1.5]" :look-at="[0, chairCenterY, chairCenterZ]" />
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
    <TresMesh :position="[0, seatHeight + panelThickness / 2, 0]" cast-shadow receive-shadow>
      <TresBoxGeometry :args="[chairWidth, panelThickness, panelDepth]" />
      <TresMeshStandardMaterial color="#c9a679" />
    </TresMesh>

    <!-- Backrest panel, hinged at the rear of the seat and reclining backward. -->
    <TresMesh
      :position="[
        0,
        seatHeight + panelThickness + (dims.backSupportHeight * mm / 2) * Math.cos(backrestAngle),
        -panelDepth / 2 - (dims.backSupportHeight * mm / 2) * Math.sin(backrestAngle),
      ]"
      :rotation="[-backrestAngle, 0, 0]"
      cast-shadow
      receive-shadow
    >
      <TresBoxGeometry :args="[chairWidth, dims.backSupportHeight * mm, panelThickness]" />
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
