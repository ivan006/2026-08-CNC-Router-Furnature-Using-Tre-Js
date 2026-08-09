<script setup lang="ts">
import { reactive, computed } from "vue";
import {
  PCFSoftShadowMap,
  SRGBColorSpace,
  NoToneMapping,
  Shape,
  ExtrudeGeometry,
} from "three";
import { TresCanvas } from "@tresjs/core";
import { OrbitControls, ContactShadows } from "@tresjs/cientos";
import { BasicShadowMap } from "three";

// ============================================================
// DIMENSIONS — millimetres
//
// X = left ↔ right
// Y = back ↔ front
// Z = floor ↔ up
// ============================================================

const dims = {
  backRestShelfYv: 120,
  frontFootYv: 120,
  backFootYv: 180,
  seatYv: 500,
  feetSpanYv: 620,

  boardThickness: 18,

  chairWidthXv: 600,

  backRestHeightZv: 500,
  seatHeightZv: 450,
  sidePanelArchHeightZv: 220,
};

// ============================================================
// CONVERT mm → metres
// ============================================================

const t = computed(() => dims.boardThickness / 1000);

const sw = computed(() => dims.chairWidthXv / 1000);
const sd = computed(() => dims.seatYv / 1000);

const sh = computed(() => dims.seatHeightZv / 1000);
const bh = computed(() => dims.backRestHeightZv / 1000);

const archHeight = computed(() => dims.sidePanelArchHeightZv / 1000);

// Backrest angle
const backRad = computed(() => (14 * Math.PI) / 180);

// ============================================================
// SIDE PANEL
//
// Profile is drawn in Y/Z.
// Extruded through X by board thickness.
// ============================================================

const sidePanelGeometry = computed(() => {
  const feetSpan = dims.feetSpanYv / 1000;
  const frontFoot = dims.frontFootYv / 1000;
  const backFoot = dims.backFootYv / 1000;

  const frontEdge = -feetSpan / 2;
  const backEdge = feetSpan / 2;

  const frontFootEnd = frontEdge + frontFoot;
  const backFootStart = backEdge - backFoot;

  const kneeZ = archHeight.value * 0.7;

  const frontKneeY = frontFootEnd + (backFootStart - frontFootEnd) * 0.25;

  const backKneeY = frontFootEnd + (backFootStart - frontFootEnd) * 0.75;

  const apexY = (frontFootEnd + backFootStart) / 2;

  // Shape coordinates:
  // X = extrusion thickness
  // Y = chair depth
  // Z = chair height
  const shape = new Shape();

  shape.moveTo(frontEdge, 0);
  shape.lineTo(frontFootEnd, 0);

  // Four arch faces
  shape.lineTo(frontKneeY, kneeZ);
  shape.lineTo(apexY, archHeight.value);
  shape.lineTo(backKneeY, kneeZ);
  shape.lineTo(backFootStart, 0);

  // Rear foot
  shape.lineTo(backEdge, 0);

  // Rear support
  shape.lineTo(backEdge, sh.value + bh.value);

  // Top/front
  shape.lineTo(frontEdge, sh.value);

  shape.closePath();

  const geometry = new ExtrudeGeometry(shape, {
    depth: t.value,
    bevelEnabled: false,
  });

  // ExtrudeGeometry creates thickness along local Z.
  // Rotate so thickness becomes world X.
  geometry.rotateY(Math.PI / 2);

  return geometry;
});

// ============================================================
// WEBGL SETTINGS
// ============================================================

const gl = {
  clearColor: "#82DBC5",
  shadows: true,
  alpha: false,
  shadowMapType: BasicShadowMap,
  outputColorSpace: SRGBColorSpace,
  toneMapping: NoToneMapping,
};
</script>

<template>
  <TresCanvas v-bind="gl">
    <TresPerspectiveCamera :position="[1.2, 1, 1.2]" />

    <OrbitControls />

    <!-- =====================================================
         CHAIR FOUNDATION
         Everything inside this group is positioned relative
         to the chair's foundation coordinate system.
         ===================================================== -->

    <TresGroup :position="[0, 0, 0]">
      <!-- ===================================================
           LEFT SIDE / LEG PANEL
           =================================================== -->

      <TresMesh
        :geometry="sidePanelGeometry"
        :position="[-sw / 2 + t / 2, 0, 0]"
        cast-shadow
        receive-shadow
      >
        <TresMeshStandardMaterial color="#a9855f" />
      </TresMesh>

      <!-- ===================================================
           RIGHT SIDE / LEG PANEL
           =================================================== -->

      <TresMesh
        :geometry="sidePanelGeometry"
        :position="[sw / 2 - t / 2, 0, 0]"
        cast-shadow
        receive-shadow
      >
        <TresMeshStandardMaterial color="#a9855f" />
      </TresMesh>

      <!-- ===================================================
           SEAT
           Positioned relative to foundation
           =================================================== -->
      <TresMesh :position="[0, 0, sh - t / 2]" cast-shadow receive-shadow>
        <TresBoxGeometry :args="[sw, sd, t]" />
        <TresMeshStandardMaterial color="#c9a679" />
      </TresMesh>

      <!-- ===================================================
           BACKREST
           Positioned relative to foundation
           =================================================== -->

      <TresMesh
        :position="[
          0,

          -sd / 2 - (bh / 2) * Math.sin(backRad),

          sh + (bh / 2) * Math.cos(backRad),
        ]"
        :rotation="[-backRad, 0, 0]"
        cast-shadow
        receive-shadow
      >
        <TresBoxGeometry :args="[sw, t, bh]" />

        <TresMeshStandardMaterial color="#c9a679" />
      </TresMesh>

      <!-- ===================================================
           BACKREST TOP SHELF
           =================================================== -->

      <TresMesh
        :position="[
          0,

          -sd / 2 - bh * Math.sin(backRad),

          sh + bh * Math.cos(backRad),
        ]"
        :rotation="[-backRad, 0, 0]"
        cast-shadow
        receive-shadow
      >
        <TresBoxGeometry :args="[sw, dims.backRestShelfYv / 1000, t]" />

        <TresMeshStandardMaterial color="#b58d63" />
      </TresMesh>
    </TresGroup>

    <!-- =====================================================
         LIGHTING
         ===================================================== -->

    <ContactShadows />

    <TresDirectionalLight
      :position="[2, 3, 2]"
      :intensity="1.2"
      cast-shadow
      :shadow-mapSize-width="2048"
      :shadow-mapSize-height="2048"
      :shadow-camera-near="0.1"
      :shadow-camera-far="10"
      :shadow-camera-left="-1"
      :shadow-camera-right="1"
      :shadow-camera-top="1"
      :shadow-camera-bottom="-1"
      :shadow-bias="-0.001"
    />

    <TresAmbientLight :intensity="0.4" />
  </TresCanvas>
</template>
