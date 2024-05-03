# Odoo SLV contribution brief guidelines

## 1. Introduction

This brief guide will try to help Odoo addons creation and update/bugfix, preserving common procedures and style for SLV contributions.

A very complete and useful guide can be found, for OCA contributions, in [this link](https://github.com/OCA/odoo-community.org/blob/master/website/Contribution/CONTRIBUTING.rst).

## 2. New module basics

### 2.1. Before is created...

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

### 2.2. Placement & naming

Placing the addon in the right location and naming it properly could save a lot of time later. For you in the future and for team in general:
* Depending on module functionality, select de `slv-` proper repository. When module is a glue/bridge one between different repos, please call team expert ;)
* Module name is very important. Please go from general to particular. No matter if it seems to be long, a very short name could lead to confusion, and it could be reserved to very general base/app addons. Prefix/refer to addon you are inheriting from.

### 2.3. Module(s) structure

* It's very important defining modules structure, in plural. When a general functionality is informed to developers, it could be finally implemented in one or more separated but linked addons.
* When we start a module development for a desired functionality and we find that has a lot of other module dependencies, it's a clear clue that we should split it on two or more addons!
* Other strategy that could help as defining a proper module structure should be module reuse. Sometimes (a lot of times, indeed!), a complete set of requirements are end-customer defined, but if we inspect them in depth, we could find a subset that could be useful for other customers, so with a little extra effort we could split it in two addons (that could be placed in the same PR), one generic and the other with the very specific functionality. Think about those addons that we have developed once and installed in two or even more customer installations!
* An "advanced" or "extension" module should be a very bad idea, I'm sure there are specific and clearly named functionalities (more than one, so more than one module) behind it.
* Anyway, when a module seems to be large, please call Odoo Team expert for advice.

Once module(s) count are determined,
* For every single module, simply copy & paste from other similar addon and remove those files that couldn't be reused.

### 2.4. Manifest

