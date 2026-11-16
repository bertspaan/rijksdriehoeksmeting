<template>
  <div id="app">
    <template v-if="showIntro">
      <StandaloneText v-on:close="showIntro = false" />
    </template>
    <template v-else-if="locations">
      <div id="split">
        <LocationsMap :locations="locations" :initialCenter="initialCenter" v-on:update="updateImages" />
        <template v-if="images.length">
          <Images :images="images" numbered v-on:select-image="modalImage"/>
        </template>
        <template v-else>
          <NoImagesFound />
        </template>
      </div>
      <template v-if="modal">
        <ModalImage :photos="modal.location.properties.photos" :pointNumber="pointNumber" :photoIndex="modal.photoIndex"
          v-on:select-photo="selectPhoto" v-on:close="closePhoto" />
      </template>
    </template>
    <template v-else>
      <Loading />
    </template>
  </div>
</template>

<script setup lang="ts">
import { computed, onBeforeUnmount, onMounted, ref, shallowRef } from 'vue'
import axios from 'axios'
import LocationsMap from './components/Map.vue'
import Images from './components/Images.vue'
import Loading from './components/Loading.vue'
import ModalImage from './components/ModalImage.vue'
import StandaloneText from './components/StandaloneText.vue'
import NoImagesFound from './components/NoImagesFound.vue'
import type { Locations, LocationFeature } from './types'

const showIntro = ref(true)
const locations = shallowRef<Locations>()
const images = ref<LocationFeature[]>([])
const modal = shallowRef<{ location: LocationFeature; photoIndex: number }>()
const initialCenter = shallowRef<[number, number]>()
const pointNumber = computed(() => {
  const index = images.value.findIndex((image) => image.id === modal.value?.location.id)
  return index >= 0 ? index + 1 : undefined
})

function updateImages(ids: number[], mapMoved: boolean) {
  if (mapMoved) showIntro.value = false
  images.value = ids.map((id) => locations.value!.features[id])
}

function setPhotoUrl(iiifId?: string) {
  const url = new URL(window.location.href)
  if (iiifId) url.searchParams.set('photo', iiifId)
  else url.searchParams.delete('photo')
  if (url.href !== window.location.href) window.history.pushState(null, '', url)
  syncPhotoFromUrl()
}

function syncPhotoFromUrl() {
  const iiifId = new URL(window.location.href).searchParams.get('photo')
  modal.value = undefined
  if (!iiifId) return
  for (const location of locations.value?.features ?? []) {
    const photoIndex = location.properties.photos.findIndex((photo) => photo.iiifId === iiifId)
    if (photoIndex < 0) continue
    modal.value = { location, photoIndex }
    showIntro.value = false
    return
  }
}

function modalImage(location: LocationFeature) {
  setPhotoUrl(location.properties.photos[0].iiifId)
}

function selectPhoto(index: number) {
  const photo = modal.value?.location.properties.photos[index]
  if (photo) setPhotoUrl(photo.iiifId)
}

function closePhoto() {
  setPhotoUrl()
}

onMounted(async () => {
  window.addEventListener('popstate', syncPhotoFromUrl)
  const response = await axios.get<Locations>(`${import.meta.env.BASE_URL}locations.display.geojson`)
  locations.value = response.data
  syncPhotoFromUrl()
  if (modal.value) {
    const [lng, lat] = modal.value.location.geometry.coordinates
    initialCenter.value = [lng, lat]
  }
})

onBeforeUnmount(() => window.removeEventListener('popstate', syncPhotoFromUrl))
</script>

<style>
@import './assets/main.css';

#split {
  width: 100%;
  height: 100%;
  display: flex;
  flex-direction: row;
  align-items: center;
  justify-content: center;
}

#split > * {
  width: 50%;
  height: 100%;
  position: relative;
}

@media screen and (orientation: portrait) {
  #split {
    flex-direction: column;
  }

  #split > * {
    width: 100%;
    height: 50%;
  }
}
</style>
