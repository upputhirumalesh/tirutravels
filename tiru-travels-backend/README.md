# 🚗 Tiru Travels — Backend API

Production-ready Express.js + MongoDB backend for the Tiru Travels cab booking website.

---

## 📁 Project Structure

```
tiru-travels-backend/
├── config/
│   └── db.js                  # MongoDB connection
├── models/
│   └── Booking.js             # Mongoose schema
├── controllers/
│   └── bookingController.js   # All business logic
├── routes/
│   └── bookingRoutes.js       # Route definitions
├── admin-dashboard.html       # Admin UI (open in browser)
├── server.js                  # Entry point
├── package.json
├── .env.example
└── .gitignore
```

---

## ⚙️ Setup

### 1. Install dependencies
```bash
npm install
```

### 2. Configure environment
```bash
cp .env.example .env
# Edit .env and set your MONGO_URI
```

### 3. Run the server
```bash
# Development (auto-restart)
npm run dev

# Production
npm start
```

Server runs at: `http://localhost:5000`

---

## 🔗 API Reference

### Health Check
```
GET /
```

---

### Create Booking
```
POST /api/bookings
```
**Body:**
```json
{
  "name":     "Ravi Kumar",
  "phone":    "9876543210",
  "pickup":   "Tirupati",
  "drop":     "Chennai",
  "carType":  "Sedan",
  "tripType": "KM",
  "distance": 150,
  "price":    1800,
  "date":     "2024-12-25"
}
```

---

### Get All Bookings (Admin)
```
GET /api/bookings
GET /api/bookings?status=Pending
GET /api/bookings?carType=SUV
GET /api/bookings?page=1&limit=20
```

---

### Get Single Booking
```
GET /api/bookings/:id
```

---

### Update Booking Status
```
PUT /api/bookings/:id
```
**Body:**
```json
{ "status": "Confirmed" }
```
Valid statuses: `Pending` | `Confirmed` | `Completed` | `Cancelled`

---

### Delete Booking
```
DELETE /api/bookings/:id
```

---

### Get Booking Stats (Admin)
```
GET /api/bookings/stats
```
**Response:**
```json
{
  "success": true,
  "data": {
    "total": 42,
    "pending": 10,
    "confirmed": 15,
    "completed": 14,
    "cancelled": 3,
    "totalRevenue": 87500
  }
}
```

---

### Calculate Price
```
POST /api/calculate-price
```
**Body (KM trip):**
```json
{
  "carType":  "Sedan",
  "tripType": "KM",
  "distance": 100
}
```
**Body (Hourly trip):**
```json
{
  "carType":  "SUV",
  "tripType": "Hourly",
  "hours":    3
}
```
**Response:**
```json
{
  "success":  true,
  "carType":  "Sedan",
  "tripType": "KM",
  "price":    1200,
  "breakdown": {
    "rate":     "₹12/km",
    "distance": "100 km",
    "total":    "₹1200"
  }
}
```

---

## 💰 Pricing Table

| Car     | Per KM | Per Hour |
|---------|--------|----------|
| Sedan   | ₹12    | ₹250     |
| SUV     | ₹18    | ₹400     |
| Innova  | ₹20    | ₹450     |

---

## 🖥️ Admin Dashboard

Open `admin-dashboard.html` in your browser.
- Set the API base URL (default: `http://localhost:5000`)
- View all bookings with live stats
- Update booking status
- Delete bookings
- Filter by status / search by name or phone

---

## 🌐 Deployment (Railway / Render)

1. Push to GitHub
2. Set `MONGO_URI` environment variable (MongoDB Atlas connection string)
3. Set `NODE_ENV=production`
4. Start command: `npm start`
