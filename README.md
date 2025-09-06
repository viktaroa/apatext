# Arkesel Bulk Messenger

A comprehensive bulk messaging platform built with Next.js, TypeScript, and Prisma, designed to work with the Arkesel SMS API. This application allows users to send bulk SMS messages, manage contacts, and track message history.

## Features

- 🔐 User authentication with NextAuth.js
- 📱 Send bulk SMS messages
- 📇 Contact management
- 📝 Message templates
- 📊 Dashboard with message analytics
- 🔄 Real-time message status updates
- 📅 Scheduled messaging

## Prerequisites

- Node.js 14+ and npm/yarn
- MySQL database (XAMPP, MySQL, or similar)
- Arkesel API key (get one from [Arkesel](https://sms.arkesel.com))

## Getting Started

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/arkesel-bulk-messenger.git
   cd arkesel-bulk-messenger
   ```

2. **Install dependencies**
   ```bash
   npm install
   # or
   yarn
   ```

3. **Set up environment variables**
   Create a `.env` file in the root directory with the following variables:
   ```env
   DATABASE_URL="mysql://username:password@localhost:3306/arkesel_bulk_messenger"
   NEXTAUTH_SECRET="your-secret-key"
   NEXTAUTH_URL="http://localhost:3000"
   ARKESEL_API_BASE_URL="https://sms.arkesel.com"
   ARKESEL_API_KEY="your-arkesel-api-key"
   ```

4. **Set up the database**
   - Create a MySQL database named `arkesel_bulk_messenger`
   - Run database migrations:
     ```bash
     npx prisma migrate dev --name init
     ```

5. **Start the development server**
   ```bash
   npm run dev
   # or
   yarn dev
# or
pnpm dev
# or
bun dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

You can start editing the page by modifying `app/page.tsx`. The page auto-updates as you edit the file.

This project uses [`next/font`](https://nextjs.org/docs/app/building-your-application/optimizing/fonts) to automatically optimize and load [Geist](https://vercel.com/font), a new font family for Vercel.

## Learn More

To learn more about Next.js, take a look at the following resources:

- [Next.js Documentation](https://nextjs.org/docs) - learn about Next.js features and API.
- [Learn Next.js](https://nextjs.org/learn) - an interactive Next.js tutorial.

You can check out [the Next.js GitHub repository](https://github.com/vercel/next.js) - your feedback and contributions are welcome!

## Deploy on Vercel

The easiest way to deploy your Next.js app is to use the [Vercel Platform](https://vercel.com/new?utm_medium=default-template&filter=next.js&utm_source=create-next-app&utm_campaign=create-next-app-readme) from the creators of Next.js.

Check out our [Next.js deployment documentation](https://nextjs.org/docs/app/building-your-application/deploying) for more details.
