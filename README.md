<!DOCTYPE html>
<html>
<head>
  <meta charset="UTF-8">
  <title>Non-Custodial Crypto Wallet</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <style>
    body { font-family: sans-serif; max-width: 600px; margin: auto; padding: 20px; }
    input, button, textarea { width: 100%; margin-top: 10px; padding: 10px; font-size: 16px; }
    #qrcode { margin: 20px auto; text-align: center; }
  </style>
</head>
<body>
  <h2>My Crypto Wallet (Ethereum)</h2>
  <button onclick="generateWallet()">Generate Wallet</button>
  <p><strong>Address:</strong> <span id="address"></span></p>
  <p><strong>Mnemonic:</strong></p>
  <textarea id="mnemonic" readonly></textarea>
  <p><strong>Private Key:</strong></p>
  <textarea id="privateKey" readonly></textarea>
  <div id="qrcode"></div>
  <script src="https://cdn.jsdelivr.net/npm/ethers@5.7.2/dist/ethers.umd.min.js"></script>
  <script src="https://cdn.jsdelivr.net/npm/qrcode/build/qrcode.min.js"></script>
  <script>
    async function generateWallet() {
      const wallet = ethers.Wallet.createRandom();
      document.getElementById('address').textContent = wallet.address;
      document.getElementById('mnemonic').value = wallet.mnemonic.phrase;
      document.getElementById('privateKey').value = wallet.privateKey;
      QRCode.toCanvas(document.getElementById('qrcode'), wallet.address, { width: 200 }, function (error) {
        if (error) console.error(error);
      });
    }
  </script>
</body>
</html>
  # my-crypto-wallet
A simple non-custodial Ethereum wallet made with HTML and JavaScript.
