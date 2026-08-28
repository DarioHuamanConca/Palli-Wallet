# Demo: Conexión de dApp (Svelte) con Pali Wallet

Este repositorio contiene una demostración práctica construida con el framework **Svelte** y la librería **Ethers.js**, cumpliendo con los requisitos para conectar una dApp a **Pali Wallet**.

## Características Implementadas

1. **Iniciar sesión con Pali Wallet**: Utilizando `window.ethereum.request({ method: 'eth_requestAccounts' })`.
2. **Leer el address**: Obteniendo la dirección pública de la cuenta conectada.
3. **Leer el saldo**: Consultando el balance de la cuenta a través de Ethers.js y mostrándolo formateado en SYS/ETH.

## Requisitos Previos

- Tener instalado [Node.js](https://nodejs.org/).
- Tener instalada la extensión de [Pali Wallet](https://paliwallet.com/) en tu navegador (asegúrate de tenerla desbloqueada y lista para conectar).

## Instrucciones de Ejecución

1. **Clonar o descargar el repositorio**.
2. **Instalar las dependencias**:
   ```bash
   npm install
   ```
3. **Iniciar el servidor de desarrollo**:
   ```bash
   npm run dev
   ```
4. **Abrir la aplicación**: Ve a la URL que te muestra la terminal (usualmente `http://localhost:5173/`).
5. Haz clic en el botón **"Iniciar sesión con Pali Wallet"**, acepta la solicitud en la ventana emergente de Pali Wallet, y verás tu *Address* y *Saldo* en la pantalla.

## Tecnologías Utilizadas
- [Svelte](https://svelte.dev/) (Vite)
- [Ethers.js v6](https://docs.ethers.org/v6/)
