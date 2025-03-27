# Installation Guide

## 📥 Prerequisites
Before installing NexusBD, make sure you have the following installed on your system:

- **Node.js** (v18 or later) - [Download here](https://nodejs.org/)
- **npm** (comes with Node.js) or **yarn**
- **Git** - [Download here](https://git-scm.com/)

## 🚀 Installation Steps

### 1️⃣ Clone the Repository
Open a terminal and run:
```bash
git clone https://github.com/t9tuco/nexusbd.git
cd nexusbd
```

### 2️⃣ Install Dependencies
Run the following command inside the project folder:
```bash
npm install
# OR
yarn install
```

### 3️⃣ Set Up Environment Variables
Create a `.env.local` file in the root directory and add the required environment variables:
```plaintext
NEXT_PUBLIC_APP_URL=http://localhost:3000
DISCORD_CLIENT_ID=your_discord_client_id
DISCORD_CLIENT_SECRET=your_discord_client_secret
NEXTAUTH_SECRET=your_secret_key
```

### 4️⃣ Start the Development Server
Run:
```bash
npm run dev
# OR
yarn dev
```
Then open [http://localhost:3000](http://localhost:3000) in your browser.

## 🌍 Deployment
NexusBD can be deployed easily using Vercel:
1. Install the Vercel CLI: `npm install -g vercel`
2. Run `vercel` in the project directory and follow the setup steps.
3. Once deployed, update the `.env.local` variables with the correct production URLs.

For more deployment options, check [Vercel Docs](https://vercel.com/docs).

## 🎉 You're Ready to Go!
Now you can start managing your Discord bot with NexusBD. 🚀
