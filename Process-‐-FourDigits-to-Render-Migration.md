In this document we describe restoring data to the Render environment.

* These steps are performed from a local command prompt
* You do **not** need access to the KlimaatHelpdesk code or VSCod, only terminal access

---

## Preparation

### Install MinIO client (mc)

Install the `mc` tool to manage the S3 bucket:
[https://docs.min.io/enterprise/aistor-object-store/reference/cli/?tab=quickstart-windows](https://docs.min.io/enterprise/aistor-object-store/reference/cli/?tab=quickstart-windows)

You can install it anywhere on your PC, outside the KlimaatHelpdesk project.

---

### Configure access

Create a `config.json` file for MC:

```json
{
  "version": "10",
  "aliases": {
    "play": {
      "url": "https://play.min.io",
      "accessKey": "Q3AM3UQ867SPQQA43P2F",
      "secretKey": "zuf+tfteSlswRu7BJ86wekitnifILbZam1KYY3TG",
      "api": "S3v4",
      "path": "auto"
    },
    "kh_prod_test": {
      "url": "https://minio-server-7ydy.onrender.com",
      "accessKey": "FaLrQknx0r0v0tgoSOXUcZSKcPVjGfnaUxPCAE1kRhU=",
      "secretKey": "secretKey",
      "api": "S3v4",
      "path": "auto"
    }
  }
}
```

Replace **secretKey** with the value from Render:

Render → MinIO service → Environment → `MINIO_ROOT_PASSWORD`

---

### Verify MinIO connection (IMPORTANT — do this first)

Open a command prompt in the folder containing `mc.exe`.

Check alias is loaded:

```
mc alias list
```

Check bucket exists:

```
mc ls kh_prod_test
```

You should see:

```
khprod/
testfiles/
```

Check media folder:

```
mc ls kh_prod_test/khprod
```

You should see:

```
media/
```

If these commands fail → stop here (credentials wrong).

---

### Database access

Go to the **klimaathelpdeskprod** database on Render
Add your IP to **PostgreSQL Inbound IP Rules**

---

## Migration procedure

### Pre-migration communication

* Inform Gerrit (editor in chief)
* Editing will be unavailable during migration
* Disable editing on old site:

  * Remove **Can access Wagtail admin** for role *WebEditor*

---

### Obtain backups

Ask FourDigits for:

* database backup
* media backup

---

## Restore database

Place backup in:
**WebDevelopers General → databaseBackups**

Set password:

```
set PGPASSWORD=PasswordKlimaatHelpdeskProd
```

(Password found in Render database dashboard)

Restore database:

```
psql --host=dpg-d5ucls94tr6s73elp0pg-a.frankfurt-postgres.render.com --port=5432 --username=klimaathelpdeskprod_user --dbname=klimaathelpdeskprod --file="C:\Users\chris\Stichting Klimaathelpdesk\WebDevelopers - General\databaseBackups\backup.psql"
```

---

## Restore media files

Run `mc.exe` locally.

### 1. Empty bucket (DESTRUCTIVE! double-check path)

```
mc rm --recursive --force kh_prod_test/khprod/media/
```

---

### 2. Upload backup media

Extract backup into:
**WebDevelopers General → Media backup**

Then upload:

```
mc cp --recursive "C:\Users\chris\Stichting Klimaathelpdesk\WebDevelopers - General\Media backup\media\*" kh_prod_test/khprod/media
```

Verify upload:

```
mc ls kh_prod_test/khprod/media
```

You must see folders like:

```
documents/
images/
```

---

## Final production steps

1. Change DNS record for `www.klimaathelpdesk.org` to CNAME via Cloudflare. Make sure to also change the record for klimaathelpdesk.org (without www)
2. Test the website thoroughly
3. Check for questions that were asked during the migration on via [the old website](https://klimaathelpdesk.prd.fourdigits.dev)
4. Restore editor access:

   * enable **Can access Wagtail admin**


