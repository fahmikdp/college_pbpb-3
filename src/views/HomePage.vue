<template>
  <ion-page>

    <ion-content :fullscreen="true">
      <div id="container">
        <div v-if="loading">
          <p>Memuat data...</p>
        </div>
        <div v-else-if="error">
          <p>Gagal memuat data: {{ error }}</p>
        </div>
        <div v-else>

          <ion-button style="margin-top: 20px;" @click="refreshPage">Refresh</ion-button>

          <ion-grid v-if="cryptoData.length > 0">
            <ion-row style="background-color: #FFF2CC; border: solid 1px #D0A81D;" v-for="data in cryptoData" :key="data.id">
              <ion-col size="2">
                <span>Rank</span> <br>
                {{ data.rank }}
              </ion-col>
              <ion-col style="text-align: left;">
                <span>{{ data.name }}</span> <br>
                {{ data.symbol }}
              </ion-col>
              <ion-col style="text-align: left;">
                <span>USD</span> <br>
                {{ parseFloat(data.price_usd).toFixed(2)  }}
              </ion-col>
            </ion-row>
          </ion-grid>
        </div>
      </div>
    </ion-content>
  </ion-page>
</template>

<script setup lang="ts">
import {
  IonContent, IonHeader, IonPage,
  IonRow, IonCol,
  IonGrid, IonButton
  } from '@ionic/vue';
import { ref, onMounted } from 'vue';
import axios from 'axios';

interface CryptoDataRes{
  id: string,
  name: string,
  symbol: string,
  price_usd: string,
  rank: number
}

interface ApiRes{
  data: CryptoDataRes[]
}

const API_URL = "https://api.coinlore.net/api/tickers/";
const cryptoData = ref<CryptoDataRes[]>([]);
const error = ref<String | null>(null);
const loading = ref(true);

const fetchCryptoData = async () => {
  
  try {
    
    const res = await axios.get<ApiRes>(API_URL);
    cryptoData.value = res.data.data;

  } catch (err) {
    if(axios.isAxiosError(err)){
      error.value = `Gagal mengambil data: ${err.message}`;
    }else{
      error.value = `Terjadi Kesalahan: ${(err as Error).message}`;
    }
  }finally{
    loading.value = false;
  }

}

const refreshPage = () => {
  window.location.reload();  
}

onMounted(() => {
  fetchCryptoData()
})
</script>

<style scoped>
#container {
  text-align: center;
  
  position: absolute;
  left: 0;
  right: 0;
  top: 50%; 
  transform: translateY(-7%);
}

span {
  font-size: 11px;
}

#container strong {
  font-size: 20px;
  line-height: 26px;
}

#container p {
  font-size: 16px;
  line-height: 22px;
  
  color: #8c8c8c;
  
  margin: 0;
}

#container a {
  text-decoration: none;
}
</style>
