# iis_urlrewrite Cookbook CHANGELOG

This file is used to list changes made in each version of the iis_urlrewrite cookbook.

## [3.0.6](https://github.com/sous-chefs/iis_urlrewrite/compare/v3.0.5...v3.0.6) (2026-12-08)


### Bug Fixes

* **ci:** grant PR title validation access ([ce6c594](https://github.com/sous-chefs/iis_urlrewrite/commit/ce6c594c3ecf121eab100dd1a6b0d48476a1da87))

## [3.0.5](https://github.com/sous-chefs/iis_urlrewrite/compare/v3.0.4...v3.0.5) (2026-11-10)


### Bug Fixes

* **ci:** Update workflows to use release pipeline ([#37](https://github.com/sous-chefs/iis_urlrewrite/issues/37)) ([952f686](https://github.com/sous-chefs/iis_urlrewrite/commit/952f6863ec3fa3fa2add070172148dae33b231d5))

## [3.0.4](https://github.com/sous-chefs/iis_urlrewrite/compare/3.0.3...v3.0.4) (2025-10-15)


### Bug Fixes

* **ci:** Update workflows to use release pipeline ([#37](https://github.com/sous-chefs/iis_urlrewrite/issues/37)) ([952f686](https://github.com/sous-chefs/iis_urlrewrite/commit/952f6863ec3fa3fa2add070172148dae33b231d5))

## 3.0.0 - *2023-12-21*

* Finish adoption into sous-chefs org
* Bump minimum required version to 15.3

## 2.1.7 - *2023-05-03*

* Update standardfiles
* Update workflow to 2.0.2

## 2.1.4 - *2023-02-14*

* Remove delivery folder

## 2.1.3 - *2021-08-17*

* Standardise files with files in sous-chefs/repo-management

## 2.1.1 (2020-11-17)

* Cookstyle fixes - [@tas50](https://github.com/tas50)
* Testing updates - [@tas50](https://github.com/tas50)
* Remove metadata.rb long_description field - [@tas50](https://github.com/tas50)
* IIS url overwrite URL changed - [@publius-github](https://github.com/publius-github)
* resolved cookstyle error: metadata.rb:13:1 refactor: `ChefModernize/RespondToInMetadata`

## 2.1.0 (2017-03-20)

* Support Windows 2016 installations by using the new urlrewrite package
* Test with Local Delivery and not Rake
* Add basic chefspec testing
* Fix the issue_url and source_url metadata
* Fix the metadata to state we support Chef 12.6+
* Add integration testing in Appveyer and remove Travis testing

## 2.0.1 (2017-02-21)

* Remove the need for windows cookbook as a dependency

## 2.0.0 (2017-02-21)

* Moved the repository to the chef-cookbooks organization
* Updated the recipe to use package instead of windows_package, which requires chef-client 12.6 or later now
* Added testing framework to get linting in Travis CI
* Added new metadata for the Supermarket
