GTM Health Check Scorecard — Netlify Deployment Package

Included files:
1. index.html — public survey app
2. admin.html — private admin dashboard
3. netlify/functions/submit-survey.mjs — saves every survey response
4. netlify/functions/benchmarks.mjs — returns aggregate benchmark data only
5. netlify/functions/admin.mjs — returns full survey data only with admin key
6. netlify.toml — Netlify build/function configuration
7. package.json — required dependency for Netlify Blobs
8. .env.example — environment variable template

Your generated admin key for this package:
W1RuUYU2pb8PmPL0eTKsfPMM5FI0GBvr

What this Netlify version does:
- Retains the same premium navy / gold / white format.
- Uses Netlify Functions + Netlify Blobs for multi-user, multi-device tracking.
- Users see only their own result + aggregate benchmark scores.
- Users cannot see names, emails, companies, comments, or individual answers from others.
- Admin can see all survey details using admin.html?key=YOUR_ADMIN_KEY.
- Keeps only one user download option: professional PDF report.
- Book Advisory Discussion opens mail to avinashdeepak21@gmail.com.
- Includes optional Netlify Forms notification backup.
- Includes optional Resend email integration for automatic discreet email alerts.

Recommended deployment method:
Use Netlify Git deploy or Netlify CLI. This package includes serverless functions, npm dependency and Netlify Blobs, so Git deploy / CLI is safer than simple static drag-and-drop.

Netlify setup steps:
1. Create a new GitHub repository.
2. Upload the full contents of this folder to the repository.
3. Go to Netlify > Add new site > Import an existing project.
4. Connect the GitHub repository.
5. Keep build command blank unless Netlify asks for one.
6. Confirm publish directory is: .
7. Deploy site.

Environment variables:
Go to Netlify > Site configuration > Environment variables.
Add:
ADMIN_KEY=W1RuUYU2pb8PmPL0eTKsfPMM5FI0GBvr
ADMIN_EMAIL=avinashdeepak21@gmail.com

Optional automatic email alerts using Resend:
1. Create a free Resend account.
2. Create API key.
3. In Netlify environment variables, add:
RESEND_API_KEY=your_resend_api_key
EMAIL_FROM=GTM Health Check <onboarding@resend.dev>
4. If you verify your own domain in Resend, replace EMAIL_FROM with your verified sender.

Optional Netlify Forms email backup:
1. Deploy the site once.
2. Open Netlify dashboard > Forms.
3. Confirm form name appears: gtm-survey-submission.
4. Go to Site configuration > Notifications > Form submission notifications.
5. Add email notification to: avinashdeepak21@gmail.com.

Public links after deployment:
- Public survey link: https://YOUR-SITE.netlify.app/
- Private admin link: https://YOUR-SITE.netlify.app/admin.html?key=W1RuUYU2pb8PmPL0eTKsfPMM5FI0GBvr

Testing checklist:
1. Open public survey link.
2. Complete one dummy survey.
3. Confirm result dashboard appears.
4. Click Download PDF Report.
5. Refresh page and confirm benchmark appears.
6. Open admin link with admin key.
7. Confirm survey row is visible.
8. Open admin.html without key and confirm details do not show.
9. If Resend or Netlify Forms notification is configured, confirm email arrives at avinashdeepak21@gmail.com.

Privacy model:
- Public users receive only aggregate benchmark data.
- Individual survey data is stored in Netlify Blobs and returned only by the admin function when the correct ADMIN_KEY is supplied.
- Do not share the admin URL or admin key publicly.

Important note:
A fully static site cannot securely store multi-user survey data or send private emails. This Netlify package uses serverless functions and Netlify Blobs to handle private tracking and benchmarks.
