# EGGORA NUTRITION - Farm Fresh Eggs Website

A modern, fast, mobile-first website for **EGGORA NUTRITION PVT LTD**, designed with the clean, high-trust simplicity of *zeggssorganic.com* while infused with EGGORA's authentic brand flavor, packaging stickers, 11 safety checks, and direct WhatsApp / Phone ordering flow.

---

## 🌟 Key Highlights & Design Decisions

1. **No Add-To-Cart Friction (Direct Phone & WhatsApp Conversion)**:
   - Built specifically for high-conversion Indian direct-to-consumer egg delivery.
   - Every product card has an interactive pack selector (**6 Eggs | 10 Eggs | 25 Eggs**).
   - Clicking **"Order on WhatsApp"** automatically generates a pre-formatted message directly to **`+91 9958809935`**.
   - Direct click-to-call buttons for instant phone orders.
   - Mobile-optimized sticky bottom bar with one-tap Call and one-tap WhatsApp.

2. **Authentic EGGORA Brand Identity (From Real Printing Stickers)**:
   - **Logo**: Handcrafted SVG vector logo featuring the signature EGGORA egg 'O' with golden yolk and fresh sprout leaf.
   - **Color Palette**: Warm Eggshell Canvas (`#FAF6F0`), Deep Earthy Farm Brown (`#4A2E1B`, `#2E1C13`), Sunny Golden Yolk Amber (`#F4A61D`), and Fresh Leaf Green (`#2E7D32`).
   - **Actual Packaging Images**: Real sticker images (`eggora-brown-10.jpg`, `eggora-white-10.jpg`, `eggora-brown-25.jpg`, `eggora-white-25.jpg`) featured in the hero interactive switchers and product cards.
   - **Legal & Address Transparency**: Vasant Kunj address (`Plot No. 220, B-Block, Vasant Kunj, New Delhi-110070`), FSSAI Lic. Nos. (`233260110004790` & `10012011000168`), and Barcode (`8 906118 410006`).

3. **11 Safety Checks Showcase**:
   - Complete 11-step biosecurity inspection grid (Microbial Test, Feed Control, UV Sanitization, Cleaning, Candling, Shell Strength, Temperature, pH Test, Freshness, Antibiotic Check, Purity Pack Seal).

4. **Lab Nutrition Facts**:
   - Accurate Per-100g nutritional panel extracted directly from the package (143 kcal, 12.6g Protein, 9.5g Total Fat, 54mg Calcium, 176mg Phosphorus, Vitamin D & Omega 3).

5. **Zeggss Simplicity & Trust Features**:
   - 4-Pillars Trust Bar (UV-Sanitized, Herbal Feed, 11 Safety Checks, 24-Hour Farm Collection)
   - Farm Story & Hen Welfare
   - Verified Customer Reviews from Delhi NCR
   - Interactive FAQ Accordion
   - Quick WhatsApp Order Generator Form

---

## 📁 Project Structure

```
EGGORA/
├── index.html                   # Main single-page website
├── assets/
│   └── images/
│       ├── eggora-brown-10.jpg  # 10 Brown Eggs sticker
│       ├── eggora-white-10.jpg  # 10 White Eggs sticker
│       ├── eggora-brown-25.jpg  # 25 Brown Eggs sticker
│       └── eggora-white-25.jpg  # 25 White Eggs sticker
└── README.md                    # Project documentation
```

---

## 🚀 How to Run Locally

You can open `index.html` directly in your browser:
- Double click `index.html` in Windows Explorer, OR
- Run a local server:
  ```powershell
  python -m http.server 3000
  ```
  Then open `http://localhost:3000` in your browser.

---

## 🌐 Free 1-Click Deployment

This website is static and requires zero build step:
- **Netlify**: Drag and drop the `EGGORA` folder to [app.netlify.com/drop](https://app.netlify.com/drop)
- **Vercel**: Deploy via `vercel deploy` or GitHub integration
- **Cloudflare Pages**: Connect repository or direct upload
