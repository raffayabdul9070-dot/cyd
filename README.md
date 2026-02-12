# Capital Cuts - Premium Halal Chicken Online Store

A modern, full-featured React e-commerce website for selling premium halal chicken with admin panel and order tracking.

## 🌟 Features

### Customer Features
- **Beautiful Landing Page** with hero slider, featured products, offers, and news sections
- **Product Catalog** with search functionality and category filters
- **Shopping Cart** with quantity adjustment and price calculation
- **Checkout System** with Cash on Delivery payment option
- **Order Tracking** with real-time status updates and timeline
- **Dynamic WhatsApp Button** for instant customer support
- **Responsive Design** - Works perfectly on all devices
- **About Page** with company story, values, and process
- **Contact Page** with contact form and business information

### Admin Features
- **Admin Panel** with password protection (password: admin123)
- **Order Management** - View all orders with filtering
- **Status Updates** - Update order status in real-time
- **Order Statistics** - Dashboard with key metrics
- **Customer Information** - View delivery details and contact info

### Technical Features
- **React Router** for seamless navigation
- **Local Storage** for cart and order persistence
- **Beautiful Animations** using CSS keyframes
- **Clean Color Scheme** - Red (#8B0000) primary, Green (#2ECC71) secondary
- **100% Responsive** - Mobile-first design approach
- **SEO Optimized** with proper meta tags
- **Fast Performance** with optimized images and code

## 🎨 Color Scheme

- **Primary**: #8B0000 (Dark Red) - Represents quality and freshness
- **Secondary**: #2ECC71 (Green) - Represents halal and organic
- **Accent**: #F39C12 (Orange) - For highlights and CTAs
- **Background**: #F8F9FA (Light Gray)
- **Text**: #2C3E50 (Dark Gray)

## 📁 Project Structure

```
capital-cuts/
├── public/
│   └── index.html
├── src/
│   ├── components/
│   │   ├── Navbar.jsx
│   │   ├── Navbar.css
│   │   ├── Footer.jsx
│   │   ├── Footer.css
│   │   ├── WhatsAppButton.jsx
│   │   └── WhatsAppButton.css
│   ├── pages/
│   │   ├── Home.jsx
│   │   ├── Home.css
│   │   ├── Products.jsx
│   │   ├── Products.css
│   │   ├── About.jsx
│   │   ├── About.css
│   │   ├── Contact.jsx
│   │   ├── Contact.css
│   │   ├── Cart.jsx
│   │   ├── Cart.css
│   │   ├── Checkout.jsx
│   │   ├── Checkout.css
│   │   ├── TrackOrder.jsx
│   │   ├── TrackOrder.css
│   │   ├── AdminPanel.jsx
│   │   └── AdminPanel.css
│   ├── App.jsx
│   ├── App.css
│   ├── index.js
│   └── index.css
└── package.json
```

## 🚀 Getting Started

### Prerequisites
- Node.js (v14 or higher)
- npm or yarn

### Installation

1. **Navigate to project directory**
   ```bash
   cd capital-cuts
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Start development server**
   ```bash
   npm start
   ```

4. **Open browser**
   ```
   http://localhost:3000
   ```

## 📱 Key Pages

### Home Page (/)
- Hero slider with 3 rotating slides
- Features section with key benefits
- Freshness section with farm-to-table story
- Featured products grid
- Special offers section
- Latest news section
- Call-to-action section

### Products (/products)
- Product search functionality
- Category filtering (Premium Cuts, Popular, Economy, etc.)
- 12 different chicken products
- Add to cart functionality
- Product details with images and descriptions

### Cart (/cart)
- View all cart items
- Adjust quantities
- Remove items
- See delivery fee calculation
- Free delivery over Rs. 1500
- Proceed to checkout

### Checkout (/checkout)
- Customer information form
- Delivery address input
- Cash on Delivery payment
- Order summary
- Form validation

### Track Order (/track-order)
- Search by Order ID
- Visual timeline showing order status
- Order details and items
- Customer and delivery information
- Real-time status updates

### Admin Panel (/admin)
- Password: **admin123**
- View all orders
- Filter by status
- Update order status
- Customer details
- Order statistics

### About (/about)
- Company story
- Core values
- Process timeline
- Why choose us section

### Contact (/contact)
- Contact form
- Business information
- Contact details
- Social media links
- Office hours

## 🛠️ Customization

### Change WhatsApp Number
Edit `src/components/WhatsAppButton.jsx`:
```javascript
const phoneNumber = '923001234567'; // Replace with your number
```

### Update Admin Password
Edit `src/pages/AdminPanel.jsx`:
```javascript
if (password === 'admin123') { // Change password here
```

### Modify Product List
Edit `src/pages/Products.jsx` - update the `allProducts` array

### Change Color Scheme
Edit `src/App.css` - modify the CSS variables in `:root`

### Update Contact Information
Edit `src/pages/Contact.jsx` and `src/components/Footer.jsx`

## 🎯 Features to Highlight

1. **100% Halal Certified** - All products are halal
2. **Farm Fresh** - Delivered within 24 hours
3. **Fast Delivery** - Same-day delivery in Rawalpindi/Islamabad
4. **Quality Assured** - Hand-selected premium cuts
5. **Cash on Delivery** - No online payment required
6. **Order Tracking** - Real-time status updates
7. **Customer Support** - WhatsApp integration
8. **Admin Panel** - Easy order management

## 📦 Production Build

```bash
npm run build
```

This creates an optimized production build in the `build` folder.

## 🌐 Deployment

The website can be deployed to:
- Netlify
- Vercel
- GitHub Pages
- Heroku
- Any static hosting service

## 📞 Support

For any queries or issues:
- WhatsApp: +92 300 1234567
- Email: info@capitalcuts.com

## 📄 License

This project is created for Capital Cuts.

---

**Capital Cuts** - Freshness at Your Doorstep 🥩
