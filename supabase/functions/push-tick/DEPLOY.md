# Deploy weather notifications

Deploy the updated `push-send` before changing `push-tick`.

The cron job and `push-tick` share a dedicated credential. Save the same random value
as `weather_push_cron_secret` in Vault and `WEATHER_PUSH_CRON_SECRET` in Edge Function
Secrets. Keep the value out of the repository and shell history.

## Update the existing cron job

Preserve its schedule and owner. Replace `<PROJECT_REF>` and run this after the
Vault secret is in place.

```sql
select cron.alter_job(
  job_id := (select jobid from cron.job where jobname = 'weather-push-tick'),
  command := $job$
    select net.http_post(
      url := 'https://<PROJECT_REF>.supabase.co/functions/v1/push-tick',
      headers := jsonb_build_object(
        'Content-Type', 'application/json',
        'X-Push-Cron-Secret', (select decrypted_secret
          from vault.decrypted_secrets where name = 'weather_push_cron_secret')
      ),
      body := '{}'::jsonb
    );
  $job$
);
```

If the job doesn't exist, create it with the same SQL body and the schedule
`*/15 * * * *`. Use the project's database owner as the cron job owner.

## Deploy and verify

```sh
supabase functions deploy push-tick --remote=<PROJECT_REF> --use-api --no-verify-jwt
```

The handler accepts the dedicated cron credential or the project service-role
bearer. A call without either receives HTTP 401. Check the next scheduled
invocation in Supabase to confirm delivery. A manual authorized invocation
evaluates real alert conditions and may deliver notifications.
