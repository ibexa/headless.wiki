ibexa/headless v5.0.4 change log

Changes since v5.0.3

## [ibexa/admin-ui](https://github.com/ibexa/admin-ui) changes between [v5.0.3](https://github.com/ibexa/admin-ui/releases/tag/v5.0.3) and [v5.0.4](https://github.com/ibexa/admin-ui/releases/tag/v5.0.4)


### Improvements

- [IBX-9840](https://issues.ibexa.co/browse/IBX-9840): Implemented service fetching content fields from expression and validating if field is within expression ([#1500](https://github.com/ibexa/admin-ui/pull/1500))
- [IBX-10533](https://issues.ibexa.co/browse/IBX-10533): Quick action btn manager for handling & displaying multiple btns ([#1726](https://github.com/ibexa/admin-ui/pull/1726))
- [IBX-10848](https://issues.ibexa.co/browse/IBX-10848): Changed notifications z-index to cover help center btn ([#1754](https://github.com/ibexa/admin-ui/pull/1754))
- [IBX-10932](https://issues.ibexa.co/browse/IBX-10932): Changed z-index for notifications modal ([#1764](https://github.com/ibexa/admin-ui/pull/1764))
- [IBX-10932](https://issues.ibexa.co/browse/IBX-10932): Changed back to top btn hover effect & text visibility ([#1766](https://github.com/ibexa/admin-ui/pull/1766))
- [IBX-9667](https://issues.ibexa.co/browse/IBX-9667): Updated emails template ([#1494](https://github.com/ibexa/admin-ui/pull/1494))
- [IBX-9667](https://issues.ibexa.co/browse/IBX-9667): Added symfony notifier support for UserInvitation & image header in UserPasswordReset ([#1773](https://github.com/ibexa/admin-ui/pull/1773))
- [IBX-10936](https://issues.ibexa.co/browse/IBX-10936): Implemented fetching field definitions from an expression ([#1765](https://github.com/ibexa/admin-ui/pull/1765))
- [IBX-10955](https://issues.ibexa.co/browse/IBX-10955): Changed UDW z-index to cover help center btn ([#1771](https://github.com/ibexa/admin-ui/pull/1771))
- [IBX-10800](https://issues.ibexa.co/browse/IBX-10800): Added content_details_extra_items variable to authors tab template that allows to pass extra data ([#1753](https://github.com/ibexa/admin-ui/pull/1753))
- [IBX-9663](https://issues.ibexa.co/browse/IBX-9663): Added request property to ContentEditEvent ([#1767](https://github.com/ibexa/admin-ui/pull/1767))
- [IBX-10302](https://issues.ibexa.co/browse/IBX-10302): Add "Suggest Taxonomy Entries" Action Type (UI) ([#1673](https://github.com/ibexa/admin-ui/pull/1673))

### Bugs

- [IBX-10668](https://issues.ibexa.co/browse/IBX-10668): make date picker configuration respect 'isStatic' attribute ([#1741](https://github.com/ibexa/admin-ui/pull/1741))
- [IBX-10751](https://issues.ibexa.co/browse/IBX-10751): fix missing close tooltip in UDW after search ([#1738](https://github.com/ibexa/admin-ui/pull/1738))
- [IBX-10575](https://issues.ibexa.co/browse/IBX-10575): Fixed dropdown alignment ([#1750](https://github.com/ibexa/admin-ui/pull/1750))
- [IBX-10421](https://issues.ibexa.co/browse/IBX-10421): Fixed invite members styling ([#1744](https://github.com/ibexa/admin-ui/pull/1744))
- [IBX-10889](https://issues.ibexa.co/browse/IBX-10889): Fixed loose typing for Content Type Limitation while creating content ([#1762](https://github.com/ibexa/admin-ui/pull/1762))
- [IBX-10663](https://issues.ibexa.co/browse/IBX-10663): Z-index issue on UDW translate panel when attempting to edit translated content ([#1758](https://github.com/ibexa/admin-ui/pull/1758))
- [IBX-10574](https://issues.ibexa.co/browse/IBX-10574): Fixed firefox issue for filters in notifications list ([#1752](https://github.com/ibexa/admin-ui/pull/1752))
- [IBX-10555](https://issues.ibexa.co/browse/IBX-10555): Added blurred loader for modal ([#1757](https://github.com/ibexa/admin-ui/pull/1757))
- [IBX-10555](https://issues.ibexa.co/browse/IBX-10555): Fixed spinner mixin in modals ([#1768](https://github.com/ibexa/admin-ui/pull/1768))
- [IBX-10608](https://issues.ibexa.co/browse/IBX-10608): Added method to reset checkbox states after actions in notifications list. ([#1751](https://github.com/ibexa/admin-ui/pull/1751))
- [IBX-10957](https://issues.ibexa.co/browse/IBX-10957): Fixed notifications popup options ([#1774](https://github.com/ibexa/admin-ui/pull/1774))
- [IBX-10571](https://issues.ibexa.co/browse/IBX-10571): Added missing SEO fields to "add translation" view ([#1760](https://github.com/ibexa/admin-ui/pull/1760))
- [IBX-10651](https://issues.ibexa.co/browse/IBX-10651): Fixed user name size in user menu ([#1779](https://github.com/ibexa/admin-ui/pull/1779))
- [IBX-10198](https://issues.ibexa.co/browse/IBX-10198): Share button is moving for empty content title ([#1776](https://github.com/ibexa/admin-ui/pull/1776))
- [IBX-10933](https://issues.ibexa.co/browse/IBX-10933): Fix tooltip display by adding data-tooltip-container for popup ([#1781](https://github.com/ibexa/admin-ui/pull/1781))
- [IBX-11029](https://issues.ibexa.co/browse/IBX-11029): Fixed z-indexes ([#1789](https://github.com/ibexa/admin-ui/pull/1789))
- [IBX-11029](https://issues.ibexa.co/browse/IBX-11029): Fixed tests ([#1790](https://github.com/ibexa/admin-ui/pull/1790))
- [IBX-11035](https://issues.ibexa.co/browse/IBX-11035): Hid all quick action buttons inside iframes ([#1791](https://github.com/ibexa/admin-ui/pull/1791))
- [IBX-10960](https://issues.ibexa.co/browse/IBX-10960): Fixed creator field in global search ([#1785](https://github.com/ibexa/admin-ui/pull/1785))
- [IBX-10660](https://issues.ibexa.co/browse/IBX-10660): Fixed styling of alt radio in selecting languages for edit content item ([#1763](https://github.com/ibexa/admin-ui/pull/1763))
- [IBX-9266](https://issues.ibexa.co/browse/IBX-9266): Added REST endpoint loading available site accesses for location ([#1759](https://github.com/ibexa/admin-ui/pull/1759))
- [IBX-11055](https://issues.ibexa.co/browse/IBX-11055): Included missing scss file ([#1793](https://github.com/ibexa/admin-ui/pull/1793))
- [IBX-11035](https://issues.ibexa.co/browse/IBX-11035): Added scss file import lost during merge-up ([#1795](https://github.com/ibexa/admin-ui/pull/1795))

### Misc

- [IBX-10333](https://issues.ibexa.co/browse/IBX-10333): [Behat] Added scenario for hide later coverage ([#1731](https://github.com/ibexa/admin-ui/pull/1731))

## [ibexa/admin-ui-assets](https://github.com/ibexa/admin-ui-assets) changes between [v5.0.3](https://github.com/ibexa/admin-ui-assets/releases/tag/v5.0.3) and [v5.0.4](https://github.com/ibexa/admin-ui-assets/releases/tag/v5.0.4)


### Improvements

- [IBX-10792](https://issues.ibexa.co/browse/IBX-10792): Prepare scripts for dev version of admin-ui-assets ([#43](https://github.com/ibexa/admin-ui-assets/pull/43))

## [ibexa/app-switcher](https://github.com/ibexa/app-switcher) changes between [v5.0.3](https://github.com/ibexa/app-switcher/releases/tag/v5.0.3) and [v5.0.4](https://github.com/ibexa/app-switcher/releases/tag/v5.0.4)


No significant changes.

## [ibexa/calendar](https://github.com/ibexa/calendar) changes between [v5.0.3](https://github.com/ibexa/calendar/releases/tag/v5.0.3) and [v5.0.4](https://github.com/ibexa/calendar/releases/tag/v5.0.4)


No significant changes.

## [ibexa/collaboration](https://github.com/ibexa/collaboration) changes between [v5.0.3](https://github.com/ibexa/collaboration/releases/tag/v5.0.3) and [v5.0.4](https://github.com/ibexa/collaboration/releases/tag/v5.0.4)


### Improvements

- [IBX-10370](https://issues.ibexa.co/browse/IBX-10370): Added ParticipantType and ParticipantScope criteria ([#103](https://github.com/ibexa/collaboration/pull/103))

## [ibexa/connect](https://github.com/ibexa/connect) changes between [v5.0.3](https://github.com/ibexa/connect/releases/tag/v5.0.3) and [v5.0.4](https://github.com/ibexa/connect/releases/tag/v5.0.4)


No significant changes.

## [ibexa/connector-ai](https://github.com/ibexa/connector-ai) changes between [v5.0.3](https://github.com/ibexa/connector-ai/releases/tag/v5.0.3) and [v5.0.4](https://github.com/ibexa/connector-ai/releases/tag/v5.0.4)


### Improvements

- [IBX-9842](https://issues.ibexa.co/browse/IBX-9842): Added Suggest Taxonomies Action Type ([#141](https://github.com/ibexa/connector-ai/pull/141))

### Bugs

- [IBX-10324](https://issues.ibexa.co/browse/IBX-10324): Fixed ai action button ([#160](https://github.com/ibexa/connector-ai/pull/160))
- [IBX-11040](https://issues.ibexa.co/browse/IBX-11040): [Taxonomy suggestions] 'Source fields' dropdown is inactive ([#164](https://github.com/ibexa/connector-ai/pull/164))

## [ibexa/connector-dam](https://github.com/ibexa/connector-dam) changes between [v5.0.3](https://github.com/ibexa/connector-dam/releases/tag/v5.0.3) and [v5.0.4](https://github.com/ibexa/connector-dam/releases/tag/v5.0.4)


No significant changes.

## [ibexa/connector-openai](https://github.com/ibexa/connector-openai) changes between [v5.0.3](https://github.com/ibexa/connector-openai/releases/tag/v5.0.3) and [v5.0.4](https://github.com/ibexa/connector-openai/releases/tag/v5.0.4)


### Improvements

- [IBX-9846](https://issues.ibexa.co/browse/IBX-9846): Added OpenAi embedding provider ([#52](https://github.com/ibexa/connector-openai/pull/52))

## [ibexa/content-forms](https://github.com/ibexa/content-forms) changes between [v5.0.3](https://github.com/ibexa/content-forms/releases/tag/v5.0.3) and [v5.0.4](https://github.com/ibexa/content-forms/releases/tag/v5.0.4)


No significant changes.

## [ibexa/content-tree](https://github.com/ibexa/content-tree) changes between [v5.0.3](https://github.com/ibexa/content-tree/releases/tag/v5.0.3) and [v5.0.4](https://github.com/ibexa/content-tree/releases/tag/v5.0.4)


No significant changes.

## [ibexa/core](https://github.com/ibexa/core) changes between [v5.0.3](https://github.com/ibexa/core/releases/tag/v5.0.3) and [v5.0.4](https://github.com/ibexa/core/releases/tag/v5.0.4)


### Improvements

- [IBX-10937](https://issues.ibexa.co/browse/IBX-10937): Add the `ContentTypeGroupName` criterion for `findContentTypes` PAPI ([#675](https://github.com/ibexa/core/pull/675))
- [IBX-10936](https://issues.ibexa.co/browse/IBX-10936): Made `ProxyDomainMapperFactory` lazy ([#676](https://github.com/ibexa/core/pull/676))
- [IBX-9846](https://issues.ibexa.co/browse/IBX-9846): Added search using embeddings ([#536](https://github.com/ibexa/core/pull/536))

### Bugs

- [IBX-10840](https://issues.ibexa.co/browse/IBX-10840): Fixed missing logger in ImageExtension
- [IBX-10627](https://issues.ibexa.co/browse/IBX-10627): Fixed transformation ForbiddenException to AccessDeniedHttpException ([#673](https://github.com/ibexa/core/pull/673))
- [IBX-10865](https://issues.ibexa.co/browse/IBX-10865) set correct type for Content-Length header ([#671](https://github.com/ibexa/core/pull/671))

## [ibexa/core-persistence](https://github.com/ibexa/core-persistence) changes between [v5.0.3](https://github.com/ibexa/core-persistence/releases/tag/v5.0.3) and [v5.0.4](https://github.com/ibexa/core-persistence/releases/tag/v5.0.4)


No significant changes.

## [ibexa/core-search](https://github.com/ibexa/core-search) changes between [v5.0.3](https://github.com/ibexa/core-search/releases/tag/v5.0.3) and [v5.0.4](https://github.com/ibexa/core-search/releases/tag/v5.0.4)


No significant changes.

## [ibexa/cron](https://github.com/ibexa/cron) changes between [v5.0.3](https://github.com/ibexa/cron/releases/tag/v5.0.3) and [v5.0.4](https://github.com/ibexa/cron/releases/tag/v5.0.4)


No significant changes.

## [ibexa/design-engine](https://github.com/ibexa/design-engine) changes between [v5.0.3](https://github.com/ibexa/design-engine/releases/tag/v5.0.3) and [v5.0.4](https://github.com/ibexa/design-engine/releases/tag/v5.0.4)


No significant changes.

## [ibexa/doctrine-schema](https://github.com/ibexa/doctrine-schema) changes between [v5.0.3](https://github.com/ibexa/doctrine-schema/releases/tag/v5.0.3) and [v5.0.4](https://github.com/ibexa/doctrine-schema/releases/tag/v5.0.4)


No significant changes.

## [ibexa/elasticsearch](https://github.com/ibexa/elasticsearch) changes between [v5.0.3](https://github.com/ibexa/elasticsearch/releases/tag/v5.0.3) and [v5.0.4](https://github.com/ibexa/elasticsearch/releases/tag/v5.0.4)


### Improvements

- [IBX-9846](https://issues.ibexa.co/browse/IBX-9846): Added embedding visitor to allow search by embeddings ([#59](https://github.com/ibexa/elasticsearch/pull/59))

## [ibexa/fastly](https://github.com/ibexa/fastly) changes between [v5.0.3](https://github.com/ibexa/fastly/releases/tag/v5.0.3) and [v5.0.4](https://github.com/ibexa/fastly/releases/tag/v5.0.4)


No significant changes.

## [ibexa/fieldtype-matrix](https://github.com/ibexa/fieldtype-matrix) changes between [v5.0.3](https://github.com/ibexa/fieldtype-matrix/releases/tag/v5.0.3) and [v5.0.4](https://github.com/ibexa/fieldtype-matrix/releases/tag/v5.0.4)


No significant changes.

## [ibexa/fieldtype-query](https://github.com/ibexa/fieldtype-query) changes between [v5.0.3](https://github.com/ibexa/fieldtype-query/releases/tag/v5.0.3) and [v5.0.4](https://github.com/ibexa/fieldtype-query/releases/tag/v5.0.4)


No significant changes.

## [ibexa/fieldtype-richtext](https://github.com/ibexa/fieldtype-richtext) changes between [v5.0.3](https://github.com/ibexa/fieldtype-richtext/releases/tag/v5.0.3) and [v5.0.4](https://github.com/ibexa/fieldtype-richtext/releases/tag/v5.0.4)


### Bugs

- [IBX-9733](https://issues.ibexa.co/browse/IBX-9733): Fix custom class for tables not show in subsequent edits ([#270](https://github.com/ibexa/fieldtype-richtext/pull/270))
- [IBX-10861](https://issues.ibexa.co/browse/IBX-10861): Fixed IbexaTable Plugin import ([#272](https://github.com/ibexa/fieldtype-richtext/pull/272))
- [IBX-10725](https://issues.ibexa.co/browse/IBX-10725): Fixed image filter dropdown on first selection ([#271](https://github.com/ibexa/fieldtype-richtext/pull/271))
- [IBX-10565](https://issues.ibexa.co/browse/IBX-10565): Fallback configuration when failing init ([#273](https://github.com/ibexa/fieldtype-richtext/pull/273))
- [IBX-9657](https://issues.ibexa.co/browse/IBX-9657): Added option to set shouldFireInputEvent in updateInput via attribute to prevent error message removal ([#274](https://github.com/ibexa/fieldtype-richtext/pull/274))
- [IBX-9266](https://issues.ibexa.co/browse/IBX-9266): Allowed the selection of site access when creating a RTE link ([#267](https://github.com/ibexa/fieldtype-richtext/pull/267))

## [ibexa/graphql](https://github.com/ibexa/graphql) changes between [v5.0.3](https://github.com/ibexa/graphql/releases/tag/v5.0.3) and [v5.0.4](https://github.com/ibexa/graphql/releases/tag/v5.0.4)


No significant changes.

## [ibexa/headless-assets](https://github.com/ibexa/headless-assets) changes between [v5.0.3](https://github.com/ibexa/headless-assets/releases/tag/v5.0.3) and [v5.0.4](https://github.com/ibexa/headless-assets/releases/tag/v5.0.4)


No significant changes.

## [ibexa/http-cache](https://github.com/ibexa/http-cache) changes between [v5.0.3](https://github.com/ibexa/http-cache/releases/tag/v5.0.3) and [v5.0.4](https://github.com/ibexa/http-cache/releases/tag/v5.0.4)


No significant changes.

## [ibexa/i18n](https://github.com/ibexa/i18n) changes between [v5.0.3](https://github.com/ibexa/i18n/releases/tag/v5.0.3) and [v5.0.4](https://github.com/ibexa/i18n/releases/tag/v5.0.4)


No significant changes.

## [ibexa/image-editor](https://github.com/ibexa/image-editor) changes between [v5.0.3](https://github.com/ibexa/image-editor/releases/tag/v5.0.3) and [v5.0.4](https://github.com/ibexa/image-editor/releases/tag/v5.0.4)


### Improvements

- [IBX-10848](https://issues.ibexa.co/browse/IBX-10848): Lowered maximum z-index ([#120](https://github.com/ibexa/image-editor/pull/120))

## [ibexa/image-picker](https://github.com/ibexa/image-picker) changes between [v5.0.3](https://github.com/ibexa/image-picker/releases/tag/v5.0.3) and [v5.0.4](https://github.com/ibexa/image-picker/releases/tag/v5.0.4)


### Improvements

- [IBX-10848](https://issues.ibexa.co/browse/IBX-10848): Lowered maximum z-index ([#126](https://github.com/ibexa/image-picker/pull/126))
- [IBX-10955](https://issues.ibexa.co/browse/IBX-10955): Changed dropdown z-index ([#127](https://github.com/ibexa/image-picker/pull/127))

### Bugs

- [IBX-11029](https://issues.ibexa.co/browse/IBX-11029): Fixed z-indexes ([#128](https://github.com/ibexa/image-picker/pull/128))

## [ibexa/installer](https://github.com/ibexa/installer) changes between [v5.0.3](https://github.com/ibexa/installer/releases/tag/v5.0.3) and [v5.0.4](https://github.com/ibexa/installer/releases/tag/v5.0.4)


### Bugs

- [IBX-10320](https://issues.ibexa.co/browse/IBX-10320): Migrated root location id from `config` into a dedicated column in the `ibexa_site_public_access` table ([#194](https://github.com/ibexa/installer/pull/194))

## [ibexa/measurement](https://github.com/ibexa/measurement) changes between [v5.0.3](https://github.com/ibexa/measurement/releases/tag/v5.0.3) and [v5.0.4](https://github.com/ibexa/measurement/releases/tag/v5.0.4)


No significant changes.

## [ibexa/migrations](https://github.com/ibexa/migrations) changes between [v5.0.3](https://github.com/ibexa/migrations/releases/tag/v5.0.3) and [v5.0.4](https://github.com/ibexa/migrations/releases/tag/v5.0.4)


No significant changes.

## [ibexa/notifications](https://github.com/ibexa/notifications) changes between [v5.0.3](https://github.com/ibexa/notifications/releases/tag/v5.0.3) and [v5.0.4](https://github.com/ibexa/notifications/releases/tag/v5.0.4)


No significant changes.

## [ibexa/oauth2-client](https://github.com/ibexa/oauth2-client) changes between [v5.0.3](https://github.com/ibexa/oauth2-client/releases/tag/v5.0.3) and [v5.0.4](https://github.com/ibexa/oauth2-client/releases/tag/v5.0.4)


No significant changes.

## [ibexa/oss](https://github.com/ibexa/oss) changes between [v5.0.3](https://github.com/ibexa/oss/releases/tag/v5.0.3) and [v5.0.4](https://github.com/ibexa/oss/releases/tag/v5.0.4)


### Misc

- [IBX-10946](https://issues.ibexa.co/browse/IBX-10946): Included MariaDB 11.4 on CI ([#246](https://github.com/ibexa/oss/pull/246))

## [ibexa/personalization](https://github.com/ibexa/personalization) changes between [v5.0.3](https://github.com/ibexa/personalization/releases/tag/v5.0.3) and [v5.0.4](https://github.com/ibexa/personalization/releases/tag/v5.0.4)


No significant changes.

## [ibexa/post-install](https://github.com/ibexa/post-install) changes between [v5.0.3](https://github.com/ibexa/post-install/releases/tag/v5.0.3) and [v5.0.4](https://github.com/ibexa/post-install/releases/tag/v5.0.4)


No significant changes.

## [ibexa/product-catalog](https://github.com/ibexa/product-catalog) changes between [v5.0.3](https://github.com/ibexa/product-catalog/releases/tag/v5.0.3) and [v5.0.4](https://github.com/ibexa/product-catalog/releases/tag/v5.0.4)


### Improvements

- [IBX-10935](https://issues.ibexa.co/browse/IBX-10935): Fixed wrong icon for PiM in main menu ([#1403](https://github.com/ibexa/product-catalog/pull/1403))
- [IBX-5227](https://issues.ibexa.co/browse/IBX-5227): Added "Product Type", "Availability" and "Created at" filters to products' lists across PIM ([#1393](https://github.com/ibexa/product-catalog/pull/1393))
- [IBX-10794](https://issues.ibexa.co/browse/IBX-10794): Introduced filtering by attributes in "Variants" tab ([#1395](https://github.com/ibexa/product-catalog/pull/1395))
- [IBX-10809](https://issues.ibexa.co/browse/IBX-10809): Allowed Product Catalogs to have dedicated taxonomies
- [IBX-9704](https://issues.ibexa.co/browse/IBX-9704): Introduced Product Picker in product collection block ([#1389](https://github.com/ibexa/product-catalog/pull/1389))
- [IBX-10982](https://issues.ibexa.co/browse/IBX-10982): Added Capabilities for Product Catalog implementations
- [IBX-10811](https://issues.ibexa.co/browse/IBX-10811): Made `mimeType` check for image optional for Product thumbnail

### Bugs

- [IBX-10490](https://issues.ibexa.co/browse/IBX-10490): product selector does not work when you put several product_list attributes in a custom block ([#1402](https://github.com/ibexa/product-catalog/pull/1402))
- [IBX-10986](https://issues.ibexa.co/browse/IBX-10986): Fixed z-index for CategorySelectPopup component ([#1409](https://github.com/ibexa/product-catalog/pull/1409))
- [IBX-11029](https://issues.ibexa.co/browse/IBX-11029): Fixed z-indexes ([#1417](https://github.com/ibexa/product-catalog/pull/1417))
- [IBX-11027](https://issues.ibexa.co/browse/IBX-11027): Fixed selected products list

## [ibexa/product-catalog-date-time-attribute](https://github.com/ibexa/product-catalog-date-time-attribute) changes between [v5.0.3](https://github.com/ibexa/product-catalog-date-time-attribute/releases/tag/v5.0.3) and [v5.0.4](https://github.com/ibexa/product-catalog-date-time-attribute/releases/tag/v5.0.4)


No significant changes.

## [ibexa/product-catalog-symbol-attribute](https://github.com/ibexa/product-catalog-symbol-attribute) changes between [v5.0.3](https://github.com/ibexa/product-catalog-symbol-attribute/releases/tag/v5.0.3) and [v5.0.4](https://github.com/ibexa/product-catalog-symbol-attribute/releases/tag/v5.0.4)


No significant changes.

## [ibexa/rector](https://github.com/ibexa/rector) changes between [v5.0.3](https://github.com/ibexa/rector/releases/tag/v5.0.3) and [v5.0.4](https://github.com/ibexa/rector/releases/tag/v5.0.4)


No significant changes.

## [ibexa/rest](https://github.com/ibexa/rest) changes between [v5.0.3](https://github.com/ibexa/rest/releases/tag/v5.0.3) and [v5.0.4](https://github.com/ibexa/rest/releases/tag/v5.0.4)


### Improvements

- [IBX-10937](https://issues.ibexa.co/browse/IBX-10937): Added `ContentTypeGroupName` criterion input parser ([#204](https://github.com/ibexa/rest/pull/204))

### Bugs

- [IBX-10859](https://issues.ibexa.co/browse/IBX-10859): Fixed `ENCODER_CONTEXT` being present in response for nested objects
- [IBX-11050](https://issues.ibexa.co/browse/IBX-11050): Fixed regexp expressions after Symfony 7.3.8 ([#210](https://github.com/ibexa/rest/pull/210))

## [ibexa/scheduler](https://github.com/ibexa/scheduler) changes between [v5.0.3](https://github.com/ibexa/scheduler/releases/tag/v5.0.3) and [v5.0.4](https://github.com/ibexa/scheduler/releases/tag/v5.0.4)


### Bugs

- [IBX-10668](https://issues.ibexa.co/browse/IBX-10668): Add `is_static` parameter to scheduling modal date picker ([#153](https://github.com/ibexa/scheduler/pull/153))
- [IBX-1579](https://issues.ibexa.co/browse/IBX-1579): Added missing translation ([#155](https://github.com/ibexa/scheduler/pull/155))

## [ibexa/search](https://github.com/ibexa/search) changes between [v5.0.3](https://github.com/ibexa/search/releases/tag/v5.0.3) and [v5.0.4](https://github.com/ibexa/search/releases/tag/v5.0.4)


No significant changes.

## [ibexa/seo](https://github.com/ibexa/seo) changes between [v5.0.3](https://github.com/ibexa/seo/releases/tag/v5.0.3) and [v5.0.4](https://github.com/ibexa/seo/releases/tag/v5.0.4)


No significant changes.

## [ibexa/share](https://github.com/ibexa/share) changes between [v5.0.3](https://github.com/ibexa/share/releases/tag/v5.0.3) and [v5.0.4](https://github.com/ibexa/share/releases/tag/v5.0.4)


### Improvements

- [IBX-9667](https://issues.ibexa.co/browse/IBX-9667): Notifications email template ([#116](https://github.com/ibexa/share/pull/116))
- [IBX-10370](https://issues.ibexa.co/browse/IBX-10370): Added authors column to My shared/Shared with me drafts tabs ([#138](https://github.com/ibexa/share/pull/138))
- [IBX-10370](https://issues.ibexa.co/browse/IBX-10370): Fixed authors scss after merge up ([#148](https://github.com/ibexa/share/pull/148))
- [IBX-10800](https://issues.ibexa.co/browse/IBX-10800): Added collaborators to authors tab ([#139](https://github.com/ibexa/share/pull/139))
- [IBX-9663](https://issues.ibexa.co/browse/IBX-9663): Added share button to ContentSidebarRight menu ([#144](https://github.com/ibexa/share/pull/144))
- [IBX-10677](https://issues.ibexa.co/browse/IBX-10677): Permissions simplifications ([#151](https://github.com/ibexa/share/pull/151))
- [IBX-10677](https://issues.ibexa.co/browse/IBX-10677): [Tests] Added integration tests ([#156](https://github.com/ibexa/share/pull/156))

### Bugs

- [IBX-10214](https://issues.ibexa.co/browse/IBX-10214): Fixed displaying share actions ([#141](https://github.com/ibexa/share/pull/141))
- [IBX-9785](https://issues.ibexa.co/browse/IBX-9785): Disabled share button and share action when content/share permission is not granted ([#143](https://github.com/ibexa/share/pull/143))
- [IBX-10555](https://issues.ibexa.co/browse/IBX-10555): Not found message when user changes collaborator's permissions before session starts ([#140](https://github.com/ibexa/share/pull/140))
- [IBX-10477](https://issues.ibexa.co/browse/IBX-10477): Used versionread function instead of read to check preview action permissions ([#142](https://github.com/ibexa/share/pull/142))
- [IBX-10569](https://issues.ibexa.co/browse/IBX-10569): Fixed warning message modal for end collaboration ([#145](https://github.com/ibexa/share/pull/145))
- [IBX-10963](https://issues.ibexa.co/browse/IBX-10963): Misaligned usernames and icons for Authors in My Shared drafts/Drafts shared with me ([#149](https://github.com/ibexa/share/pull/149))
- [IBX-10198](https://issues.ibexa.co/browse/IBX-10198): Share button is moving for empty content title ([#155](https://github.com/ibexa/share/pull/155))
- [IBX-10994](https://issues.ibexa.co/browse/IBX-10994): Fixed ContentEditTranslationChoiceLoader argument order ([#160](https://github.com/ibexa/share/pull/160))
- [IBX-10989](https://issues.ibexa.co/browse/IBX-10989): Fixed filter in share dialog ([#161](https://github.com/ibexa/share/pull/161))
- [IBX-10656](https://issues.ibexa.co/browse/IBX-10656): Fix adding internal users in share dialog ([#150](https://github.com/ibexa/share/pull/150))
- [IBX-11011](https://issues.ibexa.co/browse/IBX-11011): Fixed displaying current scope ([#163](https://github.com/ibexa/share/pull/163))

## [ibexa/site-context](https://github.com/ibexa/site-context) changes between [v5.0.3](https://github.com/ibexa/site-context/releases/tag/v5.0.3) and [v5.0.4](https://github.com/ibexa/site-context/releases/tag/v5.0.4)


### Bugs

- [IBX-10257](https://issues.ibexa.co/browse/IBX-10257): Fixed missing location.pathString in full view mode to properly highlight current item in Content Tree ([#88](https://github.com/ibexa/site-context/pull/88))
- [IBX-10790](https://issues.ibexa.co/browse/IBX-10790): Fixed auto switch ([#90](https://github.com/ibexa/site-context/pull/90))

## [ibexa/solr](https://github.com/ibexa/solr) changes between [v5.0.3](https://github.com/ibexa/solr/releases/tag/v5.0.3) and [v5.0.4](https://github.com/ibexa/solr/releases/tag/v5.0.4)


### Improvements

- [IBX-9846](https://issues.ibexa.co/browse/IBX-9846): Added embedding visitor to allow search by embeddings ([#94](https://github.com/ibexa/solr/pull/94))

## [ibexa/standard-design](https://github.com/ibexa/standard-design) changes between [v5.0.3](https://github.com/ibexa/standard-design/releases/tag/v5.0.3) and [v5.0.4](https://github.com/ibexa/standard-design/releases/tag/v5.0.4)


No significant changes.

## [ibexa/system-info](https://github.com/ibexa/system-info) changes between [v5.0.3](https://github.com/ibexa/system-info/releases/tag/v5.0.3) and [v5.0.4](https://github.com/ibexa/system-info/releases/tag/v5.0.4)


No significant changes.

## [ibexa/taxonomy](https://github.com/ibexa/taxonomy) changes between [v5.0.3](https://github.com/ibexa/taxonomy/releases/tag/v5.0.3) and [v5.0.4](https://github.com/ibexa/taxonomy/releases/tag/v5.0.4)


### Improvements

- [IBX-9844](https://issues.ibexa.co/browse/IBX-9844): Added configuration to toggle indexing of taxonomy entry vectors in Elasticsearch and Solr ([#328](https://github.com/ibexa/taxonomy/pull/328))
- [IBX-9844](https://issues.ibexa.co/browse/IBX-9844): Added indexing taxonomy embeddings in solr and elasticsearch ([#341](https://github.com/ibexa/taxonomy/pull/341))

### Bugs

- [IBX-10707](https://issues.ibexa.co/browse/IBX-10707): Editing "Tag" Contenttype (with Taxonomy entry field) causes exception ([#378](https://github.com/ibexa/taxonomy/pull/378))
- [IBX-10881](https://issues.ibexa.co/browse/IBX-10881): Optimized taxonomy queries
- [IBX-11041](https://issues.ibexa.co/browse/IBX-11041): Changed NumberType to IntegerType for form fields in AbstractActionConfigurationOptions ([#384](https://github.com/ibexa/taxonomy/pull/384))

## [ibexa/tree-builder](https://github.com/ibexa/tree-builder) changes between [v5.0.3](https://github.com/ibexa/tree-builder/releases/tag/v5.0.3) and [v5.0.4](https://github.com/ibexa/tree-builder/releases/tag/v5.0.4)


### Bugs

- [IBX-11029](https://issues.ibexa.co/browse/IBX-11029): Fixed z-indexes ([#190](https://github.com/ibexa/tree-builder/pull/190))

## [ibexa/twig-components](https://github.com/ibexa/twig-components) changes between [v5.0.3](https://github.com/ibexa/twig-components/releases/tag/v5.0.3) and [v5.0.4](https://github.com/ibexa/twig-components/releases/tag/v5.0.4)


No significant changes.

## [ibexa/user](https://github.com/ibexa/user) changes between [v5.0.3](https://github.com/ibexa/user/releases/tag/v5.0.3) and [v5.0.4](https://github.com/ibexa/user/releases/tag/v5.0.4)


### Improvements

- [IBX-9667](https://issues.ibexa.co/browse/IBX-9667): Updated emails template ([#96](https://github.com/ibexa/user/pull/96))

### Bugs

- [IBX-10862](https://issues.ibexa.co/browse/IBX-10862): Fixed wrongly imported "old password" validation constraint

## [ibexa/version-comparison](https://github.com/ibexa/version-comparison) changes between [v5.0.3](https://github.com/ibexa/version-comparison/releases/tag/v5.0.3) and [v5.0.4](https://github.com/ibexa/version-comparison/releases/tag/v5.0.4)


No significant changes.

## [ibexa/workflow](https://github.com/ibexa/workflow) changes between [v5.0.3](https://github.com/ibexa/workflow/releases/tag/v5.0.3) and [v5.0.4](https://github.com/ibexa/workflow/releases/tag/v5.0.4)


No significant changes.
