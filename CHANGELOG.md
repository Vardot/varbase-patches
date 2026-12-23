# Changelog — Vardot/varbase-patches (`11.0.x`)

All notable changes on the `11.0.x` branch of [`Vardot/varbase-patches`](https://github.com/Vardot/varbase-patches), newest first.
Each release lists the commits — merged pull requests and the drupal.org issues they reference — since the previous release.
`#N` links to the pull request; 7-digit `#NNNNNNN` refs are drupal.org issues. Generated from git history.

## [Unreleased]

- Add a patch for the Admin Audit Trail module on Drupal 12: pass the Choice constraint options of the config schema as named options: on Drupal 12, Admin Audit Trail 1.0.16: `admin_audit_trail_logger.schema.yml` of the Admin Audit Trail Logger submodule (`mode`) gives one `Choice` constraint the options as a plain list, which `ConstraintManager::create()` rejects (`$options must be an associative array or NULL.`) when that config is validated. `admin_audit_trail--2026-12-23--choice-constraint-named-options.patch` stores the minimal change, only the Choice lines (no upstream issue or MR carries it yet: the upstream issue is waiting to be filed); the test project requires `drupal/admin_audit_trail` `~1.0` (upstream issue to be filed, [#1261](https://github.com/Vardot/varbase-patches/issues/1261))
- Add a patch for the ALTCHA module on Issue #3617117: Automated Drupal 12 compatibility fixes for altcha 2.0.x-dev -- Choice constraint named options for ALTCHA 1.2.2: on Drupal 12, ALTCHA 1.2.2: `altcha.schema.yml` (`integration_type`, `saas_api_region`, `auto_verification`, `floating_mode`) gives 4 `Choice` constraints the options as a plain list, which `ConstraintManager::create()` rejects (`$options must be an associative array or NULL.`) when that config is validated. `altcha--2026-12-23--3617117--mr-38-choice-constraint-1.2.2.patch` stores the Choice change of upstream MR [!38](https://git.drupalcode.org/project/altcha/-/merge_requests/38) of [#3617117](https://www.drupal.org/i/3617117) (open, green, on 2.0.x) written for the four constraints of the 1.2.2 schema, which differs from 2.0.x; the rest of the MR does not apply to 1.2.2 and is left out; the test project requires `drupal/altcha` `~1.2` ([#3617117](https://www.drupal.org/i/3617117), [#1258](https://github.com/Vardot/varbase-patches/issues/1258))
- Add a patch for the Tagify module on Drupal 12: pass the Choice constraint options of the config schema as named options: on Drupal 12, Tagify 2.0.7: `tagify_ai_suggestions.schema.yml` of the Tagify AI Suggestions submodule gives one `Choice` constraint the options as a plain list, which `ConstraintManager::create()` rejects (`$options must be an associative array or NULL.`) when that config is validated. `tagify--2026-12-23--choice-constraint-named-options.patch` stores the minimal change, only the Choice lines (no upstream issue or MR carries it yet: the upstream issue is waiting to be filed) (upstream issue to be filed, [#1254](https://github.com/Vardot/varbase-patches/issues/1254))
- Add a patch for the Views Bulk Operations (VBO) module on Issue #3645191: Drupal 12 compatibility fixes -- Choice constraint named options of the config schema: on Drupal 12, Views Bulk Operations (VBO) 4.4.11: `views_bulk_operations.views.schema.yml` (`show_multipage_selection_box`, `show_select_all`) gives 2 `Choice` constraints the options as a plain list, which `ConstraintManager::create()` rejects (`$options must be an associative array or NULL.`) when that config is validated. `views_bulk_operations--2026-12-23--3645191--mr-188-choice-constraint.patch` stores the config schema hunk of upstream MR [!188](https://git.drupalcode.org/project/views_bulk_operations/-/merge_requests/188) of [#3645191](https://www.drupal.org/i/3645191) (open, green), added to the MR after `views_bulk_operations--2026-12-20--3645191--mr-188.patch` was stored; that file stays as it is ([#3645191](https://www.drupal.org/i/3645191), [#1249](https://github.com/Vardot/varbase-patches/issues/1249))
- Add a patch for the AI Search module on Issue #3584084: Tests fail with Drupal 11.5 because run-tests.sh now fails on deprecations -- Choice constraint named options for Drupal 12: on Drupal 12, AI Search 1.3.0-alpha6: `ai_search.index.schema.yml` (`result_cache_scope`) gives one `Choice` constraint the options as a plain list, which `ConstraintManager::create()` rejects (`$options must be an associative array or NULL.`) when that config is validated. `ai_search--2026-12-23--3584084--commit-8e0b31fb-choice-constraint.patch` stores the config schema hunk of upstream commit [8e0b31fb](https://git.drupalcode.org/project/ai_search/-/commit/8e0b31fbc4) of [#3584084](https://git.drupalcode.org/project/ai_search/-/work_items/3584084) (on 1.3.x, not released yet); the `execute()` hunks of the same commit are already an entry ([#3584084](https://git.drupalcode.org/project/ai_search/-/work_items/3584084), [#1202](https://github.com/Vardot/varbase-patches/issues/1202))
- Add a patch for the ECA module on Issue #3590510: options of the Choice constraint are not a named array: on Drupal 12, ECA 3.1.12: the config schema (`eca`, `eca_base`, `eca_config`, `eca_content`, `eca_log`, `eca_render`) gives 12 `Choice` constraints the options as a plain list, which `ConstraintManager::create()` rejects (`$options must be an associative array or NULL.`) when that config is validated. `eca--2026-12-23--3590510--commit-d6b81d9b-choice-constraint.patch` stores the six config schema hunks of upstream commit [d6b81d9b](https://git.drupalcode.org/project/eca/-/commit/d6b81d9b42) of [#3590510](https://git.drupalcode.org/project/eca/-/work_items/3590510) (on 3.1.x, not released yet), without the unit test hunk; the test project requires `drupal/eca` `~3.1` ([#3590510](https://git.drupalcode.org/project/eca/-/work_items/3590510), [#1244](https://github.com/Vardot/varbase-patches/issues/1244))
- Add a patch for the Webform module on Issue #3585813: Replace calls to deprecated method get() of class Symfony\Component\HttpFoundation\Request: on Drupal 12 (Symfony 8), Webform 6.3.2 calls the removed `Request::get()` (`WebformRequest::isAjax()`, `WebformAjaxFormTrait`, `WebformSubmissionForm`): a webform does not render in a Canvas page and adding a webform block to a Canvas page answers 500. `webform--2026-12-23--3585813--mr-862-reroll-6.3.2.patch` carries upstream MR !862 (open), re-rolled on Webform 6.3.2 after the other Webform entries ([#3585813](https://www.drupal.org/i/3585813), [#1220](https://github.com/Vardot/varbase-patches/issues/1220))
- Add a patch for the Smart Date module on Issue #3635804: Drupal 12: the AllowedValues constraint of the timezone property needs named options: on Drupal 12, Smart Date 4.3.1: `SmartDateItem` gives the `timezone` property its `AllowedValues` constraint as a plain list, which `ConstraintManager::create()` rejects (`$options must be an associative array or NULL.`): validating an entity with a Smart Date field throws, which stops the Varbase Events Base test content. `smart_date--2026-12-23--3635804--mr-263.patch` carries upstream MR !263 (open); the test project requires `drupal/smart_date` `~4.3` ([#3635804](https://git.drupalcode.org/project/smart_date/-/work_items/3635804), [#1213](https://github.com/Vardot/varbase-patches/issues/1213))
- Remove a patch for the Admin Audit Trail module on Issue #3639148: Drupal 12: $account->original is removed, user update logging fails with getDisplayName() on null -- after Admin Audit Trail 1.0.16 was released: 1.0.16 carries MR [!61](https://git.drupalcode.org/project/admin_audit_trail/-/merge_requests/61), so `admin_audit_trail--2026-12-23--3639148--mr-61.patch` no longer applies and stops `composer install`. A site locked to Admin Audit Trail 1.0.15 gets the issue back until it updates to 1.0.16 ([#3639148](https://git.drupalcode.org/project/admin_audit_trail/-/work_items/3639148), [#1178](https://github.com/Vardot/varbase-patches/issues/1178))
- Add a patch for the AI Search module on Issue #3584084: Tests fail with Drupal 11.5 because run-tests.sh now fails on deprecations -- execute() signature for Drupal 12: on Drupal 12, AI Search 1.3.0-alpha6: `RagTool::execute()` and `FilterableRagTool::execute()` are not compatible with the core `ExecutableInterface::execute(?object $object = NULL)` signature: a PHP fatal error when the AI function call plugins are discovered. `ai_search--2026-12-23--3584084--commit-8e0b31fb-execute-signature.patch` stores the two `execute()` hunks of upstream commit 8e0b31fb (on 1.3.x, not released); the test project requires `drupal/ai_search` `~1.3.0` ([#3584084](https://git.drupalcode.org/project/ai_search/-/work_items/3584084), [#1202](https://github.com/Vardot/varbase-patches/issues/1202))
- Add a patch for the Admin Audit Trail module on Issue #3639148: Drupal 12: $account->original is removed, user update logging fails with getDisplayName() on null: on Drupal 12, Admin Audit Trail 1.0.15: `hook_user_update()` in `admin_audit_trail_user` and `admin_audit_trail_user_roles` reads the removed `$account->original` property: `Call to a member function getDisplayName() on null` on any user save, which stops `dr install` of Varbase Starter. `admin_audit_trail--2026-12-23--3639148--mr-61.patch` carries upstream MR !61 (open); Varbase Admin Base 1.1.x installs the module on this line too ([#3639148](https://git.drupalcode.org/project/admin_audit_trail/-/work_items/3639148), [#1178](https://github.com/Vardot/varbase-patches/issues/1178))
- Add a patch for the AI Context module on Issue #3586269: Add Drupal 12 support, and test CCC on Drupal 10, 11 and 12 in CI: on Drupal 12, AI Context 1.0.0: four `execute()` methods of the AI function call plugins are not compatible with the core `ExecutableInterface::execute(?object $object = NULL)` signature: a PHP fatal error when the plugins are discovered. `ai_context--2026-12-23--3586269--mr-423-execute-signature.patch` stores the four `execute()` hunks of MR !423; the test project requires `drupal/ai_context` `~1.0` ([#3586269](https://git.drupalcode.org/project/ai_context/-/work_items/3586269), [#1198](https://github.com/Vardot/varbase-patches/issues/1198))
- Add a patch for the Image Optimize module on Issue #3599117: Automated Drupal 12 compatibility fixes for imageapi_optimize 4.x-dev: on Drupal 12, Image Optimize 4.2.0: `ImageAPIOptimizeProcessorManager` only supports annotation-based discovery, which Drupal 12 no longer has, and `ImageAPIOptimizePipelineListBuilder::getDefaultOperations()` misses the `$cacheability` argument: the install stops. `imageapi_optimize--2026-12-23--3599117--mr-21.patch` stores MR !21; the test project requires `drupal/imageapi_optimize` `~4` ([#3599117](https://git.drupalcode.org/project/imageapi_optimize/-/work_items/3599117), [#1193](https://github.com/Vardot/varbase-patches/issues/1193))
- Add a patch for the Facets module on Issue #3598087: Automated Drupal 12 compatibility fixes for facets 3.0.x-dev: on Drupal 12, Facets 3.0.7: the plugin managers only support annotation-based discovery, which Drupal 12 no longer has, and `FacetListBuilder::getDefaultOperations()` misses the `$cacheability` argument: the install stops. `facets--2026-12-23--3598087--mr-420-reroll-3.0.7.patch` stores MR !420 without the `.info.yml` hunks of the test modules ([#3598087](https://git.drupalcode.org/project/facets/-/work_items/3598087), [#1190](https://github.com/Vardot/varbase-patches/issues/1190))
- Change a patch for the Password Policy module on Issue #3601956: Automated Drupal 12 compatibility fixes for password_policy 4.0.x-dev -- leave password_policy.install out, so it applies in any order with #3581229: the first file changes the `module_set_weight()` lines of `password_policy.install`, which the #3581229 entry also touches: Composer stopped in the varbase_starter install job, where the two are applied in the other order. `password_policy--2026-12-23--3601956--mr-130-reroll-4.0.3-2.patch` leaves that file out and applies before or after #3581229 ([#3601956](https://www.drupal.org/i/3601956), [#1170](https://github.com/Vardot/varbase-patches/issues/1170))
- Add a patch for the Webform module on Issue #3618674: The removed $entity->original magic property is still used in five places, breaking Drupal 12: on Drupal 12, Webform 6.3.2: saving a webform fails with `Call to a member function getAccessRules() on null` in `WebformEntityStorage::doPostSave()`. `webform--2026-12-23--3618674--mr-930.patch` stores MR !930 ([#3618674](https://www.drupal.org/i/3618674), [#1172](https://github.com/Vardot/varbase-patches/issues/1172))
- Add a patch for the Password Policy module on Issue #3601956: Automated Drupal 12 compatibility fixes for password_policy 4.0.x-dev: on Drupal 12, Password Policy 4.0.3: `PasswordConstraintPluginManager` only supports annotation-based discovery, which Drupal 12 no longer has: the install stops. `password_policy--2026-12-23--3601956--mr-130-reroll-4.0.3.patch` stores MR !130 re-rolled on 4.0.3 after the three entries above it ([#3601956](https://www.drupal.org/i/3601956), [#1170](https://github.com/Vardot/varbase-patches/issues/1170))
- Add a patch for the ECA Webform module on Issue #3541639: execute() of the actions is not compatible with ExecutableInterface on Drupal 12: on Drupal 12, ECA Webform 2.0.x-dev (c3443fa): the four actions narrow the argument of `execute()` to a Webform or Webform submission, which is not compatible with the core `ExecutableInterface::execute(?object $object = NULL)` signature: a PHP fatal error when the action plugins are discovered. `eca_webform--2026-12-23--3541639--execute-signature.patch` is the minimal fix stored for 10.2.x ([#3541639](https://www.drupal.org/i/3541639), [#1140](https://github.com/Vardot/varbase-patches/issues/1140))
- Add a patch for the Content Lock module on Issue #3596668: Automated Drupal 12 compatibility fixes for content_lock 3.x-dev: on Drupal 12, Content Lock 3.0.0: `Plugin\Action\BreakLock::execute(?ContentEntityInterface $object = NULL)` is not compatible with the core `ExecutableInterface::execute(?object $object = NULL)` signature: a PHP fatal error when the action plugins are discovered. `content_lock--2026-12-23--3596668--breaklock-execute-signature.patch` stores the fix of upstream MR !130 ([#3596668](https://www.drupal.org/i/3596668), [#1137](https://github.com/Vardot/varbase-patches/issues/1137))
- Add a patch for the ECA VBO module on Issue #3648987: execute() of the actions is not compatible with ExecutableInterface on Drupal 12: on Drupal 12, ECA VBO 2.2.2: the four actions declare `execute(): void`, which is not compatible with the core `ExecutableInterface::execute(?object $object = NULL)` signature: a PHP fatal error when the action plugins are discovered. `eca_vbo--2026-12-23--3648987--execute-signature.patch` stores MR !8 ([#3648987](https://www.drupal.org/i/3648987), [#1157](https://github.com/Vardot/varbase-patches/issues/1157))
- Change a patch for the ImageMagick module on Issue #3543548: Use atomic file system actions -- re-roll for ImageMagick 5.0.2: on Drupal 12, ImageMagick resolves to 5.0.2, where `imagemagick--2026-11-21--3543548--mr-54.patch` no longer applies (the toolkit has no `create()` any more): Composer stops. `imagemagick--2026-12-23--3543548--mr-54-reroll-5.0.2.patch` is the same change on 5.0.2; the test project requires `drupal/imagemagick` `~5.0` ([#3543548](https://www.drupal.org/i/3543548), [#1160](https://github.com/Vardot/varbase-patches/issues/1160))
- Add a patch for the Drupal Canvas module on Issue #3592409: Canvas AI: Pass the ComplexToolItems constraint option as a named array, which Drupal 12 requires: on Drupal 12, Drupal Canvas 1.14.2: the `#[FunctionCall]` attributes of `PlaceComponents` and `EditComponents` pass the `ComplexToolItems` constraint option as a string: a `TypeError` when the AI function call plugins are discovered. `canvas--2026-12-23--3592409--mr-2098.patch` stores MR !2098 ([#3592409](https://git.drupalcode.org/project/canvas/-/work_items/3592409), [#1154](https://github.com/Vardot/varbase-patches/issues/1154))
- Change a patch for the AI Agents module on fix: #3586043 Array to string conversion in Token::doReplace() when a dynamical token value is an array (applyTokens) -- re-roll for AI Agents 1.4: on Drupal 12, AI Agents resolves to 1.4.0-rc1, where `ai_agents--2026-06-30--3586043--mr-287.patch` no longer applies (`applyTokens()` gained `$runtime_tokens`): Composer stops. `ai_agents--2026-12-23--3586043--mr-378.patch` stores MR !378, the 1.4.x port of MR !287; the test project requires `drupal/ai_agents` `~1.4.0` ([#3586043](https://www.drupal.org/i/3586043), [#1144](https://github.com/Vardot/varbase-patches/issues/1144))
- Add a patch for the Entity Usage module on Issue #3633572: SiteDomains fails with a TypeError when an entity is saved without a request: on Drupal 12, Entity Usage 5.0.1: `SiteDomains::__construct()` passes a NULL base URL to `mb_strtolower()` when there is no routed request, for example when a recipe is applied from the command line: a TypeError. `entity_usage--2026-12-22--3633572--mr-264.patch` stores MR !264 (the base URL is only used when there is one, with the current request as fallback) ([#3633572](https://git.drupalcode.org/project/entity_usage/-/work_items/3633572), [#1111](https://github.com/Vardot/varbase-patches/issues/1111))
- Add a patch for the Schemata module on Issue #3623694: Drupal 12 Support: on Drupal 12, Schemata 8.x-1.1: `TypeMapperPluginManager` of Schemata JSON Schema only supports annotation-based discovery, which Drupal 12 no longer allows: a fatal error when a JSON schema is built. `schemata--2026-12-22--3623694--mr-31.patch` stores MR !31 (a `TypeMapper` attribute with the annotation kept, the module's type mappers on the attribute, `core_version_requirement: ^10.3 || ^11 || ^12`) ([#3623694](https://git.drupalcode.org/project/schemata/-/work_items/3623694), [#1110](https://github.com/Vardot/varbase-patches/issues/1110))
- Add a patch for the ECA Metatag module on Issue #3541626: Drupal 12: execute() of the actions is not compatible with ExecutableInterface: on Drupal 12, ECA Metatag 2.0.2 and 2.0.x-dev: `AddTag::execute()` and `SetTagValue::execute()` are not compatible with `ExecutableInterface::execute(?object $object = NULL)`: a PHP fatal error. `eca_metatag--2026-12-22--3541626--mr-4.patch` stores MR !4 (the `?object $object = NULL` parameter on both) ([#3541626](https://git.drupalcode.org/project/eca_metatag/-/work_items/3541626), [#1088](https://github.com/Vardot/varbase-patches/issues/1088))
- Add a patch for the Social Auth module on Issue #3604359: Automated Drupal 12 compatibility fixes for social_auth 4.2.x-dev: on Drupal 12, Social Auth 4.1.2 and 4.2.0-beta2: `social_auth_preprocess_login_with()` and `OAuth2ControllerBase::redirectToProvider()` call `Request::get()`, which Symfony 8 removes: the login block and the redirect to the provider fail. `social_auth--2026-12-22--3604359--mr-45.patch` stores the runtime part of MR !45 (both read `destination` from `$request->query`, and `core_version_requirement: ^10.3 || ^11 || ^12`), without its tests and composer.json hunks ([#3604359](https://www.drupal.org/project/social_auth/issues/3604359), [#1086](https://github.com/Vardot/varbase-patches/issues/1086))
- Add a patch for the Social API module on Issue #3603207: Automated Drupal 12 compatibility fixes for social_api 4.1.x-dev: on Drupal 12, Social API 4.0.2 and 4.1.0-beta1: `NetworkManager` only supports annotation-based discovery, which Drupal 12 no longer allows: a fatal error in Social Auth and every provider. `social_api--2026-12-22--3603207--mr-20.patch` stores MR !20 (a `Network` attribute with the annotation kept, so annotated provider plugins still work, and `^10.3 || ^11 || ^12`) ([#3603207](https://www.drupal.org/project/social_api/issues/3603207), [#1085](https://github.com/Vardot/varbase-patches/issues/1085))
- Add a patch for the Rabbit Hole module on Issue #3607208: Automated Drupal 12 compatibility fixes for rabbit_hole 2.0.x-dev: on Drupal 12, Rabbit Hole 2.0.0-beta3: `RabbitHoleSubscriber::getSubscribedEvents()` has no `array` return type (a PHP fatal error with Symfony 8) and the two Rabbit Hole plugin managers only support annotation-based discovery, which Drupal 12 no longer allows. `rabbit_hole--2026-12-22--3607208--mr-129.patch` stores the runtime part of MR !129 (the return type, attribute classes with the annotations kept, the module's plugins on attributes, `core_version_requirement: ^10.3 || ^11 || ^12`), without its tests and CI hunks ([#3607208](https://git.drupalcode.org/project/rabbit_hole/-/work_items/3607208), [#1084](https://github.com/Vardot/varbase-patches/issues/1084))
- Add a patch for the OpenAPI module on Issue #3601701: Automated Drupal 12 compatibility fixes for openapi 2.x-dev: on Drupal 12, OpenAPI 8.x-2.3: `OpenApiGeneratorManager` only supports annotation-based discovery, which Drupal 12 no longer allows: a fatal error as soon as the plugin managers are loaded, so Varbase API does not install. `openapi--2026-12-22--3601701--mr-25.patch` carries only the attribute class and plugin manager hunk of MR !25 ([#3601701](https://git.drupalcode.org/project/openapi/-/work_items/3601701), [#1079](https://github.com/Vardot/varbase-patches/issues/1079))
- Add a patch for the Webform module on Issue #3614713: Support CacheableMetadata parameter for entity operations: on Drupal 12, Webform 6.3.2: `WebformSubmissionListBuilder::getDefaultOperations()` and `WebformNodeReferencesListController::getDefaultOperations()` are not compatible with the core signature: a PHP fatal error on the submission and node references lists. `webform--2026-12-22--3614713--mr-909.patch` carries only the two list builder hunks of MR !909 ([#3614713](https://www.drupal.org/i/3614713), [#1066](https://github.com/Vardot/varbase-patches/issues/1066))
- Add a patch for the Webform module on Issue #3635342: Stop redeclaring $languageManager in WebformEntityStorage: core 12 types it in ConfigEntityStorage: on Drupal 12, Webform 6.3.2: `WebformEntityStorage::$languageManager` re-declares a property that core now types: a PHP fatal error. `webform--2026-12-22--3635342--commit-5a93f5f6.patch` stores commit 5a93f5f6, on 6.3.x but not released ([#3635342](https://www.drupal.org/i/3635342), [#1065](https://github.com/Vardot/varbase-patches/issues/1065))
- Add a patch for the Webform module on Issue #3537358: Support PHP attributes for plugin definitions and convert Webform's own plugins: on Drupal 12, Webform 6.3.2: `WebformElementManager` and the other four Webform plugin managers only support annotation-based discovery, which Drupal 12 no longer allows: a fatal error when Webform loads. `webform--2026-12-22--3537358--commit-3d55fc36.patch` carries only the attribute classes and plugin manager hunks of commit 3d55fc36, not released ([#3537358](https://www.drupal.org/i/3537358), [#1064](https://github.com/Vardot/varbase-patches/issues/1064))
- Add a patch for the Field Group module on Issue #3625558: Fix failing pipeline on 4.x: on Drupal 12, Field Group 4.1.0: `FieldGroupFormatterPluginManager` only supports annotation-based discovery, which Drupal 12 no longer allows: a fatal error when the module loads. `field_group--2026-12-22--3625558--mr-183.patch` carries only the attribute class and plugin manager hunk of MR !183, not released ([#3625558](https://git.drupalcode.org/project/field_group/-/work_items/3625558), [#1039](https://github.com/Vardot/varbase-patches/issues/1039))
- Add a patch for the Simple XML sitemap module on Issue #3629388: Remove getDefaultOperations overrides from ListBuilders: on Drupal 12, Simple XML sitemap 4.2.3: `SimpleSitemapListBuilder::getDefaultOperations()` and `SimpleSitemapTypeListBuilder::getDefaultOperations()` are not compatible with the core signature: a PHP fatal error. `simple_sitemap--2026-12-22--3629388--mr-158.patch` stores MR !158, merged on 4.x but not released ([#3629388](https://www.drupal.org/i/3629388), [#1038](https://github.com/Vardot/varbase-patches/issues/1038))
- Add a patch for the Simple XML sitemap module on Issue #3522435: Convert annotation-based plugin (types) to attribute based: on Drupal 12, Simple XML sitemap 4.2.3: `UrlGeneratorManager` and `SitemapGeneratorManager` only support annotation-based discovery, which Drupal 12 no longer allows: a fatal error when the module loads. `simple_sitemap--2026-12-22--3522435--commit-1956a5e.patch` carries only the attribute classes and plugin manager hunks of commit 1956a5e, not released ([#3522435](https://www.drupal.org/i/3522435), [#1037](https://github.com/Vardot/varbase-patches/issues/1037))
- Change a patch for the Access Unpublished module on Issue #3594523: Automated Drupal 12 compatibility fixes for access_unpublished 1.x-dev -- add the getDefaultOperations() signature from 2.x: on Drupal 12, Access Unpublished 8.x-1.10's `AccessTokenListBuilder::getDefaultOperations()` and `EntityFormAccessTokenListBuilder::getDefaultOperations()` are not compatible with the core signature: a PHP fatal error. `access_unpublished--2026-12-22--3594523--mr-55--commit-012ca8e.patch` adds the two `getDefaultOperations()` hunks of 2.x commit 012ca8e to the MR !55 hunks ([#3594523](https://www.drupal.org/i/3594523), [#1040](https://github.com/Vardot/varbase-patches/issues/1040))
- Add a patch for the Webform module on Issue #3618665: webform_submission.exporter injects plugin.manager.archiver, which Drupal 12 removes: on Drupal 12, Webform 6.3.2: `webform_submission.exporter` needs `plugin.manager.archiver`, which Drupal 12 removes: the container does not build. `webform--2026-12-22--3618665--mr-929.patch` stores MR !929 and applies after the #3618362 patch ([#3618665](https://www.drupal.org/i/3618665), [#1036](https://github.com/Vardot/varbase-patches/issues/1036))
- Add a patch for the Consumers module on Issue #3592591: Drupal 12 readiness: ConsumerListBuilder::getOperations() needs the new ?CacheableMetadata parameter: on Drupal 12, Consumers 8.x-1.24: `ConsumerListBuilder::getOperations()` is not compatible with the core signature: a PHP fatal error. `consumers--2026-12-22--3592591--mr-29.patch` carries only the `ConsumerListBuilder` hunk of MR !29 ([#3592591](https://git.drupalcode.org/project/consumers/-/work_items/3592591), [#1035](https://github.com/Vardot/varbase-patches/issues/1035))
- Add a patch for the Access Unpublished module on Issue #3594523: Automated Drupal 12 compatibility fixes for access_unpublished 1.x-dev: on Drupal 12, Access Unpublished 8.x-1.10: `TokenGetter::getSubscribedEvents()` and `AddHttpHeaders::getSubscribedEvents()` have no `array` return type, which Symfony 8 requires: a PHP fatal error. `access_unpublished--2026-12-22--3594523--mr-55.patch` carries only the two `getSubscribedEvents(): array` hunks of MR !55 ([#3594523](https://www.drupal.org/i/3594523), [#1002](https://github.com/Vardot/varbase-patches/issues/1002))
- Add a patch for the Webform module on Issue #3618362: Align definitions of getSortedDefinitions and getGroupedDefinitions with core: on Drupal 12, Webform 6.3.2: the Webform plugin managers' `getSortedDefinitions()` / `getGroupedDefinitions()` signatures are not compatible with Drupal 12 core: a fatal error when Webform loads. `webform--2026-12-22--3618362--mr-928.patch` stores the 6.x commit of MR !928, not released yet ([#3618362](https://www.drupal.org/i/3618362), [#1000](https://github.com/Vardot/varbase-patches/issues/1000))
- Add a patch for the Scheduler module on Issue #3596057: Support attribute discovery in SchedulerPluginManager: on Drupal 12, Scheduler 2.3.1: `SchedulerPluginManager` only supports annotation-based discovery, which Drupal 12 no longer allows: a fatal error when the module loads. `scheduler--2026-12-22--3596057--mr-303.patch` carries only the attribute class and the plugin manager hunk of MR !303 ([#3596057](https://www.drupal.org/i/3596057), [#998](https://github.com/Vardot/varbase-patches/issues/998))
- Add a patch for the OpenAPI UI module on Issue #3601704: Automated Drupal 12 compatibility fixes for openapi_ui 1.x-dev: on Drupal 12, OpenAPI UI 8.x-1.0-rc5: `OpenApiUiManager` only supports annotation-based discovery, which Drupal 12 no longer allows: a fatal error when the module loads. `openapi_ui--2026-12-22--3601704--mr-8.patch` stores MR !8 ([#3601704](https://www.drupal.org/i/3601704), [#999](https://github.com/Vardot/varbase-patches/issues/999))
- Add a patch for the Edit Media Modal module on Issue #3597533: Automated Drupal 12 compatibility fixes for edit_media_modal 2.1.0: on Drupal 12, Edit Media Modal 2.1.0: `ResponseSubscriber::getSubscribedEvents()` has no `array` return type, which Symfony 8 requires: a PHP fatal error. `edit_media_modal--2026-12-22--3597533--mr-11.patch` carries only the two `getSubscribedEvents(): array` hunks of MR !11 ([#3597533](https://www.drupal.org/i/3597533), [#1001](https://github.com/Vardot/varbase-patches/issues/1001))
- Add a patch for the Schema.org Metatag module on Issue #3602680: Automated Drupal 12 compatibility fixes for schema_metatag 3.0.x-dev: on Drupal 12, Schema.org Metatag 3.1.0: `PropertyTypeManager` only supports annotation-based discovery, which Drupal 12 no longer allows: a fatal error when the module loads. `schema_metatag--2026-12-22--3602680--mr-146.patch` carries only the attribute class and the plugin manager hunk of MR !146 ([#3602680](https://www.drupal.org/i/3602680), [#997](https://github.com/Vardot/varbase-patches/issues/997))
- Add a patch for the Storybook module on Issue #3609652: Add the array return type to AlterBodySubscriber::getSubscribedEvents() for Symfony 8: on Drupal 12, Storybook 1.0.4: `AlterBodySubscriber::getSubscribedEvents()` has no `array` return type, which Symfony 8 requires: a PHP fatal error (phpstan in Varbase Components fails on it). `storybook--2026-12-22--3609652--mr-31.patch` stores MR !31 and applies after the #3609650 patch ([#3609652](https://www.drupal.org/i/3609652), [#1003](https://github.com/Vardot/varbase-patches/issues/1003))
- Remove a patch for the Gin Admin theme on fix: #3583491 Using null as an array offset is deprecated error on admin/content and admin/people -- after Gin 5.0.17 was released: Gin 5.0.17 checks `row.node_field_data_langcode is not null` in `views-view-field--status.html.twig` ([#3591598](https://www.drupal.org/i/3591598)); the patch no longer applies and stopped `composer install`. A site locked to Gin 5.0.16 or earlier gets the issue back until it updates `drupal/gin` to 5.0.17 ([#3583491](https://www.drupal.org/i/3583491), [#972](https://github.com/Vardot/varbase-patches/issues/972))
- Remove a patch for the Gin Admin theme on fix: #3590827 Sticky form actions appear on node revision revert/delete confirm forms (incomplete exclusion pattern) -- after Gin 5.0.17 was released: Gin 5.0.17 carries the fix (`str_ends_with($form_id, '_confirm')` in `GinContentFormHelper`); the patch no longer applies and stopped `composer install`. A site locked to Gin 5.0.16 or earlier gets the issue back until it updates `drupal/gin` to 5.0.17 ([#3590827](https://www.drupal.org/i/3590827), [#970](https://github.com/Vardot/varbase-patches/issues/970))
- Add a patch for the Views Bulk Operations (VBO) module on Issue #3645191: Drupal 12 compatibility fixes: on Drupal 12, VBO 4.4.11's `EntityDeleteAction::execute()` and `CancelUserAction::execute()` are not compatible with `ExecutableInterface::execute(?object $object = null)`, a fatal error when the actions load. `views_bulk_operations--2026-12-20--3645191--mr-188.patch` carries only those two hunks of MR [!188](https://git.drupalcode.org/project/views_bulk_operations/-/merge_requests/188) and applies after the #3624972 patch ([#3645191](https://www.drupal.org/i/3645191), [#943](https://github.com/Vardot/varbase-patches/issues/943))
- Add a patch for the Views Bulk Operations (VBO) module on Issue #3624972: Convert unsupported service lazy loading: on Drupal 12 with symfony/dependency-injection 8.2, VBO 4.4.11's lazy autowired arguments stop the container dump ("Unable to dump a service container if a parameter is an object"). `views_bulk_operations--2026-12-20--3624972--mr-187.patch` stores MR [!187](https://git.drupalcode.org/project/views_bulk_operations/-/merge_requests/187) ([#3624972](https://www.drupal.org/i/3624972), [#938](https://github.com/Vardot/varbase-patches/issues/938))
- Remove a patch for the AI (Artificial Intelligence) module on fix: #3586873 PHP 8.5: AiAssistantForm uses a NULL entity ID as an array offset when adding an assistant -- after AI 1.5.4 was released: 1.5.4 carries MR [!2204](https://git.drupalcode.org/project/ai/-/merge_requests/2204), so `ai--2026-11-18--3586873--mr-2204.patch` no longer applies and stops `composer install`. A site locked to AI 1.5.3 or earlier gets the PHP 8.5 issue back until it updates to 1.5.4 ([#3586873](https://git.drupalcode.org/project/ai/-/work_items/3586873), [#883](https://github.com/Vardot/varbase-patches/issues/883))
- Change a patch for the Drupal Canvas module on fix: #3591751 Compile JSX server-side for AI-created/edited code components (fixes [object Object]) -- re-rolled against Canvas 1.14.2: Canvas 1.14.2 changed a test file the patch touches, so `canvas--2026-11-19--3591751--mr-1315.patch` no longer applies and stops `composer install`; `canvas--2026-12-17--3591751--mr-1315.patch` re-rolls that hunk, the rest of MR [!1315](https://git.drupalcode.org/project/canvas/-/merge_requests/1315) is unchanged and still unmerged upstream ([#3591751](https://git.drupalcode.org/project/canvas/-/work_items/3591751), [#888](https://github.com/Vardot/varbase-patches/issues/888))
- Change a patch for the Redirect module on Issue #2879648: Redirects from aliased paths aren't triggered (Drupal 11.4, RedirectPathProcessorManager approach) -- re-rolled against Redirect 8.x-1.14: Redirect 8.x-1.14 changed `redirect.services.yml`, `RedirectRepository` and the tests, so `redirect--2026-07-05--2879648--mr-202.patch` no longer applies and stops `composer install`; `redirect--2026-12-17--2879648--mr-202.patch` re-rolls it, the rest of MR [!202](https://git.drupalcode.org/project/redirect/-/merge_requests/202) is unchanged and still unmerged upstream. A site locked to Redirect 8.x-1.13 updates `drupal/redirect` to 8.x-1.14 together with this release ([#2879648](https://www.drupal.org/i/2879648), [#897](https://github.com/Vardot/varbase-patches/issues/897))

## [11.0.69] - 2026-12-09

- Remove a patch for the Webform module on fix: #3590360 Make tests pass on PHP 8.5 -- after Webform 6.3.2 was released: 6.3.2 carries the fix, so `webform--2026-11-18--3590360--commit-34bfb9cc.patch` no longer applies and stopped `composer install` on new Varbase sites, which now resolve Webform 6.3.2. A site locked to Webform 6.3.1 or earlier gets the PHP 8.5 issues back until it updates to 6.3.2 ([#3590360](https://www.drupal.org/i/3590360), [#834](https://github.com/Vardot/varbase-patches/issues/834))

## [11.0.68] - 2026-12-09

- Replace the conflict with Drupal Canvas 1.14 by a conflict with Canvas Override older than 1.0.6: Canvas Override 1.0.6 supports Canvas 1.14, so Composer can resolve Canvas 1.14 again, while Canvas Override 1.0.5 and earlier, which break every node page on Canvas 1.14, can no longer be installed with this package. To move a site to Canvas 1.14, update `drupal/canvas` and `drupal/canvas_override` in one `composer require`, then run `drush updatedb` ([#831](https://github.com/Vardot/varbase-patches/issues/831))
- Remove a patch for the Drupal Canvas module on fix: #3553957 Unable to use Ajax submission for a Webform block inside another component's slot -- after Drupal Canvas 1.14.0 was released: 1.14.0 carries #3553957 and #3591989, so `canvas--2026-11-10--3553957--3591989.patch` no longer applies and stops `composer install` on Canvas 1.14. A site still on Canvas 1.13 loses the Ajax-in-slot fix until it updates to 1.14 ([#3553957](https://www.drupal.org/i/3553957), [#829](https://github.com/Vardot/varbase-patches/issues/829))

## [11.0.67] - 2026-12-09

- Remove a patch for the Easy Email module on fix: #3611615 Non-canonical cast (boolean) in EmailAttachmentEvaluator is deprecated in PHP 8.4 -- after Easy Email 4.0.0 was released: 4.0.0 carries the fix, so `easy_email--2026-11-18--3611615--mr-69.patch` no longer applies and stopped `composer install` on new Drupal CMS based sites, which now resolve Easy Email 4.0.0. A site locked to Easy Email 3.0.x gets the PHP 8.4 deprecation back until it updates to 4.0.0 ([#3611615](https://www.drupal.org/i/3611615), [#826](https://github.com/Vardot/varbase-patches/issues/826))

## [11.0.66] - 2026-12-09

- Add a conflict with Drupal Canvas 1.14 and later until Canvas Override supports it: Canvas 1.14.0 carries #3553957 and #3591989, so `canvas--2026-11-10--3553957--3591989.patch` no longer applies and stopped `composer update`, and Canvas Override 1.0.5 and earlier break every node page with a 500 on Canvas 1.14.0. Composer now keeps Canvas on 1.13.x; the conflict and that patch go once a Canvas Override release supports Canvas 1.14 ([#823](https://github.com/Vardot/varbase-patches/issues/823))

## [11.0.65] - 2026-12-03

- Fix a `composer require` or partial `composer update` stopping with "Typed property cweagans\Composer\Plugin\Patches::$patchCollection must not be accessed before initialization": since 11.0.63 the plugin read the previous patch collection before composer-patches had loaded it. It now falls back to `patches.lock.json` ([#821](https://github.com/Vardot/varbase-patches/issues/821))

## [11.0.64] - 2026-12-02

- Keep patch hashes when rewriting patches.lock.json: when the plugin re-resolved patches with its allowlist it wrote `patches.lock.json` with every `sha256` and `depth` null, so composer-patches downloaded every patch again on each install and never checked its hash. It now downloads each re-resolved patch, reusing a hash already known for the same URL, and guesses its depth before writing the lock, as composer-patches does. Contributed by Dave Reid ([#806](https://github.com/Vardot/varbase-patches/issues/806), [#807](https://github.com/Vardot/varbase-patches/pull/807))
- Remove a patch for the Field Validation module on fix: #3634371 Non-canonical (double) casts are deprecated in PHP 8.5 in the legacy Numeric validation rule -- after Field Validation 3.0.1 was released: 3.0.1 carries the fix (the three casts are `(float)` in `validNumberStep()`), so `field_validation--2026-11-19--3634371--mr-34.patch` no longer applies and stopped `composer install`. A site locked to 3.0.0 gets the PHP 8.5 deprecation back until it runs `composer update drupal/field_validation` ([#3634371](https://git.drupalcode.org/project/field_validation/-/work_items/3634371), [#808](https://github.com/Vardot/varbase-patches/issues/808))

## [11.0.63] - 2026-11-26

- Add a patch for the Facets module on fix: #3636641 Index fields cached for the whole request: a facet on a field added later throws No available query types: Varbase recipes add search index fields and facets across several recipes in one install, and Facets caches the index fields for the whole request, so the Varbase Search Base facet fix throws "No available query types were found for facet Tags". `facets--2026-11-26--3636641--mr-421.patch` reads the fields again once before giving up. From upstream MR [!421](https://git.drupalcode.org/project/facets/-/merge_requests/421), unreleased; the patch test project now requires `drupal/facets` ~3.0 ([#3636641](https://git.drupalcode.org/project/facets/-/work_items/3636641), [#803](https://github.com/Vardot/varbase-patches/issues/803))

## [11.0.62] - 2026-11-25

- Change a patch for the Tagify module on fix: #3555084 Exposed filter tag input missing label; add aria-labelledby to Tagify input and propagate to contenteditable -- re-rolled against Tagify 2.0.6: Tagify 2.0.6 changed the select widget code in `js/tagify.js`, so `tagify--2026-10-08--3555084--mr-270.patch` no longer applies and stops `composer install`. `tagify--2026-11-25--3555084--mr-270.patch` is the same MR [!270](https://git.drupalcode.org/project/tagify/-/merge_requests/270) diff with one line of context, so it applies to Tagify 2.0.5 and 2.0.6 with the same result; the fix is still unreleased upstream ([#3555084](https://www.drupal.org/project/tagify/issues/3555084), [#797](https://github.com/Vardot/varbase-patches/issues/797))

## [11.0.61] - 2026-11-25

- Use caret constraints and allow Drupal 11.4 and later and Drupal 12 in Varbase Patches: `vardot/drupal-core-patches` is now `^11.4 || ^12.0`, so Composer picks the `11.4.x`, `11.5.x` or `12.0.x` core-patches line for the installed core; `composer/installers` and `oomphinc/composer-installers-extender` are `^2.0` and `cweagans/composer-patches` is `^1.7 || ^2.0`. A site on Drupal core 11.3 or older stays on 11.0.60 ([#794](https://github.com/Vardot/varbase-patches/issues/794))

## [11.0.60] - 2026-11-24

- Add a patch for the ImageMagick module on Issue #3543548: Use atomic file system actions: while an image style derivative is generated, the ImageMagick toolkit writes it at its final path, so a request in that moment gets the still-empty file as HTTP 200 with 0 bytes and a one-year cache lifetime, and the image stays blank (40 images on 47 pages on a fresh The Rightup site). `imagemagick--2026-11-21--3543548--mr-54.patch` writes to a temporary file and then moves it into place. From upstream MR [!54](https://git.drupalcode.org/project/imagemagick/-/merge_requests/54), rerolled for 4.0.2, unreleased; the patch test project now requires `drupal/imagemagick` ~4.0 ([#3543548](https://www.drupal.org/i/3543548), [#787](https://github.com/Vardot/varbase-patches/issues/787))

## [11.0.59] - 2026-11-20

- Add a patch for the Field Validation module on fix: #3634371 Non-canonical (double) casts are deprecated in PHP 8.5 in the legacy Numeric validation rule: Field Validation 3.0.0 still uses three `(double)` casts in the legacy `NumericFieldValidationRule::valid_number_step()`, deprecated on PHP 8.5; Varbase 11.0.x pulls it through the AI module (AI Validations) and Varbase AI Safety. From upstream MR [!34](https://git.drupalcode.org/project/field_validation/-/merge_requests/34), unreleased; the patch test project now requires `drupal/field_validation` ~3.0 ([#3634371](https://git.drupalcode.org/project/field_validation/-/work_items/3634371), [#767](https://github.com/Vardot/varbase-patches/issues/767))
- Update patches for the Entity Embed module after Entity Embed 8.x-1.8 was released: 8.x-1.8 needs Drupal ^11.3 and moved its hooks into OOP classes, so none of the three patches applied and `composer install` stopped. #3070343 and #2679875 are re-rolled for 1.8.0 as `entity_embed--2026-11-20--3070343--reroll-1.8.0.patch` and `entity_embed--2026-11-20--2679875--reroll-1.8.0.patch`; #3531672 is removed, fixed in 1.8 by MR [!62](https://git.drupalcode.org/project/entity_embed/-/merge_requests/62). The patch test project now requires `drupal/entity_embed` ~1.8. A site locked to 1.7.0 must update `drupal/entity_embed` together with this release ([#3070343](https://www.drupal.org/project/entity_embed/issues/3070343), [#2679875](https://www.drupal.org/project/entity_embed/issues/2679875), [#3531672](https://www.drupal.org/project/entity_embed/issues/3531672), [#776](https://github.com/Vardot/varbase-patches/issues/776))
- Add a patch for the Drupal Canvas module on fix: #3592058 Cron crashed on trashed entities: once a Canvas page is in Trash, every cron run fails with `Call to a member function hasTranslation() on null` in core's `PathAliasConstraintValidator`, because Trash hides the page's default revision but `Inventory::pastRevisionItems()` still lists its older revisions for the Canvas health check; the `Error` also stops every later `hook_cron()`, the Trash purge included, so the site never recovers. `canvas--2026-11-20--3592058--mr-1809.patch` skips entities with no default revision in entity query results, as `forwardRevisionItems()` already does. From upstream MR [!1809](https://git.drupalcode.org/project/canvas/-/merge_requests/1809), unreleased ([#3592058](https://git.drupalcode.org/project/canvas/-/work_items/3592058), [#781](https://github.com/Vardot/varbase-patches/issues/781))

## [11.0.58] - 2026-11-19

- Add a patch for the Social API module on fix: #3593752 Deprecated function: Drupal\social_api\AuthManager\OAuth2Manager::__construct(): Implicitly marking parameter $request as nullable is deprecated, the explicit nullable type must be used instead in include() (line 576 of vendor/composer/ClassLoader.php): Social API 4.1.0-beta1, the latest release, still declares `Request $request = NULL` in `OAuth2Manager::__construct()`, implicitly nullable and deprecated since PHP 8.4; Varbase 11 pulls it through Social Auth. Wires the existing `social_api--2026-07-17--3593752--mr-17.patch` (upstream MR [!17](https://git.drupalcode.org/project/social_api/-/merge_requests/17)) already used on `10.1.x` ([#3593752](https://www.drupal.org/i/3593752), [#763](https://github.com/Vardot/varbase-patches/issues/763))
- Change a patch for the Drupal Canvas module on fix: #3591751 Compile JSX server-side for AI-created/edited code components (fixes [object Object]) -- re-rolled against Canvas 1.13.0: Canvas 1.13.0 moved the `compiledJs` line in `EditComponentJs.php` inside an `if ($component instanceof JavaScriptComponent)` block, so `canvas--2026-07-10--3591751--mr-1315.patch` no longer applies and stops `composer install`; `canvas--2026-11-19--3591751--mr-1315.patch` re-rolls that hunk, the rest of MR [!1315](https://git.drupalcode.org/project/canvas/-/merge_requests/1315) is unchanged and still unmerged upstream. The new file does not apply to Canvas 1.12.x, so a site locked to 1.12.x updates `drupal/canvas` to 1.13.0 together with this release ([#3591751](https://git.drupalcode.org/project/canvas/-/work_items/3591751), [#758](https://github.com/Vardot/varbase-patches/issues/758))

## [11.0.57] - 2026-11-18

- Remove all patches for the Embed module after Embed 8.x-1.11 was released - obsolete and no longer applying to the released code: 8.x-1.11 and 8.x-1.12 already carry the PSR-4 namespace fix for `EmbedCKEditor5PluginBase`, so `embed--2025-06-30--3517882--mr-26.patch` no longer applies forward and stops `composer install`. A site locked to 8.x-1.10 gets the bug back until it runs `composer update drupal/embed` ([#3517882](https://www.drupal.org/project/embed/issues/3517882), [#749](https://github.com/Vardot/varbase-patches/issues/749))

## [11.0.56] - 2026-11-18

- Add a patch for the Webform Views Integration module on task: #3578380 Fix "null as array offset" deprecation in WebformSubmissionViewsData::getViewsData(): Webform Views Integration 8.x-5.6 uses a `null` foreign table as an array offset on PHP 8.5 when an entity type has no base or data table; from upstream MR [!42](https://git.drupalcode.org/project/webform_views/-/merge_requests/42), unreleased; the patch test project now requires `drupal/webform_views` ~5 ([#3578380](https://www.drupal.org/i/3578380), [#740](https://github.com/Vardot/varbase-patches/issues/740))

## [11.0.55] - 2026-11-18

- Add a patch for the Webform module on fix: #3590360 Make tests pass on PHP 8.5: Webform 6.3.1's `WebformHtmlEditor::processTextFormat()` uses a `null` default format as an array offset on PHP 8.5; from the merged 6.3.x commit [34bfb9cc](https://git.drupalcode.org/project/webform/-/commit/34bfb9cc1e3b2ec11d72733b708604055521d0ca), unreleased, drop once Webform 6.3.2 ships; the patch test project now requires `drupal/webform` ~6.3.0 ([#3590360](https://www.drupal.org/project/webform/issues/3590360), [#712](https://github.com/Vardot/varbase-patches/issues/712))
- Add a patch for the Easy Email module on fix: #3611615 Non-canonical cast (boolean) in EmailAttachmentEvaluator is deprecated in PHP 8.4: Easy Email 3.0.10 still uses the `(boolean)` cast in `EmailAttachmentEvaluator`, deprecated on PHP 8.5; from upstream MR [!69](https://git.drupalcode.org/project/easy_email/-/merge_requests/69); the patch test project now requires `drupal/easy_email` ~3 ([#3611615](https://git.drupalcode.org/project/easy_email/-/work_items/3611615), [#710](https://github.com/Vardot/varbase-patches/issues/710))
- Add a patch for the AI (Artificial Intelligence) module on fix: #3586873 PHP 8.5: AiAssistantForm uses a NULL entity ID as an array offset when adding an assistant: AI 1.5.2's `AiAssistantForm` uses a new assistant's `null` id as an array offset on PHP 8.5 at `/admin/config/ai/ai-assistant/add`; from upstream MR [!2204](https://git.drupalcode.org/project/ai/-/merge_requests/2204) ([#3586873](https://git.drupalcode.org/project/ai/-/work_items/3586873), [#709](https://github.com/Vardot/varbase-patches/issues/709))
- Add a patch for The Gin Admin theme on fix: #3583491 Using null as an array offset is deprecated error on admin/content and admin/people: Gin 5.0.16's `views-view-field--status.html.twig` passes a `null` langcode to `hasTranslation()`, a `null` array offset on PHP 8.5 on `/admin/dashboard`; from upstream MR [!785](https://git.drupalcode.org/project/gin/-/merge_requests/785) ([#3583491](https://git.drupalcode.org/project/gin/-/work_items/3583491), [#707](https://github.com/Vardot/varbase-patches/issues/707))

## [11.0.54] - 2026-11-17

- Drop `ReflectionProperty::setAccessible()` from the Composer plugin: it has had no effect since PHP 8.1 and is deprecated in PHP 8.5, where every `composer install` printed a deprecation notice from `VarbasePatchesPlugin.php`; same behaviour on every supported PHP ([#699](https://github.com/Vardot/varbase-patches/issues/699))

## [11.0.53] - 2026-11-10

- Add a patch for the Canvas module on fix: #3553957 Unable to use Ajax submission for a Webform block inside another component's slot: Twig wraps a `FormAjaxException` thrown by a webform in a Canvas slot in a `RuntimeError`, and Canvas 1.12.0 swallows it, so an AJAX submit shows "Oops, something went wrong" instead of the form's validation. `canvas--2026-11-10--3553957--3591989.patch` combines upstream MR [!701](https://git.drupalcode.org/project/canvas/-/merge_requests/701) (walking the whole exception chain, not one level) with MR [!1558](https://git.drupalcode.org/project/canvas/-/merge_requests/1558) from [#3591989](https://www.drupal.org/project/canvas/issues/3591989), which also lets `BrokenPostRequestException` through, in `RenderSafeComponentContainer`, `ComponentTreeItemList` and `Component`; runtime only, drop once both land ([#3553957](https://git.drupalcode.org/project/canvas/-/work_items/3553957), [#693](https://github.com/Vardot/varbase-patches/issues/693))
- Remove a patch for the Shield module on fix: #3562392 PHP 8.4 - Implicit nullable parameters for Shield -- after Shield 8.x-1.9 was released: 8.x-1.9, 8.x-1.10 and 8.x-1.11 already carry the explicit `?KeyPluginManager` constructor argument, so `shield--2025-12-10--3562392--mr-30.patch` no longer applies forward and would stop `composer install`; the patch file stays on the `patches` branch for existing pins. A site locked to 8.x-1.8 gets the PHP 8.4 deprecation back until it runs `composer update drupal/shield` ([#3562392](https://www.drupal.org/project/shield/issues/3562392), [#688](https://github.com/Vardot/varbase-patches/issues/688))

## [11.0.52] - 2026-10-14

- Remove a patch for the CKEditor 5 Premium Features module on fix: #3629880 Premium plugins fail to load on Drupal 11.4.9: the CDN path uses core's 47.6.3-drupal.1 version -- after CKEditor 5 Premium Features 1.8.6 was released: 1.8.6 contains the upstream fix (MR [!52](https://git.drupalcode.org/project/ckeditor5_premium_features/-/merge_requests/52)) in full, so `ckeditor5_premium_features--2026-10-10--3629880--mr-52.patch` no longer applies forward and would stop `composer install`; the patch file stays on the `patches` branch for existing pins. A site locked to 1.8.5 has the bug again until it runs `composer update drupal/ckeditor5_premium_features` ([#3629880](https://www.drupal.org/project/ckeditor5_premium_features/issues/3629880), [#683](https://github.com/Vardot/varbase-patches/issues/683))

## [11.0.51] - 2026-10-13

- Remove a patch for the Trash module on fix: #3624638 Get "The "facets_facet" entity type does not exist" when using trash -- after Trash 3.1.1 was released: 3.1.1 contains the upstream fix (MR [!157](https://git.drupalcode.org/project/trash/-/merge_requests/157)) in full, so `trash--2026-10-10--3624638--mr-157.patch` no longer applies forward and would stop `composer install`; the patch file stays on the `patches` branch for existing pins. A site locked to Trash 3.1.0 has the bug again until it runs `composer update drupal/trash` ([#3624638](https://www.drupal.org/project/trash/issues/3624638), [#680](https://github.com/Vardot/varbase-patches/issues/680))

## [11.0.50] - 2026-10-10

- Add a patch for the Trash module on fix: #3624638 Get "The "facets_facet" entity type does not exist" when using trash -- from upstream MR [!157](https://git.drupalcode.org/project/trash/-/merge_requests/157): Trash 3.1.0 decorates `entity_type.manager`, which moves its plugin cache clear after Canvas's block manager, so during a module install Canvas rebuilds its components and Views data before the new module's entity types are known, and core skips that module's optional views (on Varbase 11, AI Context's `views.view.ai_context_usage`, so `/admin/config/ai/context/items` fails with `RouteNotFoundException`); the patch clears entity types first. Applies to Trash 3.1.0, not 3.0.x, so a site locked to Trash 3.0.x must update Trash with this release; the patch test project now requires `drupal/trash` ~3.1 ([#3624638](https://www.drupal.org/project/trash/issues/3624638), [#676](https://github.com/Vardot/varbase-patches/issues/676))

## [11.0.49] - 2026-10-10

- Add a patch for the CKEditor 5 Premium Features module on fix: #3629880 Premium plugins fail to load on Drupal 11.4.9: the CDN path uses core's 47.6.3-drupal.1 version -- from upstream MR [!52](https://git.drupalcode.org/project/ckeditor5_premium_features/-/merge_requests/52): Drupal core 11.4.9 versions the ckeditor5 library `47.6.3-drupal.1`, and 1.8.5 builds its CDN URLs from that string, which 404, so the premium plugins fail to load; the patch strips the suffix before the version mapping. Applies to 1.8.4 and 1.8.5 ([#3629880](https://www.drupal.org/project/ckeditor5_premium_features/issues/3629880), [#670](https://github.com/Vardot/varbase-patches/issues/670))

## [11.0.48] - 2026-10-08

- Change a patch for the Tagify module on fix: #3555084 Exposed filter tag input missing label; add aria-labelledby to Tagify input and propagate to contenteditable -- re-rolled against Tagify 2.0.4, from upstream MR [!270](https://git.drupalcode.org/project/tagify/-/merge_requests/270) on the 2.0.x branch, which ports MR !177 unchanged: the 2026-07-28 file applies only to Tagify 1.2.54, and a fresh Drupal CMS 2.2.3 site requires `drupal/tagify` ^2.0.4, so every `composer install` that resolves Tagify 2 with these patches aborts with `No available patcher was able to apply patch`; the patch test project now requires `drupal/tagify` ~2 instead of `drupal/drupal_cms_admin_ui`, which pinned Tagify 1 ([#3555084](https://www.drupal.org/project/tagify/issues/3555084), [#658](https://github.com/Vardot/varbase-patches/issues/658))

## [11.0.47] - 2026-09-24

- Remove a patch for the Drupal CMS Helper module on fix: #3573589 Activate Full Content view mode for all new content types -- `drupal/drupal_cms_helper` installs as `dev-2.x`, a moving branch, and a 2.x commit rewrote the code around both hunks, so the patch stopped applying and every Drupal CMS build failed at `composer require` ([#656](https://github.com/Vardot/varbase-patches/issues/656))

## [11.0.46] - 2026-09-16

- Remove all patches for the php-css-lint library - obsolete, `src/CssLint/Linter.php` was rewritten upstream and the patched constructor no longer exists in php-css-lint v7.2.0 ([#644](https://github.com/Vardot/varbase-patches/issues/644))

## [11.0.45] - 2026-09-16

- Remove a patch for the Schemata module on fix: #3523349 PHP 8.4: Implicitly nullable parameter declarations deprecated (fixed upstream, released in schemata 8.x-1.1) ([#3523349](https://www.drupal.org/project/schemata/issues/3523349), [#635](https://github.com/Vardot/varbase-patches/issues/635))

## [11.0.44] - 2026-09-12

- Remove a patch for the Drupal Canvas module on feat: #3567225 Allow per-node override of Content Template via checkbox in node selector -- `drupal/canvas_override` 1.0.x no longer needs it: it ships a gated copy of Canvas's `ComponentTreeLoader` (`canvas-compat/ComponentTreeLoader.php`, Canvas's file with `final` removed and the constructor properties made `protected`), loaded under Canvas's own class name by a prepended autoloader registered from the package's Composer `autoload.files` entry, and used only while the installed Canvas still declares that class `final`; verified in a browser on plain Drupal 11.4.6 and on Varbase 11 with Varbase Starter, both on unpatched canvas 1.11.0. Removing it also ends the per-Canvas-release re-roll this patch has needed since Canvas 1.4.0 ([#3567225](https://git.drupalcode.org/project/canvas/-/work_items/3567225), [#3621557](https://www.drupal.org/project/canvas_override/issues/3621557), [#631](https://github.com/Vardot/varbase-patches/issues/631))

## [11.0.43] - 2026-09-08

- Change a patch for the Drupal Canvas module on fix: #3560889 JsComponent crash renders Canvas Editor unusable when Image Props have relative example URLs -- re-rolled against Canvas 1.11.0, which restructured `validateExampleUrl()` around a new `EXAMPLE_URL_ALLOW_LIST` constant, so the 2026-07-26 file no longer applies and every `composer install` resolving canvas 1.11.0 aborts with `No available patcher was able to apply patch`; the re-roll also guards `rewriteExampleUrl()` so a root-relative managed file is passed through instead of being rewritten into the canvas module folder ([#3560889](https://git.drupalcode.org/project/canvas/-/work_items/3560889), [#626](https://github.com/Vardot/varbase-patches/issues/626))

## [11.0.42] - 2026-09-02

- Remove a patch for the Drupal Canvas module on feat: #3585221 Fall back to active version when stored component version is not available -- the upstream MR !927 has been open and unmerged since 2026-04-16, and the patch silently converted a dangling `component_version` into a fallback instead of surfacing it, making Varbase and plain Drupal CMS behave differently on the same content ([#3585221](https://git.drupalcode.org/project/canvas/-/work_items/3585221), [#622](https://github.com/Vardot/varbase-patches/issues/622))

## [11.0.41] - 2026-09-02

- Remove a patch for the Drupal Canvas module on feat: #3584713 Add Allow Edit Global Regions permission to restrict editing of global page regions -- the `edit canvas global regions` permission is not upstream, so it existed only where varbase-patches is applied; paired with removing the `site_admin` grant in `varbase_content_base` ([#3620408](https://www.drupal.org/project/varbase_content_base/issues/3620408)) ([#3584713](https://git.drupalcode.org/project/canvas/-/work_items/3584713), [#620](https://github.com/Vardot/varbase-patches/issues/620))

- Add a patch for the Canvas Icon Picker module on fix: #3619785 Icon changes are silently discarded when the prop has no allowed icon ids -- carried only until canvas_icon_picker 1.0.4 is released ([#3619785](https://www.drupal.org/project/canvas_icon_picker/issues/3619785))

## [11.0.40] - 2026-08-28

- Add a patch for the Canvas Icon Picker module on fix: #3619510 The icon picker is silently ignored on a prop that also declares an enum -- the merged 1.0.3 to 1.0.x fix, carried only until canvas_icon_picker 1.0.4 is released ([#3619510](https://www.drupal.org/project/canvas_icon_picker/issues/3619510))

## [11.0.39] - 2026-08-19

- Remove a patch for the Drimage Improved module on fix: #3587334 Missing response and return handling in DrimageSubscriber image delivery (fixed upstream, released in drimage_improved 1.0.10) ([#3587334](https://www.drupal.org/project/drimage_improved/issues/3587334))

## [11.0.38] - 2026-08-16

- Remove a patch for the AI Context module on fix: #3586336 Remove the Drupal Canvas patch from the package -- after ai_context 1.0.0-beta4 was released, which already ships without `extra.patches` and without `patches/canvas-3575644-string-long-regex-ai-context-item.patch`, so the patch can no longer apply and aborts every build with `composer-exit-on-patch-failure` ([#3586336](https://git.drupalcode.org/project/ai_context/-/work_items/3586336))

## [11.0.37] - 2026-08-14

- Remove a patch for the Drupal Entity API module on fix: #3532309 Fix Deprecation notice from DeleteAction class causes errors in ECA module (committed upstream, released in entity 8.x-1.7)

## [11.0.36] - 2026-08-13

- Change a patch for the Drupal Canvas module on feat: #3584713 Add Allow Edit Global Regions permission to restrict editing of global page regions -- re-rolled against Canvas 1.10.1 (the 2026-06-09 file no longer applies once a project resolves canvas 1.10.1) ([#3584713](https://git.drupalcode.org/project/canvas/-/work_items/3584713))

- Remove a patch for the Drupal Canvas module on fix: #3591876 Canvas AI: page builder discards the whole build when the LLM names a region that does not exist (fixed upstream, released in canvas 1.10.1) ([#3591876](https://git.drupalcode.org/project/canvas/-/work_items/3591876))

- Change a patch for the Drupal Canvas module on feat: #3567225 Allow per-node override of Content Template via checkbox in node selector -- minimal re-roll against Canvas 1.10.0, replacing the full 11-file MR !948 re-roll with a 1-file patch limited to the `ComponentTreeLoader` extension point Canvas Override actually depends on ([#3567225](https://git.drupalcode.org/project/canvas/-/work_items/3567225))

## [11.0.34] - 2026-07-30

- Change a patch for the Drupal Canvas module on feat: #3567225 Allow per-node override of Content Template via checkbox in node selector -- re-rolled to add the tolerance guard in `CanvasConfigUpdater::blockComponentInstanceId()`, without which canvas 1.9.0 aborts a site template install with `UnexpectedValueException: Missing component source` when a recipe installs a content template before the Component entities its tree references exist ([#3567225](https://git.drupalcode.org/project/canvas/-/work_items/3567225))

## [11.0.33] - 2026-07-30

- Change a patch for the Drupal Canvas module on feat: #3567225 Allow per-node override of Content Template via checkbox in node selector -- re-rolled against canvas 1.9.0 (canvas 1.8.0's patch failed to apply once a fresh `composer update` resolves canvas 1.9.0) ([#3567225](https://git.drupalcode.org/project/canvas/-/work_items/3567225))

## [11.0.32] - 2026-07-28

- Add a patch for the Tagify module on fix: #3555084 Exposed filter tag input missing label; add aria-labelledby to Tagify input and propagate to contenteditable -- re-rolled against tagify 1.2.53 (credits MR !177 by Ethan Teague) ([#3555084](https://git.drupalcode.org/project/tagify/-/work_items/3555084))

## [11.0.31] - 2026-07-26

- Add a patch for the Drupal Canvas module on fix: #3560889 JsComponent crash renders Canvas Editor unusable when Image Props have relative example URLs ([#3560889](https://git.drupalcode.org/project/canvas/-/work_items/3560889))

- Add a patch for the Drupal Canvas module on fix: #3591751 Compile on serve when a code component's compiled JS is empty ([#3591751](https://git.drupalcode.org/project/canvas/-/work_items/3591751))

- Add a patch for the Drupal Canvas module on fix: #3591876 Canvas AI: page builder discards the whole build when the LLM names a region that does not exist ([#3591876](https://git.drupalcode.org/project/canvas/-/work_items/3591876))

## [11.0.30] - 2026-07-26

- Remove all patches for the CTools (Chaos Tool Suite) module on fix: #3492432 PHP 8.4 nullable types in MaskContentEntityStorage::doLoadMultiple() and fix: #3572317 ctools_views schema alter missing requiredKey for views_block mapping keys causes validation errors in Drupal Canvas (both fixed upstream, released in ctools 4.1.1) (#552)

## [11.0.29] - 2026-07-22

- Remove a patch for the AI (Artificial Intelligence) module on fix: #3586589 Do not assume action definitions have a type when deriving action plugin functions (fixed upstream, released in drupal/ai 1.4.5) (#549)

## [11.0.28] - 2026-07-20

- Remove a patch for the CKEditor Media Resize module on chore: #3607786 Add Drupal Core ~11.4.0 support in the CKEditor Media Resize module on the 1.1.x branch -- no longer needed, `drupal/varbase_editor_base` (1.0.0-beta3) now requires the `vardot/ckeditor_media_resize` fork (`~2.0.0`), which carries Drupal core ~11.4.0 support natively and `replace`s `drupal/ckeditor_media_resize`

## [11.0.27] - 2026-07-20

- Fix the allow-list surviving a broken third-party dependency patch on fresh builds - stop caching a negative cweagans/composer-patches version detection, and document the lock-less bootstrap window with its `patches.lock.json` bridge in the README and AGENTS.md (#541)
- Add a patch for the AI Context module on fix: #3586336 Remove the Drupal Canvas patch from the package (#544)

## [11.0.26] - 2026-07-16

- Add a patch for the CKEditor Media Resize module on chore: #3607786 Add Drupal Core ~11.4.0 support in the CKEditor Media Resize module on the 1.1.x branch (#533)

## [11.0.25] - 2026-07-16

- Remove a patch for the AI Provider amazee.ai module on fix: #3586236 Do not abort recipe apply when amazee.ai trial provisioning fails (fixed upstream in 1.3.3) (#522)

## [11.0.24] - 2026-07-14

- Add a patch for the AI (Artificial Intelligence) module on fix: #3586589 Do not assume action definitions have a type when deriving action plugin functions

## [11.0.23] - 2026-07-13

- Add a patch for the AI Provider amazee.ai module on fix: #3586236 Do not abort recipe apply when amazee.ai trial provisioning fails (#499)
- ci: Add a GitHub Actions patches test — installs Drupal and the modules this branch patches from `tests/test.composer.json`, asserts Composer Patches (v1 and v2) applies every Varbase patch, and checks that every patch file still exists

## [11.0.21] - 2026-07-10

- Change a patch for the Drupal Canvas module on fix: #3591751 Compile JSX server-side for AI-created/edited code components (fixes [object Object]) -- re-rolled against Canvas 1.8.0 (#478)
- Change a patch for the Drupal Canvas module on feat: #3567225 Allow per-node override of Content Template via checkbox in node selector -- re-rolled against Canvas 1.8.0 (#477)
- docs: lock the patch issue/PR title standard in the agent docs (#480)

## [11.0.20] - 2026-07-06

- Add a patch for the Redirect module on Drupal 11.4 compatibility for RedirectPathProcessorManager (#3607821) (#420)
- docs: Add the contribution workflow to the varbase-patches agent (#422)
- Revert "Add a patch for the Redirect module on Drupal 11.4 compat: PathProcessorManager::addInbound() removed (constructor-injected autowired path processors), applied after Issue #2879648 mr-109"
- Add a patch for the Redirect module on Drupal 11.4 compat: PathProcessorManager::addInbound() removed (constructor-injected autowired path processors), applied after Issue #2879648 mr-109
- docs: Add CHANGELOG.md for the 11.0.x branch (#432)
- fix: #446 Remove the openapi_jsonapi #3539722 patch on 11.0.x (fixed upstream in 3.x) (#447)
- fix: add the eca_helper #3608313 patch on the 11.0.x branch (same patch file as 10.1.x) (#454)
- fix: Point the redirect patch at #2879648 MR!202 and drop the superseded #3607821 patch (Drupal 11.4 RedirectPathProcessorManager)
- Change a patch for the Rabbit Hole module for Fix Return value must be of type bool fatal error (#3419073) — for Varbase 11.0.x (#465)

## [11.0.19] - 2026-06-30

- fix: #3607044 Chat: requests rejected when the conversation ends with a non-user (assistant/system) message (#414)
- fix: #3586043 Array to string conversion in Token::doReplace() when a dynamical token value is an array (applyTokens) (#413)
- fix: #3591751 Compile JSX server-side for AI-created/edited code components (fixes [object Object]) (#415)
- docs: document drupal-core-patches and update the patch-ignore guidance (#409)

## [11.0.18] - 2026-06-28

- Change a patch for the Drupal Canvas module on feat: #3567225 Allow per-node override of Content Template via checkbox in node selector #404
- fix: remove non-applying canvas patch (#3591716 mr-1285) — base blob drifted in canvas dev
- docs: document the smart core-patching workflow in AGENTS.md/CLAUDE.md

## [11.0.17] - 2026-06-28

- docs: PR/MR template with Checkpoints (no UX/UI line)
- fix: [11.0.x] apply vardot/drupal-core-patches by default (allowed-dependency-patches) (#394)
- task: require vardot/drupal-core-patches (~11 || ~12); move drupal/core patches out (#387)

## [11.0.16] - 2026-06-25

- Removed all patches for the Paragraphs module #385
- Remove a patch for the Layout Library module on chore: #3562479 PHP 8.4 - Implicit nullable SectionStorageInterface parameter #384

## [11.0.15] - 2026-06-23

- Add a patch for Drupal Canvas on fix(ui): #3591716 boolean props auto-enable when another prop is changed #383

## [11.0.14] - 2026-06-17

- Remove a patch for the Layout Builder Component Attributes module on fix: #3498301 PHP 8.4 Deprecation Notices #382

## [11.0.13] - 2026-06-17

- Remove a patch for the Drupal Canvas module on fix: #3563139 Strip JSON Schema draft-04 id keyword from prop schemas to prevent Ajv strict-mode crash on blur #381
- Remove a patch for the Drupal Canvas module on fix(Redux-integrated field widgets): #3591651 Misaligned select options in right side panel of canvas editor #380

## [11.0.12] - 2026-06-14

- Change a patch for the Content locking (anti-concurrent editing) module fix: #3544019 Form Actions Stay Cached and Disabled After Breaking Lock in Gin Admin Theme #378
- Remove a patch for the Content Lock module in fix: #3568535 SQLSTATE[42S02]: Base table or view not found: 1146 Table 'db.sessions' doesn't exist  #379

## [11.0.11] - 2026-06-14

- Add a patch for the Drupal Canvas module on fix(Redux-integrated field widgets): #3591651 Misaligned select options in right side panel of canvas editor  #377

## [11.0.10] - 2026-06-09

- Change a patch for the Drupal Canvas module on feat: #3584713 Add Allow Edit Global Regions permission to restrict editing of global page regions #376
- Remove a patch for the Drupal Canvas module on fix(Component sources): #3591624 Block validation is broken for any block without a default value for label_display #375

## [11.0.9] - 2026-06-07

- Change a patch for the Inline Entity Form on Issue #2913571: Add a setting to enable/disable inline editing for existing entities #374
- Add a patch for the Drupal Canvas module on fix(Component sources): #3591624 Block validation is broken for any block without a default value for label_display #373
- Change a patch for Drupal Canvas on fix: #3563139 Strip JSON Schema draft-04 id keyword from prop schemas to prevent Ajv strict-mode crash on blur #372
- Change a patch for the Drupal Canvas module on feat: #3584713 Add Allow Edit Global Regions permission to restrict editing of global page regions #371
- Change a patch for the Drupal Canvas module on feat: #3567225 Allow per-node override of Content Template via checkbox in node selector #370

## [11.0.8] - 2026-05-29

- Remove a patch for the Easy Encryption module on fix: #3589914 Remove global _custom_access registration from Easy Encryption admin access checker  #369

## [11.0.7] - 2026-05-19

- Add a patch for The Gin Admin theme on fix: #3590827 Sticky form actions appear on node revision revert/delete confirm forms (incomplete exclusion pattern) #367

## [11.0.6] - 2026-05-14

- Issue #366: Ship in-repo AI agent + skills for varbase-patches (Claude / AGENTS.md / CLAUDE.md)
- Issue #365: Rename docs/index.md to docs/README.md and refresh docs landing for branch 11.0.x

## [11.0.5] - 2026-05-13

- Add a patch on the Easy Encryption module on fix: #3589914 Remove global _custom_access registration from Easy Encryption admin access checker #364

## [11.0.4] - 2026-05-11

- Issue #363: Drop the extra.plugin-modifies-downloads and extra.plugin-modifies-install-path flags from composer.json. Those promote the plugin to early activation, which makes Composer's autoloader require() drupal/core's includes/bootstrap.inc before drupal/core has been extracted on a fresh composer create-project, causing "Plugin initialization failed ... Failed to open stream" and "Install of vardot/varbase-patches failed". The plugin's late-activation path (POST_PACKAGE_INSTALL of self, with reflection-driven lock rewrite for v2 and patch-map rebuild for v1) already covers the in-flight re-resolve, so the early-load flags are unnecessary.
- add missing Composer dependencies required for Varbase project installation #363
- Issue #363: Move the autoload block in composer.json so it sits immediately after the require block, before extra. JSON-equivalent change; the file still parses identically.
- Issue #363: Reformat composer.json patch entries to two indented lines (description on its own line, URL on the next) for readability, matching the long-standing layout used in older releases. JSON-equivalent change; the file still parses identically.
- Issue #363: Support cweagans/composer-patches ~1.7.0 || ~2.0 and drop the static version field from composer.json. The plugin now detects the installed cweagans version at runtime: on v2 it keeps the existing FilteredDependencies + patches.lock.json rewrite path; on v1 it rebuilds cweagans v1's in-memory patches map from composer.lock (applying allowed-dependency-patches, ignore-dependency-patches wildcards, and patches-ignore) and sets it via reflection before postInstall runs. Composer commands varbase-patches:cleanup:patches and :cleanup:patches-file work on both versions. The static "version" field is removed; the package version is now derived from the git branch/tag.
- Issue #363: Document the patches-ignore handling for Varbase Patches in README.md and docs/configuration.md. Mirrors the upstream Varbase docs layout (https://docs.varbase.vardot.com/developers/varbase-patches), shows the v1-style description-keyed schema and the equivalent flat-array schema. URL string is what matches; description is informational.
- Issue #363: Clean up README.md commands section. Restore the "List of needed patches for Varbase used packages with Composer Patches." tagline. Replace the cramped commands table with a readable, default-markdown layout (Name / Aliases / Description bullet lists plus invocation code blocks). Add a Filename convention example. No GitBook syntax.
- Issue #363: Add Composer commands varbase-patches:cleanup:patches and varbase-patches:cleanup:patches-file (aliases var-ccup and var-ccupf) to convert merge-request URLs to local timestamped patch files. Replaces the equivalent Drush commands previously shipped in varbase_core. Adds docs/ and rewrites README.md.
- Issue #362: Convert varbase-patches into a Composer plugin to add wildcard ignore-dependency-patches, allowed-dependency-patches allowlist, and patches-ignore (v1-style) support over cweagans/composer-patches v2.

## [11.0.3] - 2026-05-07

- Change a patch for the Drupal Canvas module on feat: #3567225 Allow per-node override of Content Template via checkbox in node selector -- After Canvas 1.4.0 was released #361

## [11.0.2] - 2026-05-03

- Add a patch for the Drupal Canvas module on fix: #3563139 Strip JSON Schema draft-04 id keyword from prop schemas to prevent Ajv strict-mode crash on blur #360

## [11.0.1] - 2026-04-28

- Initial tracked release on the `11.0.x` branch.