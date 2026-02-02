# Mongara App

Alarma y recordatorios (Alarms and Reminders)

## Tech Stack

- **Framework**: Next.js 14 (App Router)
- **Language**: TypeScript
- **Analytics**: Vercel Speed Insights

## Getting Started

First, install the dependencies:

```bash
npm install
```

Then, run the development server:

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

## Vercel Speed Insights

This project includes [Vercel Speed Insights](https://vercel.com/docs/speed-insights) to track and monitor web performance metrics.

The `SpeedInsights` component is integrated in the root layout (`app/layout.tsx`) and will automatically track performance metrics when deployed to Vercel.

### How it works

- The `@vercel/speed-insights/next` package is installed
- The `<SpeedInsights />` component is added to the root layout
- After deployment to Vercel, enable Speed Insights in your project dashboard
- Performance metrics will be collected and displayed in the Speed Insights tab

## Deployment

Deploy to Vercel:

```bash
vercel deploy
```

Or connect your Git repository to Vercel for automatic deployments.

### After Deployment

1. Go to your [Vercel Dashboard](https://vercel.com/dashboard)
2. Select your project
3. Navigate to the **Speed Insights** tab
4. Click **Enable** to start tracking performance metrics
5. After deployment, verify the script is loaded by checking for `/_vercel/speed-insights/script.js` in your page's body tag

## Learn More

- [Next.js Documentation](https://nextjs.org/docs)
- [Vercel Speed Insights Documentation](https://vercel.com/docs/speed-insights)
- [Speed Insights Package](https://vercel.com/docs/speed-insights/package)
