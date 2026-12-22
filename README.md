CG Exam Preparation — Login Version 2
This is a static HTML starter with Supabase email/password authentication, student dashboard, exam list, test-taking, and result saving.
Setup
In `index.html`, replace:
`https://mdemawlwxgrjyftuyglk.supabase.co`
`sb_publishable_PY3TfZQC-8S36lPUCGMb1Q_9RwIlPny`
with your Supabase Project URL and `sb_publishable_...` key.
In Supabase SQL Editor, run `setup.sql` once. It adds a signup profile trigger and a small demo exam with 3 questions.
Upload the updated `index.html` to the root of the existing GitHub repository and commit the change. You can also upload `setup.sql` and `README.md`.
Vercel will redeploy automatically after the GitHub commit.
Important:
Never put a Supabase `sb_secret_...` or `service_role` key in browser code.
This is a starter/demo. Before production, add stronger RLS policies, server-side admin tools, secure premium access, question protection, rate limiting, and privacy/terms pages.
Existing public SELECT policies on exams/questions make all current questions readable to visitors. Do not add real paid/premium questions until access control is redesigned.
