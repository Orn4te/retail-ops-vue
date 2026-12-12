<script setup>

import axios from 'axios'

import {ref} from 'vue'

const urunler = ref([])

const yukleniyor = ref(false)

const hataMesaji = ref("")

const urunleriGetir = async () => {

yukleniyor.value = true
hataMesaji.value = ""

try{
  const cevap = await axios.get("https://dummyjson.com/products")

urunler.value = cevap.data.products

} 
catch(hata){
  console.error(hata)
  hataMesaji.value = "Ürünler Yüklenirken Bir Hata Oldu Lütfen Bağlantınızı Kontrol Edin..."
}
finally{
  yukleniyor.value = false
}

}
</script>

<template>

  <h1>Perakende Paneli</h1>

 <button @click="urunleriGetir">Ürünleri Getir</button>
 <p  v-if="yukleniyor" style="color:green"> Ürünler Yükleniyor...</p>
 <p v-else-if="hataMesaji" style="color:red">{{hataMesaji}}</p>
 <p v-else-if="urunler.length===0">Ürünleri Listelemek İçin Butona Basabilirsiniz</p>
 <ul v-else>
  <li v-for="urun in urunler" :key="urun.id">
    <p>Ürün Adı: {{urun.title }}</p>
    <p>Ürün Fiyatı: {{ urun.price }} TL</p>
  </li>
  </ul>
</template>
