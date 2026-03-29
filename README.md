# 💰 FinTrack — Personal Expense Tracker
### B.Tech Mini Project | Full-Stack Finance App

---

## 📁 PROJECT FOLDER STRUCTURE

```
fintrack/
├── frontend/
│   └── index.html              ← Complete single-file frontend (standalone)
│
├── backend/                    ← Node.js + Express backend (optional)
│   ├── server.js               ← Main server entry point
│   ├── .env                    ← Environment variables
│   ├── package.json
│   ├── config/
│   │   └── db.js               ← MongoDB connection
│   ├── models/
│   │   ├── User.js             ← User schema
│   │   └── Expense.js          ← Expense schema
│   ├── routes/
│   │   ├── auth.js             ← Login / Register endpoints
│   │   └── expenses.js         ← CRUD expense endpoints
│   └── middleware/
│       └── auth.js             ← JWT authentication middleware
│
└── README.md
```

---

## ⚡ QUICK START (Frontend Only — Works Instantly)

The `frontend/index.html` is a **complete, standalone application**.
No server, no database, no installation needed.

1. Open `index.html` in any modern browser
2. Demo credentials are pre-loaded:
   - **Email:** `demo@fintrack.com`
   - **Password:** `demo123`
3. Or register a new account

That's it! Everything runs in the browser using **localStorage**.

---

## 🛠️ BACKEND SETUP (Node.js + Express + MongoDB)

### Prerequisites
- Node.js v18+
- MongoDB Atlas account (free) OR local MongoDB

### Step 1 — Install dependencies
```bash
cd backend
npm install
```

### Step 2 — Configure environment
Create `backend/.env`:
```env
PORT=5000
MONGO_URI=mongodb+srv://<user>:<password>@cluster0.mongodb.net/fintrack
JWT_SECRET=your_super_secret_key_here_make_it_long
NODE_ENV=development
```

### Step 3 — Run the server
```bash
# Development (with auto-reload)
npm run dev

# Production
npm start
```

Server runs at: `http://localhost:5000`

---

## 📋 BACKEND CODE

### package.json
```json
{
  "name": "fintrack-backend",
  "version": "1.0.0",
  "scripts": {
    "start": "node server.js",
    "dev": "nodemon server.js"
  },
  "dependencies": {
    "express": "^4.18.2",
    "mongoose": "^7.5.0",
    "bcryptjs": "^2.4.3",
    "jsonwebtoken": "^9.0.2",
    "cors": "^2.8.5",
    "dotenv": "^16.3.1",
    "express-validator": "^7.0.1"
  },
  "devDependencies": {
    "nodemon": "^3.0.1"
  }
}
```

---

### server.js
```javascript
const express = require('express');
const cors = require('cors');
const dotenv = require('dotenv');
const connectDB = require('./config/db');

dotenv.config();
const app = express();

// Connect to MongoDB
connectDB();

// Middleware
app.use(cors({ origin: '*' }));
app.use(express.json({ limit: '10mb' }));

// Routes
app.use('/api/auth', require('./routes/auth'));
app.use('/api/expenses', require('./routes/expenses'));

// Health check
app.get('/', (req, res) => res.json({ message: 'FinTrack API running 🚀', version: '1.0.0' }));

// Error handler
app.use((err, req, res, next) => {
  console.error(err.stack);
  res.status(500).json({ error: 'Internal server error' });
});

const PORT = process.env.PORT || 5000;
app.listen(PORT, () => console.log(`✅ Server running on port ${PORT}`));
```

---

### config/db.js
```javascript
const mongoose = require('mongoose');

const connectDB = async () => {
  try {
    const conn = await mongoose.connect(process.env.MONGO_URI, {
      useNewUrlParser: true,
      useUnifiedTopology: true,
    });
    console.log(`✅ MongoDB connected: ${conn.connection.host}`);
  } catch (err) {
    console.error('❌ MongoDB connection error:', err.message);
    process.exit(1);
  }
};

module.exports = connectDB;
```

---

