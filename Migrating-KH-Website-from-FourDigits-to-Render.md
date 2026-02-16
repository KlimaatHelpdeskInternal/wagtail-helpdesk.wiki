# In this document we describe restoring data to the Render environment. 
* These steps are performed from a local command prompt
* to perform these steps you do not need access to the code for KlimaatHelpdesk or Visual Studio Code, only command prompt

## preparation
* install the mc tool to manage S3 bucket. See [installation guide](https://docs.min.io/enterprise/aistor-object-store/reference/cli/?tab=quickstart-windows). You can isntall the tool anywhere on your PC, outside the KlimaatHelpdesk project
* create config.json file for MC with an entry for KH

```
`{`
	`"version": "10",`
	`"aliases": {`
		`"play": {`
			`"url": "https://play.min.io",`
			`"accessKey": "Q3AM3UQ867SPQQA43P2F",`
			`"secretKey": "zuf+tfteSlswRu7BJ86wekitnifILbZam1KYY3TG",`
			`"api": "S3v4",`
			`"path": "auto"`
		`},`
		`"kh_prod_test": {`
			`"url": "https://minio-server-7ydy.onrender.com",`
			`"accessKey": "FaLrQknx0r0v0tgoSOXUcZSKcPVjGfnaUxPCAE1kRhU=",`
			`"secretKey": "secretKey",`
			`"api": "S3v4",`
			`"path": "auto"`
		`}`

		
	`}`
`}`
```
* be sure to replace **secretKey** with the value found in the render configurationo for the minio server in the environment setting **MINIO_ROOT_PASSWORD**
* * You can find this password on [Minio environment keys in Render](https://dashboard.render.com/web/srv-d5n3o7t6ubrc73ajguc0/env)

* go to the **klimaathelpdeskprod** database on Render
* * add your IP address to the **PostgreSQL Inbound IP Rules** to make sure that you get access
## Migration procedure
To migrate from FourDigits to Render we follow the following procedure
* we inform Gerrit as the editor in Chief that we will do a migration
 * * during the migration, there will be no ability to edit answers
* we disable the editing on the old website. We can do this by disabeling "Can access Wagtail admin" for the role WebEditor. we do this on the beginning of the migration day, to make sure there are no editors working on articles
* Ask FourDigits to create a backup of the database and send it to us
* Ask FourDigits to create a backup of the media and send it to us
* Restore the database backup to the database klimaathelpdeskprod, make sure the database is emptied
* * place the received backup file in the **Media backup** folder in the **WebDevelopers General**
* * Set PGPASSWORD=**Password KlimaatHelpdeskProd**
* * You can find this password on [Render](https://dashboard.render.com/d/dpg-d5ucls94tr6s73elp0pg-a)
* * Psql --host=dpg-d5ucls94tr6s73elp0pg-a.frankfurt-postgres.render.com --port=5432 --username=klimaathelpdeskprod_user --dbname=klimaathelpdeskprod --file="C:\Users\chris\Stichting Klimaathelpdesk\WebDevelopers - General\databaseBackups\klimaathelpdesk_prd_17_11_2025_datamodel_wagtail_0_7.psql"

* Restore the media files to the S3 storage bucket khprod, be sure to delete all files in a bucket
* * Run mc.exe from your local command prompt, in the folder where you installed MC.exe
* * This removes all files from the production bucket: `mc rm --recursive --force kh_prod_test/khprod/`
* * download and extract the media files to the **Media backup folder** in the **WebDevelopers General** section on teams
* * This adds all files from the extracted backupfile: `mc cp --recursive "C:\Users\chris\Stichting Klimaathelpdesk\WebDevelopers - General\Media backup\klimaathelpdesk_download31012026\media_backup_FDS-4611\media" kh_prod_test/khprod `
* * Be sure to restore the folder containing **documents** and **images** folder

# For final production
* Change the DNS record for www.klimaathelpdesk.org to a CNAME via the CloudFlare website 
* Perform tests to see if everything is working
* Restore access to users by setting the "Can access Wagtail admin" flag to true


