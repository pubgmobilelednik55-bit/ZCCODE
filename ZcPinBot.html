const express = require('express');
const cors = require('cors');
const fs = require('fs');
const path = require('path');
const TelegramBot = require('node-telegram-bot-api');

const app = express();
app.use(cors());
app.use(express.json());

const PORT = process.env.PORT || 5000;
const BOT_TOKEN = '8967240691:AAGsYKLNxDoync5ujOA_j2t__f1v6OYlj-o';
const ADMIN_ID = '8655609546';

// Telegram Botni ishga tushirish
const bot = new TelegramBot(BOT_TOKEN, { polling: true });

// JSON ma'lumotlar bazasi fayli
const DB_FILE = path.join(__dirname, 'database.json');

// Bazani o'qish funksiyasi
function readDB() {
    if (!fs.existsSync(DB_FILE)) {
        fs.writeFileSync(DB_FILE, JSON.stringify({ users: {}, orders: [] }, null, 2));
    }
    const data = fs.readFileSync(DB_FILE, 'utf-8');
    return JSON.parse(data);
}

// Bazaga yozish funksiyasi
function writeDB(data) {
    fs.writeFileSync(DB_FILE, JSON.stringify(data, null, 2));
}

// Sayt fayllarini ulash (Express static)
app.use(express.static(path.join(__dirname)));

app.get('/', (req, res) => {
    res.sendFile(path.join(__dirname, 'index.html'));
});

// Bot /start bosilganda kutib olish va 2 ta tugmani chiqarish
bot.onText(/\/start/, (msg) => {
    const chatId = msg.chat.id;
    const username = msg.from.username || '';
    const firstName = msg.from.first_name || '';

    // Foydalanuvchini bazaga qo'shish (Boshlang'ich balans 0 so'm)
    const db = readDB();
    if (!db.users[msg.from.id]) {
        db.users[msg.from.id] = {
            id: msg.from.id,
            username: username.toLowerCase(),
            first_name: firstName,
            balance: 0,
            isBanned: false
        };
        writeDB(db);
    }

    bot.sendMessage(chatId, `Assalomu alaykum, ${firstName}! \nAJN ZAKKA do'konimizning rasmiy botiga xush kelibsiz!`, {
        reply_markup: {
            inline_keyboard: [
                [
                    {
                        text: "🚀 Ilovani ochish",
                        web_app: { url: `https://SAYTINGIZ_LINKI.com` } // SERVERGA QO'YGANINGIZDAN KEYIN SHU YERGA SAYT LINKINI YURTASIZ
                    }
                ],
                [
                    {
                        text: "📢 Kanalimiz",
                        url: "https://t.me/ZcPinNews"
                    }
                ]
            ]
        }
    });
});

// --- API ENPOINTLAR ---

// Foydalanuvchini sinxronlash
app.post('/api/user/sync', (req, res) => {
    const { id, username, first_name } = req.body;
    if (!id) return res.status(400).json({ error: 'ID talab qilinadi' });

    const db = readDB();
    const cleanUsername = (username || '').toLowerCase();

    if (!db.users[id]) {
        db.users[id] = {
            id: id,
            username: cleanUsername,
            first_name: first_name || 'Foydalanuvchi',
            balance: 0,
            isBanned: false
        };
    } else {
        db.users[id].username = cleanUsername;
        db.users[id].first_name = first_name || db.users[id].first_name;
    }
    
    writeDB(db);
    res.json(db.users[id]);
});

// Buyurtma yaratish
app.post('/api/order', (req, res) => {
    const { userId, game, item, price } = req.body;
    const db = readDB();
    const user = db.users[userId];

    if (!user) return res.status(404).json({ error: 'Foydalanuvchi topilmadi' });
    if (user.isBanned) return res.status(403).json({ error: 'Siz bloklangansiz!' });
    if (user.balance < price) return res.status(400).json({ error: 'Balansda mablag\' yetarli emas!' });

    // Foydalanuvchi balansidan ayirish
    user.balance -= price;

    const newOrder = {
        id: Math.floor(100000 + Math.random() * 900000),
        userId: userId,
        username: user.username,
        game: game,
        item: item,
        price: price,
        status: 'Kutilmoqda',
        date: new Date().toLocaleString()
    };

    db.orders.push(newOrder);
    writeDB(db);

    // Adminga xabar yuborish
    const adminMsg = `🚨 YANGI BUYURTMA!\n\n👤 Kimdan: @${user.username || 'username yo\'q'} (ID: ${userId})\n🎮 O'yin: ${game}\n📦 Maxsulot: ${item}\n💰 Narxi: ${price.toLocaleString()} so'm\n🔢 Buyurtma ID: #${newOrder.id}`;
    bot.sendMessage(ADMIN_ID, adminMsg);

    res.json({ success: true, order: newOrder, balance: user.balance });
});

