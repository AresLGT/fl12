const express = require('express');
const TelegramBot = require('node-telegram-bot-api');
const cors = require('cors');
const fs = require('fs');
const path = require('path');

// --- ⚙️ НАЛАШТУВАННЯ ---
const TOKEN = process.env.TELEGRAM_BOT_TOKEN; 
const ADMIN_ID = process.env.ADMIN_ID || 7677921905;
const WEB_APP_URL = process.env.REPLIT_DEV_DOMAIN 
    ? `https://${process.env.REPLIT_DEV_DOMAIN}` 
    : 'https://your-repl-name.username.repl.co';
const DB_PATH = './db.json'; // Приватний файл, не доступний через веб
const PORT = 5000;

// Initialize Telegram bot only if token is provided
let bot = null;
if (TOKEN) {
    bot = new TelegramBot(TOKEN, { polling: true });
    console.log('✅ Telegram bot initialized successfully');
} else {
    console.log('⚠️  TELEGRAM_BOT_TOKEN not set. Bot features disabled.');
    console.log('   Add your bot token to Replit Secrets to enable Telegram integration.');
}

const app = express();
app.use(cors());
app.use(express.json());

// Cache control for Replit iframe preview
app.use((req, res, next) => {
    res.setHeader('Cache-Control', 'no-cache, no-store, must-revalidate');
    res.setHeader('Pragma', 'no-cache');
    res.setHeader('Expires', '0');
    next();
});

// Обслуговуємо тільки публічну папку, а не всю кореневу директорію
app.use(express.static(path.join(__dirname, 'public')));

// --- 💾 БАЗА ДАНИХ ---
if (!fs.existsSync(DB_PATH)) {
    fs.writeFileSync(DB_PATH, JSON.stringify({ 
        users: {},
        driverCodes: [] // Масив для зберігання одноразових кодів
    }));
}

function getUser(userId, username = '') {
    const db = JSON.parse(fs.readFileSync(DB_PATH));
    if (!db.users[userId]) {
        const role = (String(userId) === String(ADMIN_ID)) ? 'admin' : 'client';
        db.users[userId] = { role: role, username, customName: null };
        fs.writeFileSync(DB_PATH, JSON.stringify(db, null, 2));
    }
    if (String(userId) === String(ADMIN_ID) && db.users[userId].role !== 'admin') {
         db.users[userId].role = 'admin';
         fs.writeFileSync(DB_PATH, JSON.stringify(db, null, 2));
    }
    return db.users[userId];
}

function updateUserRole(userId, role) {
    const db = JSON.parse(fs.readFileSync(DB_PATH));
    if (db.users[userId]) {
        db.users[userId].role = role;
        fs.writeFileSync(DB_PATH, JSON.stringify(db, null, 2));
    }
}

function setDriverName(userId, newName) {
    const db = JSON.parse(fs.readFileSync(DB_PATH));
    if (db.users[userId]) {
        db.users[userId].customName = newName;
        fs.writeFileSync(DB_PATH, JSON.stringify(db, null, 2));
        return true;
    }
    return false;
}

function getAllDrivers() {
    const db = JSON.parse(fs.readFileSync(DB_PATH));
    let list = [];
    for (let id in db.users) {
        if (db.users[id].role === 'driver_approved' || db.users[id].role === 'admin') {
            let name = db.users[id].customName || db.users[id].username || "Без імені";
            let roleLabel = (db.users[id].role === 'admin') ? '👑' : '🚖';
            list.push(`${roleLabel} 🆔 <code>${id}</code> — ${name}`);
        }
    }
    return list.join('\n');
}

// --- 🎫 ФУНКЦІЇ ДЛЯ РОБОТИ З КОДАМИ ВОДІЇВ ---
function generateDriverCode() {
    // Генеруємо унікальний код з букв і цифр (8 символів)
    const chars = 'ABCDEFGHJKLMNPQRSTUVWXYZ23456789'; // Без схожих символів (I, O, 0, 1, l)
    let code = '';
    for (let i = 0; i < 8; i++) {
        code += chars.charAt(Math.floor(Math.random() * chars.length));
    }
    return code;
}

