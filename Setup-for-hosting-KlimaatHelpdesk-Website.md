# General
The website is hosted in [Render.com](Render.com)
The account to log in to Render is stored in the 1Password for KlimaatHelpdesk, named 'Render'

#DNS
The DNS is managed in CloudFlare. The account is located in 1Password

# Code repository
All code is stored in Github.
## Organisation KlimaatHelpdeskInternal 
This is the Github organisation we use to develop Klimaathelpdesk website. 
## Klimaat-Helpdesk
This is the public Github organisation


# Environments
## test environment
The test environment is located in the project 'WebsiteTest' and consists of three services.
### website
This is the test website. The URL is test.klimaathelpdesk.org
During development we link this site to a different branch. Mainly it is linked to the Main branch of KlimaatHelpdeskInternal/website
### KlimaatHelpdeskDev database
This is the postgres database that contains the SQL data for the website.
Make sure that the database does not allow external connections, only from known sources. 
### S3 storage
This website is linked to the Shared service minio-server. It uses the bucket 'testfiles'

## KH Website Production
The production environment is located in the project 'KH Website Production' and consists of three services.
### websiteProd service
This is the production website. The URL is www2.klimaathelpdesk.org. After migration this will be www.klimaathelpdesk.org
It is linked to the Production branch of KlimaatHelpdeskInternal/website
### klimaathelpdeskprod database
This is the postgres database that contains the SQL data for the website
Make sure that the database does not allow external connections, only from known sources. 
### S3 storage
This website is linked to the Shared service minio-server. It uses the bucket 'khprod'
### GitLab 
The website is linked to GitLab. If you ask a question it is automatically added as a GitLab item

