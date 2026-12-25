<script setup>

import axios from 'axios'

import {ref,onMounted} from 'vue'

const urunler = ref([])

const yukleniyor = ref(false)

const hataMesaji = ref("")

const aranan = ref("")

const aramaYapildi=ref(false)

const sayfa=ref(1)

const toplamUrun=ref(0)

const sayfaBasi = 10

onMounted(()=>{urunleriGetir()})

const urunAra = async () => {

if(aranan.value.trim()===""){

  hataMesaji.value="Lütfen Aranacak Ürünün Bilgisini Giriniz"
  return
}

yukleniyor.value = true
hataMesaji.value = ""

try{
  const filtreCevap = await axios.get("https://dummyjson.com/products/search",{
  params:{
    q:aranan.value
  }
})
urunler.value = filtreCevap.data.products
aramaYapildi.value=true
}

catch(hata){
  console.error(hata)
  hataMesaji.value = "Ürünler Aranırken Bir Hata Oldu Lütfen Bağlantınızı Kontrol Edin..."

}

finally{
  yukleniyor.value = false
}
}

const urunleriGetir = async () => {

yukleniyor.value = true
hataMesaji.value = ""

try{
  const cevap = await axios.get("https://dummyjson.com/products",{
    params:{
      limit:sayfaBasi,
      skip:(sayfa.value-1)*sayfaBasi
    }
  })

urunler.value = cevap.data.products
toplamUrun.value=cevap.data.total

} 
catch(hata){
  console.error(hata)
  hataMesaji.value = "Ürünler Yüklenirken Bir Hata Oldu Lütfen Bağlantınızı Kontrol Edin..."
}
finally{
  yukleniyor.value = false
}

}

const oncekiSayfa = async()=>{

  if(sayfa.value>1){
    sayfa.value-=1
    urunleriGetir()
  }
}

const sonrakiSayfa = async()=>{
  if(sayfa.value*sayfaBasi<toplamUrun.value){
    sayfa.value+=1
    urunleriGetir()
  }
}

</script>

<template>

  <h1>Perakende Paneli</h1>
<div>
  <input type="text" placeholder="Ürün Ara" v-model="aranan" @keyup.enter="urunAra"/>
  <button @click="urunAra">Ara</button>
</div>
<div>
 <button @click="urunleriGetir">Ürünleri Getir</button>
 </div>
 <p  v-if="yukleniyor" style="color:green"> Ürünler Yükleniyor...</p>
 <p v-else-if="hataMesaji" style="color:red">{{hataMesaji}}</p>
 <p v-else-if="aramaYapildi && urunler.length===0">Aradığınız kriterde ürün bulunamadı</p>
 <p v-else-if="urunler.length===0">Ürünleri Listelemek İçin Butona Basabilirsiniz</p>
 <ul v-else>
  <li v-for="urun in urunler" :key="urun.id">
    <p>Ürün Adı: {{urun.title }}</p>
    <p>Ürün Fiyatı: {{ urun.price }} TL</p>
  </li>
  </ul>
  <div style="display: flex; justify-content: center; align-items: center; gap: 12px; margin-top: 16px;">
  <button :disabled="sayfa === 1 || yukleniyor" @click="oncekiSayfa">Önceki Sayfa</button>
  <span>Sayfa: {{ sayfa }}</span>
  <button :disabled="sayfa * sayfaBasi >= toplamUrun || yukleniyor" @click="sonrakiSayfa">Sonraki Sayfa</button>
</div>

    
  
</template>