function createDriverCode(adminId) {
    const db = JSON.parse(fs.readFileSync(DB_PATH));
    if (!db.driverCodes) db.driverCodes = [];
    
    let code;
    // Генеруємо код поки не отримаємо унікальний
    do {
        code = generateDriverCode();
    } while (db.driverCodes.some(c => c.code === code));
    
    const codeEntry = {
        code: code,
        createdAt: new Date().toISOString(),
        createdBy: adminId,
        used: false,
        usedAt: null,
        usedBy: null
    };
    
    db.driverCodes.push(codeEntry);
    fs.writeFileSync(DB_PATH, JSON.stringify(db, null, 2));
    return code;
}

function getUnusedCodes() {
    const db = JSON.parse(fs.readFileSync(DB_PATH));
    if (!db.driverCodes) return [];
    return db.driverCodes.filter(c => !c.used);
}

function validateAndUseCode(code, userId, username) {
    const db = JSON.parse(fs.readFileSync(DB_PATH));
    if (!db.driverCodes) db.driverCodes = [];
    
    const codeEntry = db.driverCodes.find(c => c.code === code && !c.used);
    
    if (!codeEntry) {
        return { valid: false, reason: 'invalid_or_used' };
    }
    
    // Позначаємо код як використаний
    codeEntry.used = true;
    codeEntry.usedAt = new Date().toISOString();
    codeEntry.usedBy = userId;
    
    fs.writeFileSync(DB_PATH, JSON.stringify(db, null, 2));
    return { valid: true, code: codeEntry };
}

// --- 🚖 ПАМ'ЯТЬ ЗАМОВЛЕНЬ ---
let orderCounter = 1;
let activeOrders = []; 
let orderMessages = {}; // Зберігаємо messageId для кожного замовлення { orderId: [messageIds] } 

// ==========================
// 🤖 ЛОГІКА БОТА
// ==========================

