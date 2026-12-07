<template>

  <q-page padding>

    <q-card class="q-pa-md">

      <q-card-section>

        <h5>Brojač klikova</h5>

        <p>Broj klikova: {{ broj }}</p>

      </q-card-section>



      <q-btn
        label="Prikaži"

        color="primary"

        @click="prikazi"

      />

    </q-card>
  </q-page>
</template>



<script setup>
import { ref } from 'vue'
const broj = ref(0)
function prikazi() {

  broj.value++

}

</script>