### models/User.js
```javascript
const mongoose = require('mongoose');
const bcrypt = require('bcryptjs');

const UserSchema = new mongoose.Schema({
  name: {
    type: String,
    required: [true, 'Name is required'],
    trim: true,
    maxlength: 50
  },
  email: {
    type: String,
    required: [true, 'Email is required'],
    unique: true,
    lowercase: true,
    match: [/^\S+@\S+\.\S+$/, 'Invalid email format']
  },
  password: {
    type: String,
    required: [true, 'Password is required'],
    minlength: 6,
    select: false  // Don't include password in queries by default
  },
  budget: {
    type: Number,
    default: 0
  },
  goals: [{
    name: String,
    target: Number,
    saved: { type: Number, default: 0 },
    createdAt: { type: Date, default: Date.now }
  }],
  createdAt: { type: Date, default: Date.now }
});

// Hash password before saving
UserSchema.pre('save', async function(next) {
  if (!this.isModified('password')) return next();
  const salt = await bcrypt.genSalt(12);
  this.password = await bcrypt.hash(this.password, salt);
  next();
});

// Compare password method
UserSchema.methods.matchPassword = async function(entered) {
  return await bcrypt.compare(entered, this.password);
};

module.exports = mongoose.model('User', UserSchema);
```

---

### models/Expense.js
```javascript
const mongoose = require('mongoose');

const ExpenseSchema = new mongoose.Schema({
  user: {
    type: mongoose.Schema.ObjectId,
    ref: 'User',
    required: true,
    index: true
  },
  title: {
    type: String,
    required: [true, 'Title is required'],
    trim: true,
    maxlength: 100
  },
  amount: {
    type: Number,
    required: [true, 'Amount is required'],
    min: [0.01, 'Amount must be positive']
  },
  type: {
    type: String,
    enum: ['expense', 'income'],
    default: 'expense'
  },
  category: {
    type: String,
    enum: ['food','travel','shopping','bills','health','entertainment','education','income','other'],
    default: 'other'
  },
  date: {
    type: Date,
    required: true
  },
  notes: {
    type: String,
    maxlength: 500
  },
  createdAt: { type: Date, default: Date.now }
});

// Index for faster queries
ExpenseSchema.index({ user: 1, date: -1 });

module.exports = mongoose.model('Expense', ExpenseSchema);
```

---

### middleware/auth.js
```javascript
const jwt = require('jsonwebtoken');
const User = require('../models/User');

const protect = async (req, res, next) => {
  let token;
  if (req.headers.authorization && req.headers.authorization.startsWith('Bearer')) {
    token = req.headers.authorization.split(' ')[1];
  }
  if (!token) return res.status(401).json({ error: 'Not authorized. Token missing.' });
  try {
    const decoded = jwt.verify(token, process.env.JWT_SECRET);
    req.user = await User.findById(decoded.id);
    if (!req.user) return res.status(401).json({ error: 'User not found.' });
    next();
  } catch (err) {
    return res.status(401).json({ error: 'Invalid token.' });
  }
};

module.exports = protect;
```

---

### routes/auth.js
```javascript
const express = require('express');
const router = express.Router();
const jwt = require('jsonwebtoken');
const { body, validationResult } = require('express-validator');
const User = require('../models/User');
const protect = require('../middleware/auth');

// Generate JWT token
const generateToken = (id) => jwt.sign({ id }, process.env.JWT_SECRET, { expiresIn: '30d' });

// @route  POST /api/auth/register
// @desc   Register new user
router.post('/register', [
  body('name').notEmpty().withMessage('Name is required'),
  body('email').isEmail().withMessage('Valid email required'),
  body('password').isLength({ min: 6 }).withMessage('Password min 6 chars'),
], async (req, res) => {
  const errors = validationResult(req);
  if (!errors.isEmpty()) return res.status(400).json({ errors: errors.array() });
  try {
    const { name, email, password } = req.body;
    const exists = await User.findOne({ email });
    if (exists) return res.status(400).json({ error: 'Email already registered' });
    const user = await User.create({ name, email, password });
    res.status(201).json({
      success: true,
      token: generateToken(user._id),
      user: { id: user._id, name: user.name, email: user.email }
    });
  } catch (err) {
    res.status(500).json({ error: err.message });
  }
});

// @route  POST /api/auth/login
// @desc   Login user
router.post('/login', [
  body('email').isEmail(),
  body('password').notEmpty(),
], async (req, res) => {
  const errors = validationResult(req);
  if (!errors.isEmpty()) return res.status(400).json({ errors: errors.array() });
  try {
    const { email, password } = req.body;
    const user = await User.findOne({ email }).select('+password');
    if (!user || !(await user.matchPassword(password)))
      return res.status(401).json({ error: 'Invalid email or password' });
    res.json({
      success: true,
      token: generateToken(user._id),
      user: { id: user._id, name: user.name, email: user.email, budget: user.budget, goals: user.goals }
    });
  } catch (err) {
    res.status(500).json({ error: err.message });
  }
});

// @route  GET /api/auth/me
// @desc   Get current user profile
router.get('/me', protect, async (req, res) => {
  res.json({ success: true, user: req.user });
});

// @route  PUT /api/auth/budget
// @desc   Update budget & goals
router.put('/budget', protect, async (req, res) => {
  try {
    const { budget, goals } = req.body;
    const user = await User.findByIdAndUpdate(req.user._id, { budget, goals }, { new: true });
    res.json({ success: true, user });
  } catch (err) {
    res.status(500).json({ error: err.message });
  }
});

module.exports = router;
```

