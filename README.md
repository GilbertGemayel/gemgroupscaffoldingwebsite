# Gem Group Scaffolding Website

Professional bilingual (English/Arabic) scaffolding company website built with Next.js 14 App Router and Tailwind CSS.

## Features

- **Bilingual Support**: Full English (`/en`) and Arabic (`/ar`) routes
- **SEO Optimized**: Hreflang tags, canonical URLs, JSON-LD structured data, sitemap, robots.txt
- **Pages**: Home, Projects (Gallery), Contact, FAQ, Quote Request
- **Quote API**: Server-side email handling with nodemailer (with graceful fallback)
- **Responsive Design**: Mobile-first, accessible, and fast

## Domain

Canonical domain: `https://gemgroupscaffolding.com`

## Environment Variables

For the quote form to send emails via SMTP, configure these environment variables:

\`\`\`env
SMTP_HOST=smtp.example.com
SMTP_PORT=587
SMTP_USER=your-email@example.com
SMTP_PASS=your-password
QUOTE_TO_EMAIL=gemgroup@live.com
\`\`\`

**Note**: If SMTP variables are not set, the quote form will show a mailto fallback to `gemgroup@live.com` so no leads are lost.

## Getting Started

### Install Dependencies

\`\`\`bash
npm install
\`\`\`

### Run Development Server

\`\`\`bash
npm run dev
\`\`\`

Open [http://localhost:3000](http://localhost:3000) to view the site.

### Build for Production

\`\`\`bash
npm run build
npm start
\`\`\`

## Deployment on Vercel

1. Push your code to GitHub
2. Import the repository in Vercel
3. Add environment variables in Vercel dashboard (Settings → Environment Variables)
4. Connect your custom domain `gemgroupscaffolding.com` in Vercel (Settings → Domains)
5. Deploy

## Project Structure

\`\`\`
app/
├── layout.tsx              # Root layout with metadata
├── page.tsx                # Root redirect to /en
├── sitemap.ts              # Dynamic sitemap
├── robots.ts               # Robots.txt configuration
├── api/quote/route.ts      # Quote form API endpoint
├── en/                     # English routes
│   ├── layout.tsx
│   ├── page.tsx            # Home
│   ├── projects/page.tsx   # Projects gallery
│   ├── contact/page.tsx    # Contact info
│   ├── faq/page.tsx        # FAQ with accordion
│   └── quote/page.tsx      # Quote request form
└── ar/                     # Arabic routes (same structure)

components/
├── Header.tsx              # Navigation header
├── Footer.tsx              # Site footer
├── Gallery.tsx             # Project gallery
├── FAQ.tsx                 # FAQ accordion
└── StructuredData.tsx      # JSON-LD scripts

data/
└── gallery.json            # Bilingual gallery data

lib/
└── site.ts                 # Site configuration (domain, contact info)
\`\`\`

## SEO Features

- **Metadata**: Title, description, Open Graph, Twitter cards
- **Hreflang**: Language alternates for EN/AR
- **Canonical URLs**: Locked to `https://gemgroupscaffolding.com`
- **JSON-LD**: Organization, LocalBusiness, Website, FAQPage schemas
- **Sitemap**: All pages included with proper priorities
- **Robots.txt**: Configured with sitemap reference

## Contact Information

- **Email**: gemgroup@live.com
- **Lebanon**: +961 3 622242 / +961 76 122292
- **France**: +33 6 21 569591
- **WhatsApp**: +961 76 122292

## License

© 2025 Gem Group Scaffolding. All rights reserved.
\`\`\`

\`\`\`typescript file="" isHidden
