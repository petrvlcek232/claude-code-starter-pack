# Starter Prompts for Claude Code

15 general-purpose prompts that work for almost any web project. Copy one, swap the
`[bracketed]` parts, paste into Claude Code.

Each follows the same three-part pattern: **context + change + constraints**. That pattern
is what keeps Claude from going off-script. (The full 50+ prompt library — including
category-specific sets for SaaS, CLI tools, and APIs — is in the paid playbook at
https://build-with-claude-playbook.vercel.app.)

---

## Scaffolding

**1. New project**
```
Set up a new Next.js project here with TypeScript, Tailwind, and shadcn/ui.
Dark mode, one accent colour. Then a clean starter homepage.
```

**2. Add CLAUDE.md**
```
Read this codebase and draft a CLAUDE.md: stack, conventions, and an
anti-patterns section. Then show it to me before saving.
```

**3. Add a page**
```
Add a [/about] page. [Describe sections]. Reuse our components and tokens.
Keep it responsive.
```

---

## Writing features

**4. A section at a time**
```
Add a hero section: kicker '[X]', headline '[Y]', one-line subhead, a primary
button '[Z]' and a quiet secondary link. shadcn Button, our tokens,
left-aligned, not centered.
```

**5. Be explicit about scope**
```
Only touch [the homepage]. Don't change the database or any shared components.
```

**6. Form with validation**
```
On [the signup page], disable the submit button until a valid email is entered
and show a small inline error when it's invalid. Match existing field styling;
don't add a library.
```

---

## Debugging

**7. Paste the error**
```
Running the app gives this error. Fix it and don't change anything unrelated:

[paste the FULL error, including file names and line numbers]
```

**8. Reproduce first**
```
When I [exact steps], [what happens] instead of [what should happen].
Find the cause before changing anything, then fix it.
```

**9. Console error**
```
The browser console shows this on [page]. Explain what it means in plain
English, then fix the root cause:

[paste]
```

---

## Planning

**10. Plan before building**
```
Before writing any code, plan how to add [feature]. List the steps, the files
you'd touch, and any decisions I should make. Wait for my OK.
```

**11. Refactor safely**
```
Refactor [file/area] for clarity without changing behaviour. Keep all existing
function names and exports. Run the tests after.
```

---

## Review & security

**12. Security pass**
```
Review [this feature] for security: is anything sensitive done in the browser,
are inputs validated, is auth checked server-side, are there ownership checks?
List issues by severity.
```

**13. Pre-commit check**
```
Before I commit: are there any leftover console.logs, TODOs, or secrets about
to be committed? List them.
```

---

## Deploy

**14. Ship it**
```
Create a private GitHub repo, push, then list exactly which env vars I must
set in Vercel (from my .env.example). Then walk me through the production
checklist.
```

---

## Working style

**15. Stay in scope**
```
Don't refactor or 'improve' anything I didn't ask about.
Make only the change I described.
```

---

> The full library (50+ prompts) — including dedicated sets for backend, auth, payments,
> RAG, responsive design, performance, and working style — is part of the paid playbook:
> https://build-with-claude-playbook.vercel.app
