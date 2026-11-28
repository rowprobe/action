# RowProbe Supabase leak check

Fails your build when someone could get at data they shouldn't in your Supabase app.
It signs in as two test users and attacks the way a curious customer would. Same engine as [rowprobe.com](https://rowprobe.com).

What it tries, on every push:

- **Other users' rows:** Alice reads, edits, deletes and creates Bob's rows; a signed-out visitor tries too.
- **Users promoting themselves:** Alice changes her own `role`, `is_admin`, `plan`, `credits` or company.
- **Other users' files:** Bob uploads a test file; Alice tries to list, download, replace and delete it.
- **Database functions:** called as a visitor and with Bob's ids, read-only, so nothing changes.
- **Anonymous sign-in:** if it's on, a throwaway anonymous account checks what anyone can read.
- **Secret keys in your website** (with `site`): service_role / secret keys, Stripe, OpenAI, database URLs, exposed `.env`.

Every test change is undone.

## Setup

1. Get a CI token at [rowprobe.com/account](https://rowprobe.com/account) (RowProbe Pro).
2. Create two test users in **different accounts/companies** of your app, with a little data each.
3. Add these repository secrets (Settings → Secrets and variables → Actions):
   `ROWPROBE_TOKEN`, `SUPABASE_URL`, `SUPABASE_ANON_KEY`,
   `ROWPROBE_ALICE_EMAIL`, `ROWPROBE_ALICE_PASSWORD`, `ROWPROBE_BOB_EMAIL`, `ROWPROBE_BOB_PASSWORD`
4. Add `.github/workflows/rowprobe.yml`:

```yaml
name: RowProbe leak check
on: [push, pull_request]
jobs:
  rowprobe:
    runs-on: ubuntu-latest
    steps:
      - uses: rowprobe/action@v1
        with:
          rowprobe-token: ${{ secrets.ROWPROBE_TOKEN }}
          supabase-url: ${{ secrets.SUPABASE_URL }}
          supabase-key: ${{ secrets.SUPABASE_ANON_KEY }}
          alice-email: ${{ secrets.ROWPROBE_ALICE_EMAIL }}
          alice-password: ${{ secrets.ROWPROBE_ALICE_PASSWORD }}
          bob-email: ${{ secrets.ROWPROBE_BOB_EMAIL }}
          bob-password: ${{ secrets.ROWPROBE_BOB_PASSWORD }}
          # site: https://staging.myapp.com   # check its code for leaked keys
          # shared: plans,countries   # tables meant to be public
          # fail-on: critical         # leak (default) | critical | never
```

The job summary lists every leak with a plain-English explanation and a copy-paste SQL fix.

## Privacy

Your Supabase keys, test logins and data stay in your CI runner. RowProbe only receives your CI token
(to check your plan), table/column/bucket/function names (to write fixes) and, if you set `site`, your
website's address (our server downloads its public code; any key found is shown masked).

## Without GitHub

```bash
npx rowprobe scan --help
```
