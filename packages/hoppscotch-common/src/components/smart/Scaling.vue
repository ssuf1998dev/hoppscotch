<template>
  <div class="flex">
    <HoppButtonSecondary
      filled
      :icon="IconMinus"
      class="rounded-s"
      @click="step('down')"
    />
    <HoppSmartInput
      v-model="num"
      :input-styles="classes['input-styles']"
      class="w-20"
      @blur.capture="blur"
      @keypress="inputting"
    ></HoppSmartInput>
    <HoppButtonSecondary
      filled
      :icon="IconPlus"
      class="rounded-e"
      @click="step('up')"
    />
  </div>
</template>

<script setup lang="ts">
import IconPlus from "~icons/lucide/plus"
import IconMinus from "~icons/lucide/minus"
import {
  applySetting,
  maxScaling,
  minScaling,
  scalingPrecision,
} from "~/newstore/settings"
import { useSetting } from "@composables/settings"
import { ref, watch } from "vue"
import { invokeAction } from "~/helpers/actions"

const scaling = useSetting("DESKTOP_SCALING")

watch(scaling, (value) => {
  invokeAction("settings.scaling", value)
})

const format = (value: number) => {
  if (Number.isNaN(value)) return "1"
  return Math.min(maxScaling, Math.max(minScaling, value))
    .toFixed(scalingPrecision)
    .replace(/(\.\d*?[1-9])0+$|\.0+$/, "$1")
}

const num = ref(format(scaling.value))

const step = (type: "down" | "up") => {
  num.value = format(Number(num.value) + 0.1 * (type === "down" ? -1 : 1))
}

const inputting = (evt: KeyboardEvent) => {
  Number.isNaN(Number(evt.key)) && evt.key !== "." && evt.preventDefault()
  evt.key === "." && num.value.includes(".") && evt.preventDefault()
}

const blur = (_evt: FocusEvent) => {
  num.value = format(Number(num.value))
}

watch(num, (value) => {
  applySetting(
    "DESKTOP_SCALING",
    Number.isNaN(Number(value)) ? 1 : Number(value)
  )
})
</script>

<style lang="scss" module="classes">
.input-styles {
  @apply rounded-l-none rounded-r-none !important;
  @apply text-center;
}
</style>