if (bot) {
bot.onText(/\/start/, (msg) => {
    const userId = msg.from.id;
    const user = getUser(userId, msg.from.first_name);
    const firstName = user.customName || user.username || msg.from.first_name || 'друже';
    
    let text = '';
    let keyboard = [];

    if (user.role === 'admin') {
        text = `Вітаю, ${firstName}! 👑\n\nВи Адміністратор і Водій.\n\n<b>Команди:</b>\n/generate - Згенерувати код для водія\n/codes - Показати невикористані коди\n/drivers - Список водіїв\n/setname ID ІМ\'Я - Змінити ім\'я`;
        keyboard = [
            [{ text: '💼 Я виконавець', web_app: { url: WEB_APP_URL + '/driver.html' } }],
            [{ text: '🙋‍♂️ Я клієнт', web_app: { url: WEB_APP_URL + '/client.html' } }]
        ];
    } else if (user.role === 'driver_approved') {
        text = `Привіт, ${firstName}! 🚖\n\nВи водій. Приймайте замовлення та заробляйте!`;
        keyboard = [
            [{ text: '💼 Приймати замовлення', web_app: { url: WEB_APP_URL + '/driver.html' } }],
            [{ text: '🙋‍♂️ Замовити для себе', web_app: { url: WEB_APP_URL + '/client.html' } }]
        ];
    } else if (user.role === 'driver_pending') {
        text = `Привіт, ${firstName}!\n\n⏳ Ваша заявка на розгляді. Очікуйте підтвердження від адміністратора.`;
        keyboard = [[{ text: '📱 Замовити послугу', web_app: { url: WEB_APP_URL + '/client.html' } }]];
    } else {
        // Звичайний клієнт
        text = `Вітаємо, ${firstName}! 🎉\n\n🚖 Швидко, зручно, надійно!\n\nЗамовте таксі, вантажне авто, кур'єра або евакуатор прямо зараз. Натисніть кнопку нижче та оберіть потрібну послугу! 👇`;
        keyboard = [[{ text: '📱 Замовити послугу', web_app: { url: WEB_APP_URL + '/client.html' } }]];
    }
    
    bot.sendMessage(userId, text, { 
        parse_mode: 'HTML',
        reply_markup: { keyboard, resize_keyboard: true }
    });
});

bot.onText(/\/drivers/, (msg) => {
    if (msg.from.id !== ADMIN_ID) return;
    const list = getAllDrivers();
    bot.sendMessage(msg.chat.id, list ? `📋 <b>Список водіїв:</b>\n\n${list}` : "Водіїв немає", { parse_mode: 'HTML' });
});

bot.onText(/\/setname (\d+) (.+)/, (msg, match) => {
    if (msg.from.id !== ADMIN_ID) return;
    const targetId = match[1];
    const newName = match[2];
    if (setDriverName(targetId, newName)) {
        bot.sendMessage(msg.chat.id, `✅ Ім'я змінено на: <b>${newName}</b>`, { parse_mode: 'HTML' });
    } else {
        bot.sendMessage(msg.chat.id, "❌ Юзера не знайдено (він має хоч раз запустити бота).");
    }
});

bot.onText(/\/generate(?:\s+(\d+))?/, (msg, match) => {
    if (msg.from.id !== ADMIN_ID) return;
    
    const count = parseInt(match[1]) || 1;
    if (count < 1 || count > 10) {
        return bot.sendMessage(msg.chat.id, '❌ Можна згенерувати від 1 до 10 кодів за раз.');
    }
    
    const codes = [];
    for (let i = 0; i < count; i++) {
        codes.push(createDriverCode(msg.from.id));
    }
    
    const codesList = codes.map(c => `<code>${c}</code>`).join('\n');
    bot.sendMessage(msg.chat.id, `✅ <b>Згенеровано ${count} ${count === 1 ? 'код' : 'кодів'}:</b>\n\n${codesList}\n\n💡 Надайте ці коди перевіреним водіям. Кожен код можна використати тільки один раз!`, { parse_mode: 'HTML' });
});

bot.onText(/\/codes/, (msg) => {
    if (msg.from.id !== ADMIN_ID) return;
    
    const unusedCodes = getUnusedCodes();
    
    if (unusedCodes.length === 0) {
        return bot.sendMessage(msg.chat.id, '📋 <b>Невикористані коди:</b>\n\nНемає доступних кодів.\n\nВикористайте /generate щоб створити нові коди.', { parse_mode: 'HTML' });
    }
    
    const codesList = unusedCodes.map(c => {
        const date = new Date(c.createdAt).toLocaleString('uk-UA');
        return `🎫 <code>${c.code}</code> — ${date}`;
    }).join('\n');
    
    bot.sendMessage(msg.chat.id, `📋 <b>Невикористані коди (${unusedCodes.length}):</b>\n\n${codesList}\n\n💡 Використайте /generate щоб створити нові коди.`, { parse_mode: 'HTML' });
});

bot.onText(/\/app/, (msg) => {
    const userId = msg.from.id;
    const user = getUser(userId);
    
    let messageText = '👋 Куди поїдемо?';
    let keyboard = [[{ text: '📱 Замовити послугу', web_app: { url: WEB_APP_URL + '/client.html' } }]];

    if (user.role === 'driver_approved' || user.role === 'admin') {
        messageText = '👋 Оберіть режим:';
        keyboard = [
            [{ text: '💼 Я виконавець', web_app: { url: WEB_APP_URL + '/driver.html' } }],
            [{ text: '🙋‍♂️ Я клієнт', web_app: { url: WEB_APP_URL + '/client.html' } }]
        ];
    } else if (user.role === 'driver_pending') {
        return bot.sendMessage(msg.chat.id, "⏳ Ваша заявка ще на перевірці.");
    }

    bot.sendMessage(msg.chat.id, messageText, {
        reply_markup: { keyboard, resize_keyboard: true }
    });
});

// Прибрали команду /register_driver - тепер використовується секретний код

bot.on('callback_query', (q) => {
    if (q.from.id !== ADMIN_ID) return;
    const [action, targetId] = q.data.split('_');
    if (action === 'approve') {
        updateUserRole(targetId, 'driver_approved');
        bot.sendMessage(targetId, '✅ Схвалено! Тисніть /app');
        bot.answerCallbackQuery(q.id, { text: 'Ок' });
    } else if (action === 'reject') {
        updateUserRole(targetId, 'client');
        bot.sendMessage(targetId, '❌ Відхилено.');
        bot.answerCallbackQuery(q.id, { text: 'Відміна' });
    }
});

bot.on('message', (msg) => {
    if (msg.text && msg.text.startsWith('/')) return;
    const senderId = msg.from.id;
    const messageText = msg.text;
    
    // Перевірка одноразового коду для реєстрації водіїв
    if (messageText && messageText.length === 8 && /^[A-Z0-9]+$/.test(messageText)) {
        const user = getUser(senderId, msg.from.first_name);
        
        if (user.role === 'admin') {
            return bot.sendMessage(senderId, 'Ви вже адміністратор і маєте повний доступ! 👑');
        }
        if (user.role === 'driver_approved') {
            return bot.sendMessage(senderId, 'Ви вже зареєстровані як водій! 🚖');
        }
        if (user.role === 'driver_pending') {
            return bot.sendMessage(senderId, 'Ваша заявка вже на розгляді. Очікуйте підтвердження! ⏳');
        }
        
        // Валідуємо і використовуємо код
        const validation = validateAndUseCode(messageText, senderId, msg.from.first_name);
        
        if (!validation.valid) {
            return bot.sendMessage(senderId, '❌ <b>Невірний або вже використаний код!</b>\n\nОтримайте дійсний код від адміністратора.', { parse_mode: 'HTML' });
        }
        
        updateUserRole(senderId, 'driver_pending');
        bot.sendMessage(senderId, '✅ <b>Код підтверджено!</b>\n\nВашу заявку прийнято. Очікуйте підтвердження від адміністратора.', { parse_mode: 'HTML' });
        bot.sendMessage(ADMIN_ID, `🔔 <b>Нова заявка на водія:</b>\n\n👤 ${msg.from.first_name}\n🆔 <code>${senderId}</code>\n🎫 Код: <code>${messageText}</code>`, {
            parse_mode: 'HTML',
            reply_markup: { inline_keyboard: [[{ text: '✅ Схвалити', callback_data: `approve_${senderId}` }, { text: '❌ Відхилити', callback_data: `reject_${senderId}` }]] }
        });
        return;
    }
    
    // Пересилання повідомлень між клієнтом і водієм
    const order = activeOrders.find(o => (o.userId == senderId || o.driverId == senderId) && o.status === 'accepted');

    if (order) {
        const senderUser = getUser(senderId);
        const senderName = senderUser.customName || senderUser.username || "Користувач";
        let targetId = (String(order.userId) === String(senderId)) ? order.driverId : order.userId;
        let page = (String(order.userId) === String(senderId)) ? '/driver.html' : '/client.html';
        let title = (String(order.userId) === String(senderId)) ? `👤 Клієнт` : `🚖 Водій (${senderName})`;

        bot.sendMessage(targetId, `💬 <b>${title}:</b> ${messageText}`, { 
            parse_mode: 'HTML',
            reply_markup: { inline_keyboard: [[{ text: "🔙 Відкрити додаток", web_app: { url: WEB_APP_URL + page } }]] }
        }).then((sentMsg) => {
            // Зберігаємо ID повідомлення для подальшого видалення
            if (!orderMessages[order.id]) orderMessages[order.id] = [];
            orderMessages[order.id].push({ chatId: targetId, messageId: sentMsg.message_id });
            orderMessages[order.id].push({ chatId: msg.chat.id, messageId: msg.message_id });
        }).catch(()=>{});
    }
});
}

