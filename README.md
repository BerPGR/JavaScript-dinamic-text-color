# 🎨 Entendendo a função `getTextColor(hex)`

A função `getTextColor` serve para determinar **qual cor de texto (preto ou branco)** fica mais legível sobre uma cor de fundo em hexadecimal.  
A função faz isso calculando o **brilho (luminância)** da cor e escolhendo automaticamente a melhor cor de texto.

### OBS: Funciona no momento apenas para cores em HEX -> #123456 | #ABCDEF

---

## Código completo

```ts
function getTextColor(hex: string) {
  const c = hex.substring(1) // Aqui remove o '#' do inicio da cor HEX
  const rgb = parseInt(c, 16) // converte ex: "26B1C0" → número decimal

  const r = (rgb >> 16) & 0xff
  const g = (rgb >> 8) & 0xff
  const b = (rgb >> 0) & 0xff

  const luminance = 0.299 * r + 0.587 * g + 0.114 * b
  return luminance > 186 ? '#000000' : '#FFFFFF'
}
```
---

## Explicando passo a passo

<h2>1. Remove o # e converte o hexadecimal</h2>

```ts
parseInt("26B1C0", 16) // → 2535872
```
Esse número representa os canais RGB em sequencia binária:

```bash
00100110 11010100 11010000
   R         G         B
```
Cada grupo de 8 bits representa um canal (R - Red, G - Green, B - Blue)

---

<h2>2. Extraindo os canais de cor com operações bitwise</h2>

```js
  const r = (rgb >> 16) & 0xff
  const g = (rgb >> 8) & 0xff
  const b = (rgb >> 0) & 0xff
```

| Canal | Operação             | Explicação                                      | Resultado |
| ----- | -------------------- | ----------------------------------------------- | --------- |
| **R** | `(rgb >> 16) & 0xff` | Move 16 bits p/ direita e mantém últimos 8 bits | `38`      |
| **G** | `(rgb >> 8) & 0xff`  | Move 8 bits p/ direita e mantém últimos 8 bits  | `212`     |
| **B** | `(rgb >> 0) & 0xff`  | Mantém últimos 8 bits diretamente               | `208`     |

---

<h2>3. Calculo da luminância</h2>

```js
const luminance = 0.299 * r + 0.587 * g + 0.114 * b
```
Esses coeficientes vêm da percepção humana — o verde pesa mais.

## 4. Decide a cor do texto
```js
return luminance > 186 ? '#000000' : '#FFFFFF'
```
- Se a cor for clara, retorna preto (#000000);
- Se for escura, retorna branco (#FFFFFF).

| Cor (HEX) | RGB extraído   | Luminância | Texto sugerido |
| --------- | -------------- | ---------- | -------------- |
| `#26B1C0` | (38, 212, 208) | ≈ 159.5    | **Branco**     |
| `#FFDD00` | (255, 221, 0)  | ≈ 221.4    | **Preto**      |
| `#222222` | (34, 34, 34)   | ≈ 34.0     | **Branco**     |

---

# Exemplo de uso em Vue com Quasar

Vamos supor que você tem um projeto em que é salvo no banco de dados a cor de um card, você pode fazer da seguinte maneira:
```ts
<template>
  <q-card
    v-for="card in cards"
    :key="card.id"
    :style="{
      backgroundColor: card.color,
      color: getTextColor(card.color)
    }"
    class="q-pa-md"
  >
    <q-card-section>
      <div class="text-h6">{{ card.name }}</div>
    </q-card-section>
  </q-card>
</template>
```

```ts
<script setup lang="ts">
import { ref, onMounted } from 'vue'
import axios from 'axios'

interface CardData {
    id: string,
    name: string,
    color: string,
}

const cards = ref<CardData[] | []>([])

onMounted(async () => {
  const { data } = await axios.get<CardData[]>('http://url.com/?query=dado+que+possui+cor+no+banco')
  cards.value = data
})

function getTextColor(hex) {
  const c = hex.substring(1)
  const rgb = parseInt(c, 16)
  const r = (rgb >> 16) & 0xff
  const g = (rgb >> 8) & 0xff
  const b = (rgb >> 0) & 0xff
  const luminance = 0.299 * r + 0.587 * g + 0.114 * b
  return luminance > 186 ? '#000000' : '#FFFFFF'
}
</script>
```