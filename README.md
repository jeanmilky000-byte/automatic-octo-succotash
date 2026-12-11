<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Medivia Hunt & Loot Calculator</title>
  <script src="https://tailwindcss.com"></script>
  <style>
    body {
      background-color: #121417;
      color: #e2e8f0;
      font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
    }
    input[type="number"]::-webkit-inner-spin-button,
    input[type="number"]::-webkit-outer-spin-button {
      -webkit-appearance: none;
      margin: 0;
    }
    .medivia-panel {
      background-color: #1e2229;
      border: 1px solid #333a45;
      box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.5);
    }
    .medivia-input {
      background-color: #121417;
      border: 1px solid #3f4756;
      color: #f8fafc;
      transition: border-color 0.15s;
    }
    .medivia-input:focus {
      outline: none;
      border-color: #eab308;
    }
  </style>
</head>
<body class="min-h-screen p-4 md:p-6">
  <div class="max-w-7xl mx-auto space-y-6">
    <!-- Header -->
    <header class="medivia-panel rounded-lg p-4 flex flex-col md:flex-row items-center justify-between gap-4">
      <div>
        <h1 class="text-2xl font-bold text-amber-400 tracking-wide">⚔️ Medivia Hunt & Loot Splitter</h1>
        <p class="text-sm text-slate-400">Calcule suprimentos, lucro líquido e gere o resumo da hunt para compartilhar</p>
      </div>
      <div class="flex flex-wrap items-center gap-3">
        <button onclick="addPlayer()" class="bg-emerald-600 hover:bg-emerald-500 text-white font-semibold px-4 py-2 rounded text-sm transition cursor-pointer">
          + Adicionar Jogador
        </button>
        <button onclick="resetAll()" class="bg-rose-700 hover:bg-rose-600 text-white font-semibold px-4 py-2 rounded text-sm transition cursor-pointer">
          Limpar Tudo
        </button>
      </div>
    </header>

    <!-- Main Grid -->
    <div class="grid grid-cols-1 lg:grid-cols-12 gap-6">
      
      <!-- Left Column: Supply Prices & Players (7 cols) -->
      <div class="lg:col-span-7 space-y-6">
        
        <!-- Supply Unit Prices -->
        <section class="medivia-panel rounded-lg p-4">
          <div class="flex items-center justify-between mb-3">
            <h2 class="text-lg font-semibold text-amber-300">🧪 Preço Unitário dos Suprimentos (GP)</h2>
            <button onclick="addSupplyType()" class="text-xs bg-slate-700 hover:bg-slate-600 px-3 py-1.5 rounded text-slate-200 cursor-pointer">
              + Novo Suprimento
            </button>
          </div>
          <div id="supply-prices-grid" class="grid grid-cols-2 sm:grid-cols-3 md:grid-cols-4 gap-2.5"></div>
        </section>

        <!-- Players Section -->
        <section class="medivia-panel rounded-lg p-4">
          <h2 class="text-lg font-semibold text-amber-300 mb-3">🛡️ Jogadores na Hunt (Antes / Depois)</h2>
          <div id="players-container" class="grid grid-cols-1 md:grid-cols-2 gap-4"></div>
        </section>
      </div>

      <!-- Right Column: Loot Table & Summary (5 cols) -->
      <div class="lg:col-span-5 space-y-6">
        
        <!-- Loot Table -->
        <section class="medivia-panel rounded-lg p-4">
          <div class="flex items-center justify-between mb-3">
            <h2 class="text-lg font-semibold text-amber-300">💰 Loot da Hunt</h2>
            <button onclick="addLootItem()" class="bg-amber-600 hover:bg-amber-500 text-white text-xs font-semibold px-3 py-1.5 rounded cursor-pointer">
              + Adicionar Item
            </button>
          </div>

          <div class="overflow-x-auto">
            <table class="w-full text-sm text-left">
              <thead>
                <tr class="text-slate-400 border-b border-slate-700 text-xs uppercase">
                  <th class="py-2">Item</th>
                  <th class="py-2 w-20 text-center">Qtd</th>
                  <th class="py-2 w-24 text-right">Preço (GP)</th>
                  <th class="py-2 w-24 text-right">Total</th>
                  <th class="py-2 w-8"></th>
                </tr>
              </thead>
              <tbody id="loot-tbody" class="divide-y divide-slate-800"></tbody>
            </table>
          </div>
        </section>

        <!-- Summary & Distribution -->
        <section class="medivia-panel rounded-lg p-4 space-y-4 border-amber-500/40">
          <h2 class="text-lg font-semibold text-amber-300">📊 Resumo e Divisão</h2>

          <div class="grid grid-cols-2 gap-3 text-sm">
            <div class="bg-slate-900/80 p-3 rounded border border-slate-800">
              <div class="text-slate-400 text-xs">Total de Suprimentos</div>
              <div id="total-supplies" class="text-lg font-bold text-rose-400">0 gp</div>
            </div>
            <div class="bg-slate-900/80 p-3 rounded border border-slate-800">
              <div class="text-slate-400 text-xs">Total de Loot</div>
              <div id="total-loot" class="text-lg font-bold text-amber-400">0 gp</div>
            </div>
            <div class="bg-slate-900/80 p-3 rounded border border-slate-800">
              <div class="text-slate-400 text-xs">Lucro Líquido (Profit)</div>
              <div id="total-profit" class="text-lg font-bold text-emerald-400">0 gp</div>
            </div>
            <div class="bg-slate-900/80 p-3 rounded border border-slate-800">
              <div class="text-slate-400 text-xs">Lucro por Jogador</div>
              <div id="profit-per-player" class="text-lg font-bold text-cyan-400">0 gp</div>
            </div>
          </div>

          <!-- Payout Table -->
          <div>
            <h3 class="text-xs font-semibold uppercase tracking-wider text-slate-400 mb-2">Pagamento por Jogador (Gasto + Lucro)</h3>
            <div id="payout-list" class="space-y-2"></div>
          </div>

          <!-- Shareable Text -->
          <div class="pt-2 border-t border-slate-700 space-y-2">
            <div class="flex items-center justify-between">
              <span class="text-xs font-semibold text-slate-300">Texto para Compartilhar (Discord / Chat)</span>
              <button onclick="copySummary()" id="copy-btn" class="bg-indigo-600 hover:bg-indigo-500 text-white text-xs font-semibold px-3 py-1.5 rounded transition cursor-pointer">
                📋 Copiar Resumo
              </button>
            </div>
            <textarea id="share-text" readonly rows="8" class="w-full medivia-input rounded p-2.5 text-xs font-mono text-slate-300"></textarea>
          </div>
        </section>

      </div>
    </div>
  </div>

  <script>
    const COMMON_ITEMS = [
      { name: "Gold Coins / Trash", price: 1 },
      { name: "The Stinger", price: 7000 },
      { name: "Skull Staff", price: 6000 },
      { name: "Tower Shield", price: 8000 },
      { name: "Knight Armor", price: 5000 },
      { name: "The Sky Piercer", price: 16500 },
      { name: "Royal Helmet", price: 30000 },
      { name: "Dragon Scale Mail", price: 40000 },
      { name: "Boots of Haste", price: 30000 },
      { name: "Giant Sword", price: 17000 },
      { name: "Vampire Shield", price: 15000 },
      { name: "Demon Shield", price: 30000 },
      { name: "Magic Plate Armor", price: 90000 },
      { name: "Mastermind Shield", price: 50000 },
      { name: "Golden Legs", price: 30000 }
    ];

    let state = {
      supplies: [
        { id: 's1', name: 'UH Rune', price: 145 },
        { id: 's2', name: 'SD Rune', price: 260 },
        { id: 's3', name: 'GFB Rune', price: 195 },
        { id: 's4', name: 'Explo Rune', price: 330 },
        { id: 's5', name: 'Magic Wall', price: 850 },
        { id: 's6', name: 'Power Bolt / Arrow', price: 4 },
        { id: 's7', name: 'Time / Might Ring', price: 1500 },
        { id: 's8', name: 'Mana Fluid', price: 85 },
        { id: 's9', name: 'Life Ring', price: 110 },
        { id: 's10', name: 'HMM Rune', price: 85 },
        { id: 's11', name: 'Ih / Other', price: 50 }
      ],
      players: [
        {
          id: 'p1',
          name: 'Seco Malditos',
          usage: { s1:, s3:, s4:, s8:, s11: [25, 6] }
        },
        {
          id: 'p2',
          name: 'Jeanzito',
          usage: { s3:, s6:, s8: [335, 26] }
        },
        {
          id: 'p3',
          name: 'Nandão',
          usage: { s3:, s4:, s8:, s10: [28, 4] }
        }
      ],
      loot: [
        { id: 'l1', name: 'Gold Coins / Trash', qty: 76466, price: 1 },
        { id: 'l2', name: 'The Stinger', qty: 4, price: 7000 },
        { id: 'l3', name: 'Skull Staff', qty: 1, price: 6000 },
        { id: 'l4', name: 'Tower Shield', qty: 2, price: 8000 },
        { id: 'l5', name: 'Knight Armor', qty: 1, price: 5000 },
        { id: 'l6', name: 'The Sky Piercer', qty: 1, price: 16500 }
      ]
    };

    function formatGP(num) {
      return Math.round(num).toLocaleString('pt-BR');
    }

    function renderSupplyPrices() {
      const container = document.getElementById('supply-prices-grid');
      container.innerHTML = state.supplies.map((s, idx) => `
        <div class="bg-slate-900/70 p-2 rounded border border-slate-800 flex flex-col gap-1">
          <div class="flex items-center justify-between gap-1">
            <input type="text" value="${s.name}" onchange="updateSupplyName(${idx}, this.value)"
              class="bg-transparent text-xs font-medium text-slate-300 w-full focus:outline-none focus:text-amber-300" />
            ${state.supplies.length > 1 ? `<button onclick="removeSupply(${idx})" class="text-slate-500 hover:text-rose-400 text-xs cursor-pointer">×</button>` : ''}
          </div>
          <div class="flex items-center gap-1">
            <input type="number" value="${s.price}" oninput="updateSupplyPrice(${idx}, this.value)"
              class="medivia-input w-full rounded px-2 py-1 text-xs font-mono text-right text-amber-300" />
