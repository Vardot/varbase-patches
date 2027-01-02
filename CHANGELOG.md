# Changelog — Vardot/varbase-patches (`9.2.x`)

All notable changes on the `9.2.x` branch of [`Vardot/varbase-patches`](https://github.com/Vardot/varbase-patches), newest first.
Each release lists the commits — merged pull requests and the drupal.org issues they reference — since the previous release.
`#N` links to the pull request; 7-digit `#NNNNNNN` refs are drupal.org issues. Generated from git history.

## [Unreleased]

- Add a patch for the Schema.org Metatag module on Issue #3602680: Automated Drupal 12 compatibility fixes for schema_metatag 3.0.x-dev -- allow Drupal 12 in the info files: Drupal 12 refuses to install the modules of Schema.org Metatag 3.1.1, whose info files stop at `^11`. `schema_metatag--2027-01-02--3602680--mr-146-info-files.patch` adds `^12` to the 25 info files ([#3602680](https://www.drupal.org/i/3602680), [MR !146](https://git.drupalcode.org/project/schema_metatag/-/merge_requests/146), [#1413](https://github.com/Vardot/varbase-patches/issues/1413))
- Remove a patch for the Editoria11y module on Issue #3625548: TypeError in the dialog:aftercreate listener when the checker panel is not on the page (setting 'zIndex'): included upstream in Editoria11y 3.0.18, whose new dialog code no longer touches the checker panel. The patch file stays on the `patches` branch ([#3625548](https://git.drupalcode.org/project/editoria11y/-/work_items/3625548), [#1399](https://github.com/Vardot/varbase-patches/issues/1399))
- Remove a patch for the Schema.org Metatag module on Issue #3602680: Automated Drupal 12 compatibility fixes for schema_metatag 3.0.x-dev: included upstream in Schema.org Metatag 3.1.1 ([#3633606](https://git.drupalcode.org/project/schema_metatag/-/work_items/3633606)). The patch file stays on the `patches` branch ([#3602680](https://www.drupal.org/i/3602680), [#1388](https://github.com/Vardot/varbase-patches/issues/1388))
- Remove a patch for the Views Bulk Operations (VBO) module on Issue #3624972: Convert unsupported service lazy loading: included upstream in Views Bulk Operations (VBO) 4.4.12. The patch file stays on the `patches` branch ([#3624972](https://www.drupal.org/i/3624972), [#1376](https://github.com/Vardot/varbase-patches/issues/1376))
- Remove a patch for the CKEditor Anchor Link module on Issue #3639592: CKEditor 5 does not start on Drupal 12: the plugin loads before the DLL shim: CKEditor Anchor Link 3.1.1 loads the shim before its plugin itself, and `anchor_link--2026-12-23--3639592--mr-42.patch` no longer applies to it. The patch file stays on the `patches` branch ([#3639592](https://git.drupalcode.org/project/anchor_link/-/work_items/3639592), [#3639595](https://git.drupalcode.org/project/anchor_link/-/work_items/3639595), [#1370](https://github.com/Vardot/varbase-patches/issues/1370))
- Change a patch for the Editoria11y module on Issue #3625548: TypeError in the dialog:aftercreate listener when the checker panel is not on the page (setting 'zIndex') -- guard on the style of the panel element: the first patch guarded on `Drupal.Ed11y.UI.panelElement`, an empty object until the checker draws its panel, so the error stayed. Upstream MR !118 now guards on `panelElement?.style`. `editoria11y--2026-12-23--3625548--mr-118-panel-style.patch` replaces `editoria11y--2026-12-23--3625548--mr-118.patch`, which stays on the `patches` branch ([#3625548](https://git.drupalcode.org/project/editoria11y/-/work_items/3625548), [#1349](https://github.com/Vardot/varbase-patches/issues/1349))
- Add a patch for the Moderation Sidebar module on Issue #3535151: The Translate panel returns a 500 on Drupal 12: Request::get() was removed in Symfony 8: on Drupal 12 the Translate panel of Moderation Sidebar returns a 500, `ModerationSidebarController::getBackButton()` calls `Request::get()`, which Symfony 8 removed. Upstream MR !32 reads `latest` from the request bags ([#3535151](https://git.drupalcode.org/project/moderation_sidebar/-/work_items/3535151), [MR !32](https://git.drupalcode.org/project/moderation_sidebar/-/merge_requests/32), [#1346](https://github.com/Vardot/varbase-patches/issues/1346))
- Add a patch for the Editoria11y module on Issue #3625548: TypeError in the dialog:aftercreate listener when the checker panel is not on the page (setting 'zIndex'): Editoria11y 3.0.17 throws `Cannot set properties of undefined (setting 'zIndex')` when a Drupal dialog opens on a page where the checker has not drawn its panel, such as the Media Library dialog on a node add form. Upstream MR !118 sets the z-index only when the panel exists; the test project requires `drupal/editoria11y` `~3.0` ([#3625548](https://git.drupalcode.org/project/editoria11y/-/work_items/3625548), [MR !118](https://git.drupalcode.org/project/editoria11y/-/merge_requests/118), [#1342](https://github.com/Vardot/varbase-patches/issues/1342))
- Add a patch for the Webform module on Issue #3603992: Make Drupal 12 compatible while keeping Drupal 10 compatible -- the original property of a saved user: on Drupal 12, `_webform_clear_webform_submission_list_cache_tag()` of Webform 6.3.2 still reads `$entity->original` of a saved user, which Drupal 12 removed, so the submission list cache tags of a role taken from a user are not cleared. The `webform.module` hunk of upstream MR !972 reads `getOriginal()` where the entity has it ([#3603992](https://www.drupal.org/i/3603992), [MR !972](https://git.drupalcode.org/project/webform/-/merge_requests/972), [#1337](https://github.com/Vardot/varbase-patches/issues/1337))
- Add a patch for the Consumers module on Issue #3610997: Consumer::preSave() reads the deprecated original property: on Drupal 12, `Consumer::preSave()` of Consumers 1.24.0 still reads `$this->original`, which Drupal 12 removed, so every save of the default consumer is treated as a newly made default. Upstream MR !35 reads `getOriginal()` where the entity has it ([#3610997](https://git.drupalcode.org/project/consumers/-/work_items/3610997), [MR !35](https://git.drupalcode.org/project/consumers/-/merge_requests/35), [#1332](https://github.com/Vardot/varbase-patches/issues/1332))
- Change a patch for the Responsive Preview module on Issue #3649029: Drupal 12: "Backbone is not defined", core/internal.backbone was removed from core -- the library alter in a Hook class: upstream MR !47 now has `hook_library_info_alter()` in a `ResponsivePreviewHooks` class with `#[Hook]`, and a `#[LegacyHook]` function for older cores, in place of a new procedural hook. `responsive_preview--2026-12-23--3649029--mr-47-hook-class.patch` replaces `responsive_preview--2026-12-23--3649029--mr-47.patch`, which stays on the `patches` branch ([#3649029](https://www.drupal.org/i/3649029), [#1328](https://github.com/Vardot/varbase-patches/issues/1328))
- Add a patch for the Config Ignore module on Issue #3596533: Automated Drupal 12 compatibility fixes for config_ignore 3.x-dev: on Drupal 12, Config Ignore 3.4.0 gives the `AllowedValues` constraint of `config_ignore.settings:mode` the options as a plain list, which `ConstraintManager::create()` rejects (`$options must be an associative array or NULL`) wherever the config is validated; both lines install and enable the module. The schema hunk of upstream MR !62; the test project requires `drupal/config_ignore` `~3.4` ([#3596533](https://git.drupalcode.org/project/config_ignore/-/work_items/3596533), [MR !62](https://git.drupalcode.org/project/config_ignore/-/merge_requests/62), [#1302](https://github.com/Vardot/varbase-patches/issues/1302))
- Add a patch for the Content Planner module on Issue #3559534: Drupal 12: the dashboard returns a 500 on 8.x-1.x, DashboardBlockPluginManager needs an attribute class: on Drupal 12, Content Planner 8.x-1.3: `DashboardBlockPluginManager` passes only an annotation class: `only supports annotation-based discovery`, a 500 on the dashboard. `content_planner--2026-12-23--3559534--mr-76.patch` carries upstream MR !76 (open): an attribute class next to the annotation class, annotations kept ([#3559534](https://git.drupalcode.org/project/content_planner/-/work_items/3559534), [#1322](https://github.com/Vardot/varbase-patches/issues/1322))
- Add a patch for the Responsive Preview module on Issue #3649029: Drupal 12: "Backbone is not defined", core/internal.backbone was removed from core: on Drupal 12, Responsive Preview 2.3.2: the `drupal.responsive-preview` library depends on `core/internal.backbone`, which core no longer has: `Backbone is not defined` on every page that loads it. `responsive_preview--2026-12-23--3649029--mr-47.patch` carries upstream MR !47 (open), which uses the Backbone of the Toolbar module; the test project requires `drupal/responsive_preview` `~2` ([#3649029](https://www.drupal.org/i/3649029), [#1318](https://github.com/Vardot/varbase-patches/issues/1318))
- Add a patch for the Real-time SEO module on Issue #3607572: Drupal 12 compatibility: on Drupal 12, Real-time SEO 8.x-2.2: `js/yoast_seo.js` calls `CKEDITOR.on()`, an API the `CKEDITOR` global of CKEditor 5 does not have: `CKEDITOR.on is not a function` on every node form. `yoast_seo--2026-12-23--3607572--mr-52.patch` carries upstream MR !52 (open); the test project requires `drupal/yoast_seo` `~2` ([#3607572](https://git.drupalcode.org/project/yoast_seo/-/work_items/3607572), [#1313](https://github.com/Vardot/varbase-patches/issues/1313))
- Add a patch for the Webform module on Issue #3603992: Make Drupal 12 compatible while keeping Drupal 10 compatible: on Drupal 12, Webform 6.3.2 keeps hooks in `includes/*.inc`, files core no longer scans, so the options hooks never run (a country select has no options), and `WebformBlock::blockForm()` still calls the removed `Request::get()`, so Canvas cannot save a page that holds a webform block or open its Patterns tab. The include hooks class (without the preprocess hooks) and the two `Request::get()` changes of upstream MR !972 ([#3603992](https://www.drupal.org/project/webform/issues/3603992), [MR !972](https://git.drupalcode.org/project/webform/-/merge_requests/972), [#1308](https://github.com/Vardot/varbase-patches/issues/1308))
- Add a patch for the Webform module on Issue #3618889: Drupal 12 removes theme hook includes, so webform's preprocess functions never run and a webform renders empty: on Drupal 12, Webform 6.3.2 renders an empty form: core no longer loads theme `file` includes or calls `template_preprocess_HOOK()`. Upstream MR !932 on top of the Drupal 12 patches of the line ([#3618889](https://www.drupal.org/project/webform/issues/3618889), [MR !932](https://git.drupalcode.org/project/webform/-/merge_requests/932), [#1293](https://github.com/Vardot/varbase-patches/issues/1293))
- Add a patch for the Display Suite module on Issue #3597396: Register template_preprocess functions explicitly for Drupal 12: on Drupal 12, Display Suite 8.x-3.37: `template_preprocess_ds_entity_view()` is no longer added to the theme registry, and an entity with a Display Suite layout renders empty. `ds--2026-12-23--3597396--mr-72-reroll-3.37.patch` carries upstream MR !72 (open), re-rolled for the packaged 8.x-3.37 ([#3597396](https://www.drupal.org/i/3597396), [#1273](https://github.com/Vardot/varbase-patches/issues/1273))
- Add a patch for the Views Bulk Operations (VBO) module on Issue #3645191: Drupal 12 compatibility fixes -- Choice constraint named options of the config schema: on Drupal 12, Views Bulk Operations (VBO) 4.4.11: `views_bulk_operations.views.schema.yml` (`show_multipage_selection_box`, `show_select_all`) gives 2 `Choice` constraints the options as a plain list, which `ConstraintManager::create()` rejects (`$options must be an associative array or NULL.`) when that config is validated. `views_bulk_operations--2026-12-23--3645191--mr-188-choice-constraint.patch` stores the config schema hunk of upstream MR [!188](https://git.drupalcode.org/project/views_bulk_operations/-/merge_requests/188) of [#3645191](https://www.drupal.org/i/3645191) (open, green), added to the MR after `views_bulk_operations--2026-12-20--3645191--mr-188.patch` was stored; that file stays as it is ([#3645191](https://www.drupal.org/i/3645191), [#1249](https://github.com/Vardot/varbase-patches/issues/1249))
- Add a patch for the RoleAssign module on Issue #3602595: Saving a user returns a 500 on Drupal 12: roleassign_user_presave() reads the removed original property: on Drupal 12, RoleAssign 2.0.3: `roleassign_user_presave()` reads `$account->original`, a property Drupal 12 removed: `Call to a member function getRoles() on null`, and saving a user returns a 500. `roleassign--2026-12-23--3602595--mr-16.patch` carries upstream MR !16 (open); the test project requires `drupal/roleassign` `~2` ([#3602595](https://git.drupalcode.org/project/roleassign/-/work_items/3602595), [#1235](https://github.com/Vardot/varbase-patches/issues/1235))
- Add a patch for the Revision Log Default module on Issue #3602552: Automated Drupal 12 compatibility fixes for revision_log_default 1.x-dev: on Drupal 12, Revision Log Default 1.4 reads the removed `$entity->original` property, so every update of a revisionable entity that is not moderated ends in `Call to a member function hasField() on null` (publishing a Canvas page, editing content). `revision_log_default--2026-12-23--3602552--mr-6.patch` carries upstream MR !6 (open); the test project requires `drupal/revision_log_default` `~1.0` ([#3602552](https://git.drupalcode.org/project/revision_log_default/-/work_items/3602552), [#1239](https://github.com/Vardot/varbase-patches/issues/1239))
- Add a patch for the Moderation Sidebar module on Issue #3535150: The sidebar returns a 500 on Drupal 12: LocalTaskManager needs the YAML cache collector: on Drupal 12, Moderation Sidebar 8.x-1.8: `ModerationSidebarController::create()` builds `LocalTaskManager` with nine arguments and Drupal 12 requires ten: `ArgumentCountError`, and the sidebar request returns a 500. `moderation_sidebar--2026-12-23--3535150--mr-31.patch` carries upstream MR !31 (open) ([#3535150](https://git.drupalcode.org/project/moderation_sidebar/-/work_items/3535150), [#1231](https://github.com/Vardot/varbase-patches/issues/1231))
- Add a patch for the CKEditor Anchor Link module on Issue #3639592: CKEditor 5 does not start on Drupal 12: the plugin loads before the DLL shim: on Drupal 12, CKEditor Anchor Link 3.0.8: `anchor-drupal.js` loads before core's `ckeditor5-dll-shim.js`: `CKEditor5 is not defined`, and CKEditor 5 does not start on a text format with the Anchor button. `anchor_link--2026-12-23--3639592--mr-42.patch` carries upstream MR !42 (open); the test project requires `drupal/anchor_link` `~3` ([#3639592](https://git.drupalcode.org/project/anchor_link/-/work_items/3639592), [#1227](https://github.com/Vardot/varbase-patches/issues/1227))
- Add a patch for the Webform module on Issue #3585813: Replace calls to deprecated method get() of class Symfony\Component\HttpFoundation\Request: on Drupal 12 (Symfony 8), Webform 6.3.2: `WebformAjaxFormTrait::isDialog()` and `WebformTemplatesController::index()` call the removed `Request::get()`: a PHP fatal error on the add webform and templates pages. `webform--2026-12-23--3585813--mr-862-reroll-6.3.2.patch` carries upstream MR !862 (open), re-rolled on Webform 6.3.2 after the other Webform entries ([#3585813](https://www.drupal.org/i/3585813), [#1220](https://github.com/Vardot/varbase-patches/issues/1220))
- Change a patch for the Webform module on Issue #3614713: Support CacheableMetadata parameter for entity operations -- carry the whole MR !909: on Drupal 12, Webform 6.3.2: `WebformOptionsListBuilder::getDefaultOperations()` calls the parent with one argument: `Too few arguments` on the options list; the access, image select and custom options list builders do the same. `webform--2026-12-23--3614713--mr-909.patch` carries the 12 files of MR !909 (open) and replaces the 22 December file, which had two ([#3614713](https://www.drupal.org/i/3614713), [#1219](https://github.com/Vardot/varbase-patches/issues/1219))
- Remove a patch for the Admin Audit Trail module on Issue #3639148: Drupal 12: $account->original is removed, user update logging fails with getDisplayName() on null -- after Admin Audit Trail 1.0.16 was released: 1.0.16 carries MR [!61](https://git.drupalcode.org/project/admin_audit_trail/-/merge_requests/61), so `admin_audit_trail--2026-12-23--3639148--mr-61.patch` no longer applies and stops `composer install`. The patch file stays on the `patches` branch ([#3639148](https://git.drupalcode.org/project/admin_audit_trail/-/work_items/3639148), [#1178](https://github.com/Vardot/varbase-patches/issues/1178))
- Add a patch for the Media Entity Twitter module on Issue #3600026: Automated Drupal 12 compatibility fixes for media_entity_twitter 2.x-dev: on Drupal 12, Media Entity Twitter 8.x-2.11: `media_entity_twitter_install()` reads `FileSystemInterface::EXISTS_ERROR`, a constant Drupal 12 removed: `Undefined constant`, which stops the install of Varbase Media Twitter. `media_entity_twitter--2026-12-23--3600026--mr-23.patch` carries upstream MR !23 (open); the test project requires `drupal/media_entity_twitter` `~2` ([#3600026](https://www.drupal.org/i/3600026), [#1209](https://github.com/Vardot/varbase-patches/issues/1209))
- Add a patch for the Media Entity Instagram module on Issue #3600017: Automated Drupal 12 compatibility fixes for media_entity_instagram 4.x-dev: on Drupal 12, Media Entity Instagram 4.0.0: the `media_entity_instagram.oembed.url_resolver` service passes `$cache_backend` by name, an argument `UrlResolver::__construct()` no longer has: `Invalid service`, which stops the Varbase install. `media_entity_instagram--2026-12-23--3600017--mr-18.patch` carries upstream MR !18 (open); the test project requires `drupal/media_entity_instagram` `~4` ([#3600017](https://www.drupal.org/i/3600017), [#1205](https://github.com/Vardot/varbase-patches/issues/1205))
- Add a patch for the Image Optimize module on Issue #3599117: Automated Drupal 12 compatibility fixes for imageapi_optimize 4.x-dev: on Drupal 12, Image Optimize 4.2.0: `ImageAPIOptimizeProcessorManager` only supports annotation-based discovery, which Drupal 12 no longer has, and `ImageAPIOptimizePipelineListBuilder::getDefaultOperations()` misses the `$cacheability` argument: the install stops. `imageapi_optimize--2026-12-23--3599117--mr-21.patch` stores MR !21; the test project requires `drupal/imageapi_optimize` `~4` ([#3599117](https://git.drupalcode.org/project/imageapi_optimize/-/work_items/3599117), [#1193](https://github.com/Vardot/varbase-patches/issues/1193))
- Change a patch for the Password Policy module on Issue #3601956: Automated Drupal 12 compatibility fixes for password_policy 4.0.x-dev: on Drupal 12, Password Policy 4.0.3: `PasswordConstraintPluginManager` only supports annotation discovery, which Drupal 12 removed, and stopped `dr install varbase`. `password_policy--2026-12-23--3601956--mr-130-reroll-4.0.3-2.patch` (upstream MR !130, open) replaces the #3615261 entry, whose `getDefaultOperations()` change it includes ([#3601956](https://www.drupal.org/i/3601956), [#1170](https://github.com/Vardot/varbase-patches/issues/1170))
- Add a patch for the Webform module on Issue #3618674: The removed $entity->original magic property is still used in five places, breaking Drupal 12: on Drupal 12, Webform 6.3.2: `WebformEntityStorage::doPostSave()`, `WebformEditorHooks` and `WebformSubmission` read the removed `$entity->original` property: `Call to a member function getAccessRules() on null` when a webform is saved, which stops `dr install varbase`. `webform--2026-12-23--3618674--mr-930.patch` carries upstream MR !930 (open) ([#3618674](https://www.drupal.org/i/3618674), [#1172](https://github.com/Vardot/varbase-patches/issues/1172))
- Add a patch for the Admin Audit Trail module on Issue #3639148: Drupal 12: $account->original is removed, user update logging fails with getDisplayName() on null: on Drupal 12, Admin Audit Trail 1.0.15: `hook_user_update()` in `admin_audit_trail_user` and `admin_audit_trail_user_roles` reads the removed `$account->original` property: `Call to a member function getDisplayName() on null` on any user save, which stops `dr install varbase`. `admin_audit_trail--2026-12-23--3639148--mr-61.patch` carries upstream MR !61 (open) ([#3639148](https://git.drupalcode.org/project/admin_audit_trail/-/work_items/3639148), [#1178](https://github.com/Vardot/varbase-patches/issues/1178))
- Add a patch for the Login Destination module on Issue #3648990: Request::get() is removed in Symfony 8: fatal error on Drupal 12: on Drupal 12, Login Destination 8.x-2.0-beta10: `LoginDestinationManager` calls `Request::get()`, which Symfony 8 removed: a fatal error on user save or login. `login_destination--2026-12-23--3648990--request-query-get.patch` backports the query bag read that 8.x-2.x has since commit f379c6c, not released ([#3648990](https://www.drupal.org/i/3648990), [#1163](https://github.com/Vardot/varbase-patches/issues/1163))
- Add a patch for the Password Policy module on Issue #3615261: Add CacheableMetadata parameter to getDefaultOperations(): on Drupal 12, Password Policy 4.0.3: `PasswordPolicyListBuilder::getDefaultOperations()` lacks the `CacheableMetadata` argument of the core `ConfigEntityListBuilder`: a PHP fatal error when the class loads. `password_policy--2026-12-23--3615261--mr-124.patch` stores MR !124 ([#3615261](https://www.drupal.org/i/3615261), [#1139](https://github.com/Vardot/varbase-patches/issues/1139))
- Add a patch for the Content Lock module on Issue #3596668: Automated Drupal 12 compatibility fixes for content_lock 3.x-dev: on Drupal 12, Content Lock 3.0.0: `Plugin\Action\BreakLock::execute(?ContentEntityInterface $object = NULL)` is not compatible with the core `ExecutableInterface::execute(?object $object = NULL)` signature: a PHP fatal error when the action plugins are discovered. `content_lock--2026-12-23--3596668--breaklock-execute-signature.patch` is a minimal fix written here; the upstream issue has no merge request yet ([#3596668](https://www.drupal.org/i/3596668), [#1137](https://github.com/Vardot/varbase-patches/issues/1137))
- Change a patch for the Layout Builder Advanced Permissions module on Issue #3599564: Automated Drupal 12 compatibility fixes for layout_builder_perms 2.2.1 -- add the SectionStorage attribute of the overrides storage: on Drupal 12, the `@SectionStorage` annotation of Layout Builder Advanced Permissions 2.2.1 passes the `EntityHasField` option as a string, a `TypeError` on entity save. `layout_builder_perms--2026-12-23--3599564--mr-31--commit-8902716.patch` stores MR !31 at commit 8902716 ([#3599564](https://www.drupal.org/i/3599564), [#1124](https://github.com/Vardot/varbase-patches/issues/1124))
- Add a patch for the Layout Builder Advanced Permissions module on Issue #3599564: Automated Drupal 12 compatibility fixes for layout_builder_perms 2.2.1: on Drupal 12, Layout Builder Advanced Permissions 2.2.1: `LayoutBuilderPermissionPluginContextProviderBase::getSubscribedEvents()` has no `array` return type, a PHP fatal error, and `LayoutBuilderPermissionPluginManager` only supports annotation-based discovery, which Drupal 12 no longer allows. `layout_builder_perms--2026-12-23--3599564--mr-31.patch` stores MR !31 ([#3599564](https://www.drupal.org/i/3599564), [#1120](https://github.com/Vardot/varbase-patches/issues/1120))
- Add a patch for the Entity Usage module on Issue #3633572: SiteDomains fails with a TypeError when an entity is saved without a request: on Drupal 12, Entity Usage 5.0.1: `SiteDomains::__construct()` passes a NULL base URL to `mb_strtolower()` when there is no routed request, for example when a recipe is applied from the command line: a TypeError. `entity_usage--2026-12-22--3633572--mr-264.patch` stores MR !264 (the base URL is only used when there is one, with the current request as fallback) ([#3633572](https://git.drupalcode.org/project/entity_usage/-/work_items/3633572), [#1111](https://github.com/Vardot/varbase-patches/issues/1111))
- Add a patch for the Schemata module on Issue #3623694: Drupal 12 Support: on Drupal 12, Schemata 8.x-1.1: `TypeMapperPluginManager` of Schemata JSON Schema only supports annotation-based discovery, which Drupal 12 no longer allows: a fatal error when a JSON schema is built. `schemata--2026-12-22--3623694--mr-31.patch` stores MR !31 (a `TypeMapper` attribute with the annotation kept, the module's type mappers on the attribute, `core_version_requirement: ^10.3 || ^11 || ^12`) ([#3623694](https://git.drupalcode.org/project/schemata/-/work_items/3623694), [#1110](https://github.com/Vardot/varbase-patches/issues/1110))
- Add a patch for the Layout Builder Blocks module on Issue #3599540: Automated Drupal 12 compatibility fixes for layout_builder_blocks 1.1.x-dev: on Drupal 12, Layout Builder Blocks 1.1.3: `BlockComponentRenderArraySubscriber::getSubscribedEvents()` has no `array` return type: a PHP fatal error with Symfony 8 when the container builds. `layout_builder_blocks--2026-12-22--3599540--mr-12.patch` stores the runtime part of MR !12 (the return type and `core_version_requirement: ^9.3 || ^10 || ^11 || ^12`), without its composer.json hunk ([#3599540](https://www.drupal.org/project/layout_builder_blocks/issues/3599540), [#1100](https://github.com/Vardot/varbase-patches/issues/1100))
- Add a patch for the Panels module on Issue #3601808: Automated Drupal 12 compatibility fixes for panels 4.x-dev: on Drupal 12, Panels 8.x-4.10: `DisplayBuilderManager` and the other three Panels plugin managers only support annotation-based discovery, which Drupal 12 no longer allows: a fatal error when Panels loads. `panels--2026-12-22--3601808--mr-43.patch` stores the runtime part of MR !43 (attribute classes with the annotations kept, the module's plugins on attributes, `core_version_requirement: ^10.3 || ^11 || ^12`), without its tests hunks ([#3601808](https://www.drupal.org/project/panels/issues/3601808), [#1087](https://github.com/Vardot/varbase-patches/issues/1087))
- Add a patch for the Social Auth module on Issue #3604359: Automated Drupal 12 compatibility fixes for social_auth 4.2.x-dev: on Drupal 12, Social Auth 4.1.2 and 4.2.0-beta2: `social_auth_preprocess_login_with()` and `OAuth2ControllerBase::redirectToProvider()` call `Request::get()`, which Symfony 8 removes: the login block and the redirect to the provider fail. `social_auth--2026-12-22--3604359--mr-45.patch` stores the runtime part of MR !45 (both read `destination` from `$request->query`, and `core_version_requirement: ^10.3 || ^11 || ^12`), without its tests and composer.json hunks ([#3604359](https://www.drupal.org/project/social_auth/issues/3604359), [#1086](https://github.com/Vardot/varbase-patches/issues/1086))
- Add a patch for the Social API module on Issue #3603207: Automated Drupal 12 compatibility fixes for social_api 4.1.x-dev: on Drupal 12, Social API 4.0.2 and 4.1.0-beta1: `NetworkManager` only supports annotation-based discovery, which Drupal 12 no longer allows: a fatal error in Social Auth and every provider. `social_api--2026-12-22--3603207--mr-20.patch` stores MR !20 (a `Network` attribute with the annotation kept, so annotated provider plugins still work, and `^10.3 || ^11 || ^12`) ([#3603207](https://www.drupal.org/project/social_api/issues/3603207), [#1085](https://github.com/Vardot/varbase-patches/issues/1085))
- Add a patch for the Rabbit Hole module on Issue #3607208: Automated Drupal 12 compatibility fixes for rabbit_hole 2.0.x-dev: on Drupal 12, Rabbit Hole 2.0.0-beta3: `RabbitHoleSubscriber::getSubscribedEvents()` has no `array` return type (a PHP fatal error with Symfony 8) and the two Rabbit Hole plugin managers only support annotation-based discovery, which Drupal 12 no longer allows. `rabbit_hole--2026-12-22--3607208--mr-129.patch` stores the runtime part of MR !129 (the return type, attribute classes with the annotations kept, the module's plugins on attributes, `core_version_requirement: ^10.3 || ^11 || ^12`), without its tests and CI hunks ([#3607208](https://git.drupalcode.org/project/rabbit_hole/-/work_items/3607208), [#1084](https://github.com/Vardot/varbase-patches/issues/1084))
- Add a patch for the OpenAPI module on Issue #3601701: Automated Drupal 12 compatibility fixes for openapi 2.x-dev: on Drupal 12, OpenAPI 8.x-2.3: `OpenApiGeneratorManager` only supports annotation-based discovery, which Drupal 12 no longer allows: a fatal error as soon as the plugin managers are loaded, so Varbase API does not install. `openapi--2026-12-22--3601701--mr-25.patch` carries only the attribute class and plugin manager hunk of MR !25 ([#3601701](https://git.drupalcode.org/project/openapi/-/work_items/3601701), [#1079](https://github.com/Vardot/varbase-patches/issues/1079))
- Add a patch for the Webform module on Issue #3614713: Support CacheableMetadata parameter for entity operations: on Drupal 12, Webform 6.3.2: `WebformSubmissionListBuilder::getDefaultOperations()` and `WebformNodeReferencesListController::getDefaultOperations()` are not compatible with the core signature: a PHP fatal error on the submission and node references lists. `webform--2026-12-22--3614713--mr-909.patch` carries only the two list builder hunks of MR !909 ([#3614713](https://www.drupal.org/i/3614713), [#1066](https://github.com/Vardot/varbase-patches/issues/1066))
- Add a patch for the Webform module on Issue #3635342: Stop redeclaring $languageManager in WebformEntityStorage: core 12 types it in ConfigEntityStorage: on Drupal 12, Webform 6.3.2: `WebformEntityStorage::$languageManager` re-declares a property that core now types: a PHP fatal error. `webform--2026-12-22--3635342--commit-5a93f5f6.patch` stores commit 5a93f5f6, on 6.3.x but not released ([#3635342](https://www.drupal.org/i/3635342), [#1065](https://github.com/Vardot/varbase-patches/issues/1065))
- Add a patch for the Webform module on Issue #3537358: Support PHP attributes for plugin definitions and convert Webform's own plugins: on Drupal 12, Webform 6.3.2: `WebformElementManager` and the other four Webform plugin managers only support annotation-based discovery, which Drupal 12 no longer allows: a fatal error when Webform loads. `webform--2026-12-22--3537358--commit-3d55fc36.patch` carries only the attribute classes and plugin manager hunks of commit 3d55fc36, not released ([#3537358](https://www.drupal.org/i/3537358), [#1064](https://github.com/Vardot/varbase-patches/issues/1064))
- Add a patch for the Webform module on Issue #3618665: webform_submission.exporter injects plugin.manager.archiver, which Drupal 12 removes: on Drupal 12, Webform 6.3.2: `webform_submission.exporter` needs `plugin.manager.archiver`, which Drupal 12 removes: the container does not build. `webform--2026-12-22--3618665--mr-929.patch` stores MR !929 and applies after the #3618362 patch ([#3618665](https://www.drupal.org/i/3618665), [#1036](https://github.com/Vardot/varbase-patches/issues/1036))
- Add a patch for the Consumers module on Issue #3592591: Drupal 12 readiness: ConsumerListBuilder::getOperations() needs the new ?CacheableMetadata parameter: on Drupal 12, Consumers 8.x-1.24: `ConsumerListBuilder::getOperations()` is not compatible with the core signature: a PHP fatal error. `consumers--2026-12-22--3592591--mr-29.patch` carries only the `ConsumerListBuilder` hunk of MR !29 ([#3592591](https://git.drupalcode.org/project/consumers/-/work_items/3592591), [#1035](https://github.com/Vardot/varbase-patches/issues/1035))
- Add a patch for the Webform module on Issue #3618362: Align definitions of getSortedDefinitions and getGroupedDefinitions with core: on Drupal 12, Webform 6.3.2: the Webform plugin managers' `getSortedDefinitions()` / `getGroupedDefinitions()` signatures are not compatible with Drupal 12 core: a fatal error when Webform loads. `webform--2026-12-22--3618362--mr-928.patch` stores the 6.x commit of MR !928, not released yet ([#3618362](https://www.drupal.org/i/3618362), [#1000](https://github.com/Vardot/varbase-patches/issues/1000))
- Add a patch for the Scheduler module on Issue #3596057: Support attribute discovery in SchedulerPluginManager: on Drupal 12, Scheduler 2.3.1: `SchedulerPluginManager` only supports annotation-based discovery, which Drupal 12 no longer allows: a fatal error when the module loads. `scheduler--2026-12-22--3596057--mr-303.patch` carries only the attribute class and the plugin manager hunk of MR !303 ([#3596057](https://www.drupal.org/i/3596057), [#998](https://github.com/Vardot/varbase-patches/issues/998))
- Add a patch for the OpenAPI UI module on Issue #3601704: Automated Drupal 12 compatibility fixes for openapi_ui 1.x-dev: on Drupal 12, OpenAPI UI 8.x-1.0-rc5: `OpenApiUiManager` only supports annotation-based discovery, which Drupal 12 no longer allows: a fatal error when the module loads. `openapi_ui--2026-12-22--3601704--mr-8.patch` stores MR !8 ([#3601704](https://www.drupal.org/i/3601704), [#999](https://github.com/Vardot/varbase-patches/issues/999))
- Add a patch for the Schema.org Metatag module on Issue #3602680: Automated Drupal 12 compatibility fixes for schema_metatag 3.0.x-dev: on Drupal 12, Schema.org Metatag 3.1.0: `PropertyTypeManager` only supports annotation-based discovery, which Drupal 12 no longer allows: a fatal error when the module loads. `schema_metatag--2026-12-22--3602680--mr-146.patch` carries only the attribute class and the plugin manager hunk of MR !146 ([#3602680](https://www.drupal.org/i/3602680), [#997](https://github.com/Vardot/varbase-patches/issues/997))
- Remove all patches for the Layout Builder UX module: nothing on the 9.3.x line requires it ([#3173730](https://www.drupal.org/i/3173730), [#3150012](https://www.drupal.org/i/3150012), [#979](https://github.com/Vardot/varbase-patches/issues/979))
- Remove all patches for the Component Libraries: Blocks module: nothing on the 9.3.x line requires it ([#3365591](https://www.drupal.org/i/3365591), [#3367477](https://www.drupal.org/i/3367477), [#978](https://github.com/Vardot/varbase-patches/issues/978))
- Add a patch for the Views Bulk Operations (VBO) module on Issue #3645191: Drupal 12 compatibility fixes: on Drupal 12, VBO 4.4.11's `EntityDeleteAction::execute()` and `CancelUserAction::execute()` are not compatible with `ExecutableInterface::execute(?object $object = null)`, a fatal error when the actions load. `views_bulk_operations--2026-12-20--3645191--mr-188.patch` carries only those two hunks of MR [!188](https://git.drupalcode.org/project/views_bulk_operations/-/merge_requests/188) and applies after the #3624972 patch ([#3645191](https://www.drupal.org/i/3645191), [#943](https://github.com/Vardot/varbase-patches/issues/943))
- Add a patch for the Views Bulk Operations (VBO) module on Issue #3624972: Convert unsupported service lazy loading: on Drupal 12 with symfony/dependency-injection 8.2, VBO 4.4.11's lazy autowired arguments stop the container dump ("Unable to dump a service container if a parameter is an object"). `views_bulk_operations--2026-12-20--3624972--mr-187.patch` stores MR [!187](https://git.drupalcode.org/project/views_bulk_operations/-/merge_requests/187) ([#3624972](https://www.drupal.org/i/3624972), [#938](https://github.com/Vardot/varbase-patches/issues/938))
- Remove a patch for the Linkit module on Issue #3201405: Edit internal link and remove the URL breaks layout builder: it only changes the CKEditor 4 link dialog, which Drupal 11 removed ([#3201405](https://www.drupal.org/i/3201405), [#932](https://github.com/Vardot/varbase-patches/issues/932))
- Remove a patch for the Linkit module on Issue #3158783: Links around media images break when edited, using Linkit and CKeditor: it only changes the CKEditor 4 link dialog, which Drupal 11 removed ([#3158783](https://www.drupal.org/i/3158783), [#931](https://github.com/Vardot/varbase-patches/issues/931))
- Remove a patch for the Update Helper module on Issue #3024165: Update Helper is no longer used on the 9.3.x line ([#3024165](https://www.drupal.org/i/3024165), [#920](https://github.com/Vardot/varbase-patches/issues/920))
- Change the patches for the Linkit module on Issue #3158783 and Issue #3201405 -- after Linkit 7.1.0 was released: 7.1.0 moved the link dialog code to `src/Hook/LinkitHooks.php`, so `3158783-24.patch` and `3201405-2.patch` no longer apply and stop `composer install`; `linkit--2026-12-19--3158783.patch` and `linkit--2026-12-19--3201405.patch` re-roll them. A site locked to Linkit 7.0.x updates `drupal/linkit` to 7.1.0 together with this release ([#3158783](https://www.drupal.org/i/3158783), [#3201405](https://www.drupal.org/i/3201405), [#922](https://github.com/Vardot/varbase-patches/issues/922))
- Change a patch for the Redirect module on Issue #2879648: Redirects from aliased paths aren't triggered (Drupal 11.4, RedirectPathProcessorManager approach) -- re-rolled against Redirect 8.x-1.14: Redirect 8.x-1.14 changed `redirect.services.yml`, `RedirectRepository` and the tests, so `redirect--2026-07-05--2879648--mr-202.patch` no longer applies and stops `composer install`; `redirect--2026-12-17--2879648--mr-202.patch` re-rolls it, the rest of MR [!202](https://git.drupalcode.org/project/redirect/-/merge_requests/202) is unchanged and still unmerged upstream. A site locked to Redirect 8.x-1.13 updates `drupal/redirect` to 8.x-1.14 together with this release ([#2879648](https://www.drupal.org/i/2879648), [#897](https://github.com/Vardot/varbase-patches/issues/897))

## [9.2.115] - 2026-12-10

- Remove a patch for the Paragraphs module on Issue #3090200 ([#858](https://github.com/Vardot/varbase-patches/pull/858))

## [9.2.114] - 2026-12-09

- Fix a `composer require` or partial `composer update` stopping with "Typed property cweagans\Composer\Plugin\Patches::$patchCollection must not be accessed before initialization": since 11.0.63 the plugin read the previous patch collection before composer-patches had loaded it. It now falls back to `patches.lock.json` ([#821](https://github.com/Vardot/varbase-patches/issues/821))

## [9.2.113] - 2026-12-09

- Remove the empty `drupal/webform` entry that the removal of the Webform #3590360 patch left in `extra.patches`; no patch changes ([#841](https://github.com/Vardot/varbase-patches/issues/841))

## [9.2.112] - 2026-12-09

- Remove a patch for the Webform module on fix: #3590360 Make tests pass on PHP 8.5 -- after Webform 6.3.2 was released: 6.3.2 carries the fix, so `webform--2026-11-18--3590360--commit-34bfb9cc.patch` no longer applies and stopped `composer install` on sites that resolve Webform 6.3.2. A site locked to Webform 6.3.1 or earlier gets the PHP 8.5 issues back until it updates to 6.3.2 ([#3590360](https://www.drupal.org/i/3590360), [#834](https://github.com/Vardot/varbase-patches/issues/834))

## [9.2.111] - 2026-12-02

- Keep patch hashes when rewriting patches.lock.json: when the plugin re-resolved patches with its allowlist it wrote `patches.lock.json` with every `sha256` and `depth` null, so composer-patches downloaded every patch again on each install and never checked its hash. It now downloads each re-resolved patch, reusing a hash already known for the same URL, and guesses its depth before writing the lock, as composer-patches does. Contributed by Dave Reid ([#806](https://github.com/Vardot/varbase-patches/issues/806), [#807](https://github.com/Vardot/varbase-patches/pull/807))

## [9.2.110] - 2026-11-24

- Remove a patch for the Varbase Layout Builder module on fix: #3638604 PHP 8.5: Bootstrap layout deriver builds layouts without a provider -- after Varbase Layout Builder 10.0.76 was released: 10.0.76 and 10.2.9 already carry the fix (commit `3f9f643`), so `varbase_layout_builder--2026-11-18--3638604--mr-122.patch` no longer applies forward and stops `composer install`; the patch file stays on the `patches` branch for existing pins. A site locked to 10.0.75 gets the PHP 8.5 deprecation back until it runs `composer update drupal/varbase_layout_builder` ([#3638604](https://www.drupal.org/project/varbase_layout_builder/issues/3638604), [#790](https://github.com/Vardot/varbase-patches/issues/790))

## [9.2.109] - 2026-11-20

- Update patches for the Entity Embed module after Entity Embed 8.x-1.8 was released: 8.x-1.8 needs Drupal ^11.3 and moved its hooks into OOP classes, so none of the three patches applied and `composer install` stopped. #3070343 and #2679875 are re-rolled for 1.8.0 as `entity_embed--2026-11-20--3070343--reroll-1.8.0.patch` and `entity_embed--2026-11-20--2679875--reroll-1.8.0.patch`; #3531672 is removed, fixed in 1.8 by MR [!62](https://git.drupalcode.org/project/entity_embed/-/merge_requests/62). The patch test project now requires `drupal/entity_embed` ~1.8. A site locked to 1.7.0 must update `drupal/entity_embed` together with this release ([#3070343](https://www.drupal.org/project/entity_embed/issues/3070343), [#2679875](https://www.drupal.org/project/entity_embed/issues/2679875), [#3531672](https://www.drupal.org/project/entity_embed/issues/3531672), [#776](https://github.com/Vardot/varbase-patches/issues/776))

## [9.2.108] - 2026-11-18

- Remove all patches for the Embed module after Embed 8.x-1.11 was released - obsolete and no longer applying to the released code: 8.x-1.11 and 8.x-1.12 already carry the PSR-4 namespace fix for `EmbedCKEditor5PluginBase`, so `embed--2025-06-30--3517882--mr-26.patch` no longer applies forward and stops `composer install`. A site locked to 8.x-1.10 gets the bug back until it runs `composer update drupal/embed` ([#3517882](https://www.drupal.org/project/embed/issues/3517882), [#749](https://github.com/Vardot/varbase-patches/issues/749))

## [9.2.107] - 2026-11-18

- Add a patch for the Webform Views Integration module on task: #3578380 Fix "null as array offset" deprecation in WebformSubmissionViewsData::getViewsData(): Webform Views Integration 8.x-5.6 uses a `null` foreign table as an array offset on PHP 8.5 when an entity type has no base or data table; from upstream MR [!42](https://git.drupalcode.org/project/webform_views/-/merge_requests/42), unreleased; the patch test project now requires `drupal/webform_views` ~5 ([#3578380](https://www.drupal.org/i/3578380), [#740](https://github.com/Vardot/varbase-patches/issues/740))

## [9.2.106] - 2026-11-18

- Add a patch for the Webform module on fix: #3590360 Make tests pass on PHP 8.5: Webform 6.3.1's `WebformHtmlEditor::processTextFormat()` uses a `null` default format as an array offset on PHP 8.5; from the merged 6.3.x commit [34bfb9cc](https://git.drupalcode.org/project/webform/-/commit/34bfb9cc1e3b2ec11d72733b708604055521d0ca), unreleased, drop once Webform 6.3.2 ships; the patch test project now requires `drupal/webform` ~6.3.0 ([#3590360](https://www.drupal.org/project/webform/issues/3590360), [#712](https://github.com/Vardot/varbase-patches/issues/712))
- Add a patch for the Content Planner module on fix: #3559532 PHP 8.5: Kanban filter form passes NULL to getStorage() for entity types without a bundle entity type: Content Planner 8.x-1.3's Kanban filter form passes a `null` bundle entity type to `getStorage()` on PHP 8.5; the patch carries only the fix commit of upstream MR [!70](https://git.drupalcode.org/project/content_planner/-/merge_requests/70), not its CI clean-up ([#3559532](https://git.drupalcode.org/project/content_planner/-/work_items/3559532), [#711](https://github.com/Vardot/varbase-patches/issues/711))
- Add a patch for the Varbase Layout Builder module on fix: #3638604 PHP 8.5: Bootstrap layout deriver builds layouts without a provider: Varbase Layout Builder 10.0.75's Bootstrap layout deriver builds layouts without a `provider`, so layout discovery passes `null` to `moduleExists()` and `themeExists()` on PHP 8.5; from upstream MR [!122](https://git.drupalcode.org/project/varbase_layout_builder/-/merge_requests/122), merged on 10.0.x but unreleased, drop once 10.0.76 ships; the patch test project now requires `drupal/varbase_layout_builder` ~10.0.0 ([#3638604](https://www.drupal.org/project/varbase_layout_builder/issues/3638604), [#708](https://github.com/Vardot/varbase-patches/issues/708))
- Add a patch for the Display Suite module on fix: #3616070 PHP 8.5 Using null as an array offset is deprecated: Display Suite 8.x-3.37 uses `null` as an array offset in `ds_field_formatter_settings_summary_alter()`, contextual links and Switch View Mode on PHP 8.5; the patch carries only the PHP 8.5 fix commits of upstream MR [!68](https://git.drupalcode.org/project/ds/-/merge_requests/68), not its CI clean-up; the patch test project now requires `drupal/ds` ~3 ([#3616070](https://www.drupal.org/project/ds/issues/3616070), [#706](https://github.com/Vardot/varbase-patches/issues/706))

## [9.2.105] - 2026-11-17

- Drop `ReflectionProperty::setAccessible()` from the Composer plugin: it has had no effect since PHP 8.1 and is deprecated in PHP 8.5, where every `composer install` printed a deprecation notice from `VarbasePatchesPlugin.php`; same behaviour on every supported PHP ([#699](https://github.com/Vardot/varbase-patches/issues/699))

## [9.2.104] - 2026-11-15

- Remove a patch for the Shield module on fix: #3562392 PHP 8.4 - Implicit nullable parameters for Shield -- after Shield 8.x-1.9 was released: 8.x-1.9, 8.x-1.10 and 8.x-1.11 already carry the explicit `?KeyPluginManager` constructor argument, so `shield--2026-07-05--php-8.4-implicit-nullable.patch` no longer applies forward and would stop `composer install`; the patch file stays on the `patches` branch for existing pins. A site locked to 8.x-1.8 gets the PHP 8.4 deprecation back until it runs `composer update drupal/shield` ([#3562392](https://www.drupal.org/project/shield/issues/3562392), [#688](https://github.com/Vardot/varbase-patches/issues/688))

## [9.2.103] - 2026-10-10

- Remove a patch for the Paragraphs Previewer module on fix: #3538671 PHP 8.4 compatibility with implicit nullable parameters in ParagraphsPreviewController -- after Paragraphs Previewer 8.x-1.10 was released: 8.x-1.10 includes the fix, so the patch no longer applies and every build that resolves 8.x-1.10 stops at patching ([#3538671](https://www.drupal.org/project/paragraphs_previewer/issues/3538671), [#665](https://github.com/Vardot/varbase-patches/issues/665))

## [9.2.102] - 2026-09-16

- Restore the php-css-lint library patch removed in [#648](https://github.com/Vardot/varbase-patches/pull/648) and released in 9.2.101 - it was removed in error: this branch also serves Varbase 9.1 sites (`vardot/varbase` 9.1.x requires `vardot/varbase-patches:~9.2.0`), which install php-css-lint **v3.2.0**, whose `\CssLint\Properties $oProperties = null` constructor is exactly what the patch fixes ([#653](https://github.com/Vardot/varbase-patches/issues/653))

## [9.2.101] - 2026-09-16

- Remove all patches for the php-css-lint library - obsolete, `src/CssLint/Linter.php` was rewritten upstream and the patched constructor no longer exists in php-css-lint v7.2.0 ([#644](https://github.com/Vardot/varbase-patches/issues/644))
- Remove all patches for the UI Patterns Settings module on Issue #3414084: Fix UI Patterns Settings issue of TypeError: array_unshift(): Argument #1 ($array) must be of type array, null given in array_unshift() Caused by Deprecated Hooks in Drupal ~10.2.0 - fixed upstream and released in ui_patterns_settings 8.x-2.4 ([#3414084](https://www.drupal.org/project/ui_patterns_settings/issues/3414084), [#644](https://github.com/Vardot/varbase-patches/issues/644))

## [9.2.100] - 2026-09-16

- Remove a patch for the Schemata module on fix: #3523349 PHP 8.4: Implicitly nullable parameter declarations deprecated (fixed upstream, released in schemata 8.x-1.1) ([#3523349](https://www.drupal.org/project/schemata/issues/3523349), [#635](https://github.com/Vardot/varbase-patches/issues/635))

## [9.2.99] - 2026-08-14

- Remove a patch for the Drupal Entity API module on fix: #3532309 Fix Deprecation notice from DeleteAction class causes errors in ECA module (committed upstream, released in entity 8.x-1.7)

## [9.2.98] - 2026-08-11

- Remove a patch for the reCAPTCHA module on fix: #3588269 Make Drupal8Post::submit() compatible with parent (fixed upstream, released in recaptcha 8.x-3.5)

## [9.2.97] - 2026-07-26

- Remove the redundant Panels (Panels) patch on fix: #3534531 php 8.4 compatibility issue (already shipped upstream in Panels 8.x-4.10; the commit patch no longer applies). The Panels IPE-forms PHP 8.4 patch is kept (still needed on 8.x-4.10). (#563)
- Remove a patch for the CTools (Chaos Tool Suite) module on fix: #3492432 PHP 8.4 nullable types in MaskContentEntityStorage::doLoadMultiple() (fixed upstream, released in ctools 4.1.1) (#555)

## [9.2.95] - 2026-07-13

- ci: Add a GitHub Actions patches test — installs Drupal and the modules this branch patches from `tests/test.composer.json`, asserts Composer Patches (v1 and v2) applies every Varbase patch, and checks that every patch file still exists

- Change a patch for the Social Auth LinkedIn module for Remove leftover reference to social_auth_linkedin.settings_form to fix Route Provider Error (#3507495) — the stored patch file could not be applied by Composer Patches v1 (#490)

## [9.2.94] - 2026-07-06

- Remove the drupal/default_content patch on 9.2.x (#419)
- docs: document drupal-core-patches and update the patch-ignore guidance (#406)
- docs: Add CHANGELOG.md for the 9.2.x branch (#429)
- fix: #433 Use the Drupal 11.4-compatible redirect patch (#3607821 / MR !199) on 9.2.x (#434)
- fix: #435 Use the corrected layout_library isSupported patch on 9.2.x (#437)
- fix: #440 Remove the openapi_jsonapi #3539722 patch on 9.2.x (fixed upstream in 3.x) (#441)
- fix: #448 Remove the openapi_jsonapi #3079209 patch on 9.2.x (implemented upstream in 3.x) (#449)
- fix: Point the redirect patch at #2879648 MR!202 and drop the superseded #3607821 patch (Drupal 11.4 RedirectPathProcessorManager)
- Add social_api PHP 8.4 implicit-nullable patch (fixes install AJAX parsererror) (#455)
- Add PHP 8.4 implicit-nullable patches for moderation_sidebar, shield, panels IPE (#456)
- fix: patch social_auth_linkedin dangling configure route on 9.2.x (#458)
- Change a patch for the Rabbit Hole module for Fix Return value must be of type bool fatal error (#3419073) — for Varbase 9.2.x (#462)

## [9.2.93] - 2026-06-28

- Remove the Social Auth patches that do not apply on the 9.2.x line (social_auth ~4.1) (#400)
- Add missing patches for shared modules on Drupal ~11.3 / PHP 8.4 (ported from 10.1.x) (#399)
- fix: patch layout_library isSupported for D11 (#3561874, port from 10.1.x) (#398)
- fix: patch jsonapi_extras for install error #3508142 (port from 10.1.x)
- fix: remove non-applying social_auth PHP 8.4 patch (#3564906) — fix is in social_auth 4.1.2

## [9.2.92] - 2026-06-28

- docs: PR/MR template with Checkpoints (no UX/UI line)
- fix: [9.2.x] apply vardot/drupal-core-patches by default (allowed-dependency-patches) (#393)
- docs: add PR/MR template with Checkpoints
- task: require vardot/drupal-core-patches (~10 || ~11 || ~12); move drupal/core patches out (#386)

## [9.2.91] - 2026-06-25

- Change patch for the Paragraphs module on Issue #3090200: Paragraph access check using incorrect revision of its parent, leading to issues editing and viewing paragraphs when content moderation is involved #385

## [9.2.90] - 2026-06-17

- Remove a patch for the Layout Builder Component Attributes module on fix: #3498301 PHP 8.4 Deprecation Notices #382

## [9.2.89] - 2026-06-07

- Change a patch for the Inline Entity Form on Issue #2913571: Add a setting to enable/disable inline editing for existing entities #374

## [9.2.88] - 2026-05-20

- Add a patch for the reCAPTCHA module on fix: #3588269 Make Drupal8Post::submit() compatible with parent #368

## [9.2.87] - 2026-05-14

- Issue #366: Backport in-repo AI agent + skills (AGENTS.md / CLAUDE.md / .claude/) to 9.2.x
- Issue #365: Rename docs/index.md to docs/README.md and refresh docs landing for branch 9.2.x

## [9.2.86] - 2026-05-11

- Issue #363: Drop the extra.plugin-modifies-downloads and extra.plugin-modifies-install-path flags from composer.json. Those promote the plugin to early activation, which makes Composer's autoloader require() drupal/core's includes/bootstrap.inc before drupal/core has been extracted on a fresh composer create-project, causing "Plugin initialization failed ... Failed to open stream" and "Install of vardot/varbase-patches failed". The plugin's late-activation path (POST_PACKAGE_INSTALL of self, with reflection-driven lock rewrite for v2 and patch-map rebuild for v1) already covers the in-flight re-resolve, so the early-load flags are unnecessary.
- add missing Composer dependencies required for Varbase project installation #363
- Issue #363: Move the autoload block in composer.json so it sits immediately after the require block, before extra. JSON-equivalent change; the file still parses identically.
- Issue #363: Reformat composer.json patch entries to two indented lines (description on its own line, URL on the next) for readability, matching the long-standing layout used in older releases. JSON-equivalent change; the file still parses identically.
- Issue #363: Support cweagans/composer-patches ~1.7.0 || ~2.0 and drop the static version field from composer.json. The plugin now detects the installed cweagans version at runtime: on v2 it keeps the existing FilteredDependencies + patches.lock.json rewrite path; on v1 it rebuilds cweagans v1's in-memory patches map from composer.lock (applying allowed-dependency-patches, ignore-dependency-patches wildcards, and patches-ignore) and sets it via reflection before postInstall runs. Composer commands varbase-patches:cleanup:patches and :cleanup:patches-file work on both versions. The static "version" field is removed; the package version is now derived from the git branch/tag.
- Issue #363: Document the patches-ignore handling for Varbase Patches in README.md and docs/configuration.md. Mirrors the upstream Varbase docs layout (https://docs.varbase.vardot.com/developers/varbase-patches), shows the v1-style description-keyed schema and the equivalent flat-array schema. URL string is what matches; description is informational.
- Issue #363: Clean up README.md commands section. Restore the "List of needed patches for Varbase used packages with Composer Patches." tagline. Replace the cramped commands table with a readable, default-markdown layout (Name / Aliases / Description bullet lists plus invocation code blocks). Add a Filename convention example. No GitBook syntax.
- Issue #363: Add Composer commands varbase-patches:cleanup:patches and varbase-patches:cleanup:patches-file (aliases var-ccup and var-ccupf) to convert merge-request URLs to local timestamped patch files. Replaces the equivalent Drush commands previously shipped in varbase_core. Adds docs/ and rewrites README.md.
- Issue #362: Convert varbase-patches into a Composer plugin to add wildcard ignore-dependency-patches, allowed-dependency-patches allowlist, and patches-ignore (v1-style) support over cweagans/composer-patches v2.

## [9.2.85] - 2026-04-26

- Change a patch for the Redirect module on feat: #2879648 Redirects from aliased paths aren't triggered -- After 8.x-1.13 was released #358
- Remove a patch for the Config Ignore module on fix: #3561884 Implicit nullable Request parameter for PHP 8.4 compatibility in Config Ignore #357
- Remove a patch for the Redirect module on fix: #3057250 Validation issue on adding url redirect -- After 8.x-1.13 was released #356

## [9.2.84] - 2026-04-22

- Remove a patch for the Scheduler content moderation integration module on Issue #3543642: Fix duplicates bundles for cleaner output -- After 3.0.5 was released #352

## [9.2.83] - 2026-04-15

- Change a patch for the WebP module on fix: #3561953 PHP 8.4 implicit nullable & constructor parameter order issues in WebP FileDownloadController - After WebP 8.x-1.0-rc2 was released #346

## [9.2.82] - 2026-04-07

- Remove a patch for the Page Manager module on fix: #3536704 PHP 8.4 implicit nullable parameters #343
- Remove a patch for the Page Manager module on Issue #3438993: Some mandatory parameters are missing (machine_name, step) to generate a URL for route entity.page.devel_load #344

## [9.2.81] - 2026-03-17

- Remove a patch for the Rabbit Hole module on fix: #3516167 Multiple Implicit Nullable Parameters for PHP 8.4 Compatibility #336

## [9.2.80] - 2026-03-05

- Remove a patch for the User protect on Issue #3510800: (PHP 8.4) Fixed implicitly marking parameter  as nullable is deprecated in userprotect_entity_field_access() #330

## [9.2.79] - 2026-01-26

- Remove a patch for the View Bulk Edit module on Issue #3561886 : Implicit nullable AccountInterface parameters for PHP 8.4 compatibility #315

## [9.2.78] - 2026-01-22

- Change a patch for the Social Auth module on fix: #3564906 PHP 8.4 compatibility - Implicit nullable parameter deprecations in Social Auth module #311
- Change a patch for the OpenAPI for JSON:API module on feat: #3079209 Hide POST, PUT, and DELETE endpoints when JSON:API is configured to be read-only #313
- Change a patch for Drupal Core on Issue #3431330: Add Action Method to Add a button plugin and settings into the Active toolbar in editor - for Drupal 10.6.2 #308
- Remove a patch for Drupal core on Issue #3044656: Add a helper method to strip subdirectories from URL paths #307
- Change a patch for Drupal Core on Issue #3326684: Fix PHP8.1+ Deprecated function: mb_strtolower(): Passing null to parameter #1 () of type string is deprecated - for Drupal 10.6.2 #309
- Change a patch for Drupal Core on feat: #3080606 add Reorder Layout Builder sections -- for Drupal 10.6.2 #306
- Change a patch for the Layout Library module on Issue #3075067: Duplicate entry for key 'block_content_field__uuid__value' #304
- Remove a patch for Media Bulk Upload on fix: #3542595 Implicit nullable Request parameter for PHP 8.4 compatibility in Media Bulk Upload #297
- Remove a patch for Drupal Core on Issue #3226791: Fix Validation error saving untranslatable Media reference field #299
- Change a patch for the User protect module on Issue #3510800: (PHP 8.4) Fixed implicitly marking parameter  as nullable is deprecated in userprotect_entity_field_access() #294
- Remove a patch for Drupal Core on Issue #3496329: Fix not loading CKEditor 5 and Tour with BigPipe enabled after Drupal 10.4 update #289

## [9.2.77] - 2026-01-18

- Remove a patch for the Diff module on Issue #3348096: Fix Entity queries must explicitly set whether the query should be access checked or not in Diff #284

## [9.2.76] - 2026-01-13

- Remove a patch for the Default Content module on fix: #3470061 [PHP 8.4] Fix implicitly nullable type declarations #275

## [9.2.75] - 2026-01-12

- Remove a patch for the Smart Trim module on fix: #3566575 Call to undefined function _token_field_label() #273

## [9.2.74] - 2026-01-11

- Add a patch for the Smart Trim module on fix: #3566575 Call to undefined function _token_field_label() #271
- Change a patch for the Simple OAuth (OAuth2) & OpenID Connect module on fix: #3565011 Install oauth2_scope entity type during simple_oauth_install() to prevent EntityTypeManager errors #269

## [9.2.73] - 2025-12-29

- Add a patch for the Simple OAuth (OAuth2) & OpenID Connect module on fix: #3565011 Install oauth2_scope entity type during simple_oauth_install() to prevent EntityTypeManager errors #264

## [9.2.72] - 2025-12-28

- Change a patch for Drupal Core on Issue #3080606: Reorder Layout Builder sections #239
- Add a patch for the Panels module on fix: #3534531 php 8.4 compatibility issue #259
- Add patch for the Page Manager module on fix: #3536704 PHP 8.4 implicit nullable parameters #258
- Add a patch for Schemata module on fix: #3523349 PHP 8.4: Implicitly nullable parameter declarations deprecated #243
- Add a patch for the Social Auth module on fix: #3564906 PHP 8.4 compatibility – Implicit nullable parameter deprecations in Social Auth module #256
- Add a patch for Schemata module on fix: #3523349 PHP 8.4: Implicitly nullable parameter declarations deprecated #243
- Add a patch for the OpenAPI module on fix: #3523346 PHP 8.4: Implicitly nullable parameter declarations deprecated #236
- Add a patch for the Content Planner module on fix: #3542886 PHP 8.4 Support fixes #240
- Add a patch for the Paragraphs Previewer module on fix: #3538671 PHP 8.4 compatibility with implicit nullable parameters in ParagraphsPreviewController #238
- Add a patch for the neilime/php-css-lint library on fix: #3498301 PHP 8.4 compatibility to fix PHP 8.4 deprecation warning for implicit nullable parameter in CssLint Linter #252
- Add a patch for the Layout Builder Component Attributes on fix: #3498301 PHP 8.4 compatibility implicit nullable SectionStorageInterface parameter #234
- Add a patch for the Google Analytics module on fix: #3562288 PHP 8.4 - Implicit Nullable Parameters for Google Analytics #241
- Add a patch for the Default Content on fix: #3470061 [PHP 8.4] Fix implicitly nullable type declarations #235
- Add a patch for the User Protect module on Issue #3510800: (PHP 8.4) Fixed implicitly marking parameter  as nullable is deprecated in userprotect_entity_field_access() #231
- Add a patch for the Media Bulk Upload module on fix: #3542595 Implicit nullable Request parameter for PHP 8.4 compatibility in Media Bulk Upload #230
- Add a patch for the WebP module on Issue #3561953 : PHP 8.4 implicit nullable & constructor parameter order issues in WebP FileDownloadController #229
- Add a patch for Views Build Edit module on Issue #3561886 : Implicit nullable AccountInterface parameters for PHP 8.4 compatibility in Views Bulk Edit #228
- Add a patch for the Config Ignore module on Issue #3561884 : Implicit nullable Request parameter for PHP 8.4 compatibility in Config Ignore #226
- Add a patch for the Rabbit Hole module on fix: #3516167 Multiple Implicit Nullable Parameters for PHP 8.4 Compatibility #237
- Update Drupal Core to ~10.6.0 #221

## [9.2.71] - 2025-11-23

- Remove a patch for Issue #3421309: Fix Unable to save Access Unpublished settings form due to TypeError in Drupal Core Render Element::children() #216

## [9.2.70] - 2025-09-08

- Add a patch for the Content Planner module on Issue #3545519: Fix Prevent fatal error when entity cannot be loaded #206

## [9.2.69] - 2025-09-04

- Change a patch for the Redirect module on Issue #3057250: Validation issue on adding url redirect after 8.x-1.12 was released #198
- Change a patch for the Redirect module on Issue #3057250: Validation issue on adding url redirect after 8.x-1.12 was released #198

## [9.2.68] - 2025-09-03

- Add a patch for the Views Bulk Edit module on Issue #3544584: Change default Change method to Replace the current value when configuring Modify field values action #204

## [9.2.67] - 2025-08-30

- Add  a patch for the Redirect module on Issue #2879648: Redirects from aliased paths aren't triggered after 8.x-1.12 was released #199
- Add a patch for Drupal Core on Issue #3538500: Fix block plugin not found warnings during Drush installation #201
- Add a patch for the Scheduler content moderation integration module on Issue #3543642: Fix duplicates bundles for cleaner output #200
- Change a patch for the Redirect module on Issue #2879648: Redirects from aliased paths aren't triggered after 8.x-1.12 was released #199
- Change a patch for the Redirect module on Issue #3057250: Validation issue on adding url redirect after 8.x-1.12 was released #198

## [9.2.66] - 2025-08-25

- Remove a patch for the CKEditor Media Embed Plugin module on Issue #3444588: Switch from base_path to origin_url to fix issues when retrieving the path of the CKEditor plugins for use in a URL #194

## [9.2.65] - 2025-08-21

- Add a patch for the DropzoneJS module on Issue #3542463: Fix TypeError: count(): Argument #1 () must be of type Countable|array, null given in DropzoneJsUploadForm::validateUploadElement() #192

## [9.2.64] - 2025-08-11

- Add a patch for Access Unpublished module on Issue #3421309: Fix Unable to save 'Access Unpublished' settings form due to TypeError in Drupal\Core\Render\Element::children() #177

## [9.2.63] - 2025-07-30

- Change the path for Varbase Patches storage branch with refs/heads/patches for the patches branch #187

## [9.2.62] - 2025-07-02

- Remove a patch for Issue #3531194: D11.2 / D10.5: Uncaught CKEditorError: Cannot read properties of undefined (reading viewUid) #172

## [9.2.61] - 2025-06-30

- Add a patch for Editor Advanced link module on Issue #3531194: D11.2 / D10.5: Uncaught CKEditorError: Cannot read properties of undefined (reading viewUid) #168

## [9.2.60] - 2025-06-23

- Remove a patch for Drupal Core on Issue #3413079: Cannot read properties of null (reading 'nodeType') on node.page.body #162
- Remove a patch for Drupal Core on Issue #2869592: Disabled update module shouldn't produce a status report warning #161
- Update Drupal Core from ~10.4.0 to ~10.5.0 #157

## [9.2.59] - 2025-05-15

- Remove a patch for the Tour module on #3506084: Remove the Tour module does not have integration with Navigation warning when saving any config as Tour 2.0.9 was released #151

## [9.2.58] - 2025-05-08

- Remove a patch Drupal Core on Issue #3458067: Fix contextual links disappear intermittently leading to console errors #150

## [9.2.57] - 2025-04-23

- Remove a patch for Block Class module on Issue #3467450: Failsafe conversion of block_classes_stored after Block Class 4.0.1 was released #149

## [9.2.56] - 2025-04-23

- Remove a patch for Field Group module on Issue #2969051: Fix HTML5 validation prevents submission in tabs #147
- Remove a patch for Field Group module on Issue #3491233: Fix Drupal 10.4 RC1 error with field_ui.js after Field Group 4.0.0 stable was released #146

## [9.2.55] - 2025-03-29

- Add a patch for Block Class module on Issue #3493849: Argument #1 () must be of type array, string given #145
- Add a patch for Block Class module on Issue #3467450: Failsafe conversion of block_classes_stored #144

## [9.2.54] - 2025-02-16

- Change a path for Drupal Core on Issue #2741877: Nested modals don't work: opening a modal from a modal closes the original #133

## [9.2.53] - 2025-02-12

- Change a patch for Tour module on Issue #3506084: Remove the Tour module does not have integration with Navigation warning when saving any config #132
- Remove a patch for Layout Builder Restrictions on Issue #3491116: Fix inlineBlocksAllowedinContext() not checking for View Display in Entity View Mode Restriction #131

## [9.2.52] - 2025-02-12

- Add a patch for Layout Builder Restriction on Issue #3491116: Fix inlineBlocksAllowedinContext() not checking for View Display in Entity View Mode Restriction #130
- Add a patch for Tour module on Issue #3506084: Remove the Tour module does not have integration with Navigation warning when saving any config #129
- Remove Documentation for 10.1.0 Until Stable Release #128

## [9.2.51] - 2025-02-06

- Change a patch for Drupal Core on Issue #2741877: Nested modals don't work: opening a modal from a modal closes the original #127

## [9.2.50] - 2025-02-05

- Remove a patch for Scheduler module on Issue #3498553: BC event class aliases are not always being loaded #126

## [9.2.49] - 2025-01-26

- Add a patch for Drupal Core on Issue #3497061: Allow recipe input values in array keys #122

## [9.2.48] - 2025-01-20

- Add a patch for Field Group module on Issue #2969051: Fix HTML5 validation prevents submission in tabs #118
- Add a patch for Field Group on Issue #3491233: Fix Drupal 10.4 RC1 error with field_ui.js #117
- Add a patch for Scheduler module on Issue #3498553: Sheduler upgrade 2.2.0 and content planner 8.x-1.2 #116
- Remove a patch for Real-time SEO module on Issue #3362165: Fix Deprecated function: Creation of dynamic property #115

## [9.2.47] - 2025-01-14

- Remove a patch for Drupal Core on Issue #3165435: Fix tour <front> route as route name when a selected node had been set as the front page for the site #113

## [9.2.46] - 2025-01-04

- Change a patch for Inline Entity Form module on Issue #3136514: IEF complex widget: Re-ordering / weight sometimes not updated #111
- Change a patch for Drupal Core on Issue #3496329: Fix not loading CKEditor 5 and Tour with BigPipe enabled after Drupal 10.4 update #110
- Change a patch for Drupal Core on Issue #3496329: Fix not loading CKEditor 5 and Tour with BigPipe enabled after Drupal 10.4 update #110

## [9.2.45] - 2024-12-31

- Add a patch for Drupal Core on Issue #3496329: Fix not loading CKEditor 5 and Tour on existing content after Drupal 10.4 update #109
- Add a patch for Inline Entity Form module on Issue #2913571: Add a setting to enable/disable inline editing for existing entities #108
- Change a patch for Inline Entity Form on Issue #3136514: IEF complex widget: Re-ordering / weight sometimes not updated to work with IEF ~3.0 #107
- Remove a patch for Inline Entity Form module on Issue #3143422: Allow to hide the Edit button in Complex widget #106
- Update Drupal Core from ~10.3.0 to ~10.4.0 for Varbase Patches #105

## [9.2.44] - 2024-12-08

- Remove a patch for Editoria11y Accessibility Checker module on Issue #3492469: Fix Error: Call to Member Function id() on Null in editoria11y Page Attachments() During Content Type Creation #103

## [9.2.43] - 2024-12-08

- Add a patch for Editoria11y Accessibility Checker module on Issue #3492469: Fix Error: Call to Member Function id() on Null in editoria11y Page Attachments() During Content Type Creation #102

## [9.2.42] - 2024-12-08

- Remove a patch for Content Moderation Notifications module on Issue #3347958: Fix Entity queries must explicitly set whether the query should be access checked or not in Content Moderation Notifications #101

## [9.2.41] - 2024-12-02

- Change a patch for the Default Content module on Issue #3160146: Add a Normalizer and Denormalizer to support Layout Builder #100

## [9.2.40] - 2024-11-17

- Remove a patch for Security Review module on Issue #3463712: Fix fatal error when pressing Run checklist button #98

## [9.2.39] - 2024-11-13

- Change a patch for the Default Content module on Issue #3160146: Add a Normalizer and Denormalizer to support Layout Builder #97
- Remove a patch for Varbase 9.1.x profile on Issue #3479338: Fix style for active menu in Admin Toolbar on Claro Theme after updating to Drupal Core 10.3.6 #96
- Update the README.md file after the 10.1.x new branch #94

## [9.2.38] - 2024-10-08

- Add a patch for Varbase 9.1.x profile on Issue #3479338: Fix style for active menu in Admin Toolbar on Claro Theme after updating to Drupal Core 10.3.6 #88

## [9.2.37] - 2024-10-03

- Remove a patch for Drupal Core on Issue #3457168: Since twig/twig 3.9: error with twig_escape_filter function usage in /core/lib/Drupal/Core/Template/TwigExtension.php #87

## [9.2.36] - 2024-10-01

- Remove the patch for JSON:API Extras on Issue #3473990: Fix PHP Fatal error on declaration of the normalize function must be compatible with normalize function return type after JSON:API Extras 8.x-3.26 was released #85

## [9.2.35] - 2024-09-12

- Add a commit patch for JSON:API Extras on Issue #3473990: Fix PHP Fatal error on Declaration of the normalize function must be compatible with normalize function return type after Schemata 8.x-1.0 was released #83

## [9.2.34] - 2024-09-12

- Add a patch for Drupal Core on Issue #3457168: Since twig/twig 3.9: error with twig_escape_filter function usage in /core/lib/Drupal/Core/Template/TwigExtension.php #82

## [9.2.33] - 2024-09-04

- Remove a patch for Issue #3471821: Fix The specified library bootstrap_barrio/messages does not exist issue #81

## [9.2.32] - 2024-09-03

- Add a patch for Bootstrap 4 Barrio theme on Issue #3471821: Fix The specified library bootstrap_barrio/messages does not exist issue #80

## [9.2.31] - 2024-08-15

- Remove a patch for Webform Views Integration module on __ Issue #3467786: Fix Major error causes WSOD Error: Uncaught TypeError __ after webform_views 8.x-5.4 was released #76

## [9.2.30] - 2024-08-13

- Remove a patch for Password Policy module on Issue #3465364: Fix Fatal error when changing password when password_policy_history is enabled after password_policy 4.0.3 was released #74

## [9.2.29] - 2024-08-13

- Add a patch for Webform Views Integration module on Issue #3467786: Fix Major error causes WSOD Error: Uncaught TypeError #7

## [9.2.28] - 2024-08-13

- Remove a patch for Webform Views Integration module on Issue #3386492: Fix Fatal error on Drupal 9/10 : ArgumentCountError: Too few arguments to function EntityViewsData::__construct(), 6 passed after webform_views 8.x-5.3 was released #72

## [9.2.27] - 2024-08-11

- Update patches for the Redirect module after redirect 8.x-1.10 was released #70
- Remove a patch for Entity Embed module on Issue #3466609: Entity Embed fails to install after Embed module update #71

## [9.2.26] - 2024-08-07

- Add a patch for Entity Embed on Issue #3466609: Entity Embed fails to install after Embed module update #68

## [9.2.25] - 2024-08-07

- Add a patch for Password Policy on Issue #3465364: Fatal error when changing password when password_policy_history is enabled #67

## [9.2.24] - 2024-08-03

- Remove a patch for Admin Toolbar module on Issue #3338408: Resolve access check errors for D10 compatibility after admin toolbar 3.5.0 was released #66

## [9.2.23] - 2024-08-01

- Add a patch for Drupal Core on Issue #3465033: Fix not saving addItemToToolbar recipe action for divider | (vertical separator) or wrapping - items to CKEditor 5 #65

## [9.2.22] - 2024-07-30

- Remove a patch for the Email Registration module on Issue #3456461: [2.x] Login fails with Drupal 10.3 after Email Registration 2.0.0-rc6 was released #63

## [9.2.21] - 2024-07-25

- Add the patch for Security Review module on Issue #3463712: Fix fatal error when pressing Run checklist button #62

## [9.2.20] - 2024-07-13

- Remove the patch for OpenAPI on Issue #3362322: PHP 8.2 Deprecations #57

## [9.2.19] - 2024-07-08

- Add a patch for Drupal Core 10.3.1 on Issue #3459881: Fix TypeError: implode(): Argument #1 () must be of type array, string given in implode() (line 537 of core/lib/Drupal/Core/Field/WidgetBase.php) #56

## [9.2.18] - 2024-07-07

- Add a patch for Node Edit Protection module on Issue #3455823: Fix the warning issue that occurs when pressing the save submit button in the Gin Admin theme #55

## [9.2.17] - 2024-07-02

- Add a patch for Varbase Core CKEditor 5 on Issue #3457431: Fix validation warnings when saving text format by remove inactive filters from the list of filters to validate for the text format #52

## [9.2.16] - 2024-06-30

- Add a patch for Drupal Core on Issue #3458067: Fix contextual links disappear intermittently leading to console errors #51

## [9.2.15] - 2024-06-29

- Add a TEMP patch for Drupal Core Big Pipe module on Issue #3456176: 10.3 upgrade now missing status-message theme suggestions #50

## [9.2.14] - 2024-06-25

- Add a patch for the Email Registration module on Issue #3456461: [2.x] Login fails with Drupal 10.3 #49

## [9.2.13] - 2024-06-20

- Update the list of patches for Drupal Core to be compatible with Drupal ~10.3.0 #43
- Update the list of patches for Drupal Core to be compatible with Drupal ~10.3.0 #43
- Update the list of patches for Drupal Core to be compatible with Drupal ~10.3.0 #43
- Update the list of patches for Drupal Core to be compatible with Drupal ~10.3.0 #43

## [9.2.12] - 2024-06-20

- Restrict old list of Drupal core's patches to Drupal ~10.2.0 in the 9.2.x branch and release the 9.2.12 tag #41

## [9.2.11] - 2024-06-06

- Remove the committed patch for Views Bulk Operations (VBO) module to Issue #3334229: Update existing 'node' entity while changing the ID is not supported when using delete action after VBO 4.2.7 #36

## [9.2.10] - 2024-05-15

- Remove all patches for the Content Lock module as they are committed in 2.4.0 #24

## [9.2.9] - 2024-05-05

- Remove all patches for drupal/ckeditor in the 9.2.x branch #20

## [9.2.8] - 2024-05-01

- Add the patch for Issue #3444588: Switch from base_path to origin_url to fix issues when retrieving the path of the CKEditor plugins for use in a URL #19

## [9.2.7] - 2024-04-16

- Add a patch for Drupal Core to Add Action Method to Add a button plugin and settings into the Active toolbar in editor #12

## [9.2.6] - 2024-04-14

- Add a patch for the Page Manager module to fix Issue #3438993: Some mandatory parameters are missing (machine_name, step) to generate a URL for route entity.page.devel_load #11

## [9.2.5] - 2024-04-08

- Remove the committed patch for Issue #3348548: Fix Entity queries must explicitly set whether the query should be access checked or not in Password Policy #10

## [9.2.4] - 2024-04-07

- Remove the Drupal Recipes patch from old Varbase 9 versions #8

## [9.2.3] - 2024-04-07

- Update Drupal Recipes patch to work with latest Drupal version #6

## [9.2.2] - 2024-04-07

- Update Drupal Recipes patch to work with latest Drupal version #6
- Update the README.md and composer.json with info #5

## [9.2.1] - 2024-04-07

- Update the README.md and composer.json with info

## [9.2.0] - 2024-04-04

- Initial tracked release on the `9.2.x` branch.

