# nerdcore
una app para nerds
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <title>NerdCore – Marketplace Seguro</title>
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <style>
    body {
      margin: 0;
      font-family: Arial, sans-serif;
      background: #0d0d0d;
      color: #fff;
    }
    header {
      background: #111;
      padding: 16px;
      text-align: center;
      font-size: 22px;
      font-weight: bold;
    }
    .container {
      padding: 20px;
      max-width: 900px;
      margin: auto;
    }
    .card {
      background: #1a1a1a;
      padding: 16px;
      border-radius: 8px;
      margin-bottom: 16px;
    }
    button {
      background: #00ff99;
      border: none;
      padding: 10px 14px;
      font-weight: bold;
      cursor: pointer;
      border-radius: 4px;
    }
    button.secondary {
      background: #444;
      color: #fff;
    }
    .hidden {
      display: none;
    }
    .warning {
      background: #222;
      border-left: 4px solid #00ff99;
      padding: 12px;
      margin-bottom: 16px;
      font-size: 14px;
    }
  </style>
</head>
<body>

<header>🎮 NerdCore Marketplace</header>

<div class="container">

  <!-- LOGIN -->
  <div id="login" class="card">
    <h2>Iniciar sesión</h2>
    <p>(Demo – no guarda datos reales)</p>
    <button onclick="login()">Entrar</button>
  </div>

  <!-- STORE -->
  <div id="store" class="hidden">
    <div class="warning">
      🔐 Todos los pagos en NerdCore usan <b>ESCROW</b>.  
      El dinero se libera solo cuando confirmas la entrega.
    </div>

    <div class="card">
      <h3>Cuenta Fortnite OG</h3>
      <p>Tipo: Digital</p>
      <p>Precio: $120</p>
      <button onclick="checkout()">Comprar</button>
    </div>

    <div class="card">
      <h3>Figura Goku SSJ</h3>
      <p>Tipo: Físico</p>
      <p>Precio: $250</p>
      <button onclick="checkout()">Comprar</button>
    </div>
  </div>

  <!-- CHECKOUT -->
  <div id="checkout" class="hidden card">
    <h2>Checkout seguro</h2>

    <p>Elegí método de pago:</p>
    <button onclick="pay('Fiat')">💳 Fiat</button>
    <button onclick="pay('Cripto')">🪙 Cripto</button>

    <div id="result" style="margin-top:16px;"></div>

    <br />
    <button class="secondary" onclick="back()">Volver</button>
  </div>

</div>

<script>
  function login() {
    document.getElementById("login").classList.add("hidden");
    document.getElementById("store").classList.remove("hidden");
  }

  function checkout() {
    document.getElementById("store").classList.add("hidden");
    document.getElementById("checkout").classList.remove("hidden");
  }

  function pay(type) {
    document.getElementById("result").innerHTML = `
      <div class="warning">
        ✅ Pago seleccionado: <b>${type}</b><br><br>
        🔒 El dinero queda retenido en <b>ESCROW</b>.<br>
        📦 El vendedor debe entregar.<br>
        👍 Vos confirmás y recién ahí se libera el pago.
      </div>
    `;
  }

  function back() {
    document.getElementById("checkout").classList.add("hidden");
    document.getElementById("store").classList.remove("hidden");
  }
</script>

</body>
</html>
