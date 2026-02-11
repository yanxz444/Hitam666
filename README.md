# Hitam666
Judi online terbaru asli wanareja x istanbul
{
  "name": "hitam999-backend",
  "version": "1.0.0",
  "main": "server.js",
  "scripts": {
    "start": "node server.js"
  },
  "dependencies": {
    "express": "^4.18.0",
    "node-fetch": "^2.6.7"
  }
}const express = require('express');
const fetch = require('node-fetch');
const app = express();

app.use(express.json());

// Database simpen di memory
let database = {
  users: {},
  deposits: [],
  withdrawals: []
};

// DANA LU BANGSAT
const DANA_NUMBER = '083121182777';

// Telegram Bot untuk notif
const TELEGRAM_BOT_TOKEN = 'GANTI_DENGAN_TOKEN_BOT_MU';
const TELEGRAM_CHAT_ID = 'GANTI_DENGAN_CHAT_ID_MU';

// Homepage
app.get('/', (req, res) => {
  res.send(`
    <h1>HITAM999 BACKEND LIVE</h1>
    <p>Total User: ${Object.keys(database.users).length}</p>
    <p>Total Deposit: Rp ${database.deposits.reduce((a,b) => a + b.amount, 0)}</p>
  `);
});

// Endpoint deposit
app.post('/deposit', (req, res) => {
  const { userId, amount, proof } = req.body;
  
  // Simpan data
  if (!database.users[userId]) {
    database.users[userId] = { poin: 0, deposit: 0 };
  }
  
  database.users[userId].poin += Math.floor(amount / 100); // 1% nilai asli
  database.users[userId].deposit += amount;
  database.deposits.push({ userId, amount, date: new Date() });
  
  // Kirim notif ke Telegram
  const message = `💰 DEPOSIT BARU!\nUser: ${userId}\nJumlah: Rp ${amount}\nDana: ${DANA_NUMBER}`;
  fetch(`https://api.telegram.org/bot${TELEGRAM_BOT_TOKEN}/sendMessage?chat_id=${TELEGRAM_CHAT_ID}&text=${encodeURIComponent(message)}`);
  
  res.json({
    success: true,
    poin: database.users[userId].poin,
    message: 'Deposit berhasil! Poin sudah ditambahkan.'
  });
});

// Endpoint main togel
app.post('/togel', (req, res) => {
  const { userId, bet, number } = req.body;
  const user = database.users[userId];
  
  if (!user || user.poin < bet) {
    return res.json({ success: false, message: 'Poin tidak cukup' });
  }
  
  // Sistem kemenangan terkontrol
  const winChance = Math.random() * 100;
  let result;
  
  if (winChance < 40) { // 40% kalah
    user.poin -= bet;
    result = { win: false, message: 'Kalah! Coba lagi.' };
  } else if (winChance < 70) { // 30% menang 2x
    user.poin += bet * 2;
    result = { win: true, multiplier: 2, prize: bet * 2 };
  } else if (winChance < 85) { // 15% menang 5x
    user.poin += bet * 5;
    result = { win: true, multiplier: 5, prize: bet * 5 };
  } else if (winChance < 95) { // 10% menang 10x
    user.poin += bet * 10;
    result = { win: true, multiplier: 10, prize: bet * 10 };
  } else { // 5% menang 50x
    user.poin += bet * 50;
    result = { win: true, multiplier: 50, prize: bet * 50 };
    // Notif jackpot
    fetch(`https://api.telegram.org/bot${TELEGRAM_BOT_TOKEN}/sendMessage?chat_id=${TELEGRAM_CHAT_ID}&text=🎰 JACKPOT! ${userId} menang Rp ${bet * 50}`);
  }
  
  res.json({
    success: true,
    ...result,
    poin: user.poin
  });
});

// Endpoint spin slot
app.post('/spin', (req, res) => {
  const { userId } = req.body;
  const user = database.users[userId];
  const spinCost = 500;
  
  if (!user || user.poin < spinCost) {
    return res.json({ success: false, message: 'Poin tidak cukup untuk spin' });
  }
  
  user.poin -= spinCost;
  
  const slots = ['🍒', '⭐', '⚡', '7️⃣', '💎'];
  const result = [
    slots[Math.floor(Math.random() * slots.length)],
    slots[Math.floor(Math.random() * slots.length)],
    slots[Math.floor(Math.random() * slots.length)]
  ];
  
  // Cek menang
  let winMultiplier = 0;
  if (result[0] === result[1] && result[1] === result[2]) {
    winMultiplier = 50; // Jackpot
  } else if (result[0] === result[1] || result[1] === result[2]) {
    winMultiplier = 5; // Menang kecil
  }
  
  if (winMultiplier > 0) {
    const winAmount = spinCost * winMultiplier;
    user.poin += winAmount;
  }
  
  res.json({
    success: true,
    result: result,
    win: winMultiplier > 0,
    winMultiplier,
    poin: user.poin
  });
});

// Jalankan server
const PORT = process.env.PORT || 3000;
app.listen(PORT, () => {
  console.log(`HITAM999 BACKEND JALAN DI PORT ${PORT}`);
});
