<template>
  <button type="button" class="download-image" :class="{ downloading }"
    :title="label" :aria-label="label" :aria-disabled="downloading" :aria-busy="downloading"
    v-on:click.stop="download">
    <svg viewBox="0 0 24 24" aria-hidden="true">
      <path d="M12 3v12m-5-5 5 5 5-5M4 16v5h16v-5" />
    </svg>
  </button>
  <span v-if="error" class="download-error" role="alert" v-on:click.stop>
    Download mislukt. Probeer opnieuw.
  </span>
</template>

<script setup lang="ts">
import { computed, onBeforeUnmount, ref } from 'vue'

const props = defineProps<{ iiifId: string }>()
const downloading = ref(false)
const error = ref(false)
const label = computed(() => downloading.value ? 'Downloaden…' : 'Download afbeelding in volledige resolutie')
let controller: AbortController | undefined

async function download() {
  if (downloading.value) return
  downloading.value = true
  error.value = false
  controller = new AbortController()
  const iiifId = props.iiifId
  try {
    // Use the original IIIF service, not the limited thumbnail endpoint.
    const response = await fetch(`https://dlc.services/iiif-img/7/1/${encodeURIComponent(iiifId)}/full/full/0/default.jpg`, {
      signal: controller.signal
    })
    if (!response.ok) throw new Error(`Download failed: ${response.status}`)
    const blob = await response.blob()
    if (!blob.type.startsWith('image/')) throw new Error('Expected an image')
    // A blob URL lets the browser honor the filename for this cross-origin image.
    const url = URL.createObjectURL(blob)
    const link = document.createElement('a')
    link.href = url
    link.download = `rijksdriehoeksmeting-${iiifId.replace(/[^a-zA-Z0-9_-]/g, '-')}.jpg`
    document.body.append(link)
    link.click()
    link.remove()
    window.setTimeout(() => URL.revokeObjectURL(url), 60_000)
  } catch {
    if (!controller.signal.aborted) error.value = true
  } finally {
    downloading.value = false
  }
}

onBeforeUnmount(() => controller?.abort())
</script>

<style scoped>
.download-image {
  position: absolute;
  top: 6px;
  right: 6px;
  display: flex;
  align-items: center;
  justify-content: center;
  width: 36px;
  height: 36px;
  padding: 7px;
  border: 1px solid rgb(255 255 255 / 60%);
  border-radius: 4px;
  background: rgb(0 0 0 / 80%);
  color: white;
  opacity: 0;
  transition: opacity 150ms ease;
}

:global(.iiif-image:hover .download-image),
.download-image:focus-visible,
.download-image.downloading {
  opacity: 1;
}

.download-image:hover {
  background: #333;
}

.download-image:focus-visible {
  outline: 2px solid white;
  outline-offset: 2px;
}

.download-image.downloading {
  cursor: progress;
}

svg {
  width: 100%;
  height: 100%;
  fill: none;
  stroke: currentColor;
  stroke-width: 1.75;
  stroke-linecap: round;
  stroke-linejoin: round;
}

.download-error {
  position: absolute;
  top: 48px;
  right: 6px;
  left: 6px;
  padding: 6px;
  background: rgb(0 0 0 / 85%);
  color: white;
  font: 13px/1.4 system-ui, sans-serif;
  text-align: center;
}

@media (hover: none), (pointer: coarse) {
  .download-image {
    opacity: 1;
    width: 44px;
    height: 44px;
  }
}

@media (prefers-reduced-motion: reduce) {
  .download-image {
    transition: none;
  }
}
</style>