// ==========================
// 🌐 API СЕРВЕРА
// ==========================

app.post('/order', (req, res) => {
    const { userId, fromAddress, toAddress, serviceType } = req.body;
    const newOrder = {
        id: orderCounter++,
        userId: String(userId),
        fromAddress,
        toAddress,
        serviceType: serviceType || 'Таксі 🚕',
        status: 'pending', 
        driverId: null
    };
    activeOrders.push(newOrder);
    res.status(201).json({ orderId: newOrder.id });
});

app.get('/get-orders', (req, res) => {
    res.status(200).json(activeOrders.filter(o => o.status === 'pending'));
});

app.get('/check-order/:id', (req, res) => {
    const order = activeOrders.find(o => o.id === parseInt(req.params.id));
    if (!order) return res.status(404).json({ status: 'not_found' });
    res.json({ status: order.status });
});

app.get('/current-order/:userId', (req, res) => {
    const userId = String(req.params.userId);
    
    // Перевіряємо чи є замовлення, де користувач є водієм
    const driverOrder = activeOrders.find(o => String(o.driverId) === userId && o.status === 'accepted');
    if (driverOrder) {
        return res.json({ found: true, role: 'driver', order: driverOrder });
    }
    
    // Перевіряємо чи є замовлення, де користувач є клієнтом (прийняте)
    const clientOrderAccepted = activeOrders.find(o => String(o.userId) === userId && o.status === 'accepted');
    if (clientOrderAccepted) {
        return res.json({ found: true, role: 'client', order: clientOrderAccepted });
    }
    
    // Перевіряємо чи є замовлення, де користувач є клієнтом (очікує)
    const clientOrderPending = activeOrders.find(o => String(o.userId) === userId && o.status === 'pending');
    if (clientOrderPending) {
        return res.json({ found: true, role: 'pending_client', order: clientOrderPending });
    }
    
    // Немає активних замовлень
    res.json({ found: false });
});

