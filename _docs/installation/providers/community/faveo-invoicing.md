---
layout: single
type: docs
permalink: /docs/installation/providers/community/faveo-invoicing/
redirect_from:
  - /theme-setup/
last_modified_at: 2026-12-31
toc: true
title: "Introduction to Faveo Invoicing"
meta_title: "Introduction to Faveo Invoicing | Faveo Docs"
description: "Learn about Faveo Invoicing, an open-source billing system for software companies to manage invoices and subscriptions."
---

<img alt="Faveo Invoicing" src="/assets/images/logos/invoicing.svg" width="105" />

---

# Introduction:

Faveo Invoicing is an open-source billing system built on the Laravel framework, specifically designed for software companies to manage their billing needs.

It offers features like creating and sending invoices, managing subscriptions, setting up different billing cycles, and generating reports.

Faveo Invoicing is designed & developed by <a href="https://www.faveohelpdesk.com/" target="_blank" rel="noopener">Ladybird Web Solution Pvt Ltd</a>, and launched in March 2016.

To run Faveo Invoicing your host just needs a couple of things:

| Component | Requirement |
|---|---|
| PHP | 8.4+ |
| Database | MySQL 8.0 |
| Web server | Apache, Nginx or IIS, with pretty URLs enabled |
| PHP extensions | curl, gd, intl, mbstring, mysqli, pdo_mysql, xml, zip, sodium, pcntl, posix |


# Installation:

The installation steps of Faveo Invoicing are same as that of **Faveo Helpdesk Community**. Follow the below installation guides till step 8 (Step 9 for Ubuntu) to install Faveo Invoicing on:

> **Important:** These guides install **PHP 8.1**, but Faveo Invoicing needs **PHP 8.4 or later**. When you follow them, use PHP 8.4 in place of 8.1 in the commands and file paths (for example, `php8.4` instead of `php8.1`), and choose **MySQL 8.0** as the database.

* [Ubuntu with Apache](/docs/installation/providers/community/ubuntu-apache)
* [Ubuntu with NGINX](/docs/installation/providers/community/ubuntu-nginx)
* [Debian with Apache](/docs/installation/providers/community/debian-apache)
* [Debian with NGINX](/docs/installation/providers/community/debian-nginx)
* [Alma Linux with Apache](/docs/installation/providers/community/alma-apache)
* [Alma Linux with Nginx](/docs/installation/providers/community/alma-nginx)
* [Rocky Linux with Apache](/docs/installation/providers/community/rocky-apache)
* [Rocky Linux with Nginx](/docs/installation/providers/community/rocky-nginx)
* [RHEL with Apache](/docs/installation/providers/community/rhel-apache)
* [RHEL with Nginx](/docs/installation/providers/community/rhel-nginx)



> **Note:** IonCube and wkhtmltopdf are not required for Faveo Invoicing and can be skipped during installation.

[Download From Github ⇓](https://github.com/faveosuite/faveo-invoicing-community){: .btn .btn--info}
