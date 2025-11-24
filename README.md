🌾 Millet IceCream Delight
A modern, interactive e-commerce website for healthy millet-based ice cream with real-time customization, nutrition tracking, and secure payments.

https://img.shields.io/badge/Millet-Healthy%2520IceCream-purple https://img.shields.io/badge/Backend-Flask-green https://img.shields.io/badge/Payment-Razorpay-blue https://img.shields.io/badge/Design-Responsive-orange

🍦 Live Demo
Visit Website • Video Demo

✨ Features
🎯 Core Features
50+ Millet Flavors: Unique ice cream flavors made from ragi, bajra, jowar, and other millets

Interactive Toppings Builder: Drag & drop interface to customize your ice cream cone

Real-time Nutrition Tracking: Live nutrition calculator as you add toppings

Shopping Cart: Persistent cart with quantity management

Secure Payments: Integrated Razorpay payment gateway

Order Management: Complete order processing with database storage

🎨 User Experience
Responsive Design: Works perfectly on desktop, tablet, and mobile

Glassmorphism UI: Modern glass-effect design with smooth animations

Interactive Navigation: Single-page application with smooth section transitions

Customer Reviews: User review system with star ratings

Order Tracking: Real-time order status and delivery information

🔧 Technical Features
Backend: Flask Python framework

Database: SQLite with order management

Frontend: Bootstrap 5 + Vanilla JavaScript

Payments: Razorpay integration

Storage: LocalStorage for cart persistence

Charts: Chart.js for nutrition visualization

🚀 Quick Start
Prerequisites
Python 3.8+

Flask

Razorpay Account

Installation
Clone the repository

bash
git clone https://github.com/your-username/millet-icecream.git
cd millet-icecream
Set up virtual environment

bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
Install dependencies

bash
pip install flask razorpay
Configure Razorpay

Sign up at Razorpay

Get your API keys from the dashboard

Update app.py with your keys:

python
razorpay_client = razorpay.Client(auth=("your_key_id", "your_key_secret"))
Run the application

bash
python app.py
Visit: http://localhost:5000

📁 Project Structure
text
millet-icecream/
├── app.py                 # Main Flask application
├── database.py           # Database models and operations
├── orders.db            # SQLite database (auto-generated)
├── templates/
│   └── index.html       # Main HTML template
├── static/
│   ├── images/          # Topping images and assets
│   └── style.css        # Additional styles
└── README.md
🛍️ How to Use
Browse Flavors: Explore 50+ millet-based ice cream flavors

Customize: Use the toppings builder to drag & drop ingredients

Track Nutrition: Watch real-time nutrition updates

Add to Cart: Click "Add to Cart" or drag toppings to purchase

Checkout: Fill delivery details and place order

Pay Securely: Complete payment via Razorpay or choose COD

🎯 Key Sections
🏠 Home
Brand introduction and value proposition

Quick cart overview

Key differentiators (healthy, natural, delivery)

🍦 Menu
50+ flavor cards with prices and ratings

One-click add to cart functionality

Search and filter capabilities

🎨 Toppings Builder
Interactive drag & drop interface

17+ toppings with nutritional information

Real-time nutrition chart

Dual functionality: visualization + purchasing

🛒 Cart & Checkout
Persistent shopping cart

Quantity management

Order summary with tax calculation

Delivery form with validation

💳 Payments
Razorpay integration for cards, UPI, net banking

Cash on Delivery option

Secure payment verification

🔧 API Endpoints
Endpoint	Method	Description
/	GET	Home page
/submit_order	POST	Process new orders
/create_order	POST	Create Razorpay order
/verify	POST	Verify payment signature
/admin/orders	GET	View all orders (admin)
📊 Database Schema
sql
orders (
    id INTEGER PRIMARY KEY,
    customer_name TEXT,
    phone TEXT,
    pincode TEXT,
    address TEXT,
    items TEXT,
    quantity INTEGER,
    total_price REAL,
    order_date TIMESTAMP,
    status TEXT
)
🎨 Customization
Adding New Flavors
Edit the FLAVOURS array in index.html:

javascript
const FLAVOURS = [
    "Your New Flavor",
    // ... existing flavors
];
Adding New Toppings
Update the TOPPINGS array with nutrition data:

javascript
{
    key: 'new_topping',
    label: 'New Topping',
    cal: 30, protein: 1.2, fat: 0.5, carbs: 6.2, fiber: 0.8,
    price: 25,
    img: 'path/to/image.png'
}
🌟 Why Choose Millet IceCream?
✅ Health Benefits
Gluten-free and easily digestible

High fiber content for better digestion

Rich in minerals like iron, calcium, and magnesium

Low glycemic index suitable for diabetics

✅ Sustainability
Water-efficient crops compared to traditional grains

Climate-resilient farming

Supports local farmers

🤝 Contributing
We welcome contributions! Please feel free to submit pull requests or open issues for:

New flavor suggestions

UI/UX improvements

Bug fixes

Feature enhancements

Development Setup
Fork the repository

Create a feature branch

Make your changes

Test thoroughly

Submit a pull request

📞 Support
Email: milleticecream@example.com

Phone: +91 9361625529

Address: 22/19, Sweet Street, IceCity, India

📄 License
This project is licensed under the MIT License - see the LICENSE file for details.

🙏 Acknowledgments
Icons by Icons8

UI inspiration from modern e-commerce platforms

Nutrition data from USDA Food Database

Razorpay for payment integration
