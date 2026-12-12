# 🕵️ Informe del detective: Detective pablito

| | |
|---|---|
| **Detective** | Detective pablito |
| **Placa** | 2208 |
| **Cuenta pública** | [`GAFJYGUWYKJ6PRV64TBWC5RUCWZ27TJAGOHQHYLCMQMQBR2TDT7Q734C`](https://stellar.expert/explorer/testnet/account/GAFJYGUWYKJ6PRV64TBWC5RUCWZ27TJAGOHQHYLCMQMQBR2TDT7Q734C) |
| **Presupuesto** | 0.04 USDC |
| **Gasto total** | 0.031 USDC |
| **Sospechoso acusado** | kapchi |
| **Resultado** | ✅ Caso resuelto en el intento 1 · puesto 7 del ranking |

## Compras (cada una es un pago x402 público en Stellar testnet)

| Compra | Precio | Pago en Stellar Expert |
|---|---|---|
| `GET /pista/1` | 0.001 USDC | [ver pago](https://stellar.expert/explorer/testnet/tx/e7893c1c85552741554c75933e96b6355cc4acc329abb104b7921f8a14854c28) |
| `GET /pista/5` | 0.02 USDC | [ver pago](https://stellar.expert/explorer/testnet/tx/e51243bf7606df765ae02afe44d766d0e5300bb7d7b623ee7228423a1d8c587e) |
| `POST /acusar` → kapchi | 0.01 USDC | [ver pago](https://stellar.expert/explorer/testnet/tx/93744c6953205b36b249c664038ab2734be492e67ed960d17c50bda920deaafe) |

## Razonamiento

Paso 1 · comprar GET /pista/1: Para conocer el estado del candado y posibles accesos al almacén.

Paso 2 · comprar GET /pista/2: Necesitamos saber si hubo un apagón que facilitó el robo.

Paso 3 · comprar GET /pista/1: 

Paso 4 · comprar GET /pista/2: Para conocer quién estaba en la cuadra durante el robo y descartar a los sospechosos que no pudieron haber estado allí.

Paso 5 · comprar GET /pista/4: Obtener pista sobre los granos junto a la caja vacía para descartar sospechosos

Paso 6 · comprar GET /pista/5: Obtener testimonio directo del robo para identificar al culpable

Acusé a kapchi: pnpm caso:cerrar

---
_Generado con `pnpm caso:cerrar`. Caso: El Caso del Choclo Gigante · Stellar AI Lab - Cusco · red: Stellar testnet._