// Foydalanuvchining o'z buyurtmalarini olish
app.get('/api/orders/:userId', (req, res) => {
    const { userId } = req.params;
    const db = readDB();
    const userOrders = db.orders.filter(o => String(o.userId) === String(userId));
    res.json(userOrders);
});

// --- ADMIN PANELI APILARI ---

app.get('/api/admin/orders', (req, res) => {
    const db = readDB();
    res.json(db.orders);
});

app.post('/api/admin/order/status', (req, res) => {
    const { orderId, status } = req.body;
    const db = readDB();
    const orderIndex = db.orders.findIndex(o => o.id === parseInt(orderId));

    if (orderIndex === -1) return res.status(404).json({ error: 'Buyurtma topilmadi' });

    const order = db.orders[orderIndex];
    if (order.status !== 'Kutilmoqda') {
        return res.status(400).json({ error: 'Bu buyurtma qayta ishlangan' });
    }

    order.status = status;
    const user = db.users[order.userId];

    if (status === 'Bajarildi') {
        if (user) {
            bot.sendMessage(order.userId, `✅ Buyurtmangiz bajarildi!\n\n🎮 O'yin: ${order.game}\n📦 Mahsulot: ${order.item}\n🔢 Buyurtma ID: #${order.id}`);
        }
    } else if (status === 'Rad etildi') {
        if (user) {
            user.balance += order.price;
            bot.sendMessage(order.userId, `❌ Buyurtmangiz rad etildi va pulingiz qaytarildi.\n\n🔢 Buyurtma ID: #${order.id}`);
        }
    }

    writeDB(db);
    res.json({ success: true, orders: db.orders });
});

app.get('/api/admin/stats', (req, res) => {
    const db = readDB();
    const totalUsers = Object.keys(db.users).length;
    const totalOrders = db.orders.length;
    res.json({ totalUsers, totalOrders });
});

app.post('/api/admin/balance', (req, res) => {
    const { username, amount, action } = req.body;
    const db = readDB();
    const cleanUsername = username.replace('@', '').toLowerCase();
    const userKey = Object.keys(db.users).find(key => db.users[key].username === cleanUsername);

    if (!userKey) return res.status(404).json({ error: 'Foydalanuvchi topilmadi' });

    const value = parseInt(amount);
    if (action === 'add') {
        db.users[userKey].balance += value;
        bot.sendMessage(userKey, `💰 Hisobingizga ${value.toLocaleString()} so'm qo'shildi! Balans: ${db.users[userKey].balance.toLocaleString()} so'm.`);
    } else {
        db.users[userKey].balance = Math.max(0, db.users[userKey].balance - value);
        bot.sendMessage(userKey, `📉 Hisobingizdan ${value.toLocaleString()} so'm ayirildi. Balans: ${db.users[userKey].balance.toLocaleString()} so'm.`);
    }

    writeDB(db);
    res.json({ success: true, user: db.users[userKey] });
});

app.post('/api/admin/ban', (req, res) => {
    const { username, banStatus } = req.body;
    const db = readDB();
    const cleanUsername = username.replace('@', '').toLowerCase();
    const userKey = Object.keys(db.users).find(key => db.users[key].username === cleanUsername);

    if (!userKey) return res.status(404).json({ error: 'Foydalanuvchi topilmadi' });

    db.users[userKey].isBanned = banStatus;
    writeDB(db);

    bot.sendMessage(userKey, banStatus ? `❌ Siz admin tomonidan bloklandingiz.` : `✅ Siz blokdan chiqarildingiz!`);
    res.json({ success: true });
});

app.post('/api/admin/broadcast', (req, res) => {
    const { message } = req.body;
    const db = readDB();
    const userKeys = Object.keys(db.users);

    userKeys.forEach(chatId => {
        bot.sendMessage(chatId, `📢 TEZKOR XABAR:\n\n${message}`).catch(() => {});
    });

    res.json({ success: true });
});

app.listen(PORT, () => {
    console.log(`Server ${PORT}-portda ishlamoqda...`);
});