<script setup>

import axios from 'axios'

import {ref} from 'vue'

const urunler = ref([])

const urunleriGetir = async () => {

const cevap = await axios.get("https://dummyjson.com/products")

urunler.value = cevap.data.products

}
</script>

<template>

  <h1>Perakende Paneli</h1>
 <button @click="urunleriGetir">Ürünleri Getir</button>

 <ul>
  <li v-for="urun in urunler" :key="urun.id">
    <p>Ürün Adı: {{urun.title }}</p>
    Ürün Fiyatı: {{ urun.price }} TL</li>
  </ul>
</template>