app.post('/accept-order', (req, res) => {
    const { orderId, driverId } = req.body;
    const order = activeOrders.find(o => o.id === parseInt(orderId));
    if (!order || order.status !== 'pending') return res.status(400).json({ message: 'Зайнято' });

    order.status = 'accepted';
    order.driverId = driverId;

    const driverUser = getUser(driverId);
    const driverName = driverUser.customName || driverUser.username || "Водій";

    // Ініціалізуємо масив для збереження повідомлень цього замовлення
    if (!orderMessages[order.id]) {
        orderMessages[order.id] = [];
    }

    if (bot) {
        bot.sendMessage(order.userId, `✅ <b>Виконавця знайдено!</b>\n\n🚖 <b>${driverName}</b> їде до вас.\nПослуга: ${order.serviceType}\nМаршрут: ${order.fromAddress} -> ${order.toAddress}`, { parse_mode: 'HTML' })
            .then((sentMsg) => {
                orderMessages[order.id].push({ chatId: order.userId, messageId: sentMsg.message_id });
            }).catch(()=>{});
    }
    res.json({ message: 'Success', order });
});

app.post('/finish-order', (req, res) => {
    const { orderId } = req.body;
    const orderIndex = activeOrders.findIndex(o => o.id === parseInt(orderId));
    
    if (orderIndex === -1) {
        return res.status(404).json({ message: 'Замовлення не знайдено' });
    }
    
    const order = activeOrders[orderIndex];
    
    // Видаляємо всі повідомлення з чату для цього замовлення
    if (bot && orderMessages[order.id]) {
        const messagesToDelete = orderMessages[order.id];
        
        // Використовуємо Promise.all для паралельного видалення всіх повідомлень
        Promise.all(
            messagesToDelete.map(({ chatId, messageId }) => 
                bot.deleteMessage(chatId, messageId).catch(() => {
                    // Ігноруємо помилки (повідомлення могло вже бути видалене користувачем)
                })
            )
        ).then(() => {
            // Після видалення всіх повідомлень надсилаємо повідомлення про завершення
            if (bot) {
                bot.sendMessage(order.userId, `✅ <b>Поїздку завершено!</b>\n\nДякуємо, що скористалися нашим сервісом!`, { parse_mode: 'HTML' }).catch(()=>{});
                if (order.driverId) {
                    bot.sendMessage(order.driverId, `✅ <b>Поїздку завершено!</b>\n\nМолодець! Можете приймати нові замовлення.`, { parse_mode: 'HTML' }).catch(()=>{});
                }
            }
        });
        
        // Очищаємо пам'ять
        delete orderMessages[order.id];
    } else {
        // Якщо немає повідомлень для видалення, просто надсилаємо повідомлення про завершення
        if (bot) {
            bot.sendMessage(order.userId, `✅ <b>Поїздку завершено!</b>\n\nДякуємо, що скористалися нашим сервісом!`, { parse_mode: 'HTML' }).catch(()=>{});
            if (order.driverId) {
                bot.sendMessage(order.driverId, `✅ <b>Поїздку завершено!</b>\n\nМолодець! Можете приймати нові замовлення.`, { parse_mode: 'HTML' }).catch(()=>{});
            }
        }
    }
    
    // Видаляємо замовлення з активних
    activeOrders.splice(orderIndex, 1);
    
    res.json({ message: 'Success' });
});

app.listen(PORT, '0.0.0.0', () => console.log(`🚀 Running on port ${PORT}`));
