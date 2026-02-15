The goal of this document is to give an overview of the services and environments used to host the KlimaatHelpdesk website. 

## Table of Contents
* [Service Interactions Diagram](https://github.com/KlimaatHelpdeskInternal/website/wiki/Overview-%E2%80%90-Website-Hosting/#service-interactions-diagram)
* [Organisation-level Services](https://github.com/KlimaatHelpdeskInternal/website/wiki/Overview-%E2%80%90-Website-Hosting/#organisation-level-services)
* [Environments](https://github.com/KlimaatHelpdeskInternal/website/wiki/Overview-%E2%80%90-Website-Hosting/#environments)
  * [Development Environment](https://github.com/KlimaatHelpdeskInternal/website/wiki/Overview-%E2%80%90-Website-Hosting/#development-environment)
  * [Testing Environment](https://github.com/KlimaatHelpdeskInternal/website/wiki/Overview-%E2%80%90-Website-Hosting/#testing-environment)
  * [Production Environment](https://github.com/KlimaatHelpdeskInternal/website/wiki/Overview-%E2%80%90-Website-Hosting/#production-environment)
* [Documentation](https://github.com/KlimaatHelpdeskInternal/website/wiki/Overview-%E2%80%90-Website-Hosting/#documentation)

***

## Service Interactions Diagram
Underneath an overview of the service interactions between different environments and services. Note that Cloudflare and GitLab are not directly included in the development pipeline.
<img width="1056" height="422" alt="image" src="https://github.com/user-attachments/assets/f03fb8f8-642f-4911-80d9-45eef31601a1" />

## Organisation-level Services
* The live website is hosted on [Render.com](https://dashboard.render.com/login). 
* The public Github organisation is [KlimaatHelpdesk](https://github.com/Klimaat-Helpdesk).
* All Domain Name Services (DNS) are managed in [Cloudflare](https://dash.cloudflare.com/login).
* Shared passwords are stored under KlimaatHelpdesk's _1Password_ account with appropriate tags, e.g. `Render`).

***

## Environments
The _Development_, _Testing_ and _Production_ environments are all parts of the pipeline in which the web-development team works on the codebase, tests it thoroughly and finally pushes it to the live version of the website. 

### Development Environment
Active development of code takes place on Github under _KlimaatHelpdeskInternal_, for the [KlimaatHelpdesk](https://www.klimaathelpdesk.org/) and peripheral projects. 
* Open issues are managed in the [Website Tickets](https://github.com/orgs/KlimaatHelpdeskInternal/projects/1) project.
* Web-developers work on issues locally in separate branches, then make a pull request for the `website/main` branch.

See [Procedures](https://github.com/KlimaatHelpdeskInternal/website/wiki/Procedures) for more details on development guidelines. See [Development Setup](https://github.com/KlimaatHelpdeskInternal/website/wiki/Process-%E2%80%90-Website-Development-Setup) to create the full programming environment.

### Testing Environment
The testing environment is hosted on _Render_ (environment named `Test`) and consists of several services:
* **Website:** The testing website is a live version of the website with a subdomain: [test.klimaathelpdesk.org](https://test.klimaathelpdesk.org/). During development, this site can be linked to a custom branch for testing procedures. It is standardly linked to the `KlimaatHelpdesk/website/main` branch.
* **Database:** The _KlimaatHelpdeskDev_ PostGreSQL database contains all SQL data for the website. It is not meant for external connections, known sources only. 
* **MinIOS3 Storage:** The S3 Storage based on the [minio-server](https://docs.min.io/enterprise/aistor-object-store/) service, using the storage bucket `testfiles`.

### Production Environment
The production environment on _Render_ (environment named `Production`) consists of the same setup as _Testing_:
* **WebsiteProd:** The production website, currently named [www2.klimaathelpdesk.org](https://www2.klimaathelpdesk.org/) linked to the`KlimaatHelpdesk/website/production` branch.

_Note: after [migration](https://github.com/KlimaatHelpdeskInternal/website/wiki/Migrating-KH-Website-from-FourDigits-to-Render), this URL will change to the default live version! (05/02/2026)_
* **Database:** The main PostGreSQL database contains all SQL data for the website. It is not meant for external connections, known sources only. 
* **MinIOS3 Storage:** The S3 Storage based on the [minio-server](https://docs.min.io/enterprise/aistor-object-store/) service, using the storage bucket `khprod`.
* **GitLab:** The Ask-A-Question on the main website is linked to _GitLab_, where questions are automatically added as new items.

***

## Documentation
* [Render Docs](https://render.com/docs)
* [MinIO Server](https://docs.min.io/enterprise/aistor-object-store/)
* [GitLab Docs](https://docs.gitlab.com/)

