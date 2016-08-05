From `v1.3-alpha` on, Pokelyzer has support for a single local time zone via the `date_key_local` and `time_key_local` columns in the `spotted_pokemon` table, and the `date_dimension_local` and `time_dimension_local` views. 

When you restore the backup Pokelyzer database, it will use whatever time zone that your server is currently in. **If you have already applied the Aug 5th patch, or installed Pokelyzer from Aug 5th on and the timezone of your database is not what you want, read on.**

Run the following command and search for your long-form name of your time zone (e.g. 'America/Halifax') from the abbreviation if you know it:

```sql
SELECT * FROM pg_timezone_names WHERE abbrev = 'PDT';
```

If you don't have the abbreviation handy, just run `SELECT * FROM pg_timezone_names;` and search through the output.

Once you have that, edit your `postgresql.conf` file, and change the timezone parameter to the long-form name of your timezone.
```
 sudo nano /etc/postgresql/9.5/main/postgresql.conf
```
![Timezone](http://imgur.com/2thy352.png)

Save, and restart your database.

```sudo /etc/init.d/postgresql restart```

**If you don't have data in your database already, you can stop here. If you do have data already, run this next line.** 

```sql
UPDATE public.spotted_pokemon SET hidden_time_utc = CAST(to_timestamp(hidden_time_unix_s) AT TIME ZONE 'UTC' AS timestamp);
```

The time zones of your data should now be correct.