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

const gl = {
  clearColor: "#82DBC5",
  shadows: true,
  alpha: false,
  shadowMapType: PCFSoftShadowMap,
  outputColorSpace: SRGBColorSpace,
  toneMapping: NoToneMapping,
};

// --- parametric chair dims (mm, scaled to m for scene) ---
const dims = reactive({
  seatWidth: 420,
  seatDepth: 400,
  seatHeight: 450, // floor to seat top
  backHeight: 420, // backrest height above seat
  backAngle: 14, // degrees, tilt back
  panelThickness: 18, // sheet stock thickness
  grooveWidth: 160, // width of the arch notch at bottom of side panel
  grooveHeight: 220, // how far up the notch cuts (creates the feet) - deeper now
});

const mm = 0.001;
const sw = computed(() => dims.seatWidth * mm);
const sd = computed(() => dims.seatDepth * mm);
const sh = computed(() => dims.seatHeight * mm);
const bh = computed(() => dims.backHeight * mm);
const t = computed(() => dims.panelThickness * mm);
const gw = computed(() => dims.grooveWidth * mm);
const gh = computed(() => dims.grooveHeight * mm);
const backRad = computed(() => (dims.backAngle * Math.PI) / 180);

// Side panel profile (X = depth, Y = height), with a triangular notch cut
// up from the bottom-center so the panel splits into a front foot + back foot.
const sidePanelGeometry = computed(() => {
  const halfDepth = sd.value / 2;
  const halfGroove = gw.value / 2;

  // 4-facet arch: foot -> knee -> apex -> knee -> foot
  // Bottom facets (foot->knee): steep, near-vertical — cuts deep before curving in.
  // Top facets (knee->apex): flat, gentle slope — forms a wide, low crown.
  const leftKnee = { x: -halfGroove * 0.75, y: gh.value * 0.7 };
  const rightKnee = { x: halfGroove * 0.75, y: gh.value * 0.7 };
  const apex = { x: 0, y: gh.value };

  const shape = new Shape();
  shape.moveTo(-halfDepth, 0);
  shape.lineTo(-halfGroove, 0);
  shape.lineTo(leftKnee.x, leftKnee.y); // surface 1
  shape.lineTo(apex.x, apex.y); // surface 2
  shape.lineTo(rightKnee.x, rightKnee.y); // surface 3
  shape.lineTo(halfGroove, 0); // surface 4
  shape.lineTo(halfDepth, 0);
  shape.lineTo(halfDepth, sh.value);
  shape.lineTo(-halfDepth, sh.value);
  shape.closePath();

  const geo = new ExtrudeGeometry(shape, {
    depth: t.value,
    bevelEnabled: false,
    curveSegments: 1,
  });
  geo.translate(0, 0, -t.value / 2); // center thickness on local origin
  geo.rotateY(Math.PI / 2); // extrusion axis (local Z) -> world X
  return geo;
});
</script>

<template>
  <TresCanvas v-bind="gl">
    <TresPerspectiveCamera
      :position="[1.2, 1, 1.2]"
      :look-at="[0, sh / 2, 0]"
    />
    <OrbitControls />

    <!-- Seat panel -->
    <TresMesh :position="[0, sh, 0]" cast-shadow receive-shadow>
      <TresBoxGeometry :args="[sw, t, sd]" />
      <TresMeshStandardMaterial color="#c9a679" />
    </TresMesh>

    <!-- Backrest panel, leaning back -->
    <TresMesh
      :position="[
        0,
        sh + (bh / 2) * Math.cos(backRad),
        -sd / 2 - (bh / 2) * Math.sin(backRad),
      ]"
      :rotation="[-backRad, 0, 0]"
      cast-shadow
      receive-shadow
    >
      <TresBoxGeometry :args="[sw, bh, t]" />
      <TresMeshStandardMaterial color="#c9a679" />
    </TresMesh>

    <!-- Left side panel: solid sheet with triangular foot groove -->
    <TresMesh
      :geometry="sidePanelGeometry"
      :position="[-sw / 2 + t / 2, 0, 0]"
      cast-shadow
      receive-shadow
    >
      <TresMeshStandardMaterial color="#a9855f" />
    </TresMesh>

    <!-- Right side panel: solid sheet with triangular foot groove -->
    <TresMesh
      :geometry="sidePanelGeometry"
      :position="[sw / 2 - t / 2, 0, 0]"
      cast-shadow
      receive-shadow
    >
      <TresMeshStandardMaterial color="#a9855f" />
    </TresMesh>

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
