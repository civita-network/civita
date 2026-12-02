# CIVITA Privacy Policy

**Effective date:** Pending approval

The CIVITA website and public scientific resources are available without registration. Restricted development features use accounts provisioned manually for authorized collaborators. Public self-registration is closed.

## Site access and accounts

Vercel hosts the website. Requests to the site may generate technical access or error logs containing IP addresses, request times, paths, and browser or device information. The CIVITA Browser in Explore also requests public scientific resources from GitHub. GitHub processes requests made to its services, including when you open or contribute to a public repository, under its [privacy statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement).

When account access is enabled, Supabase Auth manages the account email address, password hash, private account UUID, verification status, sessions, and security metadata. Authentication does not ask for a name, username, affiliation, country, or ORCID iD. Account email is used for verification and recovery. The website uses authentication and session information to control access, and uses pseudonymous rate-limit counters in Supabase-hosted PostgreSQL to protect account endpoints from abuse.

The website's account flow uses browser cookies to maintain sessions and complete verification or recovery. Session cookies are `HttpOnly`, `SameSite=Lax`, and `Secure` in production. Public pages do not require an authentication cookie.

## Contributions

Where geometry intake is enabled for authorized collaborators, a contributor may provide a name and contact email for attribution or correspondence. The workflow uses a private GitHub repository for candidate files and an associated private review issue for optional contact details. It uses Upstash for rate limiting with a pseudonymous key derived from the client IP address. Accepted resources use their own scientific identifiers. CIVITA keeps authentication IDs out of permanent scientific resources and keeps any necessary account-to-contribution association separately so it can be removed. A shared development account identifies access to the workflow, and individual attribution is handled separately.

## Retention and requests

CIVITA keeps account data for authorized access and retains security data as needed to diagnose problems, apply usage limits, and protect the site. Deleting an individual account through account settings removes the Supabase Auth user and its associated credentials and sessions from the active account system. The maintainer manages shared accounts. Account deletion and requests about provider logs, contribution records, or public GitHub attribution are handled separately.

Depending on applicable law, you may be able to request access, correction, or deletion of your personal information, or exercise other privacy rights.

**Operator and data controller:** [Confirm before publication]

**Privacy requests:** [Confirm a monitored contact before publication]