---

### routes/expenses.js
```javascript
const express = require('express');
const router = express.Router();
const { body, validationResult } = require('express-validator');
const Expense = require('../models/Expense');
const protect = require('../middleware/auth');

// All routes require authentication
router.use(protect);

// @route  GET /api/expenses
// @desc   Get all expenses for logged-in user (with filters)
router.get('/', async (req, res) => {
  try {
    const { category, type, period, search, page = 1, limit = 50 } = req.query;
    const query = { user: req.user._id };

    // Category filter
    if (category) query.category = category;
    if (type) query.type = type;

    // Period filter
    if (period) {
      const now = new Date();
      if (period === 'today') {
        const start = new Date(now.setHours(0,0,0,0));
        const end = new Date(now.setHours(23,59,59,999));
        query.date = { $gte: start, $lte: end };
      } else if (period === 'week') {
        const start = new Date(); start.setDate(start.getDate() - 7);
        query.date = { $gte: start };
      } else if (period === 'month') {
        const start = new Date(now.getFullYear(), now.getMonth(), 1);
        query.date = { $gte: start };
      }
    }

    // Text search
    if (search) query.$text = { $search: search };

    const expenses = await Expense.find(query)
      .sort({ date: -1, createdAt: -1 })
      .skip((page - 1) * limit)
      .limit(parseInt(limit));

    const total = await Expense.countDocuments(query);

    res.json({ success: true, count: expenses.length, total, expenses });
  } catch (err) {
    res.status(500).json({ error: err.message });
  }
});

// @route  POST /api/expenses
// @desc   Add new expense
router.post('/', [
  body('title').notEmpty().withMessage('Title required'),
  body('amount').isFloat({ min: 0.01 }).withMessage('Valid amount required'),
  body('date').isISO8601().withMessage('Valid date required'),
], async (req, res) => {
  const errors = validationResult(req);
  if (!errors.isEmpty()) return res.status(400).json({ errors: errors.array() });
  try {
    const expense = await Expense.create({ ...req.body, user: req.user._id });
    res.status(201).json({ success: true, expense });
  } catch (err) {
    res.status(500).json({ error: err.message });
  }
});

// @route  PUT /api/expenses/:id
// @desc   Update expense
router.put('/:id', async (req, res) => {
  try {
    let expense = await Expense.findById(req.params.id);
    if (!expense) return res.status(404).json({ error: 'Expense not found' });
    if (expense.user.toString() !== req.user._id.toString())
      return res.status(403).json({ error: 'Not authorized' });
    expense = await Expense.findByIdAndUpdate(req.params.id, req.body, { new: true, runValidators: true });
    res.json({ success: true, expense });
  } catch (err) {
    res.status(500).json({ error: err.message });
  }
});

// @route  DELETE /api/expenses/:id
// @desc   Delete expense
router.delete('/:id', async (req, res) => {
  try {
    const expense = await Expense.findById(req.params.id);
    if (!expense) return res.status(404).json({ error: 'Expense not found' });
    if (expense.user.toString() !== req.user._id.toString())
      return res.status(403).json({ error: 'Not authorized' });
    await expense.deleteOne();
    res.json({ success: true, message: 'Expense deleted' });
  } catch (err) {
    res.status(500).json({ error: err.message });
  }
});

// @route  GET /api/expenses/analytics
// @desc   Get analytics (monthly totals, category breakdown)
router.get('/analytics', async (req, res) => {
  try {
    const sixMonthsAgo = new Date();
    sixMonthsAgo.setMonth(sixMonthsAgo.getMonth() - 6);

    // Category breakdown (this month)
    const now = new Date();
    const monthStart = new Date(now.getFullYear(), now.getMonth(), 1);

    const [categoryBreakdown, monthlyTrend] = await Promise.all([
      Expense.aggregate([
        { $match: { user: req.user._id, type: 'expense', date: { $gte: monthStart } } },
        { $group: { _id: '$category', total: { $sum: '$amount' }, count: { $sum: 1 } } },
        { $sort: { total: -1 } }
      ]),
      Expense.aggregate([
        { $match: { user: req.user._id, type: 'expense', date: { $gte: sixMonthsAgo } } },
        { $group: {
          _id: { year: { $year: '$date' }, month: { $month: '$date' } },
          total: { $sum: '$amount' }
        }},
        { $sort: { '_id.year': 1, '_id.month': 1 } }
      ])
    ]);

    res.json({ success: true, categoryBreakdown, monthlyTrend });
  } catch (err) {
    res.status(500).json({ error: err.message });
  }
});

module.exports = router;
```

