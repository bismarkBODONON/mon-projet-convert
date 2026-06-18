<script setup>
import { ref } from 'vue'

const TAUX = 655.957
const montant = ref(1000)
const sens = ref('FCFA_TO_EURO')

function calculerResultat() {
  if (sens.value === 'FCFA_TO_EURO') {
    return (montant.value / TAUX).toFixed(2)
  } else {
    return (montant.value * TAUX).toFixed(2)
  }
}

const resultat = ref(calculerResultat())

function onMontantChange() {
  resultat.value = calculerResultat()
}

function inverserSens() {
  sens.value = sens.value === 'FCFA_TO_EURO' ? 'EURO_TO_FCFA' : 'FCFA_TO_EURO'
  montant.value = sens.value === 'FCFA_TO_EURO' ? 1000 : 10
  resultat.value = calculerResultat()
}
</script>

<template>
  <div class="convertisseur">
    <p class="sous-titre">Convertisseur de devises</p>

    <div class="bloc">
      <p class="label">Vous donnez</p>
      <div class="ligne">
        <input type="number" v-model="montant" @input="onMontantChange" />
        <span class="devise">{{ sens === 'FCFA_TO_EURO' ? 'FCFA' : 'Euro' }}</span>
      </div>
    </div>

    <div class="bouton-inverser">
      <button @click="inverserSens">⇅</button>
    </div>

    <div class="bloc bloc-resultat">
      <p class="label">Vous recevez</p>
      <div class="ligne">
        <span class="resultat">{{ resultat }}</span>
        <span class="devise">{{ sens === 'FCFA_TO_EURO' ? 'Euro' : 'FCFA' }}</span>
      </div>
    </div>

    <p class="taux-info">1 Euro = 655.957 FCFA</p>
  </div>
</template>

<style>
.convertisseur {
  max-width: 380px;
  margin: 50px auto;
  background: white;
  border: 1px solid #e0e0e0;
  border-radius: 16px;
  padding: 24px;
  font-family: Arial, sans-serif;
}
.sous-titre {
  text-align: center;
  font-size: 13px;
  color: #888;
  margin-bottom: 20px;
}
.bloc {
  background: #f5f5f5;
  border-radius: 10px;
  padding: 16px;
}
.bloc-resultat {
  background: #e8f8f0;
  border: 1px solid #42b883;
}
.label {
  font-size: 12px;
  color: #888;
  margin: 0 0 6px;
}
.ligne {
  display: flex;
  align-items: center;
  justify-content: space-between;
}
input {
  border: none;
  background: transparent;
  font-size: 24px;
  font-weight: bold;
  width: 100%;
  color: #1b1b1b;
}
.resultat {
  font-size: 26px;
  font-weight: bold;
  color: #1b6e4a;
}
.devise {
  font-size: 14px;
  font-weight: bold;
  color: #555;
}
.bouton-inverser {
  display: flex;
  justify-content: center;
  margin: -10px 0;
}
.bouton-inverser button {
  width: 36px;
  height: 36px;
  border-radius: 50%;
  border: 2px solid #42b883;
  background: white;
  color: #42b883;
  font-size: 16px;
  cursor: pointer;
  z-index: 1;
}
.taux-info {
  text-align: center;
  font-size: 12px;
  color: #aaa;
  margin-top: 16px;
}
</style>