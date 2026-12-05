<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>EIP-7702 Contract Attach (X Layer)</title>
  <style>
    body {
      font-family: system-ui, -apple-system, sans-serif;
      background-color: #0f172a;
      color: #f8fafc;
      display: flex;
      justify-content: center;
      align-items: center;
      min-height: 100vh;
      margin: 0;
      padding: 16px;
    }
    .card {
      background: #1e293b;
      padding: 24px;
      border-radius: 16px;
      width: 100%;
      max-width: 420px;
      box-shadow: 0 10px 25px rgba(0,0,0,0.5);
    }
    h2 { margin-top: 0; color: #38bdf8; font-size: 20px; }
    .info {
      background: #0f172a;
      padding: 12px;
      border-radius: 8px;
      font-size: 13px;
      margin-bottom: 16px;
      word-break: break-all;
      border: 1px solid #334155;
    }
    label { display: block; margin-bottom: 8px; font-size: 14px; color: #cbd5e1; }
    input {
      width: 100%;
      padding: 12px;
      border-radius: 8px;
      border: 1px solid #475569;
      background: #0f172a;
      color: white;
      font-size: 14px;
      box-sizing: border-box;
      margin-bottom: 16px;
    }
    button {
      width: 100%;
      padding: 14px;
      background: #2563eb;
      color: white;
      border: none;
      border-radius: 8px;
      font-size: 16px;
      font-weight: bold;
      cursor: pointer;
    }
    button:disabled { background: #475569; }
    #status {
      margin-top: 16px;
      padding: 12px;
      border-radius: 8px;
      font-size: 13px;
      word-break: break-all;
      display: none;
    }
    .success { background: #064e3b; color: #6ee7b7; border: 1px solid #059669; }
    .error { background: #7f1d1d; color: #fca5a5; border: 1px solid #dc2626; }
    .loading { background: #1e3a8a; color: #93c5fd; border: 1px solid #2563eb; }
  </style>
</head>
<body>

<div class="card">
  <h2>EIP-7702 Contract Attach</h2>
  
  <div class="info">
    <strong>Network:</strong> X Layer Mainnet (ID: 196)<br><br>
    <strong>Contract Address:</strong><br>
    0x3897dd64b5e3571112f9da3e7c9c023dc8b32218
  </div>

  <label for="pk">Apni Private Key Dalein (0x ke saath):</label>
  <input type="password" id="pk" placeholder="0x...">

  <button id="attachBtn">Attach Contract Now</button>

  <div id="status"></div>
</div>

<script type="module">
  import { createWalletClient, http, defineChain } from 'https://esm.sh';
  import { privateKeyToAccount } from 'https://esm.sh';

  const CONTRACT_ADDRESS = '0x3897dd64b5e3571112f9da3e7c9c023dc8b32218';

  const xLayer = defineChain({
    id: 196,
    name: 'X Layer Mainnet',
    nativeCurrency: { name: 'OKB', symbol: 'OKB', decimals: 18 },
    rpcUrls: {
      default: { http: ['https://xlayer.tech'] },
    },
  });

  const btn = document.getElementById('attachBtn');
  const statusDiv = document.getElementById('status');

  function showStatus(msg, type) {
    statusDiv.style.display = 'block';
    statusDiv.className = type;
    statusDiv.innerHTML = msg;
  }

  btn.addEventListener('click', async () => {
    let pk = document.getElementById('pk').value.trim();
    if (!pk) 
      showStatus('
      return;(0xd826113b549e35d23e76db65426fb01e2732008e02aef4ac99881c5237c21cf5)
    }
    if (!pk.startsWith('0x')) {
      pk = '0x' + pk;
    }

    btn.disabled = true;
    showStatus('⏳ Authorization sign ho rahi hai...', 'loading');

    try {
      const account = privateKeyToAccount(pk);
      const walletClient = createWalletClient({
        account,
        chain: xLayer,
        transport: http(),
      });

      const authorization = await walletClient.signAuthorization({
        contractAddress: CONTRACT_ADDRESS,
      });

      showStatus('⏳ Transaction X Layer par bheji ja rahi hai...', 'loading');

      const txHash = await walletClient.sendTransaction({
        authorizationList: [authorization],
        to: account.address,
        data: '0x',
      });

      showStatus(
        `✅ <strong>Kamyabi! Contract Attach Ho Gaya.</strong><br><br>
        <strong>Wallet:</strong> ${account.address}<br><br>
        <strong>Tx Hash:</strong> ${txHash}<br><br>
        <a href="https://oklink.com{txHash}" target="_blank" style="color:#38bdf8;">Explorer par dekhein</a>`,
        'success'
      );
    } catch (err) {
      showStatus(`❌ <strong>Error:</strong> ${err.shortMessage || err.message}`, 'error');
    } finally {
      btn.disabled = false;
    }
  });
</script>

</body>
</html>

