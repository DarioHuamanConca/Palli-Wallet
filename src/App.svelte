<script>
  import { onMount } from 'svelte';
  import { ethers } from 'ethers';

  let address = '';
  let balance = '';
  let errorMsg = '';
  let isWalletInstalled = false;
  let isLoading = false;

  onMount(() => {
    // Check if Pali Wallet (or any injected ethereum provider) is available
    setTimeout(() => {
      if (typeof window !== 'undefined' && (window.ethereum || window.pali || window.syscoin)) {
        isWalletInstalled = true;
      }
    }, 500);
  });

  async function connectWallet() {
    errorMsg = '';
    isLoading = true;
    try {
      const walletProvider = window.ethereum || window.syscoin || window.pali;

      if (!walletProvider) {
        errorMsg = 'No se detectó un proveedor Web3. Instala Pali Wallet y recarga.';
        isLoading = false;
        return;
      }

      // 1. Iniciar sesión (Request account access)
      const accounts = await walletProvider.request({ method: 'eth_requestAccounts' });
      
      if (accounts && accounts.length > 0) {
        // 2. Leer el address
        address = accounts[0];
        
        // Ethers.js requiere una dirección EVM (que empiece con 0x). 
        // Si es una dirección de Bitcoin/Syscoin (ej. bc1q...), lanzará error de ENS.
        if (!address.toLowerCase().startsWith('0x')) {
          throw new Error('Estás en una red UTXO (Bitcoin/Syscoin). Por favor, abre Pali Wallet, ve a las opciones de red y cambia a una red EVM (como Syscoin Rollux o Ethereum) para poder leer el saldo con Ethers.js.');
        }
        
        // 3. Leer el saldo usando ethers.js
        const provider = new ethers.BrowserProvider(walletProvider);
        const balanceBigInt = await provider.getBalance(address);
        
        // Convertir el balance a Ether/SYS
        balance = ethers.formatEther(balanceBigInt);
      } else {
         errorMsg = 'No se obtuvo ninguna cuenta.';
      }
    } catch (err) {
      console.error(err);
      // Extraemos el mensaje real o manejamos el error de ENS explícitamente
      if (err.message && err.message.includes('getEnsAddress')) {
         errorMsg = 'La dirección no es EVM válida. Cambia de red en tu Pali Wallet a una EVM (ej. Rollux).';
      } else {
         errorMsg = err.message ? err.message : 'Ocurrió un error al conectar.';
      }
    } finally {
      isLoading = false;
    }
  }
</script>

<main class="container">
  <div class="glass-card">
    <div class="header">
      <div class="pulse-dot" class:connected={address}></div>
      <span class="status-text">{address ? 'Conectado' : 'Desconectado'}</span>
    </div>

    <h1>Pali Wallet Demo</h1>
    <p class="subtitle">dApp desarrollada en Svelte con Ethers.js</p>
    
    {#if errorMsg}
      <div class="error-banner">
        <p>{errorMsg}</p>
      </div>
    {/if}

    {#if !address}
      <div class="action-section">
        <button class="primary-btn" on:click={connectWallet} disabled={isLoading}>
          {isLoading ? 'Conectando...' : 'Conectar Wallet'}
        </button>
        {#if !isWalletInstalled}
          <p class="note">Asegúrate de tener Pali Wallet instalado y desbloqueado.</p>
        {/if}
      </div>
    {:else}
      <div class="wallet-data animate-in">
        <div class="data-row">
          <span class="label">Address</span>
          <span class="value">{address.slice(0,6)}...{address.slice(-4)}</span>
        </div>
        <div class="divider"></div>
        <div class="data-row">
          <span class="label">Saldo</span>
          <span class="value highlight">{Number(balance).toFixed(4)} SYS</span>
        </div>
      </div>
    {/if}
  </div>
</main>

<style>
  .container {
    width: 100vw;
    display: flex;
    justify-content: center;
    align-items: center;
    padding: 20px;
  }

  .glass-card {
    background: rgba(255, 255, 255, 0.03);
    backdrop-filter: blur(10px);
    border: 1px solid rgba(255, 255, 255, 0.08);
    border-radius: 24px;
    padding: 40px;
    width: 100%;
    max-width: 420px;
    box-shadow: 0 20px 40px rgba(0, 0, 0, 0.4);
    display: flex;
    flex-direction: column;
    align-items: center;
    text-align: center;
    transition: all 0.3s ease;
  }

  .header {
    display: flex;
    align-items: center;
    gap: 8px;
    margin-bottom: 24px;
    background: rgba(0, 0, 0, 0.2);
    padding: 6px 14px;
    border-radius: 20px;
  }

  .pulse-dot {
    width: 8px;
    height: 8px;
    background-color: #f44336;
    border-radius: 50%;
    box-shadow: 0 0 10px rgba(244, 67, 54, 0.5);
  }

  .pulse-dot.connected {
    background-color: #4caf50;
    box-shadow: 0 0 10px rgba(76, 175, 80, 0.5);
  }

  .status-text {
    font-size: 0.75rem;
    text-transform: uppercase;
    letter-spacing: 1px;
    color: #999;
  }

  h1 {
    font-size: 1.8rem;
    font-weight: 600;
    margin: 0 0 8px 0;
    color: #ffffff;
    letter-spacing: -0.5px;
  }

  .subtitle {
    font-size: 0.95rem;
    color: #888;
    margin: 0 0 32px 0;
  }

  .action-section {
    width: 100%;
    display: flex;
    flex-direction: column;
    gap: 16px;
  }

  .primary-btn {
    background: #ffffff;
    color: #000000;
    border: none;
    padding: 16px;
    border-radius: 12px;
    font-size: 1rem;
    font-weight: 600;
    cursor: pointer;
    width: 100%;
    transition: transform 0.2s, opacity 0.2s;
  }

  .primary-btn:hover {
    transform: translateY(-2px);
    opacity: 0.9;
  }

  .primary-btn:active {
    transform: translateY(0);
  }

  .primary-btn:disabled {
    opacity: 0.5;
    cursor: not-allowed;
    transform: none;
  }

  .note {
    font-size: 0.8rem;
    color: #666;
  }

  .error-banner {
    background: rgba(244, 67, 54, 0.1);
    border: 1px solid rgba(244, 67, 54, 0.2);
    color: #ff8a80;
    padding: 12px 16px;
    border-radius: 8px;
    margin-bottom: 24px;
    font-size: 0.85rem;
    width: 100%;
  }

  .wallet-data {
    width: 100%;
    background: rgba(0, 0, 0, 0.3);
    border-radius: 16px;
    padding: 24px;
  }

  .data-row {
    display: flex;
    justify-content: space-between;
    align-items: center;
  }

  .label {
    color: #888;
    font-size: 0.9rem;
  }

  .value {
    color: #fff;
    font-family: monospace;
    font-size: 1.05rem;
  }

  .highlight {
    color: #4caf50;
    font-weight: bold;
  }

  .divider {
    height: 1px;
    background: rgba(255, 255, 255, 0.05);
    margin: 16px 0;
  }

  .animate-in {
    animation: slideUp 0.4s cubic-bezier(0.16, 1, 0.3, 1) forwards;
  }

  @keyframes slideUp {
    from {
      opacity: 0;
      transform: translateY(10px);
    }
    to {
      opacity: 1;
      transform: translateY(0);
    }
  }
</style>
