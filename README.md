# Abundant Bloom

A mobile-friendly shop management app for sales, expenses, Udhaar, inventory, staff access, and reports.

## Setup

1. Create the tables in Supabase using `supabase-schema.sql`.
2. Enable Google authentication in Supabase.
3. Add the app URL and Supabase callback URL to Google OAuth settings.
4. The public publishable key is already configured in `app.js`; never add secret/service-role keys to this repository.

## Changing opening balances

In Supabase Table Editor, open `cash_bank_settings` and edit the row with `id` `1`:

- `opening_cash` is the starting cash amount.
- `opening_bank` is the starting QR amount.

The dashboard adds recorded cash/QR sales and subtracts recorded cash/QR expenses from these amounts. For an existing database, set the row to your desired starting amounts; rerunning the schema does not overwrite an existing row. You can also update it in SQL Editor:

```sql
UPDATE public.cash_bank_settings
SET opening_cash = 500, opening_bank = 47000
WHERE id = 1;
```

## Live app

https://prashantshahind-png.github.io/Abundant-Bloom-/
