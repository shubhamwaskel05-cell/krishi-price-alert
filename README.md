Krishi Price Alert – Full-Stack Minor Project
Farmers can check daily crop prices by quality grade posted by mandis and sellers, view price trends, and set price alerts that notify them when a price crosses their target.
Stack: React (Vite) · Node.js + Express · MySQL · JWT + bcrypt
Users (roles)
Role
What they can do
Farmer
View today's prices, filter by crop / grade / district, see 7-90 day trend, create price alerts, receive notifications
Mandi
Post daily price per crop & quality grade, update or delete own prices
Seller (trader)
Same as Mandi
Quality grades
Grade
Meaning
A – Premium
Clean, dry (low moisture), uniform, no damage
B – Standard (FAQ)
Fair average quality
C – Below standard
Higher moisture, broken / damaged / mixed
Setup
Requires Node.js 18+ and MySQL 8+.
# 1) Backend
cd backend
cp .env.example .env        # set DB_PASSWORD and JWT_SECRET
npm install
npm run init-db             # creates database, tables and crop list
npm run seed                # OPTIONAL: demo users + 10 days of SAMPLE prices
npm start                   # http://localhost:3000

# 2) Frontend (new terminal)
cd frontend
npm install
npm run dev                 # http://localhost:5173
Demo logins after npm run seed (password demo123): farmer@demo.com · mandi.indore@demo.com · seller.shree@demo.com
Seeded prices are random sample data for testing, not real market rates.
How alerts work
Farmer creates an alert: Wheat · Grade A · price goes above Rs.2550 · Indore.
A mandi/seller posts today's price (POST /api/prices).
services/alertEngine.js runs a SQL query to find active alerts matching crop, grade, district and price condition.
For each match a row is saved in notifications (shown with a badge in the app, refreshed every 30 s) and services/notifier.js is called to send an SMS. In this project the SMS part only prints to the console; plug in Fast2SMS / MSG91 / Twilio there to send real messages.
Only prices dated today trigger alerts, so back-dated corrections don't spam farmers.
API
Method
Endpoint
Who
Purpose
POST
/api/auth/register, /api/auth/login
public
Account + JWT
GET
/api/crops
public
Crop list
GET
/api/prices?date=&crop_id=&grade=&district=
public
Prices for a day
GET
/api/prices/summary?date=&district=
public
Min / max / avg by crop and grade
GET
/api/prices/history?crop_id=&days=
public
Daily average per grade
POST
/api/prices
mandi, seller
Post / update price (triggers alerts)
GET
/api/prices/mine
mandi, seller
Own recent prices
DELETE
/api/prices/:id
mandi, seller
Delete own price
GET / POST
/api/alerts
farmer
List / create alerts
PUT
/api/alerts/:id/toggle
farmer
Pause / resume
DELETE
/api/alerts/:id
farmer
Delete alert
GET
/api/notifications
logged in
Alerts received + unread count
PUT
/api/notifications/read-all
logged in
Mark all read
Database (ER summary)
users(id, name, email, password_hash, role, phone, organization, district, state)
crops(id, name, name_hi)
prices(id, crop_id, seller_id, grade, price_per_quintal, arrival_qty, price_date)
        UNIQUE(crop_id, seller_id, grade, price_date)
alerts(id, farmer_id, crop_id, grade NULL, condition_type, target_price, district NULL, active)
notifications(id, user_id, alert_id, price_id, message, is_read)
users 1—N prices · crops 1—N prices · users(farmer) 1—N alerts · alerts 1—N notifications
Future scope
Real SMS/WhatsApp, Hindi/English language switch, mandi verification by admin, government MSP comparison, live data from Agmarknet, price prediction, mobile app.
