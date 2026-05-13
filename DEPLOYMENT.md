# Deployment Guide

Complete guide to deploy NextStep Elevation to production.

## 🚀 Deployment Options

### Option 1: Vercel (Recommended)

**Vercel is the official deployment platform for Next.js.**

#### Prerequisites
- GitHub account
- Vercel account (free at vercel.com)

#### Steps

1. **Push to GitHub** (already done)

2. **Connect to Vercel**
   - Go to [vercel.com](https://vercel.com)
   - Click "Import Project"
   - Select your GitHub repository
   - Vercel auto-detects Next.js configuration

3. **Set Environment Variables**
   - In Vercel dashboard: Settings → Environment Variables
   - Add your env variables:
     ```
     NEXT_PUBLIC_CONTACT_EMAIL=info@nextstepelevation.com
     NEXT_PUBLIC_WHATSAPP_NUMBER=256701234567
     ```

4. **Deploy**
   - Click "Deploy"
   - Wait for build to complete
   - Your site is live! 🎉

#### Domain Setup
1. In Vercel: Settings → Domains
2. Add your custom domain
3. Update DNS records as shown

---

### Option 2: Netlify

#### Steps

1. **Install Netlify CLI**
   ```bash
   npm install -g netlify-cli
   ```

2. **Build the Project**
   ```bash
   npm run build
   ```

3. **Deploy**
   ```bash
   netlify deploy --prod
   ```

4. **Configure Environment Variables**
   - Netlify Dashboard → Site settings → Build & deploy → Environment
   - Add your variables

---

### Option 3: AWS Amplify

#### Steps

1. **Create Amplify App**
   - Go to AWS Amplify Console
   - Select "Hosting with Git"
   - Connect your GitHub repository

2. **Configure Build Settings**
   - Build command: `npm run build`
   - Start command: `npm start`

3. **Add Environment Variables**
   - In Amplify Console: App settings → Environment variables
   - Add your configuration

4. **Deploy**
   - Automatic deployment on push to main branch

---

### Option 4: Docker (Self-Hosted)

#### Steps

1. **Create Dockerfile**
   ```dockerfile
   FROM node:18-alpine

   WORKDIR /app

   COPY package.json package-lock.json ./
   RUN npm ci

   COPY . .

   RUN npm run build

   EXPOSE 3000

   CMD ["npm", "start"]
   ```

2. **Build Docker Image**
   ```bash
   docker build -t nextstep-elevation .
   ```

3. **Run Container**
   ```bash
   docker run -p 3000:3000 \
     -e NEXT_PUBLIC_CONTACT_EMAIL=info@nextstepelevation.com \
     -e NEXT_PUBLIC_WHATSAPP_NUMBER=256701234567 \
     nextstep-elevation
   ```

4. **Deploy to Cloud**
   - AWS ECS, Google Cloud Run, Azure Container Instances, etc.

---

### Option 5: GitHub Pages (Static Export)

#### Setup

1. **Update next.config.js**
   ```js
   const nextConfig = {
     output: 'export',
     basePath: '/nextstep-elevation', // if not at root domain
   }
   module.exports = nextConfig
   ```

2. **Build Static Files**
   ```bash
   npm run build
   ```

3. **Create GitHub Actions Workflow**
   - Create `.github/workflows/deploy.yml`
   - See template below

#### Deploy Workflow
```yaml
name: Deploy to GitHub Pages

on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - uses: actions/setup-node@v3
        with:
          node-version: '18'
      
      - run: npm ci
      - run: npm run build
      
      - uses: actions/upload-pages-artifact@v2
        with:
          path: './out'
      
      - uses: actions/deploy-pages@v1
```

---

## 🔐 Security Checklist

Before production deployment:

- [ ] Remove dummy phone numbers and emails
- [ ] Set `.env.local` variables in production
- [ ] Enable HTTPS (automatic on Vercel/Netlify)
- [ ] Configure CORS if needed
- [ ] Set up security headers
- [ ] Enable rate limiting for forms
- [ ] Test all contact forms
- [ ] Verify WhatsApp integration
- [ ] Test on multiple devices
- [ ] Run Lighthouse audit

---

## 📊 Performance Optimization

### Vercel Analytics
```bash
npm install @vercel/analytics
```

Add to `app/layout.tsx`:
```tsx
import { Analytics } from '@vercel/analytics/react'

export default function RootLayout({ children }) {
  return (
    <html>
      <body>
        {children}
        <Analytics />
      </body>
    </html>
  )
}
```

### Google Analytics

Add to `app/layout.tsx`:
```tsx
import Script from 'next/script'

export default function RootLayout({ children }) {
  return (
    <html>
      <head>
        <Script
          strategy="afterInteractive"
          src={`https://www.googletagmanager.com/gtag/js?id=GA_MEASUREMENT_ID`}
        />
        <Script
          id="google-analytics"
          strategy="afterInteractive"
          dangerouslySetInnerHTML={{
            __html: `
              window.dataLayer = window.dataLayer || [];
              function gtag(){dataLayer.push(arguments);}
              gtag('js', new Date());
              gtag('config', 'GA_MEASUREMENT_ID');
            `,
          }}
        />
      </head>
      <body>{children}</body>
    </html>
  )
}
```

---

## 🚨 Troubleshooting

### Build Fails on Deployment

**Check logs in deployment platform**:
- Vercel: Deployments → Failed build → View logs
- Netlify: Deploys → Failed → Open log

**Common issues**:
- Missing environment variables
- Incorrect Node version
- Import/export errors

### Images Not Loading

- Verify image URLs are accessible
- Check next.config.js allowlist
- Use absolute URLs for external images

### WhatsApp Not Opening

- Verify phone number format (international)
- Test WhatsApp link in browser
- Ensure number includes country code

---

## 📈 Monitoring

### Set Up Alerts

1. **Vercel Monitoring**
   - Enable in project settings
   - Get notified of build failures

2. **Uptime Monitoring**
   - Use services like Uptime Robot
   - Monitor 24/7 availability

3. **Error Tracking**
   - Sentry.io for error monitoring
   - Datadog for performance

---

## 🔄 CI/CD Pipeline

### GitHub Actions Example

Create `.github/workflows/ci.yml`:

```yaml
name: CI/CD Pipeline

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
        with:
          node-version: '18'
      - run: npm ci
      - run: npm run lint
      - run: npm run build

  deploy:
    needs: test
    runs-on: ubuntu-latest
    if: github.event_name == 'push'
    steps:
      - uses: actions/checkout@v3
      - run: npm install -g vercel
      - run: vercel --prod --token=${{ secrets.VERCEL_TOKEN }}
```

---

## 📞 Support

For deployment issues:
- Check platform documentation
- Review build logs
- Ask in community forums
- Contact platform support

**Good luck! 🚀**
