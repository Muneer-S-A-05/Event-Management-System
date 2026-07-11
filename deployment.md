# Deployment Guide

This guide provides step-by-step instructions for deploying the TAGALONG backend to Vercel and connecting it to a remote MySQL database.

## 1. Setting up the Remote MySQL Database

Since the application requires a single MySQL database, you can host it remotely using a service like Aiven, TiDB Cloud, or PlanetScale.

1. Create an account on your preferred MySQL hosting provider.
2. Create a new MySQL cluster/database.
3. Obtain the connection string (URI). It should look similar to `mysql://user:password@host:port/database` or `mysql+pymysql://...`.
4. Ensure your database allows connections from anywhere (since Vercel IP addresses are dynamic), or configure appropriate firewall rules if your provider supports it for Vercel.
5. Run your database migrations on the new remote database. You can do this locally by temporarily setting your `DATABASE_URL` environment variable:
   ```bash
   export DATABASE_URL="your-remote-database-uri"
   flask db upgrade
   ```

## 2. Configuring Vercel Environment Variables

To ensure your application runs securely and connects to your database, you must set the required environment variables in the Vercel dashboard.

1. Go to your project on the Vercel dashboard.
2. Navigate to **Settings** > **Environment Variables**.
3. Add the following variables:
   - `SECRET_KEY`: A strong, random string used for session signing and security.
   - `DATABASE_URL`: The connection URI obtained from your remote MySQL provider. (If it starts with `mysql://`, the application will automatically handle it).

## 3. Deploying via Vercel CLI

You can easily deploy the application using the Vercel CLI.

1. Install the Vercel CLI if you haven't already:
   ```bash
   npm i -g vercel
   ```
2. Open your terminal and navigate to the project root directory.
3. Authenticate with Vercel:
   ```bash
   vercel login
   ```
4. Deploy the project:
   ```bash
   vercel
   ```
5. Follow the prompts to set up and deploy the project. Vercel will automatically detect the Python environment and use the `api/index.py` entry point as configured in `vercel.json`.
6. To deploy to production:
   ```bash
   vercel --prod
   ```

## 4. Verification

After deployment, Vercel will provide a URL for your live application. 
- Visit the provided URL to ensure the backend is responsive.
- Test your API endpoints or registration flows to confirm the database connection is working correctly.
