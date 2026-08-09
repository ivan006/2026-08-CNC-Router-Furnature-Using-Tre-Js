<script setup lang="ts">
import { extend } from "@tresjs/core";

import { reactive } from "vue";
import { BasicShadowMap, SRGBColorSpace, NoToneMapping } from "three";
import { TresCanvas } from "@tresjs/core";
import { OrbitControls, ContactShadows } from "@tresjs/cientos";

const gl = {
  clearColor: "#82DBC5",
  shadows: true,
  alpha: false,
  shadowMapType: BasicShadowMap,
  outputColorSpace: SRGBColorSpace,
  toneMapping: NoToneMapping,
};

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
</script>

<template>
  <TresCanvas v-bind="gl">
    <TresPerspectiveCamera :position="[9, 9, 9]" />
    <OrbitControls />
    <TresMesh>
      <TresBoxGeometry :args="[1, 1, 1]" />
      <TresMeshNormalMaterial />
    </TresMesh>
    <ContactShadows />
    <TresDirectionalLight :position="[0, 2, 4]" :intensity="1.2" cast-shadow />
  </TresCanvas>
</template>
