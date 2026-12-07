---
slug: MVC-maintenance-only
title: LMC MVC-based Modules are now security-only
authors: [ericr]
tags: [lm-commons, MVC, upgrade]
---
With the announcement from the Laminas Technical Committee to put all Laminas MVC components into **security-only**,
we have decided to do the same for the LMC packages that are based on Laminas MVC.

Therefore, the following packages will be set to Security-Only and they will **not** be updated to support PHP 8.6:

| Package                  | Version |
|--------------------------|---------|
| LmcUser                  | 3       |
| LmcUserDoctrineORM       | All     |
| LmcUserDoctrineMongoODM  | All     |
| LmcRbacMvc               | All     |
| LmcRbacMvcDeveloperTools | 1       |
| LmcCors                  | 1       |
| LmcAdmin                 | All     |
