# Configuration of app-config-schema.json

| Type                      | `object`                                                |
| ------------------------- | ------------------------------------------------------- |
| **Additional properties** | [[Not allowed]](# "Additional Properties not allowed.") |

**Description:** General configurations with which you can customize the startup of LoIDE are described below.

| Property                   | Pattern | Type   | Deprecated | Definition | Title/Description          |
| -------------------------- | ------- | ------ | ---------- | ---------- | -------------------------- |
| - [loide_url](#loide_url ) | No      | string | No         | -          | LoIDE URL                  |
| + [max_age](#max_age )     | No      | number | No         | -          | HSTS max age               |
| + [port](#port )           | No      | object | No         | -          | Ports configuration object |
| - [path](#path )           | No      | object | No         | -          | Paths configuration object |

## <a name="loide_url"></a>1. [Optional] Property `LoIDE general configurations > loide_url`

**Title:** LoIDE URL

| Type       | `string` |
| ---------- | -------- |
| **Format** | `url`    |

**Description:** Parameter indicating url of the application. Userful for SEO purpose.

## <a name="max_age"></a>2. [Required] Property `LoIDE general configurations > max_age`

**Title:** HSTS max age

| Type | `number` |
| ---- | -------- |

**Description:** This property specifies HTTP Strict Transport Security max age.

| Restrictions |        |
| ------------ | ------ |
| **Minimum**  | &ge; 0 |

## <a name="port"></a>3. [Required] Property `LoIDE general configurations > port`

**Title:** Ports configuration object

| Type                      | `object`                                                |
| ------------------------- | ------------------------------------------------------- |
| **Additional properties** | [[Not allowed]](# "Additional Properties not allowed.") |

**Description:** This object contains information about ports that are listened to for the different protocols.

| Property                | Pattern | Type   | Deprecated | Definition | Title/Description   |
| ----------------------- | ------- | ------ | ---------- | ---------- | ------------------- |
| + [http](#port_http )   | No      | number | No         | -          | HTTP port requests  |
| - [https](#port_https ) | No      | number | No         | -          | HTTPS port requests |

### <a name="port_http"></a>3.1. [Required] Property `LoIDE general configurations > port > http`

**Title:** HTTP port requests

| Type | `number` |
| ---- | -------- |

**Description:** This property sets the port that is listened for HTTP requestes.

| Restrictions |            |
| ------------ | ---------- |
| **Minimum**  | &ge; 0     |
| **Maximum**  | &le; 65535 |

### <a name="port_https"></a>3.2. [Optional] Property `LoIDE general configurations > port > https`

**Title:** HTTPS port requests

| Type | `number` |
| ---- | -------- |

**Description:** This property sets the port that is listened for HTTPS requestes.

| Restrictions |            |
| ------------ | ---------- |
| **Minimum**  | &ge; 0     |
| **Maximum**  | &le; 65535 |

## <a name="path"></a>4. [Optional] Property `LoIDE general configurations > path`

**Title:** Paths configuration object

| Type                      | `object`                                                |
| ------------------------- | ------------------------------------------------------- |
| **Additional properties** | [[Not allowed]](# "Additional Properties not allowed.") |

**Description:** This object contains information about paths to be used for the various configurations.

| Property              | Pattern | Type   | Deprecated | Definition | Title/Description |
| --------------------- | ------- | ------ | ---------- | ---------- | ----------------- |
| + [key](#path_key )   | No      | string | No         | -          | HTTPS key         |
| + [cert](#path_cert ) | No      | string | No         | -          | HTTPS certificate |

### <a name="path_key"></a>4.1. [Required] Property `LoIDE general configurations > path > key`

**Title:** HTTPS key

| Type       | `string`        |
| ---------- | --------------- |
| **Format** | `uri-reference` |

**Description:** This property specifies the path for the HTTPS key.

### <a name="path_cert"></a>4.2. [Required] Property `LoIDE general configurations > path > cert`

**Title:** HTTPS certificate

| Type       | `string`        |
| ---------- | --------------- |
| **Format** | `uri-reference` |

**Description:** This property specifies the path for the HTTPS certificate.

----------------------------------------------------------------------------------------------------------------------------
Generated using [json-schema-for-humans](https://github.com/coveooss/json-schema-for-humans)
