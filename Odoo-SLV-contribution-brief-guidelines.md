# Odoo SLV contribution brief guidelines

## Introduction

This brief guide will try to help Odoo addons creation and update/bugfix, preserving common procedures and style for SLV contributions.

A very complete and useful guide can be found, for OCA contributions, in [this link](https://github.com/OCA/odoo-community.org/blob/master/website/Contribution/CONTRIBUTING.rst).

## New module basics

### Before is created...

Before creating an addon, these are the right questions we should do ourselves:
* (1) _Does the functionality required already exist?_
* (2) _If doesn't exist yet, are there some basic stuff already created?_

For (1) question, please check:
* Try Odoo runbot and/or OCA runboat (for the target functionality). E.g. a new Sales enhacement is required, so I should check in runbot general Sales functionality and existing settings options. If not found, we should visit OCA/sale-workflow runboat and take a look.
* Sometimes looking for an addon by name is a good option too. Visit github repository for the target version and check by name. Inspect code for module candidates. Also check for N+1 and N-1 versions, if functionality already exists but it's not ported yet to target version.
* If we found nothing, don't hesitate asking for other colleagues of the Odoo team, they may know if such functionality exists or existed!!

For (2) question, check the following:
* Locate the "base" candidate module.
* Make an analysis, focusing in possible inheritance or possible improvement (OCA PR).
* Ask for Odoo team experts and look for their advice (making a complete new developement, or a new module inheriting on an existing one, or even make a PR improvement for the existing one).

If the decision is creating a new addon, please continue reading this page.

### Placement & naming

Placing the addon in the right location and naming it properly could save a lot of time later. For you in the future and for team in general:
* Depending on module functionality, select de `slv-` proper repository. When module is a glue/bridge one between different repos, please call team expert ;)
* Module name is very important. Please go from general to particular. No matter if it seems to be long, a very short name could lead to confusion, and it could be reserved to very general base/app addons. Prefix/refer to addon you are inheriting from.

### Module structure

Simply copy & paste from other similar addon and remove those files that couldn't be reused.

### Manifest

* A brief `name`, remembering module name is a good option.
* `summary` should be a human/user brief description.
* Use `LGPL-3` license in general, but if module depends on an OCA one, use `AGLP-3` instead.
* `website` should obviously match target repo.
* `depends` is a key feature. Don't forget a module dependency, is a common mistake, and could lead to a lot of problems later! And don't repeat dependencies (e.g. if `purchase_stock` dependency is present, `purchase` and `stock` are totally unnecessary), please take some time inspecting it, and you'll learn about addon Odoo/OCA key addons hierarchical tree, it could be very useful. Add `slv-` or OCA repo to `oca_dependencies.txt` file when an external dependency is required.
* `python-depends` use is stranger, but should be added anyway. And, in that case, `requirements.txt` python library reference (that's the most important thing).

### Data, models & views

* For both, separate model definitions and model views in standalone files. Call the files as `my_model.py` and `my_model_views.xml` respectively.
* For actions and menus, `my_module_menus.xml` could be a good option.
* For data, `my_model_data.xml` as well.

### Security

* For new models, a good practice could be create two level access (or even three, is access for everyone is needed).
* Don't take in account security definitions in the latest phases of the development, because it could force to a lot of stuff and fixes later.

### Translations

Leave them to the end. During addon development use english without no fear. Make a little effort selecting good and short descriptions in general. Use Odoo conventions (call the things as Odoo often does), and also take in account users! 

### Readme

Always fill `CONTRIBUTORS.rst` and `DESCRIPTION.rst` files. Use `oca-gen-addon-readme` of [OCA maintainers repo](https://github.com/OCA/maintainer-tools/) only when addon seems to be finished (has already passed the first revision, that could affect manifest information).

## New module in depth

### Creating a new model

* Select a good name, taking in account other related existing models. E.g. if we want to create a new model that will create categories for purchase orders, a good name should be `purchase.order.category`.
* Place it in a single python file, replacing `.` with `_` in the file name.
* Always include a very brief `_description`.
* Setup a default `_order` criteria.
* Add `name`, `company_id` and `active` fields when needed (they're usually needed, but not always, think about it).
* Don't create a `1,1,1,1` ACL by default, unless the model represents master data (e.g. category for purchase orders).
* If `company_id` field is included, create the company global record rule.

### Inheriting from an existing model

TODO

### Field definition key features

TODO

### CRUD method inheritance

TODO

### New methods

TODO

### Existing methods inheritance

TODO

### View definition key features

TODO

### Hooks

TODO 

### Github PR & commits protocol

TODO 

## Update a module in depth

### In general...

TODO

### Github PR & commits protocol

TODO
