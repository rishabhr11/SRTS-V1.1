# Deployment Instructions

This document provides step-by-step instructions for deploying the SunrajTech Systems website with Supabase integration and email notifications.

## Prerequisites

- Node.js 18+ installed
- Supabase account ([supabase.com](https://supabase.com))
- Resend account ([resend.com](https://resend.com)) or SendGrid account
- Git repository access

## Environment Variables

### Frontend Environment Variables

Create a `.env` file in the root directory:

```env
# Supabase Configuration
VITE_SUPABASE_URL=https://your-project-ref.supabase.co
VITE_SUPABASE_PUBLISHABLE_KEY=your-anon-key-here
```

**Important:** 
- Never commit `.env` files to version control
- Add `.env` to `.gitignore`
- Use `.env.example` as a template (see below)

### Backend Environment Variables (Supabase Secrets)

Set these in Supabase Dashboard → Project Settings → Edge Functions → Secrets:

```env
RESEND_API_KEY=re_your_resend_api_key_here
FROM_EMAIL=noreply@yourdomain.com
TO_EMAIL=info@yourdomain.com
```

Or use Supabase CLI:

```bash
supabase secrets set RESEND_API_KEY=re_your_key
supabase secrets set FROM_EMAIL=noreply@yourdomain.com
supabase secrets set TO_EMAIL=info@yourdomain.com
```

## Step-by-Step Deployment

### 1. Supabase Setup

#### 1.1 Create Supabase Project

1. Go to [supabase.com](https://supabase.com)
2. Create a new project
3. Note your project URL and anon key from Settings → API

#### 1.2 Run Database Migrations

The database schema is already defined in `supabase/migrations/`. To apply it:

```bash
# Install Supabase CLI
npm install -g supabase

# Login
supabase login

# Link to your project
supabase link --project-ref your-project-ref

# Push migrations
supabase db push
```

Or use the Supabase Dashboard:
1. Go to SQL Editor
2. Copy the contents of `supabase/migrations/20260122093356_088399ec-c371-4be7-8746-eef3ca64fb36.sql`
3. Run the SQL

#### 1.3 Deploy Edge Function

```bash
# Deploy the email notification function
supabase functions deploy send-quote-notification
```

### 2. Resend Setup (Email Service)

#### 2.1 Create Resend Account

1. Go to [resend.com](https://resend.com)
2. Sign up for a free account
3. Verify your email address

#### 2.2 Get API Key

1. Navigate to API Keys in Resend dashboard
2. Click "Create API Key"
3. Name it (e.g., "SunrajTech Supabase")
4. Copy the API key (starts with `re_`)

#### 2.3 Verify Domain (Recommended)

1. Go to Domains section
2. Click "Add Domain"
3. Enter your domain (e.g., `sunrajtech.com`)
4. Add the provided DNS records to your domain registrar
5. Wait for verification (usually takes a few minutes)

#### 2.4 Set Environment Variables

Add the Resend API key to Supabase secrets (see Backend Environment Variables above).

### 3. Frontend Setup

#### 3.1 Install Dependencies

```bash
npm install
```

#### 3.2 Configure Environment Variables

1. Copy `.env.example` to `.env` (if it exists)
2. Add your Supabase credentials:

```env
VITE_SUPABASE_URL=https://your-project-ref.supabase.co
VITE_SUPABASE_PUBLISHABLE_KEY=your-anon-key-here
```

#### 3.3 Build for Production

```bash
npm run build
```

This creates an optimized build in the `dist` folder.

#### 3.4 Deploy Frontend

**Option A: Vercel (Recommended)**

1. Install Vercel CLI: `npm i -g vercel`
2. Run: `vercel`
3. Follow prompts to link project
4. Add environment variables in Vercel dashboard

**Option B: Netlify**

1. Install Netlify CLI: `npm i -g netlify-cli`
2. Run: `netlify deploy --prod`
3. Add environment variables in Netlify dashboard

**Option C: Traditional Hosting**

1. Upload `dist` folder contents to your web server
2. Configure server to serve `index.html` for all routes
3. Set environment variables on your hosting platform

### 4. Verify Deployment

#### 4.1 Test Form Submission

1. Navigate to your deployed website
2. Fill out the "Request a Free Quote" form
3. Submit the form
4. Check:
   - Success toast appears
   - Data appears in Supabase `quote_requests` table
   - Email notification is received

#### 4.2 Check Supabase Dashboard

1. Go to Table Editor → `quote_requests`
2. Verify new submissions appear
3. Check Edge Functions logs for email delivery status

#### 4.3 Check Email Delivery

1. Check the inbox specified in `TO_EMAIL`
2. Verify email format and content
3. Test reply-to functionality

## Troubleshooting

### Form Submission Fails

**Error: "Failed to submit quote request"**

- Check Supabase URL and anon key in `.env`
- Verify Row Level Security policies allow INSERT
- Check browser console for detailed error messages
- Verify network connectivity to Supabase

### Email Not Sending

**Error in Edge Function logs**

- Verify `RESEND_API_KEY` is set correctly in Supabase secrets
- Check that `FROM_EMAIL` is verified in Resend
- Verify `TO_EMAIL` is correct
- Check Edge Function logs in Supabase Dashboard

### Environment Variables Not Working

- Ensure `.env` file is in root directory
- Restart development server after changing `.env`
- For production, set variables in hosting platform dashboard
- Variables must start with `VITE_` to be accessible in frontend

### CORS Errors

- Edge Function already includes CORS headers
- If issues persist, check Supabase project settings
- Verify function is deployed correctly

## Security Best Practices

1. **Never expose service role keys** in frontend code
2. **Use anon key** for client-side operations
3. **Row Level Security** is enabled - only INSERT is allowed from frontend
4. **Environment variables** should never be committed to Git
5. **API keys** should be stored as secrets, not in code

## Monitoring

### Supabase Dashboard

- Monitor database usage in Dashboard
- Check Edge Function invocations and errors
- Review API usage and limits

### Resend Dashboard

- Monitor email delivery rates
- Check for bounces or failures
- Review API usage limits

## Support

For issues or questions:
- Supabase: [docs.supabase.com](https://docs.supabase.com)
- Resend: [resend.com/docs](https://resend.com/docs)
- React Query: [tanstack.com/query](https://tanstack.com/query)
