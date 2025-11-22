# Eco-Next E-Commerce Store

A modern, full-stack e-commerce application built with Next.js 14, featuring a headless CMS (Sanity) for content management and Stripe for secure payment processing.

![Next.js](https://img.shields.io/badge/Next.js-14-black?style=for-the-badge&logo=next.js)
![React](https://img.shields.io/badge/React-18-blue?style=for-the-badge&logo=react)
![Sanity](https://img.shields.io/badge/Sanity-CMS-red?style=for-the-badge&logo=sanity)
![Stripe](https://img.shields.io/badge/Stripe-Payments-purple?style=for-the-badge&logo=stripe)

## Features

- **Product Catalog** - Browse products with images, descriptions, and pricing
- **Shopping Cart** - Add/remove items, adjust quantities with real-time updates
- **Secure Checkout** - Stripe integration for safe payment processing
- **Dynamic Banners** - Hero and footer banners managed through Sanity CMS
- **Product Details** - Detailed product pages with image gallery
- **Related Products** - "You may also like" recommendations
- **Toast Notifications** - User feedback for cart actions
- **Success Animation** - Confetti celebration on successful purchase
- **Responsive Design** - Mobile-friendly interface

## Tech Stack

| Technology | Purpose |
|------------|---------|
| [Next.js 14](https://nextjs.org/) | React framework with SSR/SSG |
| [React 18](https://reactjs.org/) | UI library |
| [Sanity](https://www.sanity.io/) | Headless CMS for products & banners |
| [Stripe](https://stripe.com/) | Payment processing |
| [React Context](https://reactjs.org/docs/context.html) | State management |
| [react-hot-toast](https://react-hot-toast.com/) | Toast notifications |
| [react-icons](https://react-icons.github.io/react-icons/) | Icon library |
| [canvas-confetti](https://www.npmjs.com/package/canvas-confetti) | Success animations |

## Project Structure

```
eco-next/
├── components/          # Reusable UI components
│   ├── Cart.jsx         # Shopping cart sidebar
│   ├── Footer.jsx       # Site footer
│   ├── FooterBanner.jsx # Promotional footer banner
│   ├── HeroBanner.jsx   # Main hero section
│   ├── Layout.jsx       # Page layout wrapper
│   ├── Navbar.jsx       # Navigation bar with cart
│   ├── Product.jsx      # Product card component
│   └── index.js         # Component exports
├── context/
│   └── StateContext.js  # Global state (cart, quantities)
├── lib/
│   ├── client.js        # Sanity client configuration
│   ├── getStripe.js     # Stripe client loader
│   └── utils.js         # Utility functions (confetti)
├── pages/
│   ├── api/
│   │   └── stripe.js    # Stripe checkout API route
│   ├── product/
│   │   └── [slug].js    # Dynamic product pages
│   ├── _app.js          # App wrapper with providers
│   ├── index.js         # Homepage
│   └── success.js       # Order success page
├── public/              # Static assets
└── styles/
    ├── globals.css      # Global styles
    └── Home.module.css  # Homepage styles
```

## Getting Started

### Prerequisites

- Node.js 18+
- npm or yarn
- Sanity account
- Stripe account

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd eco-next
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Configure environment variables**

   Create a `.env.local` file in the root directory:
   ```env
   # Sanity
   SANITY_PROJECT_ID=your_project_id
   SANITY_DATASET=production
   TokenId=your_sanity_token

   # Stripe
   NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY=pk_test_xxx
   STRIPE_SECRET_KEY=sk_test_xxx
   ```

4. **Run the development server**
   ```bash
   npm run dev
   ```

5. **Open your browser**

   Navigate to [http://localhost:3000](http://localhost:3000)

## Available Scripts

| Command | Description |
|---------|-------------|
| `npm run dev` | Start development server |
| `npm run build` | Build for production |
| `npm run start` | Start production server |
| `npm run lint` | Run ESLint |

## Sanity CMS Setup

This project requires a Sanity CMS backend with the following schemas:

### Product Schema
- `name` - Product name
- `slug` - URL-friendly identifier
- `price` - Product price
- `details` - Product description
- `image` - Array of product images

### Banner Schema
- `image` - Banner image
- `buttonText` - CTA button text
- `product` - Featured product name
- `desc` - Banner description
- `smallText` - Secondary text
- `midText` - Middle text
- `largeText1` - Large heading
- `largeText2` - Large subheading
- `discount` - Discount text
- `saleTime` - Sale duration

## Stripe Integration

The checkout process uses Stripe Checkout Sessions:

1. User adds items to cart
2. Clicks "Pay with Stripe"
3. API creates a Checkout Session
4. User is redirected to Stripe's hosted checkout
5. On success, redirected to `/success` page
6. On cancel, redirected to homepage

## Deployment

### Vercel (Recommended)

1. Push your code to GitHub
2. Import project in [Vercel](https://vercel.com)
3. Configure environment variables
4. Deploy

### Other Platforms

Build the production bundle:
```bash
npm run build
npm run start
```

## API Routes

### POST `/api/stripe`

Creates a Stripe Checkout Session.

**Request Body:**
```json
[
  {
    "_id": "product_id",
    "name": "Product Name",
    "price": 99,
    "quantity": 2,
    "image": [{ "asset": { "_ref": "image-ref" } }]
  }
]
```

**Response:**
```json
{
  "id": "cs_xxx",
  "url": "https://checkout.stripe.com/..."
}
```

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

This project is open source and available under the [MIT License](LICENSE).

---

Built with Next.js and Sanity
