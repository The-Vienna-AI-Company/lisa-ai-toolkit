# Manifest reference

Every field of the manifest, from the manifest schema of the contract. Rules that a schema cannot say are in the contract, section 4.

## Fields

| Field | Type | Required | Limits | Description |
| --- | --- | --- | --- | --- |
| `contractVersion` | `1` | yes |  |  |
| `provider` | object | yes |  |  |
| `provider.code` | [providerCode](#providercode) | yes |  |  |
| `provider.name` | [localizedLabel](#localizedlabel) | yes |  |  |
| `provider.description` | [localizedText](#localizedtext) | yes |  |  |
| `provider.modelDescription` | [localizedModelDescription](#localizedmodeldescription) | yes |  |  |
| `provider.category` | `"sales_crm"`, `"marketing_content"`, `"customer_service"`, `"workshop_service"`, `"vehicles_inventory"`, `"finance_accounting"`, `"hr_team"`, `"documents_data"`, `"other"` | no |  | What the app is mainly for. LISA's catalogue filters by it. Absent: other. |
| `provider.logo` | [picture](#picture) | yes |  |  |
| `provider.screenshots` | list of [screenshot](#screenshot) | no | maxItems `5` |  |
| `provider.instructions` | [localizedInstructions](#localizedinstructions) | no |  |  |
| `provider.dataKinds` | list of [dataKind](#datakind) | yes | maxItems `11` | The kinds of data LISA sends to this app's backend. An app that receives none declares an empty list. |
| `provider.subprocessors` | list of [subprocessor](#subprocessor) | yes | maxItems `30` | The other companies the partner passes the customer's data on to. An app with none declares an empty list. |
| `provider.setupUrl` | [httpsUrl](#httpsurl) | no |  | The partner's own page where the administrator finishes the setup after installing. LISA never calls it. Its host must be on a domain verified for the partner. |
| `provider.screen` | object | no |  | The app's own screen inside LISA: the partner's web page, opened in a frame from LISA's navigation. Every address is https, on a domain verified for the partner, without credentials, port, query or fragment. |
| `provider.screen.environments` | object | yes |  |  |
| `provider.screen.environments.sandbox` | [screenEndpoint](#screenendpoint) | yes |  |  |
| `provider.screen.environments.production` | [screenEndpoint](#screenendpoint) | no |  |  |
| `provider.screen.label` | [localizedLabel](#localizedlabel) | no |  |  |
| `provider.screen.requiresPersonalConnection` | boolean | no |  |  |
| `release` | object | yes |  |  |
| `release.version` | string | yes | maxLength `64`, pattern `"^(0\|[1-9][0-9]*)\\.(0\|[1-9][0-9]*)\\.(0\|[1-9][0-9]*)(-[0-9A-Za-z.-]+)?$"` |  |
| `release.changes` | [localizedChanges](#localizedchanges) | no |  | What changed in this version, for people. |
| `hosting` | object | yes |  |  |
| `hosting.mode` | `"partner_hosted"` | yes |  |  |
| `environments` | object | yes |  |  |
| `environments.sandbox` | [endpoint](#endpoint) | yes |  |  |
| `environments.production` | [endpoint](#endpoint) | no |  |  |
| `settings` | list of [setting](#setting) | yes |  |  |
| `oauth` | [oauth](#oauth) | no |  |  |
| `permissions` | list of [permissionScope](#permissionscope) | yes |  |  |
| `actions` | list of [action](#action) | yes | minItems `1` |  |
| `notifications` | list of [notificationKind](#notificationkind) | no | maxItems `20` |  |
| `widgets` | list of [widget](#widget) | no | maxItems `10` | Ready-made dashboard cards. Each reads one Action of type read; LISA draws the answer. |

## Definitions

### action

Type: object.

| Field | Type | Required | Limits | Description |
| --- | --- | --- | --- | --- |
| `code` | [localCode](#localcode) | yes |  |  |
| `name` | [localizedLabel](#localizedlabel) | yes |  |  |
| `summary` | [localizedSummary](#localizedsummary) | no |  | A short description of the Action for people. |
| `description` | string | yes | minLength `1`, maxLength `1024` |  |
| `kind` | `"read"`, `"mutation"` | yes |  |  |
| `type` | `"read"`, `"change"`, `"critical"` | yes |  | What the Action does to data: read changes nothing, change alters data that can usually be corrected, critical is money, irreversible or a message to a customer. A read Action has type read; a mutation has change or critical. |
| `confirmation` | `"required"`, `"none"` | yes |  |  |
| `idempotency` | `"required"`, `"none"` | yes |  |  |
| `retries` | `"allowed"`, `"prohibited"` | yes |  | Whether LISA may retry this Action automatically. LISA decides each retry; prohibited means never. |
| `dataLeavesEu` | boolean | yes |  | True when running this Action sends the customer's data to a place outside the EU and the EEA, by the partner or by one of its subprocessors. |
| `requires` | object | yes |  |  |
| `requires.permissions` | list of [localCode](#localcode) | yes |  |  |
| `requires.settings` | list of [settingKey](#settingkey) | yes |  |  |
| `timeoutMs` | integer | yes | minimum `1`, maximum `30000` |  |
| `maxDurationSeconds` | integer | no | minimum `1`, maximum `14400` | Declares that this Action may answer accepted with a job. The longest time the partner needs to finish the job. Absent: the Action always answers within timeoutMs. |
| `platforms` | list of [platformCode](#platformcode) | yes | minItems `1` |  |
| `inputSchema` | object | yes |  |  |
| `inputSchema.type` | `"object"` | yes |  |  |
| `outputSchema` | [boundedSchema](#boundedschema) | yes |  |  |
| `displaySchema` | [boundedSchema](#boundedschema) | no |  |  |
| `views` | object | no |  | How the Action is shown to a person. A view that is absent is LISA's generic view. The file of a card is sent in the registration request next to the manifest. |
| `views.confirmation` | [cardView](#cardview) | no |  | Allowed on an Action of type change or critical only. |
| `views.result` | object | no |  | Allowed on an Action of any type. A card, or the partner's own page. |
| `presentationHints` | object | no |  | Screen texts and formats for the fields of the Action's schemas. The AI never receives them. |
| `presentationHints.input` | [fieldHints](#fieldhints) | no |  |  |
| `presentationHints.output` | [fieldHints](#fieldhints) | no |  |  |
| `presentationHints.display` | [fieldHints](#fieldhints) | no |  |  |
| `callableBy` | list of `"model"`, `"page"` | no | minItems `1` | Who may call the Action: the model, the page of a result, or both. Absent means both. |
| `answersWithModelFiles` | boolean | no |  | True when the answer of this Action carries files the model should read. LISA gives the model the files it accepts, up to the app's limit, only for a call the model made in a chat. |
| `mcp` | object | no |  | Only read for an endpoint with transport mcp. tool is the MCP tool name; without it the Action code is the tool name. |
| `mcp.tool` | string | yes | minLength `1`, maxLength `128`, pattern `"^[A-Za-z0-9_.-]+$"` |  |

### boundedSchema

Type: object.

| Field | Type | Required | Limits | Description |
| --- | --- | --- | --- | --- |
| `type` | [schemaType](#schematype) or list of [schemaType](#schematype) | no |  |  |
| `description` | string | no | maxLength `1024` |  |
| `title` | string | no |  | Accepted and ignored. |
| `default` | any | no |  | Accepted and ignored: LISA never fills a default. |
| `examples` | array | no |  | Accepted and ignored. |
| `$schema` | `"https://json-schema.org/draft/2020-12/schema"` | no |  | Root of a schema only. Accepted and ignored. |
| `$defs` | object | no |  | Root of a schema only. |
| `$ref` | string | no | pattern `"^#/\\$defs/[^/]+$"` | A local definition. Alone in its node apart from annotations. |
| `anyOf` | list of [boundedSchema](#boundedschema) | no | minItems `2`, maxItems `2` | A nullable value only: two branches, one of them {"type": "null"}. |
| `properties` | object | no |  |  |
| `required` | list of string | no |  |  |
| `additionalProperties` | boolean | no |  |  |
| `items` | [boundedSchema](#boundedschema) | no |  |  |
| `format` | `"uri"`, `"date"`, `"date-time"`, `"chat-file"` | no |  |  |
| `enum` | list of [scalar](#scalar) | no | minItems `1`, maxItems `100` |  |
| `const` | [scalar](#scalar) | no |  |  |
| `minLength` | integer | no | minimum `0` |  |
| `maxLength` | integer | no | minimum `0` |  |
| `minimum` | number | no |  |  |
| `maximum` | number | no |  |  |
| `minItems` | integer | no | minimum `0` |  |
| `maxItems` | integer | no | minimum `0` |  |

### cardView

A view shown by the partner's own card.

Type: object.

| Field | Type | Required | Limits | Description |
| --- | --- | --- | --- | --- |
| `type` | `"card"` | yes |  |  |
| `file` | string | yes | maxLength `64`, pattern `"^[a-z0-9-]+\\.js$"` |  |
| `sha256` | string | yes | pattern `"^[0-9a-f]{64}$"` |  |
| `runtime` | `1` | yes |  |  |

### countryCode

ISO 3166-1 alpha-2 country code in upper case, for example DE, AT, US.

Type: `"AD"`, `"AE"`, `"AF"`, `"AG"`, `"AI"`, `"AL"`, `"AM"`, `"AO"`, `"AR"`, `"AS"`, `"AT"`, `"AU"`, `"AW"`, `"AX"`, `"AZ"`, `"BA"`, `"BB"`, `"BD"`, `"BE"`, `"BF"`, `"BG"`, `"BH"`, `"BI"`, `"BJ"`, `"BL"`, `"BM"`, `"BN"`, `"BO"`, `"BQ"`, `"BR"`, `"BS"`, `"BT"`, `"BW"`, `"BY"`, `"BZ"`, `"CA"`, `"CC"`, `"CD"`, `"CF"`, `"CG"`, `"CH"`, `"CI"`, `"CK"`, `"CL"`, `"CM"`, `"CN"`, `"CO"`, `"CR"`, `"CU"`, `"CV"`, `"CW"`, `"CX"`, `"CY"`, `"CZ"`, `"DE"`, `"DJ"`, `"DK"`, `"DM"`, `"DO"`, `"DZ"`, `"EC"`, `"EE"`, `"EG"`, `"EH"`, `"ER"`, `"ES"`, `"ET"`, `"FI"`, `"FJ"`, `"FK"`, `"FM"`, `"FO"`, `"FR"`, `"GA"`, `"GB"`, `"GD"`, `"GE"`, `"GF"`, `"GG"`, `"GH"`, `"GI"`, `"GL"`, `"GM"`, `"GN"`, `"GP"`, `"GQ"`, `"GR"`, `"GT"`, `"GU"`, `"GW"`, `"GY"`, `"HK"`, `"HN"`, `"HR"`, `"HT"`, `"HU"`, `"ID"`, `"IE"`, `"IL"`, `"IM"`, `"IN"`, `"IO"`, `"IQ"`, `"IR"`, `"IS"`, `"IT"`, `"JE"`, `"JM"`, `"JO"`, `"JP"`, `"KE"`, `"KG"`, `"KH"`, `"KI"`, `"KM"`, `"KN"`, `"KP"`, `"KR"`, `"KW"`, `"KY"`, `"KZ"`, `"LA"`, `"LB"`, `"LC"`, `"LI"`, `"LK"`, `"LR"`, `"LS"`, `"LT"`, `"LU"`, `"LV"`, `"LY"`, `"MA"`, `"MC"`, `"MD"`, `"ME"`, `"MF"`, `"MG"`, `"MH"`, `"MK"`, `"ML"`, `"MM"`, `"MN"`, `"MO"`, `"MP"`, `"MQ"`, `"MR"`, `"MS"`, `"MT"`, `"MU"`, `"MV"`, `"MW"`, `"MX"`, `"MY"`, `"MZ"`, `"NA"`, `"NC"`, `"NE"`, `"NF"`, `"NG"`, `"NI"`, `"NL"`, `"NO"`, `"NP"`, `"NR"`, `"NU"`, `"NZ"`, `"OM"`, `"PA"`, `"PE"`, `"PF"`, `"PG"`, `"PH"`, `"PK"`, `"PL"`, `"PM"`, `"PR"`, `"PS"`, `"PT"`, `"PW"`, `"PY"`, `"QA"`, `"RE"`, `"RO"`, `"RS"`, `"RU"`, `"RW"`, `"SA"`, `"SB"`, `"SC"`, `"SD"`, `"SE"`, `"SG"`, `"SH"`, `"SI"`, `"SJ"`, `"SK"`, `"SL"`, `"SM"`, `"SN"`, `"SO"`, `"SR"`, `"SS"`, `"ST"`, `"SV"`, `"SX"`, `"SY"`, `"SZ"`, `"TC"`, `"TD"`, `"TG"`, `"TH"`, `"TJ"`, `"TK"`, `"TL"`, `"TM"`, `"TN"`, `"TO"`, `"TR"`, `"TT"`, `"TV"`, `"TW"`, `"TZ"`, `"UA"`, `"UG"`, `"US"`, `"UY"`, `"UZ"`, `"VA"`, `"VC"`, `"VE"`, `"VG"`, `"VI"`, `"VN"`, `"VU"`, `"WF"`, `"WS"`, `"XK"`, `"YE"`, `"YT"`, `"ZA"`, `"ZM"`, `"ZW"`.

### dataKind

One kind of data that LISA sends to the partner's backend. The customer sees these kinds before installing.

Type: `"customer_contact"` or `"customer_vehicle"` or `"customer_history"` or `"employee_contact"` or `"messages"` or `"documents"` or `"media"` or `"calendar"` or `"orders_and_prices"` or `"call_recordings"` or `"organization_profile"`.

### endpoint

Type: object.

| Field | Type | Required | Limits | Description |
| --- | --- | --- | --- | --- |
| `transport` | `"https"`, `"mcp"` | yes |  |  |
| `url` | [httpsUrl](#httpsurl) | yes |  |  |
| `events` | [httpsUrl](#httpsurl) | no |  | Where LISA sends lifecycle events (installed, uninstalled, suspended, resumed, erasure_requested, credential_revoked). Same host as url (rule X-13). Absent: no events are sent. |

### fieldHint

Type: object.

| Field | Type | Required | Limits | Description |
| --- | --- | --- | --- | --- |
| `label` | [localizedLabel](#localizedlabel) | no |  |  |
| `values` | object | no | maxProperties `100` |  |
| `format` | `"money"` | no |  |  |
| `currency` | string | no | pattern `"^[A-Z]{3}$"` |  |

### fieldHints

Field path to hints, for one schema of an Action.

Type: object. maxProperties `200`.

### httpsUrl

Type: string. maxLength `2048`, pattern `"^https://[^/?#@\\s]+(/[^?#\\s]*)?$"`.

### inputPropertyNames

Property names of an input schema, at every depth. A model provider refuses a whole request when one tool has another name.

Type: object.

| Field | Type | Required | Limits | Description |
| --- | --- | --- | --- | --- |
| `properties` | object | no |  |  |
| `items` | [inputPropertyNames](#inputpropertynames) | no |  |  |
| `anyOf` | list of [inputPropertyNames](#inputpropertynames) | no |  |  |
| `$defs` | object | no |  |  |

### localCode

Type: string. maxLength `30`, pattern `"^[a-z][a-z0-9]*(_[a-z0-9]+)*$"`.

### localizedChanges

Type: object.

| Field | Type | Required | Limits | Description |
| --- | --- | --- | --- | --- |
| `en` | string | yes | minLength `1`, maxLength `1000` |  |
| `de` | string | yes | minLength `1`, maxLength `1000` |  |

### localizedInstructions

Type: object.

| Field | Type | Required | Limits | Description |
| --- | --- | --- | --- | --- |
| `en` | string | yes | minLength `1`, maxLength `16000` |  |
| `de` | string | yes | minLength `1`, maxLength `16000` |  |

### localizedLabel

Type: object.

| Field | Type | Required | Limits | Description |
| --- | --- | --- | --- | --- |
| `en` | string | yes | minLength `1`, maxLength `80` |  |
| `de` | string | yes | minLength `1`, maxLength `80` |  |

### localizedModelDescription

Type: object.

| Field | Type | Required | Limits | Description |
| --- | --- | --- | --- | --- |
| `en` | string | yes | minLength `1`, maxLength `1000` |  |
| `de` | string | yes | minLength `1`, maxLength `1000` |  |

### localizedSummary

Type: object.

| Field | Type | Required | Limits | Description |
| --- | --- | --- | --- | --- |
| `en` | string | yes | minLength `1`, maxLength `240` |  |
| `de` | string | yes | minLength `1`, maxLength `240` |  |

### localizedText

Type: object.

| Field | Type | Required | Limits | Description |
| --- | --- | --- | --- | --- |
| `en` | string | yes | minLength `1`, maxLength `1024` |  |
| `de` | string | yes | minLength `1`, maxLength `1024` |  |

### notificationKind

Type: object.

| Field | Type | Required | Limits | Description |
| --- | --- | --- | --- | --- |
| `code` | [localCode](#localcode) | yes |  |  |
| `name` | [localizedLabel](#localizedlabel) | yes |  |  |
| `priority` | `"info"`, `"medium"`, `"urgent"` | yes |  |  |

### oauth

Type: object.

| Field | Type | Required | Limits | Description |
| --- | --- | --- | --- | --- |
| `authorizeUrl` | [httpsUrl](#httpsurl) | yes |  |  |
| `tokenUrl` | [httpsUrl](#httpsurl) | yes |  |  |
| `revokeUrl` | [httpsUrl](#httpsurl) | no |  |  |
| `userInfoUrl` | [httpsUrl](#httpsurl) | no |  |  |
| `scopes` | list of string | yes | minItems `1`, maxItems `50` |  |
| `pkce` | `"S256"`, `"none"` | yes |  |  |

### pageAddresses

https origins the page may use. The form of each one is checked beyond this schema.

Type: list of string. maxItems `20`.

### pageView

A view shown by the partner's own page, written for MCP Apps.

Type: object.

| Field | Type | Required | Limits | Description |
| --- | --- | --- | --- | --- |
| `type` | `"page"` | yes |  |  |
| `file` | string | yes | maxLength `64`, pattern `"^[a-z0-9-]+\\.html$"` |  |
| `sha256` | string | yes | pattern `"^[0-9a-f]{64}$"` |  |
| `standard` | `"mcp-apps/2026-01-26"` | yes |  |  |
| `resourceDomains` | [pageAddresses](#pageaddresses) | no |  |  |
| `connectDomains` | [pageAddresses](#pageaddresses) | no |  |  |

### permissionScope

Type: object.

| Field | Type | Required | Limits | Description |
| --- | --- | --- | --- | --- |
| `code` | [localCode](#localcode) | yes |  |  |
| `title` | [localizedLabel](#localizedlabel) | yes |  |  |
| `description` | [localizedText](#localizedtext) | yes |  |  |

### picture

Type: object.

| Field | Type | Required | Limits | Description |
| --- | --- | --- | --- | --- |
| `sha256` | string | yes | pattern `"^[0-9a-f]{64}$"` |  |
| `mediaType` | `"image/png"`, `"image/jpeg"`, `"image/webp"` | yes |  |  |

### platformCode

Type: string. maxLength `32`, pattern `"^[a-z][a-z0-9]*(_[a-z0-9]+)*$"`.

### providerCode

Type: string. maxLength `32`, pattern `"^[a-z][a-z0-9]*(_[a-z0-9]+)*$"`.

### scalar

Type: string or number or integer or boolean or null.

### schemaType

Type: `"object"`, `"array"`, `"string"`, `"integer"`, `"number"`, `"boolean"`, `"null"`.

### screenEndpoint

Type: object.

| Field | Type | Required | Limits | Description |
| --- | --- | --- | --- | --- |
| `url` | string | yes | minLength `1`, maxLength `2048` |  |

### screenshot

Type: object.

| Field | Type | Required | Limits | Description |
| --- | --- | --- | --- | --- |
| `sha256` | string | yes | pattern `"^[0-9a-f]{64}$"` |  |
| `mediaType` | `"image/png"`, `"image/jpeg"`, `"image/webp"` | yes |  |  |
| `caption` | [localizedLabel](#localizedlabel) | no |  |  |

### setting

Type: object.

| Field | Type | Required | Limits | Description |
| --- | --- | --- | --- | --- |
| `key` | [settingKey](#settingkey) | yes |  |  |
| `type` | `"text"`, `"number"`, `"boolean"`, `"select"`, `"url"` | no |  |  |
| `level` | `"provider"`, `"account"`, `"user"` | yes |  |  |
| `secret` | boolean | yes |  |  |
| `required` | boolean | yes |  |  |
| `forwardToPartner` | boolean | yes |  |  |
| `label` | [localizedLabel](#localizedlabel) | yes |  |  |
| `description` | [localizedText](#localizedtext) | no |  |  |
| `options` | list of [settingOption](#settingoption) | no | minItems `1`, maxItems `100` |  |

### settingKey

Type: string. maxLength `64`, pattern `"^[a-z][a-z0-9]*(_[a-z0-9]+)*$"`.

### settingOption

Type: object.

| Field | Type | Required | Limits | Description |
| --- | --- | --- | --- | --- |
| `value` | string | yes | minLength `1`, maxLength `64` |  |
| `label` | [localizedLabel](#localizedlabel) | yes |  |  |

### subprocessor

A company, other than the partner, to which the partner passes the customer's data on.

Type: object.

| Field | Type | Required | Limits | Description |
| --- | --- | --- | --- | --- |
| `name` | string | yes | minLength `1`, maxLength `120` |  |
| `purpose` | object | yes |  |  |
| `purpose.en` | string | yes | minLength `1`, maxLength `200` |  |
| `purpose.de` | string | yes | minLength `1`, maxLength `200` |  |
| `country` | [countryCode](#countrycode) | yes |  |  |

### widget

Type: object.

| Field | Type | Required | Limits | Description |
| --- | --- | --- | --- | --- |
| `key` | [localCode](#localcode) | yes |  | Stable across releases: a saved card refers to it. |
| `title` | [localizedLabel](#localizedlabel) | yes |  |  |
| `description` | [widgetText](#widgettext) | yes |  |  |
| `action` | [localCode](#localcode) | yes |  |  |
| `input` | object | no |  |  |
| `variants` | list of [widgetVariant](#widgetvariant) | no | minItems `1`, maxItems `10` |  |
| `display` | [widgetDisplay](#widgetdisplay) | yes |  |  |
| `dataPath` | [widgetPath](#widgetpath) | no |  |  |
| `labelPath` | [widgetPath](#widgetpath) | no |  |  |
| `valuePath` | [widgetPath](#widgetpath) | no |  |  |
| `listFields` | [widgetListFields](#widgetlistfields) | no |  |  |
| `aggregation` | [widgetAggregation](#widgetaggregation) | no |  |  |
| `unit` | string | no | maxLength `20` |  |
| `size` | [widgetSize](#widgetsize) | no |  |  |

### widgetAggregation

Type: `"none"`, `"count"`, `"sum"`, `"average"`.

### widgetDisplay

Type: `"kpi"`, `"text"`, `"table"`, `"list"`, `"bar"`, `"horizontalBar"`, `"line"`, `"area"`, `"donut"`.

### widgetListFields

Type: object.

| Field | Type | Required | Limits | Description |
| --- | --- | --- | --- | --- |
| `title` | [widgetPath](#widgetpath) | yes |  |  |
| `description` | [widgetPath](#widgetpath) | no |  |  |
| `metadata` | [widgetPath](#widgetpath) | no |  |  |
| `timestamp` | [widgetPath](#widgetpath) | no |  |  |
| `endTimestamp` | [widgetPath](#widgetpath) | no |  |  |
| `url` | [widgetPath](#widgetpath) | no |  |  |

### widgetPath

A dot path into the Action's output. Empty selects the value itself.

Type: string. maxLength `200`, pattern `"^(?!(?:.*\\.)?(?:__proto__|prototype|constructor)(?:\\.|$))[A-Za-z0-9_.-]*$"`.

### widgetSize

Type: `"compact"`, `"medium"`, `"large"`.

### widgetText

Type: object.

| Field | Type | Required | Limits | Description |
| --- | --- | --- | --- | --- |
| `en` | string | yes | minLength `1`, maxLength `200` |  |
| `de` | string | yes | minLength `1`, maxLength `200` |  |

### widgetVariant

Type: object.

| Field | Type | Required | Limits | Description |
| --- | --- | --- | --- | --- |
| `key` | [localCode](#localcode) | yes |  |  |
| `label` | [localizedLabel](#localizedlabel) | yes |  |  |
| `input` | object | yes |  |  |