---

## 🗄️ DATABASE SETUP (MongoDB Atlas — Free)

### Step 1 — Create Free Cluster
1. Go to [mongodb.com/atlas](https://www.mongodb.com/atlas)
2. Sign up → Create Free Cluster
3. Username: `fintrack_user`, Password: (note it down)
4. Network Access → Add IP → Allow All (`0.0.0.0/0`)

### Step 2 — Get Connection String
1. Cluster → Connect → Connect your application
2. Copy URI: `mongodb+srv://fintrack_user:<password>@cluster0.xxxxx.mongodb.net/fintrack`
3. Paste into `.env` as `MONGO_URI`

### Step 3 — Collections (auto-created)
MongoDB creates these automatically on first use:
- `users` — user accounts
- `expenses` — all transaction records

---

## 🌐 API ENDPOINTS REFERENCE

| Method | Endpoint | Description | Auth |
|--------|----------|-------------|------|
| POST | `/api/auth/register` | Register new user | ❌ |
| POST | `/api/auth/login` | Login & get JWT | ❌ |
| GET | `/api/auth/me` | Get profile | ✅ |
| PUT | `/api/auth/budget` | Update budget/goals | ✅ |
| GET | `/api/expenses` | Get all expenses | ✅ |
| POST | `/api/expenses` | Add expense | ✅ |
| PUT | `/api/expenses/:id` | Edit expense | ✅ |
| DELETE | `/api/expenses/:id` | Delete expense | ✅ |
| GET | `/api/expenses/analytics` | Charts data | ✅ |

---

## ✅ FEATURES CHECKLIST

| Feature | Status |
|---------|--------|
| User Registration & Login | ✅ |
| JWT Authentication | ✅ |
| Dashboard with Summary Cards | ✅ |
| Pie Chart (Category-wise) | ✅ |
| Bar Chart (Monthly Trend) | ✅ |
| Add / Edit / Delete Expenses | ✅ |
| Smart Auto-Categorization | ✅ |
| Search & Filters | ✅ |
| Monthly Budget + Alerts | ✅ |
| AI Expense Prediction | ✅ |
| Savings Goals + Progress | ✅ |
| Export to CSV | ✅ |
| Dark / Light Mode | ✅ |
| Voice Input | ✅ |
| Mobile Responsive | ✅ |
| Sidebar Navigation | ✅ |

---

## 🛡️ SECURITY FEATURES
- Passwords hashed with **bcryptjs** (12 salt rounds)
- **JWT tokens** (30-day expiry) for session management
- Input validation using **express-validator**
- Each user sees only their own data (user-scoped queries)
- No sensitive data in localStorage (only email + name in frontend mode)

---

## 🎓 TECH STACK SUMMARY

| Layer | Technology |
|-------|-----------|
| Frontend | HTML5, CSS3, Vanilla JS |
| Charts | Chart.js 4.x |
| Icons | Font Awesome 6 |
| Fonts | Syne + DM Sans (Google Fonts) |
| Backend | Node.js + Express.js |
| Database | MongoDB + Mongoose |
| Auth | JWT + bcryptjs |
| Storage (offline) | localStorage |

---

*Built as a B.Tech Mini Project — FinTrack v1.0.0*