* A brief `name`, remembering module name is a good option.
* `summary` should be a human/user brief description.
* A new addon must start from e.g. `16.0.1.0.0` version (for v16), because `16.0` is Odoo major version, and addon starts in its `1.0.0` version.
* Use `LGPL-3` license in general, but if module depends on an OCA one, use `AGLP-3` instead.
* `website` should obviously match target repo.
* `depends` is a key feature. Don't forget a module dependency, is a common mistake, and could lead to a lot of problems later! And don't repeat dependencies (e.g. if `purchase_stock` dependency is present, `purchase` and `stock` are totally unnecessary), please take some time inspecting it, and you'll learn about addon Odoo/OCA key addons hierarchical tree, it could be very useful. Add `slv-` or OCA repo to `oca_dependencies.txt` file when an external dependency is required.
* `python-depends` use is stranger, but should be added anyway. And, in that case, `requirements.txt` python library reference (that's the most important thing).

### 2.5. Data, models & views

* For both, separate model definitions and model views in standalone files. Call the files as `my_model.py` and `my_model_views.xml` respectively.
* For actions and menus, `my_module_menus.xml` could be a good option.
* For data, `my_model_data.xml` as well.

### 2.6. Security

* For new models, a good practice could be create two level access (or even three, is access for everyone is needed).
* Don't take in account security definitions in the latest phases of the development, because it could force to a lot of stuff and fixes later.

### 2.7. Translations

Leave them to the end. During addon development use english without no fear. Make a little effort selecting good and short descriptions in general. Use Odoo conventions (call the things as Odoo often does), and also take in account users! 

### 2.8. Readme

Always fill `CONTRIBUTORS.rst` and `DESCRIPTION.rst` files. Use `oca-gen-addon-readme` of [OCA maintainers repo](https://github.com/OCA/maintainer-tools/) only when addon seems to be finished (has already passed the first revision, that could affect manifest information).

## 3. New module in depth

### 3.1. Creating a new model

* Select a good name, taking in account other related existing models. E.g. if we want to create a new model that will create categories for purchase orders, a good name should be `purchase.order.category`.
* Place it in a single python file, replacing `.` with `_` in the file name.
* Always include a very brief `_description`.
* Setup a default `_order` criteria.
* Add `name`, `company_id` and `active` fields when needed (they're usually needed, but not always, think about it).
* Don't create a `1,1,1,1` ACL by default, unless the model represents master data (e.g. category for purchase orders).
* If `company_id` field is included, create the company global record rule.

### 3.2. Inheriting from an existing model

* Look at `depends` in manifest, ensure that this model dependency is included (the base module that belongs to, or an advanced one if required).
* If new fields are added, pay attention if affected model often has a lot of records (like `account.move.line`, `stock.move` and `stock.move.line`). Then, field initialization is very important, specially for computed stored fields. See hooks and migrations considerations. At this point, developer environments and production environments are very different during addon installations!

### 3.3. Field definition key features

* Field name should be representative, and should be identificable listing together with other fields of the model (specially for `res.company` and `res.config.settings` models). If field type is `Many2one` should end with `_id`, and `Many2many` and One2many with `_ids`.
* `string` attribute should only be defined if camel case conversion from field name differs than desired.
* `default` management should be simpler as far as possible, when needed.
* `copy` is default to `True`, so be careful when leaving it undefined. Think about consequences duplicating a record for each new field and take a decision about it.
* If the field won't be filled by user across the frontend, the field should be set as `readonly=True`. Don't set it in (every) view if in python definition could be solved.
* If `required=True` is set in field definition, ensure a `default` value as well.
* When the field is a technical one (it hasn't an obvious usage in frontend) add a `help` detailed attribute.
* Be careful with computed fields definition. When field will only be used in form views, it should be non-stored, as the simplest way (in this cases, think about `compute_sudo=True` possibility sometimes). Otherwise, e.g. when is used in search or tree views, make it `store=True`. In this last case, if user can even edit it, `readonly=False`. For compute methods considerations, see below.

### 3.4. CRUD method inheritance

* For `create()` redefinition, look at base implementation of the model and determine if `@api.model` (older Odoo versions) or `@api.model_create_multi` (newer versions) was used, and use the same one. Don't suppose by default the non-multi way!!
* For `write()` redefinition remember that's always a `multi` method, so `self.my_field` access should be avoided. Use a for loop or even better, use Odoo ORM recordset capabilities and update subsets together, remember that `filtered()` and recordsets addition and subtract operations are your friends!
* For `unlink()` usage, remember that is also multi and look at OCA examples for usages and options, because its usage is not frequent.
* If you're adding some validations, think about using `@api.constrains` instead, when possible.
* When some fields are python-updated across both `create()` and `write()` methods, think about if those fields could be computed instead.

### 3.5. Compute methods

* For non-stored fields, don't use `@api.depends` for the method (it actually be called always). Ensure that every record field will be set, so be carefull with `if` statements without the following `else` (otherwise sometimes an error could be fired).
* For stored fields, ensure that every field called in our computed field calculation is included in `@api.depends` field definition. Remember that this method is still `multi`, when possible use ORM recordset capabilities.
* Compute methods for stored fields will be called during addon installation or update, when field is added. Ensure that it won't be a potential problem during final installation (define hook/migration scripts if needed).

### 3.6. New methods

* When defining methods remember that not only we have the possibility of parameters definition (with or without default values), but also environment context values.
* Think about later inheritance, but it's not strictly needed (we can refactor later).
* New methods could be useful for code reuse or prepare ones (for `create()` values).
* When we're inspecting or updating a model from other model class, this could be placed in a method of target model.

### 3.7. Existing methods inheritance

* Every method inheritance should strictly call `super()` method ensuring passing current parameters, so original code integrity is granted.
* NEVER NEVER fully overwrite original call because we can't find another way to obtain the desired behavior. In that case please ask for Odoo Team experts and we'll find a solution together.
* `self.env.context` could be your friend in very complicated cases!

### 3.8. View definition key features

In general,

* Place the actions and views that belong to a model in a separate file (e.g. `my_model_views.xml` for a `my_model` model).
* Some actions and menus could be placed in a file called `my_module_menu.xml` for a `my_module` addon. This should be the last file included in manifest.

For new views and fields,

* For new models, new views should be needed. Always create at least one `form`, `tree` and `search` view. Others could be optional, but `kanban` should be required for responsive performance, and `graph`, `pivot`, etc when there will be some analytic around the model.
* For existing models, sometimes a very different view could be needed. Anyway, there's another option: inheriting as `primary` an existing view, so we can create a "new view" (that doesn't change other views behavior) with less effort.
* `id` should be explicit, like e.g. `view_my_model_form` for the `form` view of `my_model` model.
* `name` is not very important, unless there are some e.g. `form` views independent, called from different points of our application. In that case, consider use different `priority` value for them, as one of them will be marked as default (the minor one).
* For `form` views, is a good practice defining a `sheet`, with a `header` and a `button` placeholder, even if we have still no buttons. Anyway they could be added later. Define two columns for fields.
* For `search` views, always cover `field` search fields and think about useful `filter` and `groupby` definitions.
* For `tree` views, some fields could be improved with the proper widget (like `selection` fields starting from v14, or boolean fields). Remember `optional` attribute, for secondary fields.
* When a new field is added, it's usually placed in a `form` view from scratch, but we should think about also adding it to other views (like `tree` and `search`), we usually miss it, or original requirements don't demand it. But is a good practice consider it, at lest.
* Use `groups` with those fields related to other models that could need security level access. This links with testing, because we often forget that normal user is not `admin` user and shoudn't access every field in views!

For inherited views,
* Preserve the same `id` for the new view (as complete `XMLId` will be different anyway, as will be prefixed by our module name). That will help us identifying which views inherit from other one.
* For the `name`, repeat base view one, adding e.g. (in `my_module`) at the end of the description.
* Don't use `groups_id` if possible for security access, because it's removed in v16.
* Use clear and as far as simpler `xpath` definitions in `form` and `search` views, but those definitions will be unique and secure anyway (not ambiguous). In `tree` views it's easier to use direct field definitions instead of XPath.
* NEVER NEVER use `replace`, taking some time and help, 99% of causes could be avoided. If we are in the 1% corner case, define a very low `priority` for the view (e.g. `999`), so that `replace` will be applied at the final of inheritance string and view breaking situations will be minimized.

### 3.9. Report definition key features

* Don't use custom `<report>` node, because it's forbidden in recent Odoo versions.
* Ensure passing context to report views (e.g. like proper `lang` variable).
* Sometimes the same views could be used for different reports (and we can save a lot of time and avoid copy & paste templates) using report parameters.
* Remember that `<template>` will be accessed for different roles, but is usual they should be render the same report. This imply that we often call `sudo()` when making an output for certain fields or python expressions within templates.
* `xpath` expressions could be very complex here. Please ensure that will work always, making them complex if needed.
* Use `t-field` when possible, even for related fields. `t-esc` / `t-raw` (or `t-out` in later versions) usage shoulb be used only if the situation is required.
* Try simple python expressions within templates without fear! Remember `sudo()` usage when needed. If expressions become very complex, we could simply move them to python methods that return desired result, even dictionaries, lists and recordsets!

### 3.10. Menus & settings

* For a module that add new methods, we should think about the better place for menus that enable access to this new data. They should usually be main menus in an existing app for specific models, Configure menu for master data, and Reporting for report definitions.
* An special case are general parameters, that must be placed in `res.config.settings` menu.
* When settings are added, we should tank about them in `README` description or `USAGE`.

### 3.11. Hooks

* For new computed stored fields for existing models, a pre-init hook (that force us to even create field in database tables) could be needed. Think about production database volume for this model now or in the future (if there are more than 100,000 records, or more than 1,000 and a complex compute definition, we should consider it). Stock move and account move models are typical cases for this.
* When initialization depends on a very complex method, it could be called in post-init hook instead.
* There are plenty of examples in OCA modules anyway for pre and post.

## 4. Update a module in depth

### 4.1. In general...

* A lot of "new module in depth" considerations could be useful updating a module, as you can guess.
* Version bump will be increasing the last number for fixes, and increasing the previous number to the last for minor changes (and then resetting last number). Only the third number should be update for major updates. E.g. from `15.0.1.2.0` to `15.0.1.2.1` for a fix, and then to `15.0.1.3.0` for a minor change.
* A module update should be fix a problem or add an improvement in this way: it shouldn't need external help (that should be covered by migration scripts) and make a unit with the addon, so installing it after update should be transparent (addon integrity).
* Be careful with those additions that add new dependencies, don't forget adding them to manifest.
* During development, we could make rollbacks using Git capabilities, so we can go to a previous version updating it "in the past", and then update them "in the future" again, without no fear and preventing with that tests future update deployment in Production environments. This will be specially important when migration scripts are included.

### 4.2. Migration scripts

* They work in a similar way that installation hooks.
* Use `openupgradelib` functionalities when possible, because it add some useful features and more log control. There are a lot of examples in OCA repositories.

## 5. Security

Please take in account security considerations during development and testing:

* When a new model is created, check access for common groups (if model belongs to an existing application) or even create them, for new applications.
* A universal read ACL could be useful for master data model; otherwise, only lowest-level group should access that model.
* When adding create, write & unlink access (for user and/or manager group), first think about it. Sometimes some of this access are needed only for background processes (Odoo users shouldn't directly manage this access level), so we can replace it by `sudo()` usage.
* When a new field is added to an existing model, prevent future security issues when that field is a relational one (`Many2one`, `One2many`, `Reference` or even `Many2many`). If possible, don't put security control in field definition but in view `groups` definition. In python code, use `sudo()` if access to that fields is needed, but control from views is not guaranteed.
* Always use global company record rules when `company_id` field is added. There are a lot of examples in Odoo & OCA addons.
* Other record rules could be very complex and difficult to understand, but sometimes could be needed anyway. In that cases please look for Odoo Team experts advise.
* Please remember: ACLs (usually defined in a `.csv` file) and security group won't be modified by admin users (`noupdate="0"`, that is default value), but record rules should be more flexible, so we'd define them under a `noupdate="1"` section.
* When we define ACLs and record rules, and `sudo()` seems to be required, testing with low & high level access users is even more important!
* When we define menus & `form` button actions, we should always ask ourselves about groups should be access such menus and actions. This also applies when accessing in general any Odoo model from other in python code.

## 6. Migrations

### 6.1. In general...

TODO

### 6.2. GitHub PR

TODO

## 7. Common issues

TODO

## 8. Github PR & commits protocol

* Follow general conventions, adopted from OCA, for PR definitions and commits structure as well.
* Each PR should have a single commit with the desired functionality (new addon, or improvement or fix of an existing one). Squashing once finished your development will be very useful!
* Sometimes make more than a commit could be recommended anyway, please tell Odoo Team expert.
* Commits title should be `[ADD] my_module` for a new module, `[IMP] my_module: single-line improvement description` for an improvement and `[FIX] my_module: single-line bug description` for a bugfix.
* We can add a detailed comment for a commit (that will be automatically placed in PR description when pushing and creating PR from scratch) when needed, specially for a key fix or improvement.
* Commits are usually Odoo version agnostic, and version won't be included. For the PR, that will be named as commit do, it's the opposite: we must prefix it with Odoo version (e.g. `[15.0][FIX] my_module: brief desc of bug`)

## 9. Testing & revision

During development, these two steps should be made:

* It's very important test a new module (or even an improvement of an existing one) with at list two different roles (usually `admin` and `demo` users). With `admin` we could test the whole functionality; with `demo` we could make more advanced testing, like (1) zero permissions around such functionality (testing that no errors are fired using Odoo near that functionality), and (2) lower permissions around functionality (and still works).
* Other two test complement actions are testing it (specially for new modules) (1) only installing that module from an empty database, and (2) testing it with the whole addons installed (usually customer Test environment). Please take in account that with (1) we're checking our addon is actually independent of other one, and with (2) our addon isn't making interferences with other ones.

For peer revisions,

* We should help our colleagues reviewing their code, as they review our one.
* Code review is very relevant. Coding with commented protocols help us inspecting it and detecting potential problems even not testing it. Even if we don't know the full list of requirements, a code review could be made.
* Of course, for a functional review we need certain level of functional requirements knowledge. But even if we have no a depth kwnoledge about it, if we are not the developer, corner cases could be arise and help our teammate.
