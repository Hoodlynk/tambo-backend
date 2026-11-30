# Contact form email

How a public website's contact form becomes an email in the team's inbox. This setup has run for Impact
Prism since 2026-11-30. Use the same pattern for any website or API hosted on the shared droplet.

## 1. How it works

1. A visitor fills in the form on the website. Cloudflare Turnstile adds a token that shows a person sent it.
2. The browser posts the form to the project's API (`POST /v1/contact`). The website never sends email itself.
3. The API checks the fields, the Turnstile token and a rate limit, then saves the enquiry in PostgreSQL.
4. A background job emails the enquiry to the team inbox through Zoho ZeptoMail, over HTTPS.
5. The visitor sees the thank-you message as soon as step 3 succeeds.

The email is sent **from** a no-reply address (`no-reply@<domain>`), **to** the team inbox (for Impact Prism,
`impactprism@divergentnetworks.org`), with **Reply-To** set to the visitor. Pressing Reply answers the
visitor. Nothing is delivered to the no-reply address: it is only the sender name on the envelope.

## 2. Why not SMTP

The droplet's provider (DigitalOcean) blocks outgoing mail ports 465 and 587. A connection to any SMTP
server times out, so nodemailer, Swoosh SMTP and similar libraries fail without a clear error. Mail must
leave over HTTPS (port 443) through an email API. ZeptoMail is Zoho's service for automated mail, which
fits a domain whose mailboxes are already on Zoho Mail.

Check from the droplet:

```bash
for p in 465 587; do timeout 6 bash -c "</dev/tcp/smtppro.zoho.com/$p" 2>/dev/null && echo "$p open" || echo "$p blocked"; done
```

## 3. What you need

| Thing | Where it lives | Notes |
| --- | --- | --- |
| Team inbox | Zoho Mail | Must exist as a mailbox, an alias or a group that accepts mail from outside. |
| Sending domain | ZeptoMail, Domains | Add one DKIM TXT record and one bounce CNAME at the DNS host. The main SPF record stays as it is. |
| Mail Agent and Send Mail token | ZeptoMail, Agents, the agent, SMTP/API, API | Store the token without the `Zoho-enczapikey ` prefix. |
| Turnstile widget | Cloudflare | Site key (public) goes in the website build. Secret key goes in the API. |
| Allowed origin | API environment (`CORS_ORIGINS`) | The website's exact origin, with `https://`. |

DNS for `divergentnetworks.org` is hosted at stableserver.net. Records added anywhere else are not seen.

## 4. Set up for a new site, in this order

1. Create the team inbox in Zoho Mail and send it a normal email to confirm it arrives.
2. In ZeptoMail, add the domain, add the two DNS records, and press Verify.
3. Create a Mail Agent for the project and copy its Send Mail token.
4. Create the Turnstile widget for the website's hostname.
5. On the server, put the token and the Turnstile secret in the API's environment file. Type them at a
   hidden prompt (`read -rsp`), never into chat, a ticket or the repository.
6. Run the check in section 5. Go on only when it answers `201` and the email arrives.
7. Deploy the API, then set the Turnstile site key in the website and rebuild it. `NEXT_PUBLIC_` values
   are fixed at build time.
8. Submit the live form once and confirm the email arrives.

## 5. Check ZeptoMail from the server

```bash
TOKEN=$(grep '^ZEPTOMAIL_API_KEY=' /etc/<project>-api.env | cut -d= -f2-)
curl -s -w '\nHTTP %{http_code}\n' https://api.zeptomail.com/v1.1/email \
  -H "Authorization: Zoho-enczapikey $TOKEN" -H 'Content-Type: application/json' \
  -d '{"from":{"address":"no-reply@<domain>"},"to":[{"email_address":{"address":"<team inbox>"}}],"subject":"ZeptoMail check","textbody":"ok"}'
unset TOKEN
```

`HTTP 201` means ZeptoMail accepted the message. Then look at the email's entry in ZeptoMail to see
Delivered or Hard bounce.

## 6. When it fails

| What you see | Cause | Fix |
| --- | --- | --- |
| The form shows its error message | The API is not reachable, the origin is not allowed, or the site was built without the Turnstile site key | Check the API's `/health`, `CORS_ORIGINS`, then rebuild the website |
| The form says thank you, no email arrives | The background job failed | Read the job's error in the database, then use the rows below |
| Job error: network timeout to a mail server | SMTP ports are blocked | Send through ZeptoMail over HTTPS |
| ZeptoMail answers `HTTP 500` with an empty body | The token was stored with the `Zoho-enczapikey ` prefix | Store only the part after the space |
| Hard bounce, `5.1.1 User does not exist` | The team inbox does not exist | Create the mailbox or alias in Zoho Mail |
| `HTTP 201` but nothing in the inbox | Bounce, spam folder, or a group that refuses outside senders | Open the email's entry in ZeptoMail and read the reason |

## 7. Rules

- Do not test with an address that may not exist. Hard bounces count against a new ZeptoMail account.
- ZeptoMail is pay as you go. A new account has free credits that expire and a limit of 100 emails a day
  until Zoho has reviewed it. Buy a credit after the review, before the free ones run out.
- A failed email does not lose the enquiry: it stays in the database. Check for failed sends after every
  deploy and after any change to mail settings.
- Reference implementation: `impact-prism-api` (`lib/impact_prism/enquiries`, `config/runtime.exs`), with
  the operating commands in its `docs/DEPLOY_RUNBOOK.md` section 11.

## 8. How this applies to this project

- Contact form: none. There is no contact, enquiry, waitlist, Turnstile or reCAPTCHA code in `src/` or the docs. The public website is a separate repo (`tambo_website`) and has no form.
- The API does send email: sign-in and verification codes, password resets, buddy invites, theft alerts, evidence packs and "went quiet" alerts. Sends are fire and forget (`src/services/notifier.service.ts`, `src/services/otp.service.ts`).
- Provider: Resend over HTTPS, one `fetch` to `https://api.resend.com/emails` in `src/services/mailer/resend.mailer.ts`. There is no SMTP library. `MAIL_DRIVER` picks `console`, `noop` or `resend`.
- Env var names (see `.env.example`): `MAIL_DRIVER`, `MAIL_FROM`, `RESEND_API_KEY`, `APP_URL`, `API_PUBLIC_URL`.
- Sending domain and DNS (at Cloudflare) are set up in `docs/cloudflare.md` section 1. Diagnosis of missing mail is in `docs/otp-mail-runbook.md` (including `npm run mail:test`). The client side of the code flows is in `docs/android-otp-email-guide.md`. They are not repeated here.
- Hosting: `docs/deploy.md` says the Docker image runs on any container platform and that the hosting platform is not recorded there. Not determined from the repo whether it runs on the shared droplet.
- What must change to follow this guide: nothing for the SMTP block, because mail already leaves over HTTPS. The differences are the provider (Resend, not ZeptoMail) and the DNS host (Cloudflare, not stableserver.net).
