# Changelog — Vardot/varbase-patches (`10.1.x`)

All notable changes on the `10.1.x` branch of [`Vardot/varbase-patches`](https://github.com/Vardot/varbase-patches), newest first.
Each release lists the commits — merged pull requests and the drupal.org issues they reference — since the previous release.
`#N` links to the pull request; 7-digit `#NNNNNNN` refs are drupal.org issues. Generated from git history.

## [Unreleased]

- Add a patch for the Schema.org Metatag module on Issue #3602680: Automated Drupal 12 compatibility fixes for schema_metatag 3.0.x-dev -- allow Drupal 12 in the info files: Drupal 12 refuses to install the modules of Schema.org Metatag 3.1.1, whose info files stop at `^11`. `schema_metatag--2027-01-02--3602680--mr-146-info-files.patch` adds `^12` to the 25 info files ([#3602680](https://www.drupal.org/i/3602680), [MR !146](https://git.drupalcode.org/project/schema_metatag/-/merge_requests/146), [#1413](https://github.com/Vardot/varbase-patches/issues/1413))
- Change a patch for the openai-php/client library on fix: PHP 8.4 compatibility - TypeError when API returns null for results array -- after 1.0.0 was released: 1.0.0 rewrote the line that `openai-php--client--2025-12-30--pr-725.patch` changes, which stopped `composer install`. `openai-php--client--2027-01-01--pr-725.patch` applies to 0.13.0 up to 1.0.0; the test project requires `openai-php/client` `~0.20 || ~1.0` ([openai-php/client#725](https://github.com/openai-php/client/pull/725), [#1402](https://github.com/Vardot/varbase-patches/issues/1402))
- Remove a patch for the Editoria11y module on Issue #3625548: TypeError in the dialog:aftercreate listener when the checker panel is not on the page (setting 'zIndex'): included upstream in Editoria11y 3.0.18, whose new dialog code no longer touches the checker panel. The patch file stays on the `patches` branch ([#3625548](https://git.drupalcode.org/project/editoria11y/-/work_items/3625548), [#1399](https://github.com/Vardot/varbase-patches/issues/1399))
- Remove a patch for the Schema.org Metatag module on Issue #3602680: Automated Drupal 12 compatibility fixes for schema_metatag 3.0.x-dev: included upstream in Schema.org Metatag 3.1.1 ([#3633606](https://git.drupalcode.org/project/schema_metatag/-/work_items/3633606)). The patch file stays on the `patches` branch ([#3602680](https://www.drupal.org/i/3602680), [#1388](https://github.com/Vardot/varbase-patches/issues/1388))
- Remove a patch for the Views Bulk Operations (VBO) module on Issue #3624972: Convert unsupported service lazy loading: included upstream in Views Bulk Operations (VBO) 4.4.12. The patch file stays on the `patches` branch ([#3624972](https://www.drupal.org/i/3624972), [#1376](https://github.com/Vardot/varbase-patches/issues/1376))
- Remove a patch for the CKEditor Anchor Link module on Issue #3639592: CKEditor 5 does not start on Drupal 12: the plugin loads before the DLL shim: CKEditor Anchor Link 3.1.1 loads the shim before its plugin itself, and `anchor_link--2026-12-23--3639592--mr-42.patch` no longer applies to it. The patch file stays on the `patches` branch ([#3639592](https://git.drupalcode.org/project/anchor_link/-/work_items/3639592), [#3639595](https://git.drupalcode.org/project/anchor_link/-/work_items/3639595), [#1370](https://github.com/Vardot/varbase-patches/issues/1370))
- Add a patch for the Autosave Form module on Issue #3642562: Drupal 12 compatibility: allow installing, and fix the CKEDITOR.on() error with CKEditor 5: on Drupal 12, Autosave Form 8.x-1.12: `js/autosave_form.js` calls `CKEDITOR.on()`, an API the `CKEDITOR` global of CKEditor 5 does not have: `CKEDITOR.on is not a function` on node forms. `autosave_form--2026-12-24--3642562--mr-44-ckeditor-on.patch` carries the `js/autosave_form.js` hunk of upstream MR !44 (open, green); the test project requires `drupal/autosave_form` `~1.12` ([#3642562](https://www.drupal.org/i/3642562), [MR !44](https://git.drupalcode.org/project/autosave_form/-/merge_requests/44), [#1360](https://github.com/Vardot/varbase-patches/issues/1360))
- Add a patch for the CKEditor 5 Premium Features module on Issue #3649293: The Content templates plugin replaces CKEditor 5's UI Template class on window.CKEDITOR and breaks other plugins: on Drupal 12, CKEditor 5 Premium Features 2.0.0 sets `window.CKEDITOR.Template` to its Content templates plugin, replacing the UI `Template` class of CKEditor 5 on every text format, so the AI Assistant of AI CKEditor fails with `e.to is not a function` and its button never shows. `ckeditor5_premium_features--2026-12-24--3649293--mr-61.patch` carries upstream MR !61 (open), which exposes the plugin as `CKEDITOR.ContentTemplates`; the test project requires `drupal/ckeditor5_premium_features` `~2.0` ([#3649293](https://www.drupal.org/i/3649293), [MR !61](https://git.drupalcode.org/project/ckeditor5_premium_features/-/merge_requests/61), [#1359](https://github.com/Vardot/varbase-patches/issues/1359))
- Add a patch for the Gin theme on Drupal 12: register the hooks of its includes/*.theme files in a Hook class: on Drupal 12, Gin 5.0.18 keeps 37 hooks in `includes/*.theme`, where core no longer looks, so the sticky action bar, the form, page and toolbar preprocessing and the theme suggestions are gone. Adds `src/Hook/GinHooks.php`, a class with a `#[Hook]` method per hook that calls the existing function; no Gin file is changed. Gin closed its Drupal 12 issue without a fix ([#3598596](https://git.drupalcode.org/project/gin/-/work_items/3598596), [#3598644](https://git.drupalcode.org/project/gin/-/work_items/3598644), [#1353](https://github.com/Vardot/varbase-patches/issues/1353))
- Change a patch for the Editoria11y module on Issue #3625548: TypeError in the dialog:aftercreate listener when the checker panel is not on the page (setting 'zIndex') -- guard on the style of the panel element: the first patch guarded on `Drupal.Ed11y.UI.panelElement`, an empty object until the checker draws its panel, so the error stayed. Upstream MR !118 now guards on `panelElement?.style`. `editoria11y--2026-12-23--3625548--mr-118-panel-style.patch` replaces `editoria11y--2026-12-23--3625548--mr-118.patch`, which stays on the `patches` branch ([#3625548](https://git.drupalcode.org/project/editoria11y/-/work_items/3625548), [#1349](https://github.com/Vardot/varbase-patches/issues/1349))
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
- Add a patch for the Taxonomy Manager module on Issue #3610451: Automated Drupal 12 compatibility fixes for taxonomy_manager 2.0.x-dev: on Drupal 12, Taxonomy Manager 2.0.23 uses the removed `REQUIREMENT_OK` constant in `taxonomy_manager_requirements()`, so the status report and every page that reads the requirements (`/admin/config`) end in a fatal error. Upstream MR !91 without its test file, which the release tarball does not ship ([#3610451](https://git.drupalcode.org/project/taxonomy_manager/-/work_items/3610451), [MR !91](https://git.drupalcode.org/project/taxonomy_manager/-/merge_requests/91), [#1275](https://github.com/Vardot/varbase-patches/issues/1275))
- Add a patch for the Tagify module on Drupal 12: pass the Choice constraint options of the config schema as named options: on Drupal 12, Tagify 2.0.7: `tagify_ai_suggestions.schema.yml` of the Tagify AI Suggestions submodule gives one `Choice` constraint the options as a plain list, which `ConstraintManager::create()` rejects (`$options must be an associative array or NULL.`) when that config is validated. `tagify--2026-12-23--choice-constraint-named-options.patch` stores the minimal change, only the Choice lines (no upstream issue or MR carries it yet: the upstream issue is waiting to be filed) (upstream issue to be filed, [#1254](https://github.com/Vardot/varbase-patches/issues/1254))
- Add a patch for the Views Bulk Operations (VBO) module on Issue #3645191: Drupal 12 compatibility fixes -- Choice constraint named options of the config schema: on Drupal 12, Views Bulk Operations (VBO) 4.4.11: `views_bulk_operations.views.schema.yml` (`show_multipage_selection_box`, `show_select_all`) gives 2 `Choice` constraints the options as a plain list, which `ConstraintManager::create()` rejects (`$options must be an associative array or NULL.`) when that config is validated. `views_bulk_operations--2026-12-23--3645191--mr-188-choice-constraint.patch` stores the config schema hunk of upstream MR [!188](https://git.drupalcode.org/project/views_bulk_operations/-/merge_requests/188) of [#3645191](https://www.drupal.org/i/3645191) (open, green), added to the MR after `views_bulk_operations--2026-12-20--3645191--mr-188.patch` was stored; that file stays as it is ([#3645191](https://www.drupal.org/i/3645191), [#1249](https://github.com/Vardot/varbase-patches/issues/1249))
- Add a patch for the RoleAssign module on Issue #3602595: Saving a user returns a 500 on Drupal 12: roleassign_user_presave() reads the removed original property: on Drupal 12, RoleAssign 2.0.3: `roleassign_user_presave()` reads `$account->original`, a property Drupal 12 removed: `Call to a member function getRoles() on null`, and saving a user returns a 500. `roleassign--2026-12-23--3602595--mr-16.patch` carries upstream MR !16 (open); the test project requires `drupal/roleassign` `~2` ([#3602595](https://git.drupalcode.org/project/roleassign/-/work_items/3602595), [#1235](https://github.com/Vardot/varbase-patches/issues/1235))
- Add a patch for the Revision Log Default module on Issue #3602552: Automated Drupal 12 compatibility fixes for revision_log_default 1.x-dev: on Drupal 12, Revision Log Default 1.4 reads the removed `$entity->original` property, so every update of a revisionable entity that is not moderated ends in `Call to a member function hasField() on null` (publishing a Canvas page, editing content). `revision_log_default--2026-12-23--3602552--mr-6.patch` carries upstream MR !6 (open); the test project requires `drupal/revision_log_default` `~1.0` ([#3602552](https://git.drupalcode.org/project/revision_log_default/-/work_items/3602552), [#1239](https://github.com/Vardot/varbase-patches/issues/1239))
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
- Remove a patch for the Easy Email module on fix: #3611615 Non-canonical cast (boolean) in EmailAttachmentEvaluator is deprecated in PHP 8.4: Varbase Email 10.2.x requires Easy Email `^4`; 4.0.0 has the fix and the 3.0.x patch no longer applies, which stopped `composer install` ([#3611615](https://www.drupal.org/i/3611615), [#1167](https://github.com/Vardot/varbase-patches/issues/1167))
- Add a patch for the Login Destination module on Issue #3648990: Request::get() is removed in Symfony 8: fatal error on Drupal 12: on Drupal 12, Login Destination 8.x-2.0-beta10: `LoginDestinationManager` calls `Request::get()`, which Symfony 8 removed: a fatal error on user save or login. `login_destination--2026-12-23--3648990--request-query-get.patch` backports the query bag read that 8.x-2.x has since commit f379c6c, not released ([#3648990](https://www.drupal.org/i/3648990), [#1163](https://github.com/Vardot/varbase-patches/issues/1163))
- Add a patch for the ECA VBO module on Issue #3648987: execute() of the actions is not compatible with ExecutableInterface on Drupal 12: on Drupal 12, ECA VBO 2.2.2: the four actions declare `execute(): void`, which is not compatible with the core `ExecutableInterface::execute(?object $object = NULL)` signature: a PHP fatal error when the action plugins are discovered. `eca_vbo--2026-12-23--3648987--execute-signature.patch` stores MR !8 ([#3648987](https://www.drupal.org/i/3648987), [#1157](https://github.com/Vardot/varbase-patches/issues/1157))
- Add a patch for the ECA Webform module on Issue #3541639: execute() of the actions is not compatible with ExecutableInterface on Drupal 12: on Drupal 12, ECA Webform 2.0.x-dev (c3443fa): the four actions narrow the argument of `execute()` to a Webform or Webform submission, which is not compatible with the core `ExecutableInterface::execute(?object $object = NULL)` signature: a PHP fatal error when the action plugins are discovered. `eca_webform--2026-12-23--3541639--execute-signature.patch` is a minimal fix written here; upstream issue filed, merge request to follow ([#3541639](https://www.drupal.org/i/3541639), [#1140](https://github.com/Vardot/varbase-patches/issues/1140))
- Add a patch for the Password Policy module on Issue #3615261: Add CacheableMetadata parameter to getDefaultOperations(): on Drupal 12, Password Policy 4.0.3: `PasswordPolicyListBuilder::getDefaultOperations()` lacks the `CacheableMetadata` argument of the core `ConfigEntityListBuilder`: a PHP fatal error when the class loads. `password_policy--2026-12-23--3615261--mr-124.patch` stores MR !124 ([#3615261](https://www.drupal.org/i/3615261), [#1139](https://github.com/Vardot/varbase-patches/issues/1139))
- Add a patch for the Configuration Split module on Issue #3596578: Automated Drupal 12 compatibility fixes for config_split 2.0.x-dev: on Drupal 12, Configuration Split 2.0.2: `ConfigSplitEntityListBuilder::getDefaultOperations()` lacks the `CacheableMetadata` argument and `SplitImportExportSubscriber::getSubscribedEvents()` lacks the `array` return type: PHP fatal errors when the classes load. `config_split--2026-12-23--3596578--drupal-12-signatures.patch` is a minimal fix written here; the upstream issue has no merge request yet ([#3596578](https://www.drupal.org/i/3596578), [#1138](https://github.com/Vardot/varbase-patches/issues/1138))
- Add a patch for the Content Lock module on Issue #3596668: Automated Drupal 12 compatibility fixes for content_lock 3.x-dev: on Drupal 12, Content Lock 3.0.0: `Plugin\Action\BreakLock::execute(?ContentEntityInterface $object = NULL)` is not compatible with the core `ExecutableInterface::execute(?object $object = NULL)` signature: a PHP fatal error when the action plugins are discovered. `content_lock--2026-12-23--3596668--breaklock-execute-signature.patch` is a minimal fix written here; the upstream issue has no merge request yet ([#3596668](https://www.drupal.org/i/3596668), [#1137](https://github.com/Vardot/varbase-patches/issues/1137))
- Change a patch for the Default Content module on Issue #3160146: Add Layout Builder Normalizer and Denormalize -- rebase on the 2.0.x Drupal 12 commit: on Drupal 12, Composer resolves Default Content to `dev-2.0.x`, where the old patch file no longer applies and was skipped. `default_content--2026-12-23--3160146--mr-15--rebased-on-70ee532.patch` stores MR !15 rebased on 70ee532 ([#3160146](https://www.drupal.org/i/3160146), [#1134](https://github.com/Vardot/varbase-patches/issues/1134))
- Add a patch for the ECA Tamper module on Issue #3582658: Fix the deprecations reported on Drupal 11.5: on Drupal 12, ECA Tamper 2.0.11: `Plugin\Action\Tamper::execute(): void` is not compatible with the core `ExecutableInterface::execute(?object $object = NULL)` signature: a PHP fatal error when ECA Tamper loads. `eca_tamper--2026-12-23--3582658--commit-a92b4c9.patch` carries only the Tamper action hunk of commit a92b4c9, not released ([#3582658](https://www.drupal.org/i/3582658), [#1131](https://github.com/Vardot/varbase-patches/issues/1131))
- Add a patch for the Tamper module on Issue #3620786: Support Drupal 12: on Drupal 12, Tamper 8.x-1.0: `TamperManager::getSortedDefinitions()` is not compatible with the core `CategorizingPluginManagerInterface` signature (`string $label_key = 'label'`): a PHP fatal error when ECA Tamper loads. `tamper--2026-12-23--3620786--mr-65.patch` carries only the TamperManager hunks of MR !65 ([#3620786](https://www.drupal.org/i/3620786), [#1128](https://github.com/Vardot/varbase-patches/issues/1128))
- Change a patch for the Layout Builder Advanced Permissions module on Issue #3599564: Automated Drupal 12 compatibility fixes for layout_builder_perms 2.2.1 -- add the SectionStorage attribute of the overrides storage: on Drupal 12, the `@SectionStorage` annotation of Layout Builder Advanced Permissions 2.2.1 passes the `EntityHasField` option as a string, a `TypeError` on entity save. `layout_builder_perms--2026-12-23--3599564--mr-31--commit-8902716.patch` stores MR !31 at commit 8902716 ([#3599564](https://www.drupal.org/i/3599564), [#1124](https://github.com/Vardot/varbase-patches/issues/1124))
- Add a patch for the Layout Builder Advanced Permissions module on Issue #3599564: Automated Drupal 12 compatibility fixes for layout_builder_perms 2.2.1: on Drupal 12, Layout Builder Advanced Permissions 2.2.1: `LayoutBuilderPermissionPluginContextProviderBase::getSubscribedEvents()` has no `array` return type, a PHP fatal error, and `LayoutBuilderPermissionPluginManager` only supports annotation-based discovery, which Drupal 12 no longer allows. `layout_builder_perms--2026-12-23--3599564--mr-31.patch` stores MR !31 ([#3599564](https://www.drupal.org/i/3599564), [#1120](https://github.com/Vardot/varbase-patches/issues/1120))
- Add a patch for the Entity Usage module on Issue #3633572: SiteDomains fails with a TypeError when an entity is saved without a request: on Drupal 12, Entity Usage 5.0.1: `SiteDomains::__construct()` passes a NULL base URL to `mb_strtolower()` when there is no routed request, for example when a recipe is applied from the command line: a TypeError. `entity_usage--2026-12-22--3633572--mr-264.patch` stores MR !264 (the base URL is only used when there is one, with the current request as fallback) ([#3633572](https://git.drupalcode.org/project/entity_usage/-/work_items/3633572), [#1111](https://github.com/Vardot/varbase-patches/issues/1111))
- Add a patch for the Schemata module on Issue #3623694: Drupal 12 Support: on Drupal 12, Schemata 8.x-1.1: `TypeMapperPluginManager` of Schemata JSON Schema only supports annotation-based discovery, which Drupal 12 no longer allows: a fatal error when a JSON schema is built. `schemata--2026-12-22--3623694--mr-31.patch` stores MR !31 (a `TypeMapper` attribute with the annotation kept, the module's type mappers on the attribute, `core_version_requirement: ^10.3 || ^11 || ^12`) ([#3623694](https://git.drupalcode.org/project/schemata/-/work_items/3623694), [#1110](https://github.com/Vardot/varbase-patches/issues/1110))
- Add a patch for the Layout Builder Blocks module on Issue #3599540: Automated Drupal 12 compatibility fixes for layout_builder_blocks 1.1.x-dev: on Drupal 12, Layout Builder Blocks 1.1.3: `BlockComponentRenderArraySubscriber::getSubscribedEvents()` has no `array` return type: a PHP fatal error with Symfony 8 when the container builds. `layout_builder_blocks--2026-12-22--3599540--mr-12.patch` stores the runtime part of MR !12 (the return type and `core_version_requirement: ^9.3 || ^10 || ^11 || ^12`), without its composer.json hunk ([#3599540](https://www.drupal.org/project/layout_builder_blocks/issues/3599540), [#1100](https://github.com/Vardot/varbase-patches/issues/1100))
- Add a patch for the ECA Metatag module on Issue #3541626: Drupal 12: execute() of the actions is not compatible with ExecutableInterface: on Drupal 12, ECA Metatag 2.0.2 and 2.0.x-dev: `AddTag::execute()` and `SetTagValue::execute()` are not compatible with `ExecutableInterface::execute(?object $object = NULL)`: a PHP fatal error. `eca_metatag--2026-12-22--3541626--mr-4.patch` stores MR !4 (the `?object $object = NULL` parameter on both) ([#3541626](https://git.drupalcode.org/project/eca_metatag/-/work_items/3541626), [#1088](https://github.com/Vardot/varbase-patches/issues/1088))
- Add a patch for the Social Auth module on Issue #3604359: Automated Drupal 12 compatibility fixes for social_auth 4.2.x-dev: on Drupal 12, Social Auth 4.1.2 and 4.2.0-beta2: `social_auth_preprocess_login_with()` and `OAuth2ControllerBase::redirectToProvider()` call `Request::get()`, which Symfony 8 removes: the login block and the redirect to the provider fail. `social_auth--2026-12-22--3604359--mr-45.patch` stores the runtime part of MR !45 (both read `destination` from `$request->query`, and `core_version_requirement: ^10.3 || ^11 || ^12`), without its tests and composer.json hunks ([#3604359](https://www.drupal.org/project/social_auth/issues/3604359), [#1086](https://github.com/Vardot/varbase-patches/issues/1086))
- Add a patch for the Social API module on Issue #3603207: Automated Drupal 12 compatibility fixes for social_api 4.1.x-dev: on Drupal 12, Social API 4.0.2 and 4.1.0-beta1: `NetworkManager` only supports annotation-based discovery, which Drupal 12 no longer allows: a fatal error in Social Auth and every provider. `social_api--2026-12-22--3603207--mr-20.patch` stores MR !20 (a `Network` attribute with the annotation kept, so annotated provider plugins still work, and `^10.3 || ^11 || ^12`) ([#3603207](https://www.drupal.org/project/social_api/issues/3603207), [#1085](https://github.com/Vardot/varbase-patches/issues/1085))
- Add a patch for the Rabbit Hole module on Issue #3607208: Automated Drupal 12 compatibility fixes for rabbit_hole 2.0.x-dev: on Drupal 12, Rabbit Hole 2.0.0-beta3: `RabbitHoleSubscriber::getSubscribedEvents()` has no `array` return type (a PHP fatal error with Symfony 8) and the two Rabbit Hole plugin managers only support annotation-based discovery, which Drupal 12 no longer allows. `rabbit_hole--2026-12-22--3607208--mr-129.patch` stores the runtime part of MR !129 (the return type, attribute classes with the annotations kept, the module's plugins on attributes, `core_version_requirement: ^10.3 || ^11 || ^12`), without its tests and CI hunks ([#3607208](https://git.drupalcode.org/project/rabbit_hole/-/work_items/3607208), [#1084](https://github.com/Vardot/varbase-patches/issues/1084))
- Add a patch for the OpenAPI module on Issue #3601701: Automated Drupal 12 compatibility fixes for openapi 2.x-dev: on Drupal 12, OpenAPI 8.x-2.3: `OpenApiGeneratorManager` only supports annotation-based discovery, which Drupal 12 no longer allows: a fatal error as soon as the plugin managers are loaded, so Varbase API does not install. `openapi--2026-12-22--3601701--mr-25.patch` carries only the attribute class and plugin manager hunk of MR !25 ([#3601701](https://git.drupalcode.org/project/openapi/-/work_items/3601701), [#1079](https://github.com/Vardot/varbase-patches/issues/1079))
- Add a patch for the Webform module on Issue #3614713: Support CacheableMetadata parameter for entity operations: on Drupal 12, Webform 6.3.2: `WebformSubmissionListBuilder::getDefaultOperations()` and `WebformNodeReferencesListController::getDefaultOperations()` are not compatible with the core signature: a PHP fatal error on the submission and node references lists. `webform--2026-12-22--3614713--mr-909.patch` carries only the two list builder hunks of MR !909 ([#3614713](https://www.drupal.org/i/3614713), [#1066](https://github.com/Vardot/varbase-patches/issues/1066))
- Add a patch for the Webform module on Issue #3635342: Stop redeclaring $languageManager in WebformEntityStorage: core 12 types it in ConfigEntityStorage: on Drupal 12, Webform 6.3.2: `WebformEntityStorage::$languageManager` re-declares a property that core now types: a PHP fatal error. `webform--2026-12-22--3635342--commit-5a93f5f6.patch` stores commit 5a93f5f6, on 6.3.x but not released ([#3635342](https://www.drupal.org/i/3635342), [#1065](https://github.com/Vardot/varbase-patches/issues/1065))
- Add a patch for the Webform module on Issue #3537358: Support PHP attributes for plugin definitions and convert Webform's own plugins: on Drupal 12, Webform 6.3.2: `WebformElementManager` and the other four Webform plugin managers only support annotation-based discovery, which Drupal 12 no longer allows: a fatal error when Webform loads. `webform--2026-12-22--3537358--commit-3d55fc36.patch` carries only the attribute classes and plugin manager hunks of commit 3d55fc36, not released ([#3537358](https://www.drupal.org/i/3537358), [#1064](https://github.com/Vardot/varbase-patches/issues/1064))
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
- Remove a patch for the Component Libraries: Theme Server module on Issue #3456661: Update Drupal core to ^10.3 and ^11 and drop the use of the SDC experimental module: nothing on the 10.2.x line requires it ([#3456661](https://www.drupal.org/i/3456661), [#977](https://github.com/Vardot/varbase-patches/issues/977))
- Remove all patches for the Component Libraries: Blocks module: nothing on the 10.2.x line requires it ([#3365591](https://www.drupal.org/i/3365591), [#3367477](https://www.drupal.org/i/3367477), [#976](https://github.com/Vardot/varbase-patches/issues/976))
- Remove a patch for the Gin Admin theme on fix: #3583491 Using null as an array offset is deprecated error on admin/content and admin/people -- after Gin 5.0.17 was released: Gin 5.0.17 checks `row.node_field_data_langcode is not null` in `views-view-field--status.html.twig` ([#3591598](https://www.drupal.org/i/3591598)); the patch no longer applies and stopped `composer install`. A site locked to Gin 5.0.16 or earlier gets the issue back until it updates `drupal/gin` to 5.0.17 ([#3583491](https://www.drupal.org/i/3583491), [#964](https://github.com/Vardot/varbase-patches/issues/964))
- Remove a patch for the Gin Admin theme on fix: #3590827 Sticky form actions appear on node revision revert/delete confirm forms (incomplete exclusion pattern) -- after Gin 5.0.17 was released: Gin 5.0.17 carries the fix (`str_ends_with($form_id, '_confirm')` in `GinContentFormHelper`); the patch no longer applies and stopped `composer install`. A site locked to Gin 5.0.16 or earlier gets the issue back until it updates `drupal/gin` to 5.0.17 ([#3590827](https://www.drupal.org/i/3590827), [#962](https://github.com/Vardot/varbase-patches/issues/962))
- Remove a patch for the Gin Admin theme on Issue #3325263: Fix user.data ServiceNotFoundException when using Gin as distribution installer theme -- after Gin 5.0.17 was released: Gin 5.0.17 covers it: `GinSettings` takes `user.data` as optional, and [#3588053](https://www.drupal.org/i/3588053) skips `gin_preprocess_html()` and the user form alter during installation; the patch no longer applies and stopped `composer install`. A site locked to Gin 5.0.16 or earlier gets the issue back until it updates `drupal/gin` to 5.0.17 ([#3325263](https://www.drupal.org/i/3325263), [#960](https://github.com/Vardot/varbase-patches/issues/960))
- Add a patch for the Views Bulk Operations (VBO) module on Issue #3645191: Drupal 12 compatibility fixes: on Drupal 12, VBO 4.4.11's `EntityDeleteAction::execute()` and `CancelUserAction::execute()` are not compatible with `ExecutableInterface::execute(?object $object = null)`, a fatal error when the actions load. `views_bulk_operations--2026-12-20--3645191--mr-188.patch` carries only those two hunks of MR [!188](https://git.drupalcode.org/project/views_bulk_operations/-/merge_requests/188) and applies after the #3624972 patch ([#3645191](https://www.drupal.org/i/3645191), [#943](https://github.com/Vardot/varbase-patches/issues/943))
- Add a patch for the Views Bulk Operations (VBO) module on Issue #3624972: Convert unsupported service lazy loading: on Drupal 12 with symfony/dependency-injection 8.2, VBO 4.4.11's lazy autowired arguments stop the container dump ("Unable to dump a service container if a parameter is an object"). `views_bulk_operations--2026-12-20--3624972--mr-187.patch` stores MR [!187](https://git.drupalcode.org/project/views_bulk_operations/-/merge_requests/187) ([#3624972](https://www.drupal.org/i/3624972), [#938](https://github.com/Vardot/varbase-patches/issues/938))
- Remove a patch for the AI (Artificial Intelligence) module on fix: #3586873 PHP 8.5: AiAssistantForm uses a NULL entity ID as an array offset when adding an assistant -- after AI 1.5.4 was released: 1.5.4 carries MR [!2204](https://git.drupalcode.org/project/ai/-/merge_requests/2204), so `ai--2026-11-18--3586873--mr-2204.patch` no longer applies and stops `composer install`. A site locked to AI 1.5.3 or earlier gets the PHP 8.5 issue back until it updates to 1.5.4 ([#3586873](https://git.drupalcode.org/project/ai/-/work_items/3586873), [#883](https://github.com/Vardot/varbase-patches/issues/883))
- Change a patch for the Redirect module on Issue #2879648: Redirects from aliased paths aren't triggered (Drupal 11.4, RedirectPathProcessorManager approach) -- re-rolled against Redirect 8.x-1.14: Redirect 8.x-1.14 changed `redirect.services.yml`, `RedirectRepository` and the tests, so `redirect--2026-07-05--2879648--mr-202.patch` no longer applies and stops `composer install`; `redirect--2026-12-17--2879648--mr-202.patch` re-rolls it, the rest of MR [!202](https://git.drupalcode.org/project/redirect/-/merge_requests/202) is unchanged and still unmerged upstream. A site locked to Redirect 8.x-1.13 updates `drupal/redirect` to 8.x-1.14 together with this release ([#2879648](https://www.drupal.org/i/2879648), [#897](https://github.com/Vardot/varbase-patches/issues/897))

## [10.1.106] - 2026-12-10

- Remove a patch for the Paragraphs module on Issue #3090200 ([#860](https://github.com/Vardot/varbase-patches/pull/860))

## [10.1.105] - 2026-12-09

- Fix a `composer require` or partial `composer update` stopping with "Typed property cweagans\Composer\Plugin\Patches::$patchCollection must not be accessed before initialization": since 11.0.63 the plugin read the previous patch collection before composer-patches had loaded it. It now falls back to `patches.lock.json` ([#821](https://github.com/Vardot/varbase-patches/issues/821))

## [10.1.104] - 2026-12-09

- Remove the empty `drupal/webform` entry that the removal of the Webform #3590360 patch left in `extra.patches`; no patch changes ([#841](https://github.com/Vardot/varbase-patches/issues/841))

## [10.1.103] - 2026-12-09

- Remove a patch for the Webform module on fix: #3590360 Make tests pass on PHP 8.5 -- after Webform 6.3.2 was released: 6.3.2 carries the fix, so `webform--2026-11-18--3590360--commit-34bfb9cc.patch` no longer applies and stopped `composer install` on sites that resolve Webform 6.3.2. A site locked to Webform 6.3.1 or earlier gets the PHP 8.5 issues back until it updates to 6.3.2 ([#3590360](https://www.drupal.org/i/3590360), [#834](https://github.com/Vardot/varbase-patches/issues/834))

## [10.1.102] - 2026-12-02

- Keep patch hashes when rewriting patches.lock.json: when the plugin re-resolved patches with its allowlist it wrote `patches.lock.json` with every `sha256` and `depth` null, so composer-patches downloaded every patch again on each install and never checked its hash. It now downloads each re-resolved patch, reusing a hash already known for the same URL, and guesses its depth before writing the lock, as composer-patches does. Contributed by Dave Reid ([#806](https://github.com/Vardot/varbase-patches/issues/806), [#807](https://github.com/Vardot/varbase-patches/pull/807))
- Remove a patch for the Field Validation module on fix: #3634371 Non-canonical (double) casts are deprecated in PHP 8.5 in the legacy Numeric validation rule -- after Field Validation 3.0.1 was released: 3.0.1 carries the fix (the three casts are `(float)` in `validNumberStep()`), so `field_validation--2026-11-19--3634371--mr-34.patch` no longer applies and stopped `composer install`. A site locked to 3.0.0 gets the PHP 8.5 deprecation back until it runs `composer update drupal/field_validation` ([#3634371](https://git.drupalcode.org/project/field_validation/-/work_items/3634371), [#808](https://github.com/Vardot/varbase-patches/issues/808))

## [10.1.101] - 2026-11-25

- Change a patch for the Tagify module on fix: #3555084 Exposed filter tag input missing label; add aria-labelledby to Tagify input and propagate to contenteditable -- re-rolled against Tagify 2.0.6: Tagify 2.0.6 changed the select widget code in `js/tagify.js`, so `tagify--2026-10-08--3555084--mr-270.patch` no longer applies and stops `composer install`. `tagify--2026-11-25--3555084--mr-270.patch` is the same MR [!270](https://git.drupalcode.org/project/tagify/-/merge_requests/270) diff with one line of context, so it applies to Tagify 2.0.5 and 2.0.6 with the same result; the fix is still unreleased upstream ([#3555084](https://www.drupal.org/project/tagify/issues/3555084), [#797](https://github.com/Vardot/varbase-patches/issues/797))

## [10.1.100] - 2026-11-20

- Add a patch for the Field Validation module on fix: #3634371 Non-canonical (double) casts are deprecated in PHP 8.5 in the legacy Numeric validation rule: Field Validation 3.0.0 still uses three `(double)` casts in the legacy `NumericFieldValidationRule::valid_number_step()`, deprecated on PHP 8.5; Varbase 10.1.x pulls it through the AI module (AI Validations). From upstream MR [!34](https://git.drupalcode.org/project/field_validation/-/merge_requests/34), unreleased; the patch test project now requires `drupal/field_validation` ~3.0 ([#3634371](https://git.drupalcode.org/project/field_validation/-/work_items/3634371), [#767](https://github.com/Vardot/varbase-patches/issues/767))
- Add a patch for the Schema.org Blueprints module on fix: #3629683 Replace the case statements followed by a semicolon, deprecated in PHP 8.5: Schema.org Blueprints 1.0.0-alpha39 still has two `default;` labels, deprecated on PHP 8.5; from upstream MR [!326](https://git.drupalcode.org/project/schemadotorg/-/merge_requests/326), applied after the mr-325 patch ([#3629683](https://git.drupalcode.org/project/schemadotorg/-/work_items/3629683), [#771](https://github.com/Vardot/varbase-patches/issues/771))
- Update patches for the Entity Embed module after Entity Embed 8.x-1.8 was released: 8.x-1.8 needs Drupal ^11.3 and moved its hooks into OOP classes, so none of the three patches applied and `composer install` stopped. #3070343 and #2679875 are re-rolled for 1.8.0 as `entity_embed--2026-11-20--3070343--reroll-1.8.0.patch` and `entity_embed--2026-11-20--2679875--reroll-1.8.0.patch`; #3531672 is removed, fixed in 1.8 by MR [!62](https://git.drupalcode.org/project/entity_embed/-/merge_requests/62). The patch test project now requires `drupal/entity_embed` ~1.8. A site locked to 1.7.0 must update `drupal/entity_embed` together with this release ([#3070343](https://www.drupal.org/project/entity_embed/issues/3070343), [#2679875](https://www.drupal.org/project/entity_embed/issues/2679875), [#3531672](https://www.drupal.org/project/entity_embed/issues/3531672), [#776](https://github.com/Vardot/varbase-patches/issues/776))

## [10.1.99] - 2026-11-19

- Change a patch for the Layout library module on fix: #3561874 corrected SupportAwareSectionStorageInterface namespace for Varbase 10.1.x: `layout_library--2026-01-21--3561874--mr-21.patch` imported `Drupal\layout_builder\SectionStorage\SupportAwareSectionStorageInterface`, which does not exist, so the `Library` section storage plugin never loaded and `/admin/structure/layouts` returned HTTP 500 on every fresh Varbase 10.1.x site. `10.1.x` now uses `layout_library--2026-07-02--3561874--mr-21.patch`, the corrected file 9.2.x already uses ([#3561874](https://git.drupalcode.org/project/layout_library/-/work_items/3561874), [#761](https://github.com/Vardot/varbase-patches/issues/761))

## [10.1.98] - 2026-11-18

- Remove all patches for the Embed module after Embed 8.x-1.11 was released - obsolete and no longer applying to the released code: 8.x-1.11 and 8.x-1.12 already carry the PSR-4 namespace fix for `EmbedCKEditor5PluginBase`, so `embed--2025-06-30--3517882--mr-26.patch` no longer applies forward and stops `composer install`. A site locked to 8.x-1.10 gets the bug back until it runs `composer update drupal/embed` ([#3517882](https://www.drupal.org/project/embed/issues/3517882), [#749](https://github.com/Vardot/varbase-patches/issues/749))

## [10.1.97] - 2026-11-18

- Add a patch for the Webform Views Integration module on task: #3578380 Fix "null as array offset" deprecation in WebformSubmissionViewsData::getViewsData(): Webform Views Integration 8.x-5.6 uses a `null` foreign table as an array offset on PHP 8.5 when an entity type has no base or data table; from upstream MR [!42](https://git.drupalcode.org/project/webform_views/-/merge_requests/42), unreleased; the patch test project now requires `drupal/webform_views` ~5 ([#3578380](https://www.drupal.org/i/3578380), [#740](https://github.com/Vardot/varbase-patches/issues/740))

- Add a patch for the Schema.org Blueprints module on fix: #3629682 Replace the non-canonical (boolean) casts deprecated in PHP 8.5: Schema.org Blueprints 1.0.0-alpha39 still has 12 `(boolean)` casts in 9 files, deprecated on PHP 8.5; from upstream MR [!325](https://git.drupalcode.org/project/schemadotorg/-/merge_requests/325); the patch test project now requires `drupal/schemadotorg` ~1 ([#3629682](https://git.drupalcode.org/project/schemadotorg/-/work_items/3629682), [#737](https://github.com/Vardot/varbase-patches/issues/737))

## [10.1.96] - 2026-11-18

- Add a patch for the Webform module on fix: #3590360 Make tests pass on PHP 8.5: Webform 6.3.1's `WebformHtmlEditor::processTextFormat()` uses a `null` default format as an array offset on PHP 8.5; from the merged 6.3.x commit [34bfb9cc](https://git.drupalcode.org/project/webform/-/commit/34bfb9cc1e3b2ec11d72733b708604055521d0ca), unreleased, drop once Webform 6.3.2 ships; the patch test project now requires `drupal/webform` ~6.3.0 ([#3590360](https://www.drupal.org/project/webform/issues/3590360), [#712](https://github.com/Vardot/varbase-patches/issues/712))
- Add a patch for the Content Planner module on fix: #3559532 PHP 8.5: Kanban filter form passes NULL to getStorage() for entity types without a bundle entity type: Content Planner 8.x-1.3's Kanban filter form passes a `null` bundle entity type to `getStorage()` on PHP 8.5; the patch carries only the fix commit of upstream MR [!70](https://git.drupalcode.org/project/content_planner/-/merge_requests/70), not its CI clean-up ([#3559532](https://git.drupalcode.org/project/content_planner/-/work_items/3559532), [#711](https://github.com/Vardot/varbase-patches/issues/711))
- Add a patch for the Easy Email module on fix: #3611615 Non-canonical cast (boolean) in EmailAttachmentEvaluator is deprecated in PHP 8.4: Easy Email 3.0.10 still uses the `(boolean)` cast in `EmailAttachmentEvaluator`, deprecated on PHP 8.5; from upstream MR [!69](https://git.drupalcode.org/project/easy_email/-/merge_requests/69); the patch test project now requires `drupal/easy_email` ~3 ([#3611615](https://git.drupalcode.org/project/easy_email/-/work_items/3611615), [#710](https://github.com/Vardot/varbase-patches/issues/710))
- Add a patch for the AI (Artificial Intelligence) module on fix: #3586873 PHP 8.5: AiAssistantForm uses a NULL entity ID as an array offset when adding an assistant: AI 1.5.2's `AiAssistantForm` uses a new assistant's `null` id as an array offset on PHP 8.5 at `/admin/config/ai/ai-assistant/add`; from upstream MR [!2204](https://git.drupalcode.org/project/ai/-/merge_requests/2204); the patch test project now requires `drupal/ai` ^1.5 ([#3586873](https://git.drupalcode.org/project/ai/-/work_items/3586873), [#709](https://github.com/Vardot/varbase-patches/issues/709))
- Add a patch for The Gin Admin theme on fix: #3583491 Using null as an array offset is deprecated error on admin/content and admin/people: Gin 5.0.16's `views-view-field--status.html.twig` passes a `null` langcode to `hasTranslation()`, a `null` array offset on PHP 8.5 on `/admin/dashboard`; from upstream MR [!785](https://git.drupalcode.org/project/gin/-/merge_requests/785) ([#3583491](https://git.drupalcode.org/project/gin/-/work_items/3583491), [#707](https://github.com/Vardot/varbase-patches/issues/707))
- Add a patch for the Display Suite module on fix: #3616070 PHP 8.5 Using null as an array offset is deprecated: Display Suite 8.x-3.37 uses `null` as an array offset in `ds_field_formatter_settings_summary_alter()`, contextual links and Switch View Mode on PHP 8.5; the patch carries only the PHP 8.5 fix commits of upstream MR [!68](https://git.drupalcode.org/project/ds/-/merge_requests/68), not its CI clean-up; the patch test project now requires `drupal/ds` ~3 ([#3616070](https://www.drupal.org/project/ds/issues/3616070), [#706](https://github.com/Vardot/varbase-patches/issues/706))

## [10.1.95] - 2026-11-17

- Drop `ReflectionProperty::setAccessible()` from the Composer plugin: it has had no effect since PHP 8.1 and is deprecated in PHP 8.5, where every `composer install` printed a deprecation notice from `VarbasePatchesPlugin.php`; same behaviour on every supported PHP ([#699](https://github.com/Vardot/varbase-patches/issues/699))

## [10.1.94] - 2026-11-15

- Remove a patch for the Shield module on fix: #3562392 PHP 8.4 - Implicit nullable parameters for Shield -- after Shield 8.x-1.9 was released: 8.x-1.9, 8.x-1.10 and 8.x-1.11 already carry the explicit `?KeyPluginManager` constructor argument, so `shield--2025-12-10--3562392--mr-30.patch` no longer applies forward and would stop `composer install`; the patch file stays on the `patches` branch for existing pins. A site locked to 8.x-1.8 gets the PHP 8.4 deprecation back until it runs `composer update drupal/shield` ([#3562392](https://www.drupal.org/project/shield/issues/3562392), [#688](https://github.com/Vardot/varbase-patches/issues/688))
- ci: Let the patch test build install ECA Helper under SA-CONTRIB-2026-193 — ECA Helper is marked unsupported with no fixed release, so Composer blocked every release and the "Patches apply" jobs stopped at dependency resolution; the advisory is ignored in `tests/test.composer.json` only, and Varbase sites are not affected ([#688](https://github.com/Vardot/varbase-patches/issues/688))

## [10.1.93] - 2026-10-14

- Remove a patch for the CKEditor 5 Premium Features module on fix: #3629880 Premium plugins fail to load on Drupal 11.4.9: the CDN path uses core's 47.6.3-drupal.1 version -- after CKEditor 5 Premium Features 1.8.6 was released: 1.8.6 contains the upstream fix (MR [!52](https://git.drupalcode.org/project/ckeditor5_premium_features/-/merge_requests/52)) in full, so `ckeditor5_premium_features--2026-10-10--3629880--mr-52.patch` no longer applies forward and would stop `composer install`; the patch file stays on the `patches` branch for existing pins. A site locked to 1.8.5 has the bug again until it runs `composer update drupal/ckeditor5_premium_features` ([#3629880](https://www.drupal.org/project/ckeditor5_premium_features/issues/3629880), [#683](https://github.com/Vardot/varbase-patches/issues/683))

## [10.1.92] - 2026-10-10

- Add a patch for the CKEditor 5 Premium Features module on fix: #3629880 Premium plugins fail to load on Drupal 11.4.9: the CDN path uses core's 47.6.3-drupal.1 version -- from upstream MR [!52](https://git.drupalcode.org/project/ckeditor5_premium_features/-/merge_requests/52): Drupal core 11.4.9 versions the ckeditor5 library `47.6.3-drupal.1`, and 1.8.5 builds its CDN URLs from that string, which 404, so the premium plugins fail to load; the patch strips the suffix before the version mapping. Applies to 1.8.4 and 1.8.5 ([#3629880](https://www.drupal.org/project/ckeditor5_premium_features/issues/3629880), [#670](https://github.com/Vardot/varbase-patches/issues/670))

## [10.1.91] - 2026-10-10

- Change a patch for the Tagify module on fix: #3555084 Exposed filter tag input missing label; add aria-labelledby to Tagify input and propagate to contenteditable -- use the Tagify 2.x patch on every branch: point the entry at `tagify--2026-10-08--3555084--mr-270.patch`, the same file 11.0.x uses, from upstream MR [!270](https://git.drupalcode.org/project/tagify/-/merge_requests/270) on the 2.0.x branch; the 2026-07-28 file applies only to Tagify 1.2.53 and 1.2.54, and every Varbase consumer moves to `drupal/tagify` ~2.0; the patch test project now requires `drupal/tagify` ~2, so CI applies the patch ([#3555084](https://www.drupal.org/project/tagify/issues/3555084), [#662](https://github.com/Vardot/varbase-patches/issues/662))

## [10.1.90] - 2026-09-16

- Remove all patches for the php-css-lint library - obsolete, `src/CssLint/Linter.php` was rewritten upstream and the patched constructor no longer exists in php-css-lint v7.2.0 ([#644](https://github.com/Vardot/varbase-patches/issues/644))

## [10.1.89] - 2026-09-16

- Remove a patch for the Schemata module on fix: #3523349 PHP 8.4: Implicitly nullable parameter declarations deprecated (fixed upstream, released in schemata 8.x-1.1) ([#3523349](https://www.drupal.org/project/schemata/issues/3523349), [#635](https://github.com/Vardot/varbase-patches/issues/635))

## [10.1.88] - 2026-08-14

- Remove a patch for the Drupal Entity API module on fix: #3532309 Fix Deprecation notice from DeleteAction class causes errors in ECA module (committed upstream, released in entity 8.x-1.7)

## [10.1.87] - 2026-08-11

- Remove a patch for the reCAPTCHA module on fix: #3588269 Make Drupal8Post::submit() compatible with parent (fixed upstream, released in recaptcha 8.x-3.5)

## [10.1.86] - 2026-08-10

- Remove a patch for the CKEditor5 Media Resize module on chore: #3607786 Add Drupal Core ~11.4.0 support on the 1.1.x branch (fixed upstream, released in ckeditor_media_resize 1.1.1)

## [10.1.85] - 2026-07-28

- Add a patch for the Tagify module on fix: #3555084 Exposed filter tag input missing label; add aria-labelledby to Tagify input and propagate to contenteditable -- re-rolled against tagify 1.2.53 (credits MR !177 by Ethan Teague) ([#3555084](https://git.drupalcode.org/project/tagify/-/work_items/3555084))

## [10.1.84] - 2026-07-26

- Remove a patch for the CTools (Chaos Tool Suite) module on fix: #3492432 PHP 8.4 nullable types in MaskContentEntityStorage::doLoadMultiple() (fixed upstream, released in ctools 4.1.1) (#553)

## [10.1.83] - 2026-07-17

- Add a patch for the Social API module on fix: #3593752 Deprecated function: Drupal\social_api\AuthManager\OAuth2Manager::__construct(): Implicitly marking parameter $request as nullable is deprecated, the explicit nullable type must be used instead in include() (line 576 of vendor/composer/ClassLoader.php). (#538)

## [10.1.82] - 2026-07-16

- Remove a patch for the AI Provider amazee.ai module on fix: #3586236 Do not abort recipe apply when amazee.ai trial provisioning fails (fixed upstream in 1.3.3) (#522)

## [10.1.81] - 2026-07-16

- Add a patch for the CKEditor Media Resize module on chore: #3607786 Add Drupal Core ~11.4.0 support in the CKEditor Media Resize module on the 1.1.x branch (#525)

## [10.1.79] - 2026-07-13

- Add a patch for the AI Provider amazee.ai module on fix: #3586236 Do not abort recipe apply when amazee.ai trial provisioning fails (#499)
- ci: Add a GitHub Actions patches test — installs Drupal and the modules this branch patches from `tests/test.composer.json`, asserts Composer Patches (v1 and v2) applies every Varbase patch, and checks that every patch file still exists
- ci: Fix the `install-log` artifact name on pull requests by using `github.run_id` instead of `github.ref_name` (#501)

## [10.1.77] - 2026-07-06

- docs: document drupal-core-patches and update the patch-ignore guidance (#408)
- docs: Add CHANGELOG.md for the 10.1.x branch (#431)
- Replace the drupal/redirect #2879648 (mr-109) stored patch with the Drupal 11.4 compatible merge request (#439)
- fix: #444 Remove the openapi_jsonapi #3539722 patch on 10.1.x (fixed upstream in 3.x) (#445)
- Add a patch for the ECA Helper module on fix: #3608313 Guard null event and catch Throwable in Messenger decorator (#453)
- fix: Point the redirect patch at #2879648 MR!202 and drop the superseded #3607821 patch (Drupal 11.4 RedirectPathProcessorManager)
- Change a patch for the Rabbit Hole module for Fix Return value must be of type bool fatal error (#3419073) — for Varbase 10.1.x (#464)

## [10.1.76] - 2026-06-28

- docs: PR/MR template with Checkpoints (no UX/UI line)
- fix: [10.1.x] apply vardot/drupal-core-patches by default (allowed-dependency-patches) (#395)
- task: require vardot/drupal-core-patches (~11 || ~12); move drupal/core patches out (#388)

## [10.1.75] - 2026-06-25

- Fix invalid JSON in composer.json: remove trailing comma in drupal/layout_library patches
- Remove a patch for the Layout Library module on chore: #3562479 PHP 8.4 - Implicit nullable SectionStorageInterface parameter #384
- Change patch for the Paragraphs module on Issue #3090200: Paragraph access check using incorrect revision of its parent, leading to issues editing and viewing paragraphs when content moderation is involved #385
- Remove a patch for the Layout Library module on chore: #3562479 PHP 8.4 - Implicit nullable SectionStorageInterface parameter #384

## [10.1.74] - 2026-06-17

- Remove a patch for the Layout Builder Component Attributes module on fix: #3498301 PHP 8.4 Deprecation Notices #382

## [10.1.73] - 2026-06-08

- Change a patch for the Inline Entity Form on Issue #2913571: Add a setting to enable/disable inline editing for existing entities #374
- Change a patch for the Inline Entity Form on Issue #2913571: Add a setting to enable/disable inline editing for existing entities #374

## [10.1.72] - 2026-05-20

- Add a patch for the reCAPTCHA module on fix: #3588269 Make Drupal8Post::submit() compatible with parent #368

## [10.1.71] - 2026-05-19

- Add a patch for The Gin Admin theme on fix: #3590827 Sticky form actions appear on node revision revert/delete confirm forms (incomplete exclusion pattern) #367

## [10.1.70] - 2026-05-14

- Issue #366: Backport in-repo AI agent + skills (AGENTS.md / CLAUDE.md / .claude/) to 10.1.x
- Issue #365: Rename docs/index.md to docs/README.md and refresh docs landing for branch 10.1.x

## [10.1.69] - 2026-05-11

- Issue #363: Drop the extra.plugin-modifies-downloads and extra.plugin-modifies-install-path flags from composer.json. Those promote the plugin to early activation, which makes Composer's autoloader require() drupal/core's includes/bootstrap.inc before drupal/core has been extracted on a fresh composer create-project, causing "Plugin initialization failed ... Failed to open stream" and "Install of vardot/varbase-patches failed". The plugin's late-activation path (POST_PACKAGE_INSTALL of self, with reflection-driven lock rewrite for v2 and patch-map rebuild for v1) already covers the in-flight re-resolve, so the early-load flags are unnecessary.
- add missing Composer dependencies required for Varbase project installation #363
- Issue #363: Move the autoload block in composer.json so it sits immediately after the require block, before extra. JSON-equivalent change; the file still parses identically.
- Issue #363: Reformat composer.json patch entries to two indented lines (description on its own line, URL on the next) for readability, matching the long-standing layout used in older releases. JSON-equivalent change; the file still parses identically.
- Issue #363: Support cweagans/composer-patches ~1.7.0 || ~2.0 and drop the static version field from composer.json. The plugin now detects the installed cweagans version at runtime: on v2 it keeps the existing FilteredDependencies + patches.lock.json rewrite path; on v1 it rebuilds cweagans v1's in-memory patches map from composer.lock (applying allowed-dependency-patches, ignore-dependency-patches wildcards, and patches-ignore) and sets it via reflection before postInstall runs. Composer commands varbase-patches:cleanup:patches and :cleanup:patches-file work on both versions. The static "version" field is removed; the package version is now derived from the git branch/tag.
- Issue #363: Document the patches-ignore handling for Varbase Patches in README.md and docs/configuration.md. Mirrors the upstream Varbase docs layout (https://docs.varbase.vardot.com/developers/varbase-patches), shows the v1-style description-keyed schema and the equivalent flat-array schema. URL string is what matches; description is informational.
- Issue #363: Clean up README.md commands section. Restore the "List of needed patches for Varbase used packages with Composer Patches." tagline. Replace the cramped commands table with a readable, default-markdown layout (Name / Aliases / Description bullet lists plus invocation code blocks). Add a Filename convention example. No GitBook syntax.
- Issue #363: Add Composer commands varbase-patches:cleanup:patches and varbase-patches:cleanup:patches-file (aliases var-ccup and var-ccupf) to convert merge-request URLs to local timestamped patch files. Replaces the equivalent Drush commands previously shipped in varbase_core. Adds docs/ and rewrites README.md.
- Issue #362: Convert varbase-patches into a Composer plugin to add wildcard ignore-dependency-patches, allowed-dependency-patches allowlist, and patches-ignore (v1-style) support over cweagans/composer-patches v2.

## [10.1.68] - 2026-04-26

- Change a patch for the Redirect module on feat: #2879648 Redirects from aliased paths aren't triggered -- After 8.x-1.13 was released #358
- Remove a patch for the Config Ignore module on fix: #3561884 Implicit nullable Request parameter for PHP 8.4 compatibility in Config Ignore #357
- Remove a patch for the Redirect module on fix: #3057250 Validation issue on adding url redirect -- After 8.x-1.13 was released #356

## [10.1.67] - 2026-04-26

- Remove a patch for the Trash module on feat: #3491947 Add support for taxonomy terms -- After Trash 2.0.27 was released #355

## [10.1.66] - 2026-04-22

- Remove a patch for the Scheduler content moderation integration module on Issue #3543642: Fix duplicates bundles for cleaner output -- After 3.0.5 was released #352

## [10.1.65] - 2026-04-15

- Change a patch for the WebP module on fix: #3561953 PHP 8.4 implicit nullable & constructor parameter order issues in WebP FileDownloadController - After WebP 8.x-1.0-rc2 was released #346

## [10.1.64] - 2026-03-17

- Remove a patch for the Storybook module on fix: #3513496 Fix PHP 8.4 deprecations #337

## [10.1.63] - 2026-03-17

- Remove a patch for the Rabbit Hole module on fix: #3516167 Multiple Implicit Nullable Parameters for PHP 8.4 Compatibility #336

## [10.1.62] - 2026-03-12

- Add a patch for the Social Auth module on fix: #3578754 Uncaught SocialApiException shows fatal error page when credentials are not configured #335
- Change a patch for the Social Auth Facebook module on Issue #3507470: Fix fatal error for validateConfig() method signature mismatch #334

## [10.1.61] - 2026-03-11

- Remove a patch for the Modeler API module on Issue #3537810: Fix Circular Reference by Removing Autowire and Minimizing Dependencies in modeler_api.service #333

## [10.1.60] - 2026-03-05

- Remove a patch for the UI Patterns module on Issue #3496209: Add token replacement support to AttributesWidget using new centralized token and normalizer services from SourcePluginBase #332

## [10.1.59] - 2026-03-05

- Remove a patch for the Statistics module on fix: #3562419 PHP 8.4 - Implicit nullable parameters for Statistics #331
- Remove a patch for the User protect on Issue #3510800: (PHP 8.4) Fixed implicitly marking parameter  as nullable is deprecated in userprotect_entity_field_access() #330

## [10.1.58] - 2026-02-01

- Remove a patch for the Trash module on Issue #3561877 : RedirectTrashHandler should check if deleted field exists before accessing it to support Drupal ~11.3.0 #318
- Change a patch for the Trash module on feat: #3491947 Add support for taxonomy terms #317

## [10.1.57] - 2026-01-26

- Remove a patch for the View Bulk Edit module on Issue #3561886 : Implicit nullable AccountInterface parameters for PHP 8.4 compatibility #315

## [10.1.56] - 2026-01-21

- Change a patch for Layout builder library module on Issue #3561874 : Add missing isSupported method to Library class for SupportAwareSectionStorageInterface compatibility with Drupal ~11.3.0 #305
- Change a patch for the Layout Library module on Issue #3075067: Duplicate entry for key 'block_content_field__uuid__value' #304
- Change a patch for the JSON:API Extras module on fix: #3508142 installation error with JSON:API Extra in custom Drupal 11 profiles due to missing synthetic service kernel #303
- Remove a patch for the Gin Admin theme on Issue #3398040: Fix issue with changing between responsive views and Gin Toolbar over menus #301
- Change a patch for Drupal Core on fix: #3352384 Add Exception for TypeError Argument must be String in Drupal Component Utility Html escape{} #300
- Remove a patch for Media Bulk Upload on fix: #3542595 Implicit nullable Request parameter for PHP 8.4 compatibility in Media Bulk Upload #297
- Remove a patch for Drupal Core on Issue #3226791: Fix Validation error saving untranslatable Media reference field #299
- Remove leftover Composer Patches ~1.0 extra configs, which are no longer needed in both ~1 or ~2 #298
- Change a patch for Drupal Core on Issue #3543210: Quick Edit Save Via Contextual Links Redirects to 404 Page #295
- Change a patch for the User protect module on Issue #3510800: (PHP 8.4) Fixed implicitly marking parameter $items as nullable is deprecated in userprotect_entity_field_access() #294
- Remove a patch for the Drupal CMS Admin UI recipe on fix: #3568407 Remove obsolete automatic_updates_extensions from drupal_cms_admin_ui recipe #292
- Remove a patch for the Focal Point module on Issue #2906631: After changing focal point, image doesn't change until you click preview - as it was fixed in #2842260 #293
- Remove a patch for Drupal Core on Issue #3496329: Fix not loading CKEditor 5 and Tour with BigPipe enabled after Drupal 10.4 update #289
- Remove a patch for Drupal Core on Issue #3326684: Fix PHP8.1+ Deprecated function: mb_strtolower(): Passing null to parameter #1 () of type string is deprecated -- As likely it fixed in core 11.3 #288

## [10.1.55] - 2026-01-18

- Remove a patch for the Bootstrap Styles module on Issue #3282082: Support Bootstrap 5 on bootstrap_styles module - after bootstrap_styles-1.2.3 was released #286

## [10.1.54] - 2026-01-18

- Remove a patch for the Layout Builder Blocks module on feat: #3349066 Limit Layout Builder Blocks not to work in the dashboards route - after layout_builder_blocks-1.1.3 was released #285
- Remove a patch for the Diff module on Issue #3348096: Fix Entity queries must explicitly set whether the query should be access checked or not in Diff #284

## [10.1.53] - 2026-01-17

- Remove a patch for the e0ipso/twig-storybook library on Support Twig 4.x with YieldReady after twig-storybook v1.6.1 was released #278

## [10.1.52] - 2026-01-13

- Remove a patch for the Default Content module on fix: #3470061 [PHP 8.4] Fix implicitly nullable type declarations #275

## [10.1.51] - 2026-01-12

- Remove a patch for the Webform Views Integration module on fix: #3546386 PHP 8.4 Deprecation: Implicitly nullable parameter #274
- Remove a patch for the Smart Trim module on fix: #3566575 Call to undefined function _token_field_label() #273

## [10.1.50] - 2026-01-11

- Revert wrong change for Issue #3349066: Limit Layout Builder Blocks not to work in the dashboards route #272
- Change a patch for the Dashboard module on feat: #3528064 Add support for Layout Builder Restrictions after dashboard 2.2.0 was released #272
- Change a patch for the Dashboard module on feat: #3528064 Add support for Layout Builder Restrictions after dashboard 2.2.0 was released #272

## [10.1.49] - 2026-01-11

- Add a patch for the Smart Trim module on fix: #3566575 Call to undefined function _token_field_label() #271

## [10.1.48] - 2026-01-08

- Remove a patch for the CKEditor 5 Plugin Pack on fix: #3565156 PHP 8.4 compatibility - Fix implicit nullable parameter deprecations for CKEditor 5 Plugin Pack #270
- Change a patch for the Simple OAuth (OAuth2) & OpenID Connect module on fix: #3565011 Install oauth2_scope entity type during simple_oauth_install() to prevent EntityTypeManager errors #269

## [10.1.47] - 2025-12-31

- Add a patch for the CKEditor 5 Plugin Pack module on fix: #3565156 PHP 8.4 compatibility - implicit nullable parameter deprecations for CKEditor 5 Plugin Pack #265
- Add a patch for the openai-php/client library on fix: PHP 8.4 compatibility - TypeError when API returns null for results array #266
- Add a patch for the CKEditor 5 Plugin Pack module on fix: #3565156 PHP 8.4 compatibility - implicit nullable parameter deprecations for CKEditor 5 Plugin Pack #265
- Add a patch for the Simple OAuth (OAuth2) & OpenID Connect module on fix: #3565011 Install oauth2_scope entity type during simple_oauth_install() to prevent EntityTypeManager errors #264

## [10.1.46] - 2025-12-28

- Remove a patch for the Display Suite module on fix: #3507312 Fix array_unshift() Error in ds_theme_registry_alter() when running Field Group pre-process before ds_entity_view #260

## [10.1.45] - 2025-12-23

- Add a patch for the e0ipso/twig-storybook library on Support Twig 4.x with YieldReady #253

## [10.1.44] - 2025-12-21

- Add a patch for the neilime/php-css-lint library on fix: #3498301 PHP 8.4 compatibility to fix PHP 8.4 deprecation warning for implicit nullable parameter in CssLint Linter #252
- Change a patch for Drupal Core on Issue #3080606: Reorder Layout Builder sections #239
- Remove a patch for the JSON:API Extras module on Issue #3561878 : Readonly property redeclaration for dependencies in ResourceFieldEnhancer with support for Drupal ~11.3.0 #225
- Remove a patch for the Gin admin theme on fix: #3562873 Secondary admin toolbar not visible #251
- Remove a patch for the Gin admin theme on fix: #3560487 Gin Top Bar styling is fully gone in 11.3.x #250
- Add a patch for the Gin admin theme on fix: #3560487 Gin Top Bar styling is fully gone in 11.3.x #250
- Add a patch for the Gin admin theme on fix: #3560487 Gin Top Bar styling is fully gone in 11.3.x #250
- Add a patch for the Gin admin theme on fix: #3560487 Gin Top Bar styling is fully gone in 11.3.x #250
- Add a patch for the Gin admin theme on fix: #3560487 Gin Top Bar styling is fully gone in 11.3.x #250
- Add a patch for the Gin admin theme on fix: #3562873 Secondary admin toolbar not visible #251
- Add a patch for the Gin admin theme on fix: #3560487 Gin Top Bar styling is fully gone in 11.3.x #250
- Change a patch for Drupal Core on Issue #3080606: Reorder Layout Builder sections #239
- Add a patch for the Layout builder library module on fix: #3562479 PHP 8.4 - Implicit nullable SectionStorageInterface parameter #249
- Add a patch for the Password Policy module on fix: #3516906 PHP 8.4 nullable types must be explicit #248
- Add a patch for the Statistics module on fix: #3562419 PHP 8.4 - Implicit nullable parameters for Statistics #247
- Add a patch for the Shield module on fix: #3562392 PHP 8.4 - Implicit nullable parameters for Shield #246
- Add a patch for the CTools module on fix: 3492432 PHP 8.4 nullable types in MaskContentEntityStorage::doLoadMultiple() #245
- Add a patch for the OpenAPI for JSON:API module on fix: #3539722 PHP 8.4: Implicitly nullable parameter declarations deprecated #244
- Add a patch for Schemata module on fix: #3523349 PHP 8.4: Implicitly nullable parameter declarations deprecated #243
- Add a patch for the Storybook module on fix: #3513496 PHP 8.4 deprecations #242
- Add a patch for the Google Analytics module on fix: #3562288 PHP 8.4 - Implicit Nullable Parameters for Google Analytics #241
- Add a patch for the Google Analytics module on fix: #3562288 PHP 8.4 - Implicit Nullable Parameters for Google Analytics #241
- Add a patch for the Content Planner module on fix: #3542886 PHP 8.4 Support fixes #240
- Change a patch for Drupal Core on Issue #3080606: Reorder Layout Builder sections #239
- Remove a patch for the Display Suite module on Issue #3533907 : PHP 8.4 - Implicitly nullable via default value null deprecation as ds 8.x-3.32 was released #227
- Add a patch for the Paragraphs Previewer module on fix: #3538671 PHP 8.4 compatibility with implicit nullable parameters in ParagraphsPreviewController #238
- Add a patch for the Rabbit Hole module on fix: #3516167 Multiple Implicit Nullable Parameters for PHP 8.4 Compatibility #237
- Add a patch for the OpenAPI module on fix: #3523346 PHP 8.4: Implicitly nullable parameter declarations deprecated #236
- Add a patch for the Default Content on fix: #3470061 [PHP 8.4] Fix implicitly nullable type declarations #235
- Add a patch for the Layout Builder Component Attributes on fix: #3498301 PHP 8.4 compatibility implicit nullable SectionStorageInterface parameter #234
- Add a patch for the Layout Builder Advanced Permissions module on fix: #3562020 PHP 8.4 implicit nullable parameters across Layout Builder Advanced Permissions #233
- Add a patch for the Webform Views Integration module on fix: #3546386 PHP 8.4 Deprecation: Implicitly nullable parameter #232
- Add a patch for the User Protect module on Issue #3510800: (PHP 8.4) Fixed implicitly marking parameter  as nullable is deprecated in userprotect_entity_field_access() #231
- Add a patch for the Media Bulk Upload module on fix: #3542595 Implicit nullable Request parameter for PHP 8.4 compatibility in Media Bulk Upload #230
- Add a patch for the WebP module on Issue #3561953 : PHP 8.4 implicit nullable & constructor parameter order issues in WebP FileDownloadController #229
- Add a patch for Views Build Edit module on Issue #3561886 : Implicit nullable AccountInterface parameters for PHP 8.4 compatibility in Views Bulk Edit #228
- Add a patch for the Display Suite module on Issue #3533907 : PHP 8.4 - Implicitly nullable via default value null deprecation #227
- Add a patch for the Config Ignore module on Issue #3561884 : Implicit nullable Request parameter for PHP 8.4 compatibility in Config Ignore #226
- Add a patch for the JSON:API Extras module on Issue #3561878 : Readonly property redeclaration for dependencies in ResourceFieldEnhancer with support for Drupal ~11.3.0 #225
- Add a patch for the JSON:API Extras module on Issue #3561878 : Readonly property redeclaration for dependencies in ResourceFieldEnhancer with support for Drupal ~11.3.0 #225
- Add a patch for the Trash module on Issue #3561877 : RedirectTrashHandler should check if deleted field exists before accessing it to support Drupal ~11.3.0 #224
- Add a patch for the Layout Library module on Issue #3561874 : Add missing isSupported method to Library class for SupportAwareSectionStorageInterface compatibility with Drupal ~11.3.0 #223
- Remove a patch for Drupal Core on Issue #3044656: Add a helper method to strip subdirectories from URL paths #222
- Update Drupal Core to ~11.3.0 #220

## [10.1.43] - 2025-12-04

- Remove a patch for the Webform module on Issue #3556347: Fix WebformEntityStorageTrait::__get() declaration after Drupal 11.2.6 #219

## [10.1.42] - 2025-11-24

- Add a patch for the UI Patterns DS module on Issue #3504614 Render field value in component using DS field source #218
- Change a patch for the UI Patterns module on Issue #3496209: Add token replacement support to AttributesWidget using new centralized token and normalizer services from SourcePluginBase #217

## [10.1.41] - 2025-11-23

- Remove a patch for Issue #3421309: Fix Unable to save Access Unpublished settings form due to TypeError in Drupal Core Render Element::children() #216

## [10.1.40] - 2025-11-09

- Change a patch for Modeler API module on Issue #3537810: Fix Circular Reference by Removing Autowire and Minimizing Dependencies in modeler_api.service after 1.0.5 was released #215

## [10.1.39] - 2025-11-06

- Add a patch for the Webform module on #3556347: Fix WebformEntityStorageTrait::__get() declaration after Drupal 11.2.6 #214

## [10.1.38] - 2025-11-03

- Change a patch for the Modeler API module on Issue #3537810: Fix Circular Reference by Removing Autowire and Minimizing Dependencies in modeler_api.service #213

## [10.1.37] - 2025-10-19

- Remove a patch for the JSON:API Extras module on Issue #3452036: Update constructor when #3100732: Allow specifying metadata on JSON:API objects lands #212

## [10.1.36] - 2025-10-12

- Remove all patches for the Responsive Theme Preview module after 2.3.0 was released #211

## [10.1.35] - 2025-10-02

- Change a patch for the Trash module on Issue #3491947: Add support for taxonomy terms #210
- Remove a patch for ECA Helper module on [#3549723] fix: Prevent DIC RuntimeException when kernel service unavailable during Drupal installation after eca_helper 3.0.0-beta2 was released #209
- Add a patch for ECA Helper module on [#3549723] fix: Prevent DIC RuntimeException when kernel service unavailable during Drupal installation #209

## [10.1.34] - 2025-10-01

- Change a patch for the UI Patterns module on Issue #3496209: Add token replacement support to AttributesWidget using new centralized token and normalizer services from SourcePluginBase #208

## [10.1.33] - 2025-09-30

- Remove a patch for the CKEditor Media Resize module on the Issue #3531299: Fix compatibility with CKEditor5 45.x #207

## [10.1.32] - 2025-09-08

- Add a patch for the Content Planner module on Issue #3545519: Fix Prevent fatal error when entity cannot be loaded #206

## [10.1.31] - 2025-09-04

- Change a patch for the Redirect module on Issue #3057250: Validation issue on adding url redirect after 8.x-1.12 was released #198
- Change a patch for the Redirect module on Issue #2879648: Redirects from aliased paths aren't triggered after 8.x-1.12 was released #199

## [10.1.30] - 2025-09-03

- Add a patch for Drupal Core on Issue 3544608: Fix Media Library: Selected media lost after pager navigation prevents insertion #205
- Add a patch for the Views Bulk Edit module on Issue #3544584: Change default Change method to Replace the current value when configuring Modify field values action #204
- Change a patch for the Modeler API module on Issue #3537810: Fix Circular Reference by Removing Autowire and Minimizing Dependencies in modeler_api.service #203

## [10.1.29] - 2025-08-31

- Change a patch for the Dashboard module on Issue #3528064: Add support for Layout Builder Restrictions after dashboard 2.1.0 was released #202
- Add  a patch for the Redirect module on Issue #2879648: Redirects from aliased paths aren't triggered after 8.x-1.12 was released #199
- Add a patch for Drupal Core on Issue #3538500: Fix block plugin not found warnings during Drush installation #201
- Add a patch for the Scheduler content moderation integration module on Issue #3543642: Fix duplicates bundles for cleaner output #200
- Change a patch for the Redirect module on Issue #2879648: Redirects from aliased paths aren't triggered after 8.x-1.12 was released #199
- Change a patch for the Redirect module on Issue #3057250: Validation issue on adding url redirect after 8.x-1.12 was released #198

## [10.1.28] - 2025-08-27

- Change a patch for the Modeler API module on Issue #3537810: Fix Circular Reference by Removing Autowire and Minimizing Dependencies in modeler_api.service #195
- Add a patch for the Drupal Core on Issue #3543210: Quick Edit Save Via Contextual Links Redirects to 404 Page #196 (#197)

## [10.1.27] - 2025-08-25

- Remove a patch for the CKEditor Media Embed Plugin module on Issue #3444588: Switch from base_path to origin_url to fix issues when retrieving the path of the CKEditor plugins for use in a URL #194

## [10.1.26] - 2025-08-25

- Add a patch for the Trash module on Issue #3491947: Add support for taxonomy terms #193

## [10.1.25] - 2025-08-21

- Add a patch for the DropzoneJS module on Issue #3542463: Fix TypeError: count(): Argument #1 () must be of type Countable|array, null given in DropzoneJsUploadForm::validateUploadElement() #192

## [10.1.24] - 2025-08-18

- Remove a patch for the Navigation Extra Tools module on Issue #3532284: Use Icon Api for adding icons in Navigation items #191

## [10.1.23] - 2025-08-11

- Add a patch for Access Unpublished module on Issue #3421309: Fix Unable to save 'Access Unpublished' settings form due to TypeError in Drupal\Core\Render\Element::children() #177
- Issue #3421309: Fix Unable to save  settings form due to TypeError in Drupal\Core\Render\Element::children()
- Issue #3421309: Fix Unable to save `Access Unpublished` settings form due to TypeError in Drupal\Core\Render\Element::children()

## [10.1.22] - 2025-08-05

- Remove a patch for the Project Browser module on Issue #3499406: Fix fallback logic for empty  in browse() method to ensure config validation with improved fallback logic #190

## [10.1.21] - 2025-08-01

- Remove a patch for the Tour module on Issue #3535875: Add Navigation Top Bar integration for Tour module in Drupal ~11.2.0 with Gin admin theme after Tour 2.0.12 was released #189

## [10.1.20] - 2025-07-31

- Add a patch for the Entity API module on Issue #3532309: Fix Deprecation notice from DeleteAction class causes errors in ECA module #188

## [10.1.19] - 2025-07-30

- Remove a patch for the Responsive Preview module on Issue #3531527: Gin: button font #183
- Change the path for Varbase Patches storage branch with refs/heads/patches for the patches branch #187
- Add a patch for the Coffee module on Issue #3535874: Add Navigation Top Bar integration for Coffee module in Drupal ~11.2.0 and Gin ~5.0 #186
- Add a patch for the Tour module on Issue #3535875: Add Navigation Top Bar integration for Tour module in Drupal ~11.2.0 with Gin admin theme #185
- Add a patch for the Responsive Preview module on Issue #3501374: Preview displays include Navigation Toolbars #184
- Add a patch for the Responsive Preview module on Issue #3531527: Gin: button font #183
- Add a patch for the Responsive Preview module on Issue #3489112: Integrate responsive preview with Navigation top bar #182

## [10.1.18] - 2025-07-24

- Add a patch for Modeler API on Issue #3537810: Fix Circular Reference by Removing Autowire and Minimizing Dependencies in modeler_api.service #181

## [10.1.17] - 2025-07-11

- Remove a patch for Tour module on Issue #3535035: Fix uncaught TypeError in Tour module by validating focus() and currentStep usage in Shepherd callbacks Tour 2.0.11 was released #180

## [10.1.16] - 2025-07-10

- Add a patch for Navigation Extra Tools module on Issue #3532284: Use Icon Api for adding icons in Navigation items #179

## [10.1.15] - 2025-07-10

- Add a patch for the Tour module on Issue #3535035: Fix uncaught TypeError in Tour module by validating focus() and currentStep usage in Shepherd callbacks #176

## [10.1.14] - 2025-07-09

- Update a patch for Drupal Core on Issue #3049332: Fix Log error + visual warning for missing or broken block after Drupal ~11.2.0 was released #175

## [10.1.13] - 2025-07-08

- Add a patch for Drupal Core on Issue #3415961: [drupalMedia] Using the Insert Media button causes the window to scroll to the bottom of the page #156

## [10.1.12] - 2025-07-07

- Remove a patch for CKEditor 5 Premium Features module on Issue #3531493: Fix WProofreader JS Error Preventing CKEditor 5 from Loading #173

## [10.1.11] - 2025-07-02

- Remove a patch for Issue #3531194: D11.2 / D10.5: Uncaught CKEditorError: Cannot read properties of undefined (reading viewUid) #172

## [10.1.10] - 2025-06-30

- Add a patch for JSON:API Extras module on Issue #3452036: Update constructor when #3100732: Allow specifying metadata on JSON:API objects lands #171
- Add a patch for Entity Embed module on Issue #3531672: Drupal 10.5/11.2 compatability (tooltip broken, cannot edit embedded entities) #170
- Add a patch for Embed module on Issue #3517882: The namespace of EmbedCKEditor5PluginBase does not respect PSR4 #169

## [10.1.9] - 2025-06-30

- Add a patch for Editor Advanced link module on Issue #3531194: D11.2 / D10.5: Uncaught CKEditorError: Cannot read properties of undefined (reading viewUid) #168

## [10.1.8] - 2025-06-28

- Add a patch for CKEditor Media Resize module on Issue #3531299: Plugin not found error in CKEditor5 45.x prevents loading of CKEditor5 altogether when enabled #167
- Add a patch for CKEditor 5 Premium Features module on Issue #3531493: Fix WProofreader JS Error Preventing CKEditor 5 from Loading #166
- Add a patch for CKEditor 5 Plugin Pack module on Issue #3531493: Fix WProofreader JS Error Preventing CKEditor 5 from Loading #166
- Add a patch for Dashboard module on Issue #3528064: Add support for Layout Builder Restrictions #165
- Change the patch for Issue #3349066: Limit Layout Builder Blocks not to work in the dashboards route to Allow to both Dashboards and the new Dashboard module #153
- Change a patch for Drupal Core Issue #3049332: Fix Log error + visual warning for missing or broken block - After Drupal 11.2.0 was released #164
- Change a patch for Drupal Core on Issue #2741877: Nested modals don't work: opening a modal from a modal closes the original #163
- Remove a patch for Drupal Core on Issue #3413079: Cannot read properties of null (reading 'nodeType') on node.page.body #162
- Remove a patch for Drupal Core on Issue #2869592: Disabled update module shouldn't produce a status report warning #161
- Change a patch for Drupal Core on Issue #3456176: 11.2 upgrade now missing status-message theme suggestions after Drupal 11.2.0 was released #160
- Remove a patch for Drupal Core on Issue #3046152: Add playsinline option to Video media file formatter after Drupal 11.2.0 was released #159
- Update Drupal Core from ~11.1.0 to ~11.2.0 #158

## [10.1.7] - 2025-05-16

- Add a patch for the UI Patterns module on Issue #3496209: Add Support for Attributes Prop Type Source Replacing Token Values #152

## [10.1.6] - 2025-05-15

- Remove a patch for the Tour module on #3506084: Remove the Tour module does not have integration with Navigation warning when saving any config as Tour 2.0.9 was released #151

## [10.1.5] - 2025-05-08

- Remove a patch Drupal Core on Issue #3458067: Fix contextual links disappear intermittently leading to console errors #150

## [10.1.4] - 2025-04-23

- Remove a patch for Block Class module on Issue #3467450: Failsafe conversion of block_classes_stored after Block Class 4.0.1 was released #149

## [10.1.3] - 2025-04-23

- Remove a patch for Field Group module on Issue #2969051: Fix HTML5 validation prevents submission in tabs #147
- Remove a patch for Field Group module on Issue #3491233: Fix Drupal 10.4 RC1 error with field_ui.js after Field Group 4.0.0 stable was released #146

## [10.1.2] - 2025-03-29

- Add a patch for Block Class module on Issue #3493849: Argument #1 () must be of type array, string given #145
- Add a patch for Block Class module on Issue #3467450: Failsafe conversion of block_classes_stored #144
- Add a patch for Drupal Core on Issue #3352384: Add Exception for TypeError Argument must be String in Drupal Component Utility Html escape{} #143

## [10.1.1] - 2025-03-09

- Initial tracked release on the `10.1.x` branch.

