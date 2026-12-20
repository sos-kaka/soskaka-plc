# SosKAKA staff authentication setup

This site uses Supabase Auth with email/password and authenticator-app TOTP MFA. Public staff registration is intentionally not provided.

## 1. Create the Supabase project
1. Create a project in the Supabase dashboard.
2. In Project Settings → API, copy the Project URL and the publishable key (or legacy anon key).
3. Put those two public values in `supabase-config.js`.
4. Never put a `service_role` key or database password in this repository or browser code.

## 2. Configure authentication
1. In Authentication → Providers, enable Email.
2. Disable public sign-ups (invite-only access).
3. Configure the site's URL and redirect URLs for the deployed SosKAKA domain, including `https://www.soskaka.com/**` and the GitHub Pages preview URL if used.
4. Invite staff from Authentication → Users → Invite user. Staff should set their own password through the invitation flow.
5. Require MFA for staff. The login flow enrolls an authenticator factor at first sign-in and requires a valid TOTP challenge on subsequent sign-ins.

## 3. Data protection
The static staff page is only a gated interface. Do not put confidential staff or shipment records in HTML, JavaScript, or public repository files. Store private data in Supabase tables with Row Level Security enabled. Every private-data policy must verify the user's JWT assurance claim is `aal2`, in addition to the relevant staff authorization. For example, a policy predicate can include:

```sql
(auth.jwt() ->> 'aal') = 'aal2'
```

Add role-based policies before introducing administrator or staff-only records. Do not grant access based only on a client-side role check.

## 4. Deployment
After updating `supabase-config.js`, commit and deploy the site. Then test:
- An invited user can sign in.
- First sign-in requires authenticator enrollment and code verification.
- Subsequent sign-ins require a fresh authenticator code.
- Opening `staff.html` without a valid AAL2 session redirects to the login page.
- Public visitors cannot create accounts.

## Current status
The UI and MFA flow are committed as a setup scaffold. It is not operational until the project URL/key are configured, invite-only settings are applied, and the deployment is tested. No passwords, TOTP seeds, or service-role keys should be shared in chat.
