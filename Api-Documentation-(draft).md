## /api/v1/aamcmethods ##

### `GET` /api/v1/aamcmethods.{_format} ###

_Get all AamcMethod._

Get all AamcMethod.

#### Requirements ####

**_format**

  - Requirement: xml|json|html

#### Filters ####

offset:

  * Requirement: \d+
  * Description: Offset from which to start listing notes.

limit:

  * Requirement: \d+
  * Description: How many notes to return.
  * Default: 20

order_by:

  * Requirement: 
  * Description: Order by fields. Must be an array ie. &order_by[name]=ASC&order_by[description]=DESC

filters:

  * Requirement: 
  * Description: Filter by fields. Must be an array ie. &filters[id]=3

#### Response ####

id:

  * type: string

sessionTypes[]:

  * type: array of strings


### `POST` /api/v1/aamcmethods.{_format} ###

_Create a AamcMethod._

Create a AamcMethod.

#### Requirements ####

**_format**

  - Requirement: xml|json|html

#### Parameters ####

ilios_corebundle_aamcmethod_form_type:

  * type: object (AamcMethodType)
  * required: true

ilios_corebundle_aamcmethod_form_type[description]:

  * type: string
  * required: true

ilios_corebundle_aamcmethod_form_type[sessionTypes]:

  * type: choice
  * required: false

#### Response ####

id:

  * type: string

sessionTypes[]:

  * type: array of strings


## /api/v1/aamcmethods/{id} ##

### `GET` /api/v1/aamcmethods/{id}.{_format} ###

_Get a AamcMethod._

#### Requirements ####

**id**

  - Requirement: \w+
**_format**

  - Requirement: xml|json|html

#### Response ####

id:

  * type: string

sessionTypes[]:

  * type: array of strings


### `PATCH` /api/v1/aamcmethods/{id}.{_format} ###

_Partial Update to a AamcMethod._

Partial Update to a AamcMethod.

#### Requirements ####

**id**

  - Requirement: \w+
  - Type: string
  - Description: AamcMethod identifier.
**_format**

  - Requirement: xml|json|html

#### Parameters ####

ilios_corebundle_aamcmethod_form_type:

  * type: object (AamcMethodType)
  * required: true

ilios_corebundle_aamcmethod_form_type[description]:

  * type: string
  * required: true

ilios_corebundle_aamcmethod_form_type[sessionTypes]:

  * type: choice
  * required: false

#### Response ####

id:

  * type: string

sessionTypes[]:

  * type: array of strings


### `PUT` /api/v1/aamcmethods/{id}.{_format} ###

_Update a AamcMethod entity._

#### Requirements ####

**_format**

  - Requirement: xml|json|html
**id**


#### Parameters ####

ilios_corebundle_aamcmethod_form_type:

  * type: object (AamcMethodType)
  * required: true

ilios_corebundle_aamcmethod_form_type[description]:

  * type: string
  * required: true

ilios_corebundle_aamcmethod_form_type[sessionTypes]:

  * type: choice
  * required: false

#### Response ####

id:

  * type: string

sessionTypes[]:

  * type: array of strings


### `DELETE` /api/v1/aamcmethods/{id}.{_format} ###

_Delete a AamcMethod entity._

#### Requirements ####

**id**

  - Requirement: \w+
**_format**

  - Requirement: xml|json|html


## /api/v1/aamcpcrs ##

### `GET` /api/v1/aamcpcrs.{_format} ###

_Get all AamcPcrs._

Get all AamcPcrs.

#### Requirements ####

**_format**

  - Requirement: xml|json|html

#### Filters ####

offset:

  * Requirement: \d+
  * Description: Offset from which to start listing notes.

limit:

  * Requirement: \d+
  * Description: How many notes to return.
  * Default: 20

order_by:

  * Requirement: 
  * Description: Order by fields. Must be an array ie. &order_by[name]=ASC&order_by[description]=DESC

filters:

  * Requirement: 
  * Description: Filter by fields. Must be an array ie. &filters[id]=3

#### Response ####

id:

  * type: string

competencies[]:

  * type: array of strings


### `POST` /api/v1/aamcpcrs.{_format} ###

_Create a AamcPcrs._

Create a AamcPcrs.

#### Requirements ####

**_format**

  - Requirement: xml|json|html

#### Parameters ####

ilios_corebundle_aamcpcrs_form_type:

  * type: object (AamcPcrsType)
  * required: true

ilios_corebundle_aamcpcrs_form_type[pcrsId]:

  * type: string
  * required: false

ilios_corebundle_aamcpcrs_form_type[description]:

  * type: string
  * required: true

ilios_corebundle_aamcpcrs_form_type[competencies]:

  * type: choice
  * required: false

#### Response ####

id:

  * type: string

competencies[]:

  * type: array of strings


## /api/v1/aamcpcrs/{id} ##

### `PATCH` /api/v1/aamcpcrs/{id}.{_format} ###

_Partial Update to a AamcPcrs._

Partial Update to a AamcPcrs.

#### Requirements ####

**id**

  - Requirement: \w+
  - Type: string
  - Description: AamcPcrs identifier.
**_format**

  - Requirement: xml|json|html

#### Parameters ####

ilios_corebundle_aamcpcrs_form_type:

  * type: object (AamcPcrsType)
  * required: true

ilios_corebundle_aamcpcrs_form_type[pcrsId]:

  * type: string
  * required: false

ilios_corebundle_aamcpcrs_form_type[description]:

  * type: string
  * required: true

ilios_corebundle_aamcpcrs_form_type[competencies]:

  * type: choice
  * required: false

#### Response ####

id:

  * type: string

competencies[]:

  * type: array of strings


### `GET` /api/v1/aamcpcrs/{id}.{_format} ###

_Get a AamcPcrs._

#### Requirements ####

**id**

  - Requirement: \w+
**_format**

  - Requirement: xml|json|html

#### Response ####

id:

  * type: string

competencies[]:

  * type: array of strings


### `PUT` /api/v1/aamcpcrs/{id}.{_format} ###

_Update a AamcPcrs entity._

#### Requirements ####

**_format**

  - Requirement: xml|json|html
**id**


#### Parameters ####

ilios_corebundle_aamcpcrs_form_type:

  * type: object (AamcPcrsType)
  * required: true

ilios_corebundle_aamcpcrs_form_type[pcrsId]:

  * type: string
  * required: false

ilios_corebundle_aamcpcrs_form_type[description]:

  * type: string
  * required: true

ilios_corebundle_aamcpcrs_form_type[competencies]:

  * type: choice
  * required: false

#### Response ####

id:

  * type: string

competencies[]:

  * type: array of strings


### `DELETE` /api/v1/aamcpcrs/{id}.{_format} ###

_Delete a AamcPcrs entity._

#### Requirements ####

**id**

  - Requirement: \w+
**_format**

  - Requirement: xml|json|html


## /api/v1/alertchangetypes ##

### `GET` /api/v1/alertchangetypes.{_format} ###

_Get all AlertChangeType._

Get all AlertChangeType.

#### Requirements ####

**_format**

  - Requirement: xml|json|html

#### Filters ####

offset:

  * Requirement: \d+
  * Description: Offset from which to start listing notes.

limit:

  * Requirement: \d+
  * Description: How many notes to return.
  * Default: 20

order_by:

  * Requirement: 
  * Description: Order by fields. Must be an array ie. &order_by[name]=ASC&order_by[description]=DESC

filters:

  * Requirement: 
  * Description: Filter by fields. Must be an array ie. &filters[id]=3

#### Response ####

id:

  * type: integer

alerts[]:

  * type: array of strings


### `POST` /api/v1/alertchangetypes.{_format} ###

_Create a AlertChangeType._

Create a AlertChangeType.

#### Requirements ####

**_format**

  - Requirement: xml|json|html

#### Parameters ####

ilios_corebundle_alertchangetype_form_type:

  * type: object (AlertChangeTypeType)
  * required: true

ilios_corebundle_alertchangetype_form_type[title]:

  * type: string
  * required: true

ilios_corebundle_alertchangetype_form_type[alerts]:

  * type: choice
  * required: false

#### Response ####

id:

  * type: integer

alerts[]:

  * type: array of strings


## /api/v1/alertchangetypes/{id} ##

### `GET` /api/v1/alertchangetypes/{id}.{_format} ###

_Get a AlertChangeType._

#### Requirements ####

**id**

**_format**

  - Requirement: xml|json|html

#### Response ####

id:

  * type: integer

alerts[]:

  * type: array of strings


### `PATCH` /api/v1/alertchangetypes/{id}.{_format} ###

_Partial Update to a AlertChangeType._

Partial Update to a AlertChangeType.

#### Requirements ####

**id**

  - Type: integer
  - Description: AlertChangeType identifier.
**_format**

  - Requirement: xml|json|html

#### Parameters ####

ilios_corebundle_alertchangetype_form_type:

  * type: object (AlertChangeTypeType)
  * required: true

ilios_corebundle_alertchangetype_form_type[title]:

  * type: string
  * required: true

ilios_corebundle_alertchangetype_form_type[alerts]:

  * type: choice
  * required: false

#### Response ####

id:

  * type: integer

alerts[]:

  * type: array of strings


### `PUT` /api/v1/alertchangetypes/{id}.{_format} ###

_Update a AlertChangeType entity._

#### Requirements ####

**_format**

  - Requirement: xml|json|html
**id**


#### Parameters ####

ilios_corebundle_alertchangetype_form_type:

  * type: object (AlertChangeTypeType)
  * required: true

ilios_corebundle_alertchangetype_form_type[title]:

  * type: string
  * required: true

ilios_corebundle_alertchangetype_form_type[alerts]:

  * type: choice
  * required: false

#### Response ####

id:

  * type: integer

alerts[]:

  * type: array of strings


### `DELETE` /api/v1/alertchangetypes/{id}.{_format} ###

_Delete a AlertChangeType entity._

#### Requirements ####

**id**

**_format**

  - Requirement: xml|json|html


## /api/v1/alerts ##

### `GET` /api/v1/alerts.{_format} ###

_Get all Alert._

Get all Alert.

#### Requirements ####

**_format**

  - Requirement: xml|json|html

#### Filters ####

offset:

  * Requirement: \d+
  * Description: Offset from which to start listing notes.

limit:

  * Requirement: \d+
  * Description: How many notes to return.
  * Default: 20

order_by:

  * Requirement: 
  * Description: Order by fields. Must be an array ie. &order_by[name]=ASC&order_by[description]=DESC

filters:

  * Requirement: 
  * Description: Filter by fields. Must be an array ie. &filters[id]=3

#### Response ####

id:

  * type: integer

tableRowId:

  * type: integer

tableName:

  * type: string

additionalText:

  * type: string

dispatched:

  * type: string

changeTypes[]:

  * type: array of strings

instigators[]:

  * type: array of strings

recipients[]:

  * type: array of strings


### `POST` /api/v1/alerts.{_format} ###

_Create a Alert._

Create a Alert.

#### Requirements ####

**_format**

  - Requirement: xml|json|html

#### Parameters ####

ilios_corebundle_alert_form_type:

  * type: object (AlertType)
  * required: true

ilios_corebundle_alert_form_type[tableRowId]:

  * type: integer
  * required: true

ilios_corebundle_alert_form_type[tableName]:

  * type: string
  * required: true

ilios_corebundle_alert_form_type[additionalText]:

  * type: string
  * required: false

ilios_corebundle_alert_form_type[dispatched]:

  * type: boolean
  * required: true

ilios_corebundle_alert_form_type[changeTypes]:

  * type: choice
  * required: false

ilios_corebundle_alert_form_type[instigators]:

  * type: choice
  * required: false

ilios_corebundle_alert_form_type[recipients]:

  * type: choice
  * required: false

#### Response ####

id:

  * type: integer

tableRowId:

  * type: integer

tableName:

  * type: string

additionalText:

  * type: string

dispatched:

  * type: string

changeTypes[]:

  * type: array of strings

instigators[]:

  * type: array of strings

recipients[]:

  * type: array of strings


## /api/v1/alerts/{id} ##

### `PATCH` /api/v1/alerts/{id}.{_format} ###

_Partial Update to a Alert._

Partial Update to a Alert.

#### Requirements ####

**id**

  - Type: integer
  - Description: Alert identifier.
**_format**

  - Requirement: xml|json|html

#### Parameters ####

ilios_corebundle_alert_form_type:

  * type: object (AlertType)
  * required: true

ilios_corebundle_alert_form_type[tableRowId]:

  * type: integer
  * required: true

ilios_corebundle_alert_form_type[tableName]:

  * type: string
  * required: true

ilios_corebundle_alert_form_type[additionalText]:

  * type: string
  * required: false

ilios_corebundle_alert_form_type[dispatched]:

  * type: boolean
  * required: true

ilios_corebundle_alert_form_type[changeTypes]:

  * type: choice
  * required: false

ilios_corebundle_alert_form_type[instigators]:

  * type: choice
  * required: false

ilios_corebundle_alert_form_type[recipients]:

  * type: choice
  * required: false

#### Response ####

id:

  * type: integer

tableRowId:

  * type: integer

tableName:

  * type: string

additionalText:

  * type: string

dispatched:

  * type: string

changeTypes[]:

  * type: array of strings

instigators[]:

  * type: array of strings

recipients[]:

  * type: array of strings


### `GET` /api/v1/alerts/{id}.{_format} ###

_Get a Alert._

#### Requirements ####

**id**

**_format**

  - Requirement: xml|json|html

#### Response ####

id:

  * type: integer

tableRowId:

  * type: integer

tableName:

  * type: string

additionalText:

  * type: string

dispatched:

  * type: string

changeTypes[]:

  * type: array of strings

instigators[]:

  * type: array of strings

recipients[]:

  * type: array of strings


### `PUT` /api/v1/alerts/{id}.{_format} ###

_Update a Alert entity._

#### Requirements ####

**_format**

  - Requirement: xml|json|html
**id**


#### Parameters ####

ilios_corebundle_alert_form_type:

  * type: object (AlertType)
  * required: true

ilios_corebundle_alert_form_type[tableRowId]:

  * type: integer
  * required: true

ilios_corebundle_alert_form_type[tableName]:

  * type: string
  * required: true

ilios_corebundle_alert_form_type[additionalText]:

  * type: string
  * required: false

ilios_corebundle_alert_form_type[dispatched]:

  * type: boolean
  * required: true

ilios_corebundle_alert_form_type[changeTypes]:

  * type: choice
  * required: false

ilios_corebundle_alert_form_type[instigators]:

  * type: choice
  * required: false

ilios_corebundle_alert_form_type[recipients]:

  * type: choice
  * required: false

#### Response ####

id:

  * type: integer

tableRowId:

  * type: integer

tableName:

  * type: string

additionalText:

  * type: string

dispatched:

  * type: string

changeTypes[]:

  * type: array of strings

instigators[]:

  * type: array of strings

recipients[]:

  * type: array of strings


### `DELETE` /api/v1/alerts/{id}.{_format} ###

_Delete a Alert entity._

#### Requirements ####

**id**

**_format**

  - Requirement: xml|json|html


## /api/v1/apikeys ##

### `GET` /api/v1/apikeys.{_format} ###

_Get all ApiKey._

Get all ApiKey.

#### Requirements ####

**_format**

  - Requirement: xml|json|html

#### Filters ####

offset:

  * Requirement: \d+
  * Description: Offset from which to start listing notes.

limit:

  * Requirement: \d+
  * Description: How many notes to return.
  * Default: 20

order_by:

  * Requirement: 
  * Description: Order by fields. Must be an array ie. &order_by[name]=ASC&order_by[description]=DESC

filters:

  * Requirement: 
  * Description: Filter by fields. Must be an array ie. &filters[id]=3

#### Response ####

user:

  * type: string


### `POST` /api/v1/apikeys.{_format} ###

_Create a ApiKey._

Create a ApiKey.

#### Requirements ####

**_format**

  - Requirement: xml|json|html

#### Parameters ####

ilios_corebundle_apikey_form_type:

  * type: object (ApiKeyType)
  * required: true

ilios_corebundle_apikey_form_type[key]:

  * type: string
  * required: true

ilios_corebundle_apikey_form_type[user]:

  * type: choice
  * required: false

#### Response ####

user:

  * type: string


## /api/v1/apikeys/{id} ##

### `GET` /api/v1/apikeys/{id}.{_format} ###

_Get a ApiKey._

#### Requirements ####

**user**

  - Description: ApiKey identifier.
**_format**

  - Requirement: xml|json|html
**id**


#### Response ####

user:

  * type: string


### `PATCH` /api/v1/apikeys/{id}.{_format} ###

_Partial Update to a ApiKey._

Partial Update to a ApiKey.

#### Requirements ####

**user**

  - Description: ApiKey identifier.
**_format**

  - Requirement: xml|json|html
**id**


#### Parameters ####

ilios_corebundle_apikey_form_type:

  * type: object (ApiKeyType)
  * required: true

ilios_corebundle_apikey_form_type[key]:

  * type: string
  * required: true

ilios_corebundle_apikey_form_type[user]:

  * type: choice
  * required: false

#### Response ####

user:

  * type: string


### `PUT` /api/v1/apikeys/{id}.{_format} ###

_Update a ApiKey entity._

#### Requirements ####

**_format**

  - Requirement: xml|json|html
**id**


#### Parameters ####

ilios_corebundle_apikey_form_type:

  * type: object (ApiKeyType)
  * required: true

ilios_corebundle_apikey_form_type[key]:

  * type: string
  * required: true

ilios_corebundle_apikey_form_type[user]:

  * type: choice
  * required: false

#### Response ####

user:

  * type: string


### `DELETE` /api/v1/apikeys/{id}.{_format} ###

_Delete a ApiKey entity._

#### Requirements ####

**user**

  - Description: ApiKey identifier
**_format**

  - Requirement: xml|json|html
**id**



## /api/v1/assessmentoptions ##

### `GET` /api/v1/assessmentoptions.{_format} ###

_Get all AssessmentOption._

Get all AssessmentOption.

#### Requirements ####

**_format**

  - Requirement: xml|json|html

#### Filters ####

offset:

  * Requirement: \d+
  * Description: Offset from which to start listing notes.

limit:

  * Requirement: \d+
  * Description: How many notes to return.
  * Default: 20

order_by:

  * Requirement: 
  * Description: Order by fields. Must be an array ie. &order_by[name]=ASC&order_by[description]=DESC

filters:

  * Requirement: 
  * Description: Filter by fields. Must be an array ie. &filters[id]=3

#### Response ####

id:

  * type: integer

sessionTypes[]:

  * type: array of strings


### `POST` /api/v1/assessmentoptions.{_format} ###

_Create a AssessmentOption._

Create a AssessmentOption.

#### Requirements ####

**_format**

  - Requirement: xml|json|html

#### Parameters ####

ilios_corebundle_assessmentoption_form_type:

  * type: object (AssessmentOptionType)
  * required: true

ilios_corebundle_assessmentoption_form_type[name]:

  * type: string
  * required: true

#### Response ####

id:

  * type: integer

sessionTypes[]:

  * type: array of strings


## /api/v1/assessmentoptions/{id} ##

### `GET` /api/v1/assessmentoptions/{id}.{_format} ###

_Get a AssessmentOption._

#### Requirements ####

**id**

**_format**

  - Requirement: xml|json|html

#### Response ####

id:

  * type: integer

sessionTypes[]:

  * type: array of strings


### `PATCH` /api/v1/assessmentoptions/{id}.{_format} ###

_Partial Update to a AssessmentOption._

Partial Update to a AssessmentOption.

#### Requirements ####

**id**

  - Type: integer
  - Description: AssessmentOption identifier.
**_format**

  - Requirement: xml|json|html

#### Parameters ####

ilios_corebundle_assessmentoption_form_type:

  * type: object (AssessmentOptionType)
  * required: true

ilios_corebundle_assessmentoption_form_type[name]:

  * type: string
  * required: true

#### Response ####

id:

  * type: integer

sessionTypes[]:

  * type: array of strings


### `PUT` /api/v1/assessmentoptions/{id}.{_format} ###

_Update a AssessmentOption entity._

#### Requirements ####

**_format**

  - Requirement: xml|json|html
**id**


#### Parameters ####

ilios_corebundle_assessmentoption_form_type:

  * type: object (AssessmentOptionType)
  * required: true

ilios_corebundle_assessmentoption_form_type[name]:

  * type: string
  * required: true

#### Response ####

id:

  * type: integer

sessionTypes[]:

  * type: array of strings


### `DELETE` /api/v1/assessmentoptions/{id}.{_format} ###

_Delete a AssessmentOption entity._

#### Requirements ####

**id**

**_format**

  - Requirement: xml|json|html


## /api/v1/cisessions ##

### `GET` /api/v1/cisessions.{_format} ###

_Get all CISession._

Get all CISession.

#### Requirements ####

**_format**

  - Requirement: xml|json|html

#### Filters ####

offset:

  * Requirement: \d+
  * Description: Offset from which to start listing notes.

limit:

  * Requirement: \d+
  * Description: How many notes to return.
  * Default: 20

order_by:

  * Requirement: 
  * Description: Order by fields. Must be an array ie. &order_by[name]=ASC&order_by[description]=DESC

filters:

  * Requirement: 
  * Description: Filter by fields. Must be an array ie. &filters[id]=3

#### Response ####

id:

  * type: integer


### `POST` /api/v1/cisessions.{_format} ###

_Create a CISession._

Create a CISession.

#### Requirements ####

**_format**

  - Requirement: xml|json|html

#### Parameters ####

ilios_corebundle_cisession_form_type:

  * type: object (CISessionType)
  * required: true

ilios_corebundle_cisession_form_type[id]:

  * type: string
  * required: true

ilios_corebundle_cisession_form_type[ipAddress]:

  * type: string
  * required: true

ilios_corebundle_cisession_form_type[userAgent]:

  * type: string
  * required: true

ilios_corebundle_cisession_form_type[lastActivity]:

  * type: integer
  * required: true

ilios_corebundle_cisession_form_type[userData]:

  * type: string
  * required: true

#### Response ####

id:

  * type: integer


## /api/v1/cisessions/{id} ##

### `GET` /api/v1/cisessions/{id}.{_format} ###

_Get a CISession._

#### Requirements ####

**id**

  - Requirement: \w+
**_format**

  - Requirement: xml|json|html

#### Response ####

id:

  * type: integer


### `PATCH` /api/v1/cisessions/{id}.{_format} ###

_Partial Update to a CISession._

Partial Update to a CISession.

#### Requirements ####

**id**

  - Requirement: \w+
  - Type: string
  - Description: CISession identifier.
**_format**

  - Requirement: xml|json|html

#### Parameters ####

ilios_corebundle_cisession_form_type:

  * type: object (CISessionType)
  * required: true

ilios_corebundle_cisession_form_type[id]:

  * type: string
  * required: true

ilios_corebundle_cisession_form_type[ipAddress]:

  * type: string
  * required: true

ilios_corebundle_cisession_form_type[userAgent]:

  * type: string
  * required: true

ilios_corebundle_cisession_form_type[lastActivity]:

  * type: integer
  * required: true

ilios_corebundle_cisession_form_type[userData]:

  * type: string
  * required: true

#### Response ####

id:

  * type: integer


### `PUT` /api/v1/cisessions/{id}.{_format} ###

_Update a CISession entity._

#### Requirements ####

**_format**

  - Requirement: xml|json|html
**id**


#### Parameters ####

ilios_corebundle_cisession_form_type:

  * type: object (CISessionType)
  * required: true

ilios_corebundle_cisession_form_type[id]:

  * type: string
  * required: true

ilios_corebundle_cisession_form_type[ipAddress]:

  * type: string
  * required: true

ilios_corebundle_cisession_form_type[userAgent]:

  * type: string
  * required: true

ilios_corebundle_cisession_form_type[lastActivity]:

  * type: integer
  * required: true

ilios_corebundle_cisession_form_type[userData]:

  * type: string
  * required: true

#### Response ####

id:

  * type: integer


### `DELETE` /api/v1/cisessions/{id}.{_format} ###

_Delete a CISession entity._

#### Requirements ####

**id**

  - Requirement: \w+
**_format**

  - Requirement: xml|json|html


## /api/v1/cohorts ##

### `GET` /api/v1/cohorts.{_format} ###

_Get all Cohort._

Get all Cohort.

#### Requirements ####

**_format**

  - Requirement: xml|json|html

#### Filters ####

offset:

  * Requirement: \d+
  * Description: Offset from which to start listing notes.

limit:

  * Requirement: \d+
  * Description: How many notes to return.
  * Default: 20

order_by:

  * Requirement: 
  * Description: Order by fields. Must be an array ie. &order_by[name]=ASC&order_by[description]=DESC

filters:

  * Requirement: 
  * Description: Filter by fields. Must be an array ie. &filters[id]=3

#### Response ####

title:

  * type: string

id:

  * type: integer

programYear:

  * type: string

courses[]:

  * type: array of strings

learnerGroups[]:

  * type: array of strings


### `POST` /api/v1/cohorts.{_format} ###

_Create a Cohort._

Create a Cohort.

#### Requirements ####

**_format**

  - Requirement: xml|json|html

#### Parameters ####

ilios_corebundle_cohort_form_type:

  * type: object (CohortType)
  * required: true

ilios_corebundle_cohort_form_type[title]:

  * type: string
  * required: true

ilios_corebundle_cohort_form_type[programYear]:

  * type: choice
  * required: false

ilios_corebundle_cohort_form_type[courses]:

  * type: choice
  * required: false

#### Response ####

title:

  * type: string

id:

  * type: integer

programYear:

  * type: string

courses[]:

  * type: array of strings

learnerGroups[]:

  * type: array of strings


## /api/v1/cohorts/{id} ##

### `PATCH` /api/v1/cohorts/{id}.{_format} ###

_Partial Update to a Cohort._

Partial Update to a Cohort.

#### Requirements ####

**id**

  - Type: integer
  - Description: Cohort identifier.
**_format**

  - Requirement: xml|json|html

#### Parameters ####

ilios_corebundle_cohort_form_type:

  * type: object (CohortType)
  * required: true

ilios_corebundle_cohort_form_type[title]:

  * type: string
  * required: true

ilios_corebundle_cohort_form_type[programYear]:

  * type: choice
  * required: false

ilios_corebundle_cohort_form_type[courses]:

  * type: choice
  * required: false

#### Response ####

title:

  * type: string

id:

  * type: integer

programYear:

  * type: string

courses[]:

  * type: array of strings

learnerGroups[]:

  * type: array of strings


### `GET` /api/v1/cohorts/{id}.{_format} ###

_Get a Cohort._

#### Requirements ####

**id**

**_format**

  - Requirement: xml|json|html

#### Response ####

title:

  * type: string

id:

  * type: integer

programYear:

  * type: string

courses[]:

  * type: array of strings

learnerGroups[]:

  * type: array of strings


### `PUT` /api/v1/cohorts/{id}.{_format} ###

_Update a Cohort entity._

#### Requirements ####

**_format**

  - Requirement: xml|json|html
**id**


#### Parameters ####

ilios_corebundle_cohort_form_type:

  * type: object (CohortType)
  * required: true

ilios_corebundle_cohort_form_type[title]:

  * type: string
  * required: true

ilios_corebundle_cohort_form_type[programYear]:

  * type: choice
  * required: false

ilios_corebundle_cohort_form_type[courses]:

  * type: choice
  * required: false

#### Response ####

title:

  * type: string

id:

  * type: integer

programYear:

  * type: string

courses[]:

  * type: array of strings

learnerGroups[]:

  * type: array of strings


### `DELETE` /api/v1/cohorts/{id}.{_format} ###

_Delete a Cohort entity._

#### Requirements ####

**id**

**_format**

  - Requirement: xml|json|html


## /api/v1/competencies ##

### `GET` /api/v1/competencies.{_format} ###

_Get all Competency._

Get all Competency.

#### Requirements ####

**_format**

  - Requirement: xml|json|html

#### Filters ####

offset:

  * Requirement: \d+
  * Description: Offset from which to start listing notes.

limit:

  * Requirement: \d+
  * Description: How many notes to return.
  * Default: 20

order_by:

  * Requirement: 
  * Description: Order by fields. Must be an array ie. &order_by[name]=ASC&order_by[description]=DESC

filters:

  * Requirement: 
  * Description: Filter by fields. Must be an array ie. &filters[id]=3

#### Response ####

id:

  * type: integer

title:

  * type: string

owningSchool:

  * type: string

objectives[]:

  * type: array of strings

parent:

  * type: string

children[]:

  * type: array of strings

aamcPcrses[]:

  * type: array of strings

programYears[]:

  * type: array of strings


### `POST` /api/v1/competencies.{_format} ###

_Create a Competency._

Create a Competency.

#### Requirements ####

**_format**

  - Requirement: xml|json|html

#### Parameters ####

ilios_corebundle_competency_form_type:

  * type: object (CompetencyType)
  * required: true

ilios_corebundle_competency_form_type[title]:

  * type: string
  * required: false

ilios_corebundle_competency_form_type[school]:

  * type: choice
  * required: false

ilios_corebundle_competency_form_type[parent]:

  * type: choice
  * required: false

ilios_corebundle_competency_form_type[aamcPcrses]:

  * type: choice
  * required: false

ilios_corebundle_competency_form_type[programYears]:

  * type: choice
  * required: false

#### Response ####

id:

  * type: integer

title:

  * type: string

owningSchool:

  * type: string

objectives[]:

  * type: array of strings

parent:

  * type: string

children[]:

  * type: array of strings

aamcPcrses[]:

  * type: array of strings

programYears[]:

  * type: array of strings


## /api/v1/competencies/{id} ##

### `GET` /api/v1/competencies/{id}.{_format} ###

_Get a Competency._

#### Requirements ####

**id**

**_format**

  - Requirement: xml|json|html

#### Response ####

id:

  * type: integer

title:

  * type: string

owningSchool:

  * type: string

objectives[]:

  * type: array of strings

parent:

  * type: string

children[]:

  * type: array of strings

aamcPcrses[]:

  * type: array of strings

programYears[]:

  * type: array of strings


### `PATCH` /api/v1/competencies/{id}.{_format} ###

_Partial Update to a Competency._

Partial Update to a Competency.

#### Requirements ####

**id**

  - Type: integer
  - Description: Competency identifier.
**_format**

  - Requirement: xml|json|html

#### Parameters ####

ilios_corebundle_competency_form_type:

  * type: object (CompetencyType)
  * required: true

ilios_corebundle_competency_form_type[title]:

  * type: string
  * required: false

ilios_corebundle_competency_form_type[school]:

  * type: choice
  * required: false

ilios_corebundle_competency_form_type[parent]:

  * type: choice
  * required: false

ilios_corebundle_competency_form_type[aamcPcrses]:

  * type: choice
  * required: false

ilios_corebundle_competency_form_type[programYears]:

  * type: choice
  * required: false

#### Response ####

id:

  * type: integer

title:

  * type: string

owningSchool:

  * type: string

objectives[]:

  * type: array of strings

parent:

  * type: string

children[]:

  * type: array of strings

aamcPcrses[]:

  * type: array of strings

programYears[]:

  * type: array of strings


### `PUT` /api/v1/competencies/{id}.{_format} ###

_Update a Competency entity._

#### Requirements ####

**_format**

  - Requirement: xml|json|html
**id**


#### Parameters ####

ilios_corebundle_competency_form_type:

  * type: object (CompetencyType)
  * required: true

ilios_corebundle_competency_form_type[title]:

  * type: string
  * required: false

ilios_corebundle_competency_form_type[school]:

  * type: choice
  * required: false

ilios_corebundle_competency_form_type[parent]:

  * type: choice
  * required: false

ilios_corebundle_competency_form_type[aamcPcrses]:

  * type: choice
  * required: false

ilios_corebundle_competency_form_type[programYears]:

  * type: choice
  * required: false

#### Response ####

id:

  * type: integer

title:

  * type: string

owningSchool:

  * type: string

objectives[]:

  * type: array of strings

parent:

  * type: string

children[]:

  * type: array of strings

aamcPcrses[]:

  * type: array of strings

programYears[]:

  * type: array of strings


### `DELETE` /api/v1/competencies/{id}.{_format} ###

_Delete a Competency entity._

#### Requirements ####

**id**

**_format**

  - Requirement: xml|json|html


## /api/v1/courseclerkshiptypes ##

### `GET` /api/v1/courseclerkshiptypes.{_format} ###

_Get all CourseClerkshipType._

Get all CourseClerkshipType.

#### Requirements ####

**_format**

  - Requirement: xml|json|html

#### Filters ####

offset:

  * Requirement: \d+
  * Description: Offset from which to start listing notes.

limit:

  * Requirement: \d+
  * Description: How many notes to return.
  * Default: 20

order_by:

  * Requirement: 
  * Description: Order by fields. Must be an array ie. &order_by[name]=ASC&order_by[description]=DESC

filters:

  * Requirement: 
  * Description: Filter by fields. Must be an array ie. &filters[id]=3

#### Response ####

id:

  * type: integer

title:

  * type: string

courses:

  * type: array


### `POST` /api/v1/courseclerkshiptypes.{_format} ###

_Create a CourseClerkshipType._

Create a CourseClerkshipType.

#### Requirements ####

**_format**

  - Requirement: xml|json|html

#### Parameters ####

ilios_corebundle_courseclerkshiptype_form_type:

  * type: object (CourseClerkshipTypeType)
  * required: true

ilios_corebundle_courseclerkshiptype_form_type[title]:

  * type: string
  * required: true

#### Response ####

id:

  * type: integer

title:

  * type: string

courses:

  * type: array


## /api/v1/courseclerkshiptypes/{id} ##

### `GET` /api/v1/courseclerkshiptypes/{id}.{_format} ###

_Get a CourseClerkshipType._

#### Requirements ####

**id**

**_format**

  - Requirement: xml|json|html

#### Response ####

id:

  * type: integer

title:

  * type: string

courses:

  * type: array


### `PATCH` /api/v1/courseclerkshiptypes/{id}.{_format} ###

_Partial Update to a CourseClerkshipType._

Partial Update to a CourseClerkshipType.

#### Requirements ####

**id**

  - Type: integer
  - Description: CourseClerkshipType identifier.
**_format**

  - Requirement: xml|json|html

#### Parameters ####

ilios_corebundle_courseclerkshiptype_form_type:

  * type: object (CourseClerkshipTypeType)
  * required: true

ilios_corebundle_courseclerkshiptype_form_type[title]:

  * type: string
  * required: true

#### Response ####

id:

  * type: integer

title:

  * type: string

courses:

  * type: array


### `PUT` /api/v1/courseclerkshiptypes/{id}.{_format} ###

_Update a CourseClerkshipType entity._

#### Requirements ####

**_format**

  - Requirement: xml|json|html
**id**


#### Parameters ####

ilios_corebundle_courseclerkshiptype_form_type:

  * type: object (CourseClerkshipTypeType)
  * required: true

ilios_corebundle_courseclerkshiptype_form_type[title]:

  * type: string
  * required: true

#### Response ####

id:

  * type: integer

title:

  * type: string

courses:

  * type: array


### `DELETE` /api/v1/courseclerkshiptypes/{id}.{_format} ###

_Delete a CourseClerkshipType entity._

#### Requirements ####

**id**

**_format**

  - Requirement: xml|json|html


## /api/v1/courselearningmaterials ##

### `GET` /api/v1/courselearningmaterials.{_format} ###

_Get all CourseLearningMaterial._

Get all CourseLearningMaterial.

#### Requirements ####

**_format**

  - Requirement: xml|json|html

#### Filters ####

offset:

  * Requirement: \d+
  * Description: Offset from which to start listing notes.

limit:

  * Requirement: \d+
  * Description: How many notes to return.
  * Default: 20

order_by:

  * Requirement: 
  * Description: Order by fields. Must be an array ie. &order_by[name]=ASC&order_by[description]=DESC

filters:

  * Requirement: 
  * Description: Filter by fields. Must be an array ie. &filters[id]=3

#### Response ####

id:

  * type: integer

notes:

  * type: string

required:

  * type: boolean

publicNotes:

  * type: boolean

course:

  * type: string

learningMaterial:

  * type: string

meshDescriptors[]:

  * type: array of strings


### `POST` /api/v1/courselearningmaterials.{_format} ###

_Create a CourseLearningMaterial._

Create a CourseLearningMaterial.

#### Requirements ####

**_format**

  - Requirement: xml|json|html

#### Parameters ####

ilios_corebundle_courselearningmaterial_form_type:

  * type: object (CourseLearningMaterialType)
  * required: true

ilios_corebundle_courselearningmaterial_form_type[notes]:

  * type: string
  * required: false

ilios_corebundle_courselearningmaterial_form_type[required]:

  * type: boolean
  * required: true

ilios_corebundle_courselearningmaterial_form_type[publicNotes]:

  * type: boolean
  * required: true

ilios_corebundle_courselearningmaterial_form_type[course]:

  * type: choice
  * required: false

ilios_corebundle_courselearningmaterial_form_type[learningMaterial]:

  * type: choice
  * required: false

ilios_corebundle_courselearningmaterial_form_type[meshDescriptors]:

  * type: choice
  * required: false

#### Response ####

id:

  * type: integer

notes:

  * type: string

required:

  * type: boolean

publicNotes:

  * type: boolean

course:

  * type: string

learningMaterial:

  * type: string

meshDescriptors[]:

  * type: array of strings


## /api/v1/courselearningmaterials/{id} ##

### `GET` /api/v1/courselearningmaterials/{id}.{_format} ###

_Get a CourseLearningMaterial._

#### Requirements ####

**id**

**_format**

  - Requirement: xml|json|html

#### Response ####

id:

  * type: integer

notes:

  * type: string

required:

  * type: boolean

publicNotes:

  * type: boolean

course:

  * type: string

learningMaterial:

  * type: string

meshDescriptors[]:

  * type: array of strings


### `PATCH` /api/v1/courselearningmaterials/{id}.{_format} ###

_Partial Update to a CourseLearningMaterial._

Partial Update to a CourseLearningMaterial.

#### Requirements ####

**id**

  - Type: integer
  - Description: CourseLearningMaterial identifier.
**_format**

  - Requirement: xml|json|html

#### Parameters ####

ilios_corebundle_courselearningmaterial_form_type:

  * type: object (CourseLearningMaterialType)
  * required: true

ilios_corebundle_courselearningmaterial_form_type[notes]:

  * type: string
  * required: false

ilios_corebundle_courselearningmaterial_form_type[required]:

  * type: boolean
  * required: true

ilios_corebundle_courselearningmaterial_form_type[publicNotes]:

  * type: boolean
  * required: true

ilios_corebundle_courselearningmaterial_form_type[course]:

  * type: choice
  * required: false

ilios_corebundle_courselearningmaterial_form_type[learningMaterial]:

  * type: choice
  * required: false

ilios_corebundle_courselearningmaterial_form_type[meshDescriptors]:

  * type: choice
  * required: false

#### Response ####

id:

  * type: integer

notes:

  * type: string

required:

  * type: boolean

publicNotes:

  * type: boolean

course:

  * type: string

learningMaterial:

  * type: string

meshDescriptors[]:

  * type: array of strings


### `PUT` /api/v1/courselearningmaterials/{id}.{_format} ###

_Update a CourseLearningMaterial entity._

#### Requirements ####

**_format**

  - Requirement: xml|json|html
**id**


#### Parameters ####

ilios_corebundle_courselearningmaterial_form_type:

  * type: object (CourseLearningMaterialType)
  * required: true

ilios_corebundle_courselearningmaterial_form_type[notes]:

  * type: string
  * required: false

ilios_corebundle_courselearningmaterial_form_type[required]:

  * type: boolean
  * required: true

ilios_corebundle_courselearningmaterial_form_type[publicNotes]:

  * type: boolean
  * required: true

ilios_corebundle_courselearningmaterial_form_type[course]:

  * type: choice
  * required: false

ilios_corebundle_courselearningmaterial_form_type[learningMaterial]:

  * type: choice
  * required: false

ilios_corebundle_courselearningmaterial_form_type[meshDescriptors]:

  * type: choice
  * required: false

#### Response ####

id:

  * type: integer

notes:

  * type: string

required:

  * type: boolean

publicNotes:

  * type: boolean

course:

  * type: string

learningMaterial:

  * type: string

meshDescriptors[]:

  * type: array of strings


### `DELETE` /api/v1/courselearningmaterials/{id}.{_format} ###

_Delete a CourseLearningMaterial entity._

#### Requirements ####

**id**

**_format**

  - Requirement: xml|json|html


## /api/v1/courses ##

### `GET` /api/v1/courses.{_format} ###

_Get all Course._

Get all Course.

#### Requirements ####

**_format**

  - Requirement: xml|json|html

#### Filters ####

offset:

  * Requirement: \d+
  * Description: Offset from which to start listing notes.

limit:

  * Requirement: \d+
  * Description: How many notes to return.
  * Default: 20

order_by:

  * Requirement: 
  * Description: Order by fields. Must be an array ie. &order_by[name]=ASC&order_by[description]=DESC

filters:

  * Requirement: 
  * Description: Filter by fields. Must be an array ie. &filters[id]=3

#### Response ####

id:

  * type: integer

title:

  * type: string

level:

  * type: integer

year:

  * type: integer

startDate:

  * type: DateTime

endDate:

  * type: DateTime

deleted:

  * type: boolean

externalId:

  * type: string

locked:

  * type: boolean

archived:

  * type: boolean

publishedAsTbd:

  * type: boolean

clerkshipType:

  * type: string

owning_school:

  * type: string

publishEvent:

  * type: string

directors[]:

  * type: array of strings

cohorts[]:

  * type: array of strings

disciplines[]:

  * type: array of strings

objectives[]:

  * type: array of strings

meshDescriptors[]:

  * type: array of strings

learningMaterials[]:

  * type: array of strings

sessions[]:

  * type: array of strings


### `POST` /api/v1/courses.{_format} ###

_Create a Course._

Create a Course.

#### Requirements ####

**_format**

  - Requirement: xml|json|html

#### Parameters ####

ilios_corebundle_course_form_type:

  * type: object (CourseType)
  * required: true

ilios_corebundle_course_form_type[title]:

  * type: string
  * required: false

ilios_corebundle_course_form_type[level]:

  * type: integer
  * required: true

ilios_corebundle_course_form_type[year]:

  * type: integer
  * required: true

ilios_corebundle_course_form_type[startDate]:

  * type: date
  * required: true

ilios_corebundle_course_form_type[endDate]:

  * type: date
  * required: true

ilios_corebundle_course_form_type[deleted]:

  * type: boolean
  * required: true

ilios_corebundle_course_form_type[externalId]:

  * type: string
  * required: false

ilios_corebundle_course_form_type[locked]:

  * type: boolean
  * required: true

ilios_corebundle_course_form_type[archived]:

  * type: boolean
  * required: true

ilios_corebundle_course_form_type[publishedAsTbd]:

  * type: boolean
  * required: true

ilios_corebundle_course_form_type[clerkshipType]:

  * type: choice
  * required: false

ilios_corebundle_course_form_type[owningSchool]:

  * type: choice
  * required: false

ilios_corebundle_course_form_type[publishEvent]:

  * type: choice
  * required: false

ilios_corebundle_course_form_type[directors]:

  * type: choice
  * required: false

ilios_corebundle_course_form_type[cohorts]:

  * type: choice
  * required: false

ilios_corebundle_course_form_type[disciplines]:

  * type: choice
  * required: false

ilios_corebundle_course_form_type[objectives]:

  * type: choice
  * required: false

ilios_corebundle_course_form_type[meshDescriptors]:

  * type: choice
  * required: false

#### Response ####

id:

  * type: integer

title:

  * type: string

level:

  * type: integer

year:

  * type: integer

startDate:

  * type: DateTime

endDate:

  * type: DateTime

deleted:

  * type: boolean

externalId:

  * type: string

locked:

  * type: boolean

archived:

  * type: boolean

publishedAsTbd:

  * type: boolean

clerkshipType:

  * type: string

owning_school:

  * type: string

publishEvent:

  * type: string

directors[]:

  * type: array of strings

cohorts[]:

  * type: array of strings

disciplines[]:

  * type: array of strings

objectives[]:

  * type: array of strings

meshDescriptors[]:

  * type: array of strings

learningMaterials[]:

  * type: array of strings

sessions[]:

  * type: array of strings


## /api/v1/courses/{id} ##

### `GET` /api/v1/courses/{id}.{_format} ###

_Get a Course._

#### Requirements ####

**id**

**_format**

  - Requirement: xml|json|html

#### Response ####

id:

  * type: integer

title:

  * type: string

level:

  * type: integer

year:

  * type: integer

startDate:

  * type: DateTime

endDate:

  * type: DateTime

deleted:

  * type: boolean

externalId:

  * type: string

locked:

  * type: boolean

archived:

  * type: boolean

publishedAsTbd:

  * type: boolean

clerkshipType:

  * type: string

owning_school:

  * type: string

publishEvent:

  * type: string

directors[]:

  * type: array of strings

cohorts[]:

  * type: array of strings

disciplines[]:

  * type: array of strings

objectives[]:

  * type: array of strings

meshDescriptors[]:

  * type: array of strings

learningMaterials[]:

  * type: array of strings

sessions[]:

  * type: array of strings


### `PATCH` /api/v1/courses/{id}.{_format} ###

_Partial Update to a Course._

Partial Update to a Course.

#### Requirements ####

**id**

  - Type: integer
  - Description: Course identifier.
**_format**

  - Requirement: xml|json|html

#### Parameters ####

ilios_corebundle_course_form_type:

  * type: object (CourseType)
  * required: true

ilios_corebundle_course_form_type[title]:

  * type: string
  * required: false

ilios_corebundle_course_form_type[level]:

  * type: integer
  * required: true

ilios_corebundle_course_form_type[year]:

  * type: integer
  * required: true

ilios_corebundle_course_form_type[startDate]:

  * type: date
  * required: true

ilios_corebundle_course_form_type[endDate]:

  * type: date
  * required: true

ilios_corebundle_course_form_type[deleted]:

  * type: boolean
  * required: true

ilios_corebundle_course_form_type[externalId]:

  * type: string
  * required: false

ilios_corebundle_course_form_type[locked]:

  * type: boolean
  * required: true

ilios_corebundle_course_form_type[archived]:

  * type: boolean
  * required: true

ilios_corebundle_course_form_type[publishedAsTbd]:

  * type: boolean
  * required: true

ilios_corebundle_course_form_type[clerkshipType]:

  * type: choice
  * required: false

ilios_corebundle_course_form_type[owningSchool]:

  * type: choice
  * required: false

ilios_corebundle_course_form_type[publishEvent]:

  * type: choice
  * required: false

ilios_corebundle_course_form_type[directors]:

  * type: choice
  * required: false

ilios_corebundle_course_form_type[cohorts]:

  * type: choice
  * required: false

ilios_corebundle_course_form_type[disciplines]:

  * type: choice
  * required: false

ilios_corebundle_course_form_type[objectives]:

  * type: choice
  * required: false

ilios_corebundle_course_form_type[meshDescriptors]:

  * type: choice
  * required: false

#### Response ####

id:

  * type: integer

title:

  * type: string

level:

  * type: integer

year:

  * type: integer

startDate:

  * type: DateTime

endDate:

  * type: DateTime

deleted:

  * type: boolean

externalId:

  * type: string

locked:

  * type: boolean

archived:

  * type: boolean

publishedAsTbd:

  * type: boolean

clerkshipType:

  * type: string

owning_school:

  * type: string

publishEvent:

  * type: string

directors[]:

  * type: array of strings

cohorts[]:

  * type: array of strings

disciplines[]:

  * type: array of strings

objectives[]:

  * type: array of strings

meshDescriptors[]:

  * type: array of strings

learningMaterials[]:

  * type: array of strings

sessions[]:

  * type: array of strings


### `PUT` /api/v1/courses/{id}.{_format} ###

_Update a Course entity._

#### Requirements ####

**_format**

  - Requirement: xml|json|html
**id**


#### Parameters ####

ilios_corebundle_course_form_type:

  * type: object (CourseType)
  * required: true

ilios_corebundle_course_form_type[title]:

  * type: string
  * required: false

ilios_corebundle_course_form_type[level]:

  * type: integer
  * required: true

ilios_corebundle_course_form_type[year]:

  * type: integer
  * required: true

ilios_corebundle_course_form_type[startDate]:

  * type: date
  * required: true

ilios_corebundle_course_form_type[endDate]:

  * type: date
  * required: true

ilios_corebundle_course_form_type[deleted]:

  * type: boolean
  * required: true

ilios_corebundle_course_form_type[externalId]:

  * type: string
  * required: false

ilios_corebundle_course_form_type[locked]:

  * type: boolean
  * required: true

ilios_corebundle_course_form_type[archived]:

  * type: boolean
  * required: true

ilios_corebundle_course_form_type[publishedAsTbd]:

  * type: boolean
  * required: true

ilios_corebundle_course_form_type[clerkshipType]:

  * type: choice
  * required: false

ilios_corebundle_course_form_type[owningSchool]:

  * type: choice
  * required: false

ilios_corebundle_course_form_type[publishEvent]:

  * type: choice
  * required: false

ilios_corebundle_course_form_type[directors]:

  * type: choice
  * required: false

ilios_corebundle_course_form_type[cohorts]:

  * type: choice
  * required: false

ilios_corebundle_course_form_type[disciplines]:

  * type: choice
  * required: false

ilios_corebundle_course_form_type[objectives]:

  * type: choice
  * required: false

ilios_corebundle_course_form_type[meshDescriptors]:

  * type: choice
  * required: false

#### Response ####

id:

  * type: integer

title:

  * type: string

level:

  * type: integer

year:

  * type: integer

startDate:

  * type: DateTime

endDate:

  * type: DateTime

deleted:

  * type: boolean

externalId:

  * type: string

locked:

  * type: boolean

archived:

  * type: boolean

publishedAsTbd:

  * type: boolean

clerkshipType:

  * type: string

owning_school:

  * type: string

publishEvent:

  * type: string

directors[]:

  * type: array of strings

cohorts[]:

  * type: array of strings

disciplines[]:

  * type: array of strings

objectives[]:

  * type: array of strings

meshDescriptors[]:

  * type: array of strings

learningMaterials[]:

  * type: array of strings

sessions[]:

  * type: array of strings


### `DELETE` /api/v1/courses/{id}.{_format} ###

_Delete a Course entity._

#### Requirements ####

**id**

**_format**

  - Requirement: xml|json|html


## /api/v1/currentsession ##

### `GET` /api/v1/currentsession.{_format} ###

_Gets the current session_

#### Requirements ####

**_format**

  - Requirement: xml|json|html


## /api/v1/curriculuminventoryacademiclevels ##

### `GET` /api/v1/curriculuminventoryacademiclevels.{_format} ###

_Get all CurriculumInventoryAcademicLevel._

Get all CurriculumInventoryAcademicLevel.

#### Requirements ####

**_format**

  - Requirement: xml|json|html

#### Filters ####

offset:

  * Requirement: \d+
  * Description: Offset from which to start listing notes.

limit:

  * Requirement: \d+
  * Description: How many notes to return.
  * Default: 20

order_by:

  * Requirement: 
  * Description: Order by fields. Must be an array ie. &order_by[name]=ASC&order_by[description]=DESC

filters:

  * Requirement: 
  * Description: Filter by fields. Must be an array ie. &filters[id]=3

#### Response ####

id:

  * type: integer

report:

  * type: string

sequenceBlocks[]:

  * type: array of strings


### `POST` /api/v1/curriculuminventoryacademiclevels.{_format} ###

_Create a CurriculumInventoryAcademicLevel._

Create a CurriculumInventoryAcademicLevel.

#### Requirements ####

**_format**

  - Requirement: xml|json|html

#### Parameters ####

ilios_corebundle_curriculuminventoryacademiclevel_form_type:

  * type: object (CurriculumInventoryAcademicLevelType)
  * required: true

ilios_corebundle_curriculuminventoryacademiclevel_form_type[name]:

  * type: string
  * required: true

ilios_corebundle_curriculuminventoryacademiclevel_form_type[description]:

  * type: string
  * required: false

ilios_corebundle_curriculuminventoryacademiclevel_form_type[level]:

  * type: integer
  * required: true

ilios_corebundle_curriculuminventoryacademiclevel_form_type[report]:

  * type: choice
  * required: false

#### Response ####

id:

  * type: integer

report:

  * type: string

sequenceBlocks[]:

  * type: array of strings


## /api/v1/curriculuminventoryacademiclevels/{id} ##

### `GET` /api/v1/curriculuminventoryacademiclevels/{id}.{_format} ###

_Get a CurriculumInventoryAcademicLevel._

#### Requirements ####

**id**

**_format**

  - Requirement: xml|json|html

#### Response ####

id:

  * type: integer

report:

  * type: string

sequenceBlocks[]:

  * type: array of strings


### `PATCH` /api/v1/curriculuminventoryacademiclevels/{id}.{_format} ###

_Partial Update to a CurriculumInventoryAcademicLevel._

Partial Update to a CurriculumInventoryAcademicLevel.

#### Requirements ####

**id**

  - Type: integer
  - Description: CurriculumInventoryAcademicLevel identifier.
**_format**

  - Requirement: xml|json|html

#### Parameters ####

ilios_corebundle_curriculuminventoryacademiclevel_form_type:

  * type: object (CurriculumInventoryAcademicLevelType)
  * required: true

ilios_corebundle_curriculuminventoryacademiclevel_form_type[name]:

  * type: string
  * required: true

ilios_corebundle_curriculuminventoryacademiclevel_form_type[description]:

  * type: string
  * required: false

ilios_corebundle_curriculuminventoryacademiclevel_form_type[level]:

  * type: integer
  * required: true

ilios_corebundle_curriculuminventoryacademiclevel_form_type[report]:

  * type: choice
  * required: false

#### Response ####

id:

  * type: integer

report:

  * type: string

sequenceBlocks[]:

  * type: array of strings


### `PUT` /api/v1/curriculuminventoryacademiclevels/{id}.{_format} ###

_Update a CurriculumInventoryAcademicLevel entity._

#### Requirements ####

**_format**

  - Requirement: xml|json|html
**id**


#### Parameters ####

ilios_corebundle_curriculuminventoryacademiclevel_form_type:

  * type: object (CurriculumInventoryAcademicLevelType)
  * required: true

ilios_corebundle_curriculuminventoryacademiclevel_form_type[name]:

  * type: string
  * required: true

ilios_corebundle_curriculuminventoryacademiclevel_form_type[description]:

  * type: string
  * required: false

ilios_corebundle_curriculuminventoryacademiclevel_form_type[level]:

  * type: integer
  * required: true

ilios_corebundle_curriculuminventoryacademiclevel_form_type[report]:

  * type: choice
  * required: false

#### Response ####

id:

  * type: integer

report:

  * type: string

sequenceBlocks[]:

  * type: array of strings


### `DELETE` /api/v1/curriculuminventoryacademiclevels/{id}.{_format} ###

_Delete a CurriculumInventoryAcademicLevel entity._

#### Requirements ####

**id**

**_format**

  - Requirement: xml|json|html


## /api/v1/curriculuminventoryexports ##

### `GET` /api/v1/curriculuminventoryexports.{_format} ###

_Get all CurriculumInventoryExport._

Get all CurriculumInventoryExport.

#### Requirements ####

**_format**

  - Requirement: xml|json|html

#### Filters ####

offset:

  * Requirement: \d+
  * Description: Offset from which to start listing notes.

limit:

  * Requirement: \d+
  * Description: How many notes to return.
  * Default: 20

order_by:

  * Requirement: 
  * Description: Order by fields. Must be an array ie. &order_by[name]=ASC&order_by[description]=DESC

filters:

  * Requirement: 
  * Description: Filter by fields. Must be an array ie. &filters[id]=3

#### Response ####

report:

  * type: string

createdBy:

  * type: string


### `POST` /api/v1/curriculuminventoryexports.{_format} ###

_Create a CurriculumInventoryExport._

Create a CurriculumInventoryExport.

#### Requirements ####

**_format**

  - Requirement: xml|json|html

#### Parameters ####

ilios_corebundle_curriculuminventoryexport_form_type:

  * type: object (CurriculumInventoryExportType)
  * required: true

ilios_corebundle_curriculuminventoryexport_form_type[document]:

  * type: string
  * required: true

ilios_corebundle_curriculuminventoryexport_form_type[createdAt]:

  * type: datetime
  * required: true

ilios_corebundle_curriculuminventoryexport_form_type[report]:

  * type: choice
  * required: false

ilios_corebundle_curriculuminventoryexport_form_type[createdBy]:

  * type: choice
  * required: false

#### Response ####

report:

  * type: string

createdBy:

  * type: string


## /api/v1/curriculuminventoryexports/{id} ##

### `PATCH` /api/v1/curriculuminventoryexports/{id}.{_format} ###

_Partial Update to a CurriculumInventoryExport._

Partial Update to a CurriculumInventoryExport.

#### Requirements ####

**report**

  - Description: CurriculumInventoryExport identifier.
**_format**

  - Requirement: xml|json|html
**id**


#### Parameters ####

ilios_corebundle_curriculuminventoryexport_form_type:

  * type: object (CurriculumInventoryExportType)
  * required: true

ilios_corebundle_curriculuminventoryexport_form_type[document]:

  * type: string
  * required: true

ilios_corebundle_curriculuminventoryexport_form_type[createdAt]:

  * type: datetime
  * required: true

ilios_corebundle_curriculuminventoryexport_form_type[report]:

  * type: choice
  * required: false

ilios_corebundle_curriculuminventoryexport_form_type[createdBy]:

  * type: choice
  * required: false

#### Response ####

report:

  * type: string

createdBy:

  * type: string


### `GET` /api/v1/curriculuminventoryexports/{id}.{_format} ###

_Get a CurriculumInventoryExport._

#### Requirements ####

**report**

  - Description: CurriculumInventoryExport identifier.
**_format**

  - Requirement: xml|json|html
**id**


#### Response ####

report:

  * type: string

createdBy:

  * type: string


### `PUT` /api/v1/curriculuminventoryexports/{id}.{_format} ###

_Update a CurriculumInventoryExport entity._

#### Requirements ####

**_format**

  - Requirement: xml|json|html
**id**


#### Parameters ####

ilios_corebundle_curriculuminventoryexport_form_type:

  * type: object (CurriculumInventoryExportType)
  * required: true

ilios_corebundle_curriculuminventoryexport_form_type[document]:

  * type: string
  * required: true

ilios_corebundle_curriculuminventoryexport_form_type[createdAt]:

  * type: datetime
  * required: true

ilios_corebundle_curriculuminventoryexport_form_type[report]:

  * type: choice
  * required: false

ilios_corebundle_curriculuminventoryexport_form_type[createdBy]:

  * type: choice
  * required: false

#### Response ####

report:

  * type: string

createdBy:

  * type: string


### `DELETE` /api/v1/curriculuminventoryexports/{id}.{_format} ###

_Delete a CurriculumInventoryExport entity._

#### Requirements ####

**report**

  - Description: CurriculumInventoryExport identifier
**_format**

  - Requirement: xml|json|html
**id**



## /api/v1/curriculuminventoryinstitutions ##

### `GET` /api/v1/curriculuminventoryinstitutions.{_format} ###

_Get all CurriculumInventoryInstitution._

Get all CurriculumInventoryInstitution.

#### Requirements ####

**_format**

  - Requirement: xml|json|html

#### Filters ####

offset:

  * Requirement: \d+
  * Description: Offset from which to start listing notes.

limit:

  * Requirement: \d+
  * Description: How many notes to return.
  * Default: 20

order_by:

  * Requirement: 
  * Description: Order by fields. Must be an array ie. &order_by[name]=ASC&order_by[description]=DESC

filters:

  * Requirement: 
  * Description: Filter by fields. Must be an array ie. &filters[id]=3

#### Response ####

name:

  * type: string

aamcCode:

  * type: string

streetAddress:

  * type: string

city:

  * type: string

state:

  * type: string

zipCode:

  * type: string

countryCode:

  * type: string

school:

  * type: string


### `POST` /api/v1/curriculuminventoryinstitutions.{_format} ###

_Create a CurriculumInventoryInstitution._

Create a CurriculumInventoryInstitution.

#### Requirements ####

**_format**

  - Requirement: xml|json|html

#### Parameters ####

ilios_corebundle_curriculuminventoryinstitution_form_type:

  * type: object (CurriculumInventoryInstitutionType)
  * required: true

ilios_corebundle_curriculuminventoryinstitution_form_type[name]:

  * type: string
  * required: true

ilios_corebundle_curriculuminventoryinstitution_form_type[aamcCode]:

  * type: string
  * required: true

ilios_corebundle_curriculuminventoryinstitution_form_type[streetAddress]:

  * type: string
  * required: true

ilios_corebundle_curriculuminventoryinstitution_form_type[city]:

  * type: string
  * required: true

ilios_corebundle_curriculuminventoryinstitution_form_type[state]:

  * type: string
  * required: true

ilios_corebundle_curriculuminventoryinstitution_form_type[zipCode]:

  * type: string
  * required: true

ilios_corebundle_curriculuminventoryinstitution_form_type[countryCode]:

  * type: string
  * required: true

ilios_corebundle_curriculuminventoryinstitution_form_type[school]:

  * type: choice
  * required: false

#### Response ####

name:

  * type: string

aamcCode:

  * type: string

streetAddress:

  * type: string

city:

  * type: string

state:

  * type: string

zipCode:

  * type: string

countryCode:

  * type: string

school:

  * type: string


## /api/v1/curriculuminventoryinstitutions/{id} ##

### `GET` /api/v1/curriculuminventoryinstitutions/{id}.{_format} ###

_Get a CurriculumInventoryInstitution._

#### Requirements ####

**school**

  - Description: CurriculumInventoryInstitution identifier.
**_format**

  - Requirement: xml|json|html
**id**


#### Response ####

name:

  * type: string

aamcCode:

  * type: string

streetAddress:

  * type: string

city:

  * type: string

state:

  * type: string

zipCode:

  * type: string

countryCode:

  * type: string

school:

  * type: string


### `PATCH` /api/v1/curriculuminventoryinstitutions/{id}.{_format} ###

_Partial Update to a CurriculumInventoryInstitution._

Partial Update to a CurriculumInventoryInstitution.

#### Requirements ####

**school**

  - Description: CurriculumInventoryInstitution identifier.
**_format**

  - Requirement: xml|json|html
**id**


#### Parameters ####

ilios_corebundle_curriculuminventoryinstitution_form_type:

  * type: object (CurriculumInventoryInstitutionType)
  * required: true

ilios_corebundle_curriculuminventoryinstitution_form_type[name]:

  * type: string
  * required: true

ilios_corebundle_curriculuminventoryinstitution_form_type[aamcCode]:

  * type: string
  * required: true

ilios_corebundle_curriculuminventoryinstitution_form_type[streetAddress]:

  * type: string
  * required: true

ilios_corebundle_curriculuminventoryinstitution_form_type[city]:

  * type: string
  * required: true

ilios_corebundle_curriculuminventoryinstitution_form_type[state]:

  * type: string
  * required: true

ilios_corebundle_curriculuminventoryinstitution_form_type[zipCode]:

  * type: string
  * required: true

ilios_corebundle_curriculuminventoryinstitution_form_type[countryCode]:

  * type: string
  * required: true

ilios_corebundle_curriculuminventoryinstitution_form_type[school]:

  * type: choice
  * required: false

#### Response ####

name:

  * type: string

aamcCode:

  * type: string

streetAddress:

  * type: string

city:

  * type: string

state:

  * type: string

zipCode:

  * type: string

countryCode:

  * type: string

school:

  * type: string


### `PUT` /api/v1/curriculuminventoryinstitutions/{id}.{_format} ###

_Update a CurriculumInventoryInstitution entity._

#### Requirements ####

**_format**

  - Requirement: xml|json|html
**id**


#### Parameters ####

ilios_corebundle_curriculuminventoryinstitution_form_type:

  * type: object (CurriculumInventoryInstitutionType)
  * required: true

ilios_corebundle_curriculuminventoryinstitution_form_type[name]:

  * type: string
  * required: true

ilios_corebundle_curriculuminventoryinstitution_form_type[aamcCode]:

  * type: string
  * required: true

ilios_corebundle_curriculuminventoryinstitution_form_type[streetAddress]:

  * type: string
  * required: true

ilios_corebundle_curriculuminventoryinstitution_form_type[city]:

  * type: string
  * required: true

ilios_corebundle_curriculuminventoryinstitution_form_type[state]:

  * type: string
  * required: true

ilios_corebundle_curriculuminventoryinstitution_form_type[zipCode]:

  * type: string
  * required: true

ilios_corebundle_curriculuminventoryinstitution_form_type[countryCode]:

  * type: string
  * required: true

ilios_corebundle_curriculuminventoryinstitution_form_type[school]:

  * type: choice
  * required: false

#### Response ####

name:

  * type: string

aamcCode:

  * type: string

streetAddress:

  * type: string

city:

  * type: string

state:

  * type: string

zipCode:

  * type: string

countryCode:

  * type: string

school:

  * type: string


### `DELETE` /api/v1/curriculuminventoryinstitutions/{id}.{_format} ###

_Delete a CurriculumInventoryInstitution entity._

#### Requirements ####

**school**

  - Description: CurriculumInventoryInstitution identifier
**_format**

  - Requirement: xml|json|html
**id**



## /api/v1/curriculuminventoryreports ##

### `GET` /api/v1/curriculuminventoryreports.{_format} ###

_Get all CurriculumInventoryReport._

Get all CurriculumInventoryReport.

#### Requirements ####

**_format**

  - Requirement: xml|json|html

#### Filters ####

offset:

  * Requirement: \d+
  * Description: Offset from which to start listing notes.

limit:

  * Requirement: \d+
  * Description: How many notes to return.
  * Default: 20

order_by:

  * Requirement: 
  * Description: Order by fields. Must be an array ie. &order_by[name]=ASC&order_by[description]=DESC

filters:

  * Requirement: 
  * Description: Filter by fields. Must be an array ie. &filters[id]=3

#### Response ####

id:

  * type: integer

export:

  * type: string

sequence:

  * type: string

sequenceBlocks[]:

  * type: array of strings

program:

  * type: string

academicLevels[]:

  * type: array of strings


### `POST` /api/v1/curriculuminventoryreports.{_format} ###

_Create a CurriculumInventoryReport._

Create a CurriculumInventoryReport.

#### Requirements ####

**_format**

  - Requirement: xml|json|html

#### Parameters ####

ilios_corebundle_curriculuminventoryreport_form_type:

  * type: object (CurriculumInventoryReportType)
  * required: true

ilios_corebundle_curriculuminventoryreport_form_type[name]:

  * type: string
  * required: false

ilios_corebundle_curriculuminventoryreport_form_type[description]:

  * type: string
  * required: false

ilios_corebundle_curriculuminventoryreport_form_type[year]:

  * type: integer
  * required: true

ilios_corebundle_curriculuminventoryreport_form_type[startDate]:

  * type: date
  * required: true

ilios_corebundle_curriculuminventoryreport_form_type[endDate]:

  * type: date
  * required: true

ilios_corebundle_curriculuminventoryreport_form_type[export]:

  * type: choice
  * required: false

ilios_corebundle_curriculuminventoryreport_form_type[sequence]:

  * type: choice
  * required: false

ilios_corebundle_curriculuminventoryreport_form_type[program]:

  * type: choice
  * required: false

#### Response ####

id:

  * type: integer

export:

  * type: string

sequence:

  * type: string

sequenceBlocks[]:

  * type: array of strings

program:

  * type: string

academicLevels[]:

  * type: array of strings


## /api/v1/curriculuminventoryreports/{id} ##

### `GET` /api/v1/curriculuminventoryreports/{id}.{_format} ###

_Get a CurriculumInventoryReport._

#### Requirements ####

**id**

**_format**

  - Requirement: xml|json|html

#### Response ####

id:

  * type: integer

export:

  * type: string

sequence:

  * type: string

sequenceBlocks[]:

  * type: array of strings

program:

  * type: string

academicLevels[]:

  * type: array of strings


### `PATCH` /api/v1/curriculuminventoryreports/{id}.{_format} ###

_Partial Update to a CurriculumInventoryReport._

Partial Update to a CurriculumInventoryReport.

#### Requirements ####

**id**

  - Type: integer
  - Description: CurriculumInventoryReport identifier.
**_format**

  - Requirement: xml|json|html

#### Parameters ####

ilios_corebundle_curriculuminventoryreport_form_type:

  * type: object (CurriculumInventoryReportType)
  * required: true

ilios_corebundle_curriculuminventoryreport_form_type[name]:

  * type: string
  * required: false

ilios_corebundle_curriculuminventoryreport_form_type[description]:

  * type: string
  * required: false

ilios_corebundle_curriculuminventoryreport_form_type[year]:

  * type: integer
  * required: true

ilios_corebundle_curriculuminventoryreport_form_type[startDate]:

  * type: date
  * required: true

ilios_corebundle_curriculuminventoryreport_form_type[endDate]:

  * type: date
  * required: true

ilios_corebundle_curriculuminventoryreport_form_type[export]:

  * type: choice
  * required: false

ilios_corebundle_curriculuminventoryreport_form_type[sequence]:

  * type: choice
  * required: false

ilios_corebundle_curriculuminventoryreport_form_type[program]:

  * type: choice
  * required: false

#### Response ####

id:

  * type: integer

export:

  * type: string

sequence:

  * type: string

sequenceBlocks[]:

  * type: array of strings

program:

  * type: string

academicLevels[]:

  * type: array of strings


### `PUT` /api/v1/curriculuminventoryreports/{id}.{_format} ###

_Update a CurriculumInventoryReport entity._

#### Requirements ####

**_format**

  - Requirement: xml|json|html
**id**


#### Parameters ####

ilios_corebundle_curriculuminventoryreport_form_type:

  * type: object (CurriculumInventoryReportType)
  * required: true

ilios_corebundle_curriculuminventoryreport_form_type[name]:

  * type: string
  * required: false

ilios_corebundle_curriculuminventoryreport_form_type[description]:

  * type: string
  * required: false

ilios_corebundle_curriculuminventoryreport_form_type[year]:

  * type: integer
  * required: true

ilios_corebundle_curriculuminventoryreport_form_type[startDate]:

  * type: date
  * required: true

ilios_corebundle_curriculuminventoryreport_form_type[endDate]:

  * type: date
  * required: true

ilios_corebundle_curriculuminventoryreport_form_type[export]:

  * type: choice
  * required: false

ilios_corebundle_curriculuminventoryreport_form_type[sequence]:

  * type: choice
  * required: false

ilios_corebundle_curriculuminventoryreport_form_type[program]:

  * type: choice
  * required: false

#### Response ####

id:

  * type: integer

export:

  * type: string

sequence:

  * type: string

sequenceBlocks[]:

  * type: array of strings

program:

  * type: string

academicLevels[]:

  * type: array of strings


### `DELETE` /api/v1/curriculuminventoryreports/{id}.{_format} ###

_Delete a CurriculumInventoryReport entity._

#### Requirements ####

**id**

**_format**

  - Requirement: xml|json|html


## /api/v1/curriculuminventorysequenceblocks ##

### `GET` /api/v1/curriculuminventorysequenceblocks.{_format} ###

_Get all CurriculumInventorySequenceBlock._

Get all CurriculumInventorySequenceBlock.

#### Requirements ####

**_format**

  - Requirement: xml|json|html

#### Filters ####

offset:

  * Requirement: \d+
  * Description: Offset from which to start listing notes.

limit:

  * Requirement: \d+
  * Description: How many notes to return.
  * Default: 20

order_by:

  * Requirement: 
  * Description: Order by fields. Must be an array ie. &order_by[name]=ASC&order_by[description]=DESC

filters:

  * Requirement: 
  * Description: Filter by fields. Must be an array ie. &filters[id]=3

#### Response ####

id:

  * type: integer

academicLevel:

  * type: string

course:

  * type: string

parent:

  * type: string

children[]:

  * type: array of strings

report:

  * type: string

sessions[]:

  * type: array of strings


### `POST` /api/v1/curriculuminventorysequenceblocks.{_format} ###

_Create a CurriculumInventorySequenceBlock._

Create a CurriculumInventorySequenceBlock.

#### Requirements ####

**_format**

  - Requirement: xml|json|html

#### Parameters ####

ilios_corebundle_curriculuminventorysequenceblock_form_type:

  * type: object (CurriculumInventorySequenceBlockType)
  * required: true

ilios_corebundle_curriculuminventorysequenceblock_form_type[title]:

  * type: string
  * required: true

ilios_corebundle_curriculuminventorysequenceblock_form_type[description]:

  * type: string
  * required: false

ilios_corebundle_curriculuminventorysequenceblock_form_type[required]:

  * type: boolean
  * required: true

ilios_corebundle_curriculuminventorysequenceblock_form_type[childSequenceOrder]:

  * type: boolean
  * required: true

ilios_corebundle_curriculuminventorysequenceblock_form_type[orderInSequence]:

  * type: integer
  * required: true

ilios_corebundle_curriculuminventorysequenceblock_form_type[minimum]:

  * type: integer
  * required: true

ilios_corebundle_curriculuminventorysequenceblock_form_type[maximum]:

  * type: integer
  * required: true

ilios_corebundle_curriculuminventorysequenceblock_form_type[track]:

  * type: boolean
  * required: true

ilios_corebundle_curriculuminventorysequenceblock_form_type[startDate]:

  * type: date
  * required: false

ilios_corebundle_curriculuminventorysequenceblock_form_type[endDate]:

  * type: date
  * required: false

ilios_corebundle_curriculuminventorysequenceblock_form_type[duration]:

  * type: integer
  * required: true

ilios_corebundle_curriculuminventorysequenceblock_form_type[academicLevel]:

  * type: choice
  * required: false

ilios_corebundle_curriculuminventorysequenceblock_form_type[course]:

  * type: choice
  * required: false

ilios_corebundle_curriculuminventorysequenceblock_form_type[parent]:

  * type: choice
  * required: false

ilios_corebundle_curriculuminventorysequenceblock_form_type[report]:

  * type: choice
  * required: false

#### Response ####

id:

  * type: integer

academicLevel:

  * type: string

course:

  * type: string

parent:

  * type: string

children[]:

  * type: array of strings

report:

  * type: string

sessions[]:

  * type: array of strings


## /api/v1/curriculuminventorysequenceblocks/{id} ##

### `GET` /api/v1/curriculuminventorysequenceblocks/{id}.{_format} ###

_Get a CurriculumInventorySequenceBlock._

#### Requirements ####

**id**

**_format**

  - Requirement: xml|json|html

#### Response ####

id:

  * type: integer

academicLevel:

  * type: string

course:

  * type: string

parent:

  * type: string

children[]:

  * type: array of strings

report:

  * type: string

sessions[]:

  * type: array of strings


### `PATCH` /api/v1/curriculuminventorysequenceblocks/{id}.{_format} ###

_Partial Update to a CurriculumInventorySequenceBlock._

Partial Update to a CurriculumInventorySequenceBlock.

#### Requirements ####

**id**

  - Type: integer
  - Description: CurriculumInventorySequenceBlock identifier.
**_format**

  - Requirement: xml|json|html

#### Parameters ####

ilios_corebundle_curriculuminventorysequenceblock_form_type:

  * type: object (CurriculumInventorySequenceBlockType)
  * required: true

ilios_corebundle_curriculuminventorysequenceblock_form_type[title]:

  * type: string
  * required: true

ilios_corebundle_curriculuminventorysequenceblock_form_type[description]:

  * type: string
  * required: false

ilios_corebundle_curriculuminventorysequenceblock_form_type[required]:

  * type: boolean
  * required: true

ilios_corebundle_curriculuminventorysequenceblock_form_type[childSequenceOrder]:

  * type: boolean
  * required: true

ilios_corebundle_curriculuminventorysequenceblock_form_type[orderInSequence]:

  * type: integer
  * required: true

ilios_corebundle_curriculuminventorysequenceblock_form_type[minimum]:

  * type: integer
  * required: true

ilios_corebundle_curriculuminventorysequenceblock_form_type[maximum]:

  * type: integer
  * required: true

ilios_corebundle_curriculuminventorysequenceblock_form_type[track]:

  * type: boolean
  * required: true

ilios_corebundle_curriculuminventorysequenceblock_form_type[startDate]:

  * type: date
  * required: false

ilios_corebundle_curriculuminventorysequenceblock_form_type[endDate]:

  * type: date
  * required: false

ilios_corebundle_curriculuminventorysequenceblock_form_type[duration]:

  * type: integer
  * required: true

ilios_corebundle_curriculuminventorysequenceblock_form_type[academicLevel]:

  * type: choice
  * required: false

ilios_corebundle_curriculuminventorysequenceblock_form_type[course]:

  * type: choice
  * required: false

ilios_corebundle_curriculuminventorysequenceblock_form_type[parent]:

  * type: choice
  * required: false

ilios_corebundle_curriculuminventorysequenceblock_form_type[report]:

  * type: choice
  * required: false

#### Response ####

id:

  * type: integer

academicLevel:

  * type: string

course:

  * type: string

parent:

  * type: string

children[]:

  * type: array of strings

report:

  * type: string

sessions[]:

  * type: array of strings


### `PUT` /api/v1/curriculuminventorysequenceblocks/{id}.{_format} ###

_Update a CurriculumInventorySequenceBlock entity._

#### Requirements ####

**_format**

  - Requirement: xml|json|html
**id**


#### Parameters ####

ilios_corebundle_curriculuminventorysequenceblock_form_type:

  * type: object (CurriculumInventorySequenceBlockType)
  * required: true

ilios_corebundle_curriculuminventorysequenceblock_form_type[title]:

  * type: string
  * required: true

ilios_corebundle_curriculuminventorysequenceblock_form_type[description]:

  * type: string
  * required: false

ilios_corebundle_curriculuminventorysequenceblock_form_type[required]:

  * type: boolean
  * required: true

ilios_corebundle_curriculuminventorysequenceblock_form_type[childSequenceOrder]:

  * type: boolean
  * required: true

ilios_corebundle_curriculuminventorysequenceblock_form_type[orderInSequence]:

  * type: integer
  * required: true

ilios_corebundle_curriculuminventorysequenceblock_form_type[minimum]:

  * type: integer
  * required: true

ilios_corebundle_curriculuminventorysequenceblock_form_type[maximum]:

  * type: integer
  * required: true

ilios_corebundle_curriculuminventorysequenceblock_form_type[track]:

  * type: boolean
  * required: true

ilios_corebundle_curriculuminventorysequenceblock_form_type[startDate]:

  * type: date
  * required: false

ilios_corebundle_curriculuminventorysequenceblock_form_type[endDate]:

  * type: date
  * required: false

ilios_corebundle_curriculuminventorysequenceblock_form_type[duration]:

  * type: integer
  * required: true

ilios_corebundle_curriculuminventorysequenceblock_form_type[academicLevel]:

  * type: choice
  * required: false

ilios_corebundle_curriculuminventorysequenceblock_form_type[course]:

  * type: choice
  * required: false

ilios_corebundle_curriculuminventorysequenceblock_form_type[parent]:

  * type: choice
  * required: false

ilios_corebundle_curriculuminventorysequenceblock_form_type[report]:

  * type: choice
  * required: false

#### Response ####

id:

  * type: integer

academicLevel:

  * type: string

course:

  * type: string

parent:

  * type: string

children[]:

  * type: array of strings

report:

  * type: string

sessions[]:

  * type: array of strings


### `DELETE` /api/v1/curriculuminventorysequenceblocks/{id}.{_format} ###

_Delete a CurriculumInventorySequenceBlock entity._

#### Requirements ####

**id**

**_format**

  - Requirement: xml|json|html


## /api/v1/curriculuminventorysequenceblocksessions ##

### `GET` /api/v1/curriculuminventorysequenceblocksessions.{_format} ###

_Get all CurriculumInventorySequenceBlockSession._

Get all CurriculumInventorySequenceBlockSession.

#### Requirements ####

**_format**

  - Requirement: xml|json|html

#### Filters ####

offset:

  * Requirement: \d+
  * Description: Offset from which to start listing notes.

limit:

  * Requirement: \d+
  * Description: How many notes to return.
  * Default: 20

order_by:

  * Requirement: 
  * Description: Order by fields. Must be an array ie. &order_by[name]=ASC&order_by[description]=DESC

filters:

  * Requirement: 
  * Description: Filter by fields. Must be an array ie. &filters[id]=3

#### Response ####

id:

  * type: integer

sequenceBlock:

  * type: string

session:

  * type: string


### `POST` /api/v1/curriculuminventorysequenceblocksessions.{_format} ###

_Create a CurriculumInventorySequenceBlockSession._

Create a CurriculumInventorySequenceBlockSession.

#### Requirements ####

**_format**

  - Requirement: xml|json|html

#### Parameters ####

ilios_corebundle_curriculuminventorysequenceblocksession_form_type:

  * type: object (CurriculumInventorySequenceBlockSessionType)
  * required: true

ilios_corebundle_curriculuminventorysequenceblocksession_form_type[countOfferingsOnce]:

  * type: boolean
  * required: true

ilios_corebundle_curriculuminventorysequenceblocksession_form_type[sequenceBlock]:

  * type: choice
  * required: false

ilios_corebundle_curriculuminventorysequenceblocksession_form_type[session]:

  * type: choice
  * required: false

#### Response ####

id:

  * type: integer

sequenceBlock:

  * type: string

session:

  * type: string


## /api/v1/curriculuminventorysequenceblocksessions/{id} ##

### `GET` /api/v1/curriculuminventorysequenceblocksessions/{id}.{_format} ###

_Get a CurriculumInventorySequenceBlockSession._

#### Requirements ####

**id**

**_format**

  - Requirement: xml|json|html

#### Response ####

id:

  * type: integer

sequenceBlock:

  * type: string

session:

  * type: string


### `PATCH` /api/v1/curriculuminventorysequenceblocksessions/{id}.{_format} ###

_Partial Update to a CurriculumInventorySequenceBlockSession._

Partial Update to a CurriculumInventorySequenceBlockSession.

#### Requirements ####

**id**

  - Type: bigint
  - Description: CurriculumInventorySequenceBlockSession identifier.
**_format**

  - Requirement: xml|json|html

#### Parameters ####

ilios_corebundle_curriculuminventorysequenceblocksession_form_type:

  * type: object (CurriculumInventorySequenceBlockSessionType)
  * required: true

ilios_corebundle_curriculuminventorysequenceblocksession_form_type[countOfferingsOnce]:

  * type: boolean
  * required: true

ilios_corebundle_curriculuminventorysequenceblocksession_form_type[sequenceBlock]:

  * type: choice
  * required: false

ilios_corebundle_curriculuminventorysequenceblocksession_form_type[session]:

  * type: choice
  * required: false

#### Response ####

id:

  * type: integer

sequenceBlock:

  * type: string

session:

  * type: string


### `PUT` /api/v1/curriculuminventorysequenceblocksessions/{id}.{_format} ###

_Update a CurriculumInventorySequenceBlockSession entity._

#### Requirements ####

**_format**

  - Requirement: xml|json|html
**id**


#### Parameters ####

ilios_corebundle_curriculuminventorysequenceblocksession_form_type:

  * type: object (CurriculumInventorySequenceBlockSessionType)
  * required: true

ilios_corebundle_curriculuminventorysequenceblocksession_form_type[countOfferingsOnce]:

  * type: boolean
  * required: true

ilios_corebundle_curriculuminventorysequenceblocksession_form_type[sequenceBlock]:

  * type: choice
  * required: false

ilios_corebundle_curriculuminventorysequenceblocksession_form_type[session]:

  * type: choice
  * required: false

#### Response ####

id:

  * type: integer

sequenceBlock:

  * type: string

session:

  * type: string


### `DELETE` /api/v1/curriculuminventorysequenceblocksessions/{id}.{_format} ###

_Delete a CurriculumInventorySequenceBlockSession entity._

#### Requirements ####

**id**

**_format**

  - Requirement: xml|json|html


## /api/v1/curriculuminventorysequences ##

### `GET` /api/v1/curriculuminventorysequences.{_format} ###

_Get all CurriculumInventorySequence._

Get all CurriculumInventorySequence.

#### Requirements ####

**_format**

  - Requirement: xml|json|html

#### Filters ####

offset:

  * Requirement: \d+
  * Description: Offset from which to start listing notes.

limit:

  * Requirement: \d+
  * Description: How many notes to return.
  * Default: 20

order_by:

  * Requirement: 
  * Description: Order by fields. Must be an array ie. &order_by[name]=ASC&order_by[description]=DESC

filters:

  * Requirement: 
  * Description: Filter by fields. Must be an array ie. &filters[id]=3

#### Response ####

report:

  * type: string


### `POST` /api/v1/curriculuminventorysequences.{_format} ###

_Create a CurriculumInventorySequence._

Create a CurriculumInventorySequence.

#### Requirements ####

**_format**

  - Requirement: xml|json|html

#### Parameters ####

ilios_corebundle_curriculuminventorysequence_form_type:

  * type: object (CurriculumInventorySequenceType)
  * required: true

ilios_corebundle_curriculuminventorysequence_form_type[description]:

  * type: string
  * required: false

ilios_corebundle_curriculuminventorysequence_form_type[report]:

  * type: choice
  * required: false

#### Response ####

report:

  * type: string


## /api/v1/curriculuminventorysequences/{id} ##

### `GET` /api/v1/curriculuminventorysequences/{id}.{_format} ###

_Get a CurriculumInventorySequence._

#### Requirements ####

**report**

  - Description: CurriculumInventorySequence identifier.
**_format**

  - Requirement: xml|json|html
**id**


#### Response ####

report:

  * type: string


### `PATCH` /api/v1/curriculuminventorysequences/{id}.{_format} ###

_Partial Update to a CurriculumInventorySequence._

Partial Update to a CurriculumInventorySequence.

#### Requirements ####

**report**

  - Description: CurriculumInventorySequence identifier.
**_format**

  - Requirement: xml|json|html
**id**


#### Parameters ####

ilios_corebundle_curriculuminventorysequence_form_type:

  * type: object (CurriculumInventorySequenceType)
  * required: true

ilios_corebundle_curriculuminventorysequence_form_type[description]:

  * type: string
  * required: false

ilios_corebundle_curriculuminventorysequence_form_type[report]:

  * type: choice
  * required: false

#### Response ####

report:

  * type: string


### `PUT` /api/v1/curriculuminventorysequences/{id}.{_format} ###

_Update a CurriculumInventorySequence entity._

#### Requirements ####

**_format**

  - Requirement: xml|json|html
**id**


#### Parameters ####

ilios_corebundle_curriculuminventorysequence_form_type:

  * type: object (CurriculumInventorySequenceType)
  * required: true

ilios_corebundle_curriculuminventorysequence_form_type[description]:

  * type: string
  * required: false

ilios_corebundle_curriculuminventorysequence_form_type[report]:

  * type: choice
  * required: false

#### Response ####

report:

  * type: string


### `DELETE` /api/v1/curriculuminventorysequences/{id}.{_format} ###

_Delete a CurriculumInventorySequence entity._

#### Requirements ####

**report**

  - Description: CurriculumInventorySequence identifier
**_format**

  - Requirement: xml|json|html
**id**



## /api/v1/departments ##

### `GET` /api/v1/departments.{_format} ###

_Get all Department._

Get all Department.

#### Requirements ####

**_format**

  - Requirement: xml|json|html

#### Filters ####

offset:

  * Requirement: \d+
  * Description: Offset from which to start listing notes.

limit:

  * Requirement: \d+
  * Description: How many notes to return.
  * Default: 20

order_by:

  * Requirement: 
  * Description: Order by fields. Must be an array ie. &order_by[name]=ASC&order_by[description]=DESC

filters:

  * Requirement: 
  * Description: Filter by fields. Must be an array ie. &filters[id]=3

#### Response ####

id:

  * type: integer

school:

  * type: string


### `POST` /api/v1/departments.{_format} ###

_Create a Department._

Create a Department.

#### Requirements ####

**_format**

  - Requirement: xml|json|html

#### Parameters ####

ilios_corebundle_department_form_type:

  * type: object (DepartmentType)
  * required: true

ilios_corebundle_department_form_type[title]:

  * type: string
  * required: true

ilios_corebundle_department_form_type[deleted]:

  * type: boolean
  * required: true

ilios_corebundle_department_form_type[school]:

  * type: choice
  * required: false

#### Response ####

id:

  * type: integer

school:

  * type: string


## /api/v1/departments/{id} ##

### `GET` /api/v1/departments/{id}.{_format} ###

_Get a Department._

#### Requirements ####

**id**

**_format**

  - Requirement: xml|json|html

#### Response ####

id:

  * type: integer

school:

  * type: string


### `PATCH` /api/v1/departments/{id}.{_format} ###

_Partial Update to a Department._

Partial Update to a Department.

#### Requirements ####

**id**

  - Type: integer
  - Description: Department identifier.
**_format**

  - Requirement: xml|json|html

#### Parameters ####

ilios_corebundle_department_form_type:

  * type: object (DepartmentType)
  * required: true

ilios_corebundle_department_form_type[title]:

  * type: string
  * required: true

ilios_corebundle_department_form_type[deleted]:

  * type: boolean
  * required: true

ilios_corebundle_department_form_type[school]:

  * type: choice
  * required: false

#### Response ####

id:

  * type: integer

school:

  * type: string


### `PUT` /api/v1/departments/{id}.{_format} ###

_Update a Department entity._

#### Requirements ####

**_format**

  - Requirement: xml|json|html
**id**


#### Parameters ####

ilios_corebundle_department_form_type:

  * type: object (DepartmentType)
  * required: true

ilios_corebundle_department_form_type[title]:

  * type: string
  * required: true

ilios_corebundle_department_form_type[deleted]:

  * type: boolean
  * required: true

ilios_corebundle_department_form_type[school]:

  * type: choice
  * required: false

#### Response ####

id:

  * type: integer

school:

  * type: string


### `DELETE` /api/v1/departments/{id}.{_format} ###

_Delete a Department entity._

#### Requirements ####

**id**

**_format**

  - Requirement: xml|json|html


## /api/v1/disciplines ##

### `GET` /api/v1/disciplines.{_format} ###

_Get all Discipline._

Get all Discipline.

#### Requirements ####

**_format**

  - Requirement: xml|json|html

#### Filters ####

offset:

  * Requirement: \d+
  * Description: Offset from which to start listing notes.

limit:

  * Requirement: \d+
  * Description: How many notes to return.
  * Default: 20

order_by:

  * Requirement: 
  * Description: Order by fields. Must be an array ie. &order_by[name]=ASC&order_by[description]=DESC

filters:

  * Requirement: 
  * Description: Filter by fields. Must be an array ie. &filters[id]=3

#### Response ####

id:

  * type: integer

title:

  * type: string

owningSchool:

  * type: string

courses[]:

  * type: array of strings

programYears[]:

  * type: array of strings

sessions[]:

  * type: array of strings


### `POST` /api/v1/disciplines.{_format} ###

_Create a Discipline._

Create a Discipline.

#### Requirements ####

**_format**

  - Requirement: xml|json|html

#### Parameters ####

ilios_corebundle_discipline_form_type:

  * type: object (DisciplineType)
  * required: true

ilios_corebundle_discipline_form_type[title]:

  * type: string
  * required: false

ilios_corebundle_discipline_form_type[owningSchool]:

  * type: choice
  * required: false

ilios_corebundle_discipline_form_type[courses]:

  * type: choice
  * required: false

ilios_corebundle_discipline_form_type[programYears]:

  * type: choice
  * required: false

ilios_corebundle_discipline_form_type[sessions]:

  * type: choice
  * required: false

#### Response ####

id:

  * type: integer

title:

  * type: string

owningSchool:

  * type: string

courses[]:

  * type: array of strings

programYears[]:

  * type: array of strings

sessions[]:

  * type: array of strings


## /api/v1/disciplines/{id} ##

### `GET` /api/v1/disciplines/{id}.{_format} ###

_Get a Discipline._

#### Requirements ####

**id**

**_format**

  - Requirement: xml|json|html

#### Response ####

id:

  * type: integer

title:

  * type: string

owningSchool:

  * type: string

courses[]:

  * type: array of strings

programYears[]:

  * type: array of strings

sessions[]:

  * type: array of strings


### `PATCH` /api/v1/disciplines/{id}.{_format} ###

_Partial Update to a Discipline._

Partial Update to a Discipline.

#### Requirements ####

**id**

  - Type: integer
  - Description: Discipline identifier.
**_format**

  - Requirement: xml|json|html

#### Parameters ####

ilios_corebundle_discipline_form_type:

  * type: object (DisciplineType)
  * required: true

ilios_corebundle_discipline_form_type[title]:

  * type: string
  * required: false

ilios_corebundle_discipline_form_type[owningSchool]:

  * type: choice
  * required: false

ilios_corebundle_discipline_form_type[courses]:

  * type: choice
  * required: false

ilios_corebundle_discipline_form_type[programYears]:

  * type: choice
  * required: false

ilios_corebundle_discipline_form_type[sessions]:

  * type: choice
  * required: false

#### Response ####

id:

  * type: integer

title:

  * type: string

owningSchool:

  * type: string

courses[]:

  * type: array of strings

programYears[]:

  * type: array of strings

sessions[]:

  * type: array of strings


### `PUT` /api/v1/disciplines/{id}.{_format} ###

_Update a Discipline entity._

#### Requirements ####

**_format**

  - Requirement: xml|json|html
**id**


#### Parameters ####

ilios_corebundle_discipline_form_type:

  * type: object (DisciplineType)
  * required: true

ilios_corebundle_discipline_form_type[title]:

  * type: string
  * required: false

ilios_corebundle_discipline_form_type[owningSchool]:

  * type: choice
  * required: false

ilios_corebundle_discipline_form_type[courses]:

  * type: choice
  * required: false

ilios_corebundle_discipline_form_type[programYears]:

  * type: choice
  * required: false

ilios_corebundle_discipline_form_type[sessions]:

  * type: choice
  * required: false

#### Response ####

id:

  * type: integer

title:

  * type: string

owningSchool:

  * type: string

courses[]:

  * type: array of strings

programYears[]:

  * type: array of strings

sessions[]:

  * type: array of strings


### `DELETE` /api/v1/disciplines/{id}.{_format} ###

_Delete a Discipline entity._

#### Requirements ####

**id**

**_format**

  - Requirement: xml|json|html


## /api/v1/educationalyears ##

### `GET` /api/v1/educationalyears.{_format} ###

_Get all AamcMethod._

#### Requirements ####

**_format**

  - Requirement: xml|json|html

#### Filters ####

offset:

  * Requirement: \d+
  * Description: Offset from which to start listing years.

limit:

  * Requirement: \d+
  * Description: How many years to return.
  * Default: 20

order_by:

  * Requirement: 
  * Description: Order by fields. Must be an array ie. &order_by[name]=ASC&order_by[description]=DESC

filters:

  * Requirement: 
  * Description: Filter by fields. Must be an array ie. &filters[id]=3

#### Response ####

id:

  * type: string

title:

  * type: string


## /api/v1/educationalyears/{id} ##

### `GET` /api/v1/educationalyears/{id}.{_format} ###

_Gets a educational year_

#### Requirements ####

**_format**

  - Requirement: xml|json|html
**id**



## /api/v1/ilmsessionfacets ##

### `GET` /api/v1/ilmsessionfacets.{_format} ###

_Get all IlmSessionFacet._

Get all IlmSessionFacet.

#### Requirements ####

**_format**

  - Requirement: xml|json|html

#### Filters ####

offset:

  * Requirement: \d+
  * Description: Offset from which to start listing notes.

limit:

  * Requirement: \d+
  * Description: How many notes to return.
  * Default: 20

order_by:

  * Requirement: 
  * Description: Order by fields. Must be an array ie. &order_by[name]=ASC&order_by[description]=DESC

filters:

  * Requirement: 
  * Description: Filter by fields. Must be an array ie. &filters[id]=3

#### Response ####

id:

  * type: integer

learnerGroups[]:

  * type: array of strings

instructorGroups[]:

  * type: array of strings

instructors[]:

  * type: array of strings

learners[]:

  * type: array of strings

sessions[]:

  * type: array of strings


### `POST` /api/v1/ilmsessionfacets.{_format} ###

_Create a IlmSessionFacet._

Create a IlmSessionFacet.

#### Requirements ####

**_format**

  - Requirement: xml|json|html

#### Parameters ####

ilios_corebundle_ilmsessionfacet_form_type:

  * type: object (IlmSessionFacetType)
  * required: true

ilios_corebundle_ilmsessionfacet_form_type[hours]:

  * type: float
  * required: true

ilios_corebundle_ilmsessionfacet_form_type[dueDate]:

  * type: date
  * required: true

ilios_corebundle_ilmsessionfacet_form_type[learnerGroups]:

  * type: choice
  * required: false

ilios_corebundle_ilmsessionfacet_form_type[instructorGroups]:

  * type: choice
  * required: false

ilios_corebundle_ilmsessionfacet_form_type[instructors]:

  * type: choice
  * required: false

ilios_corebundle_ilmsessionfacet_form_type[learners]:

  * type: choice
  * required: false

#### Response ####

id:

  * type: integer

learnerGroups[]:

  * type: array of strings

instructorGroups[]:

  * type: array of strings

instructors[]:

  * type: array of strings

learners[]:

  * type: array of strings

sessions[]:

  * type: array of strings


## /api/v1/ilmsessionfacets/{id} ##

### `PATCH` /api/v1/ilmsessionfacets/{id}.{_format} ###

_Partial Update to a IlmSessionFacet._

Partial Update to a IlmSessionFacet.

#### Requirements ####

**id**

  - Type: integer
  - Description: IlmSessionFacet identifier.
**_format**

  - Requirement: xml|json|html

#### Parameters ####

ilios_corebundle_ilmsessionfacet_form_type:

  * type: object (IlmSessionFacetType)
  * required: true

ilios_corebundle_ilmsessionfacet_form_type[hours]:

  * type: float
  * required: true

ilios_corebundle_ilmsessionfacet_form_type[dueDate]:

  * type: date
  * required: true

ilios_corebundle_ilmsessionfacet_form_type[learnerGroups]:

  * type: choice
  * required: false

ilios_corebundle_ilmsessionfacet_form_type[instructorGroups]:

  * type: choice
  * required: false

ilios_corebundle_ilmsessionfacet_form_type[instructors]:

  * type: choice
  * required: false

ilios_corebundle_ilmsessionfacet_form_type[learners]:

  * type: choice
  * required: false

#### Response ####

id:

  * type: integer

learnerGroups[]:

  * type: array of strings

instructorGroups[]:

  * type: array of strings

instructors[]:

  * type: array of strings

learners[]:

  * type: array of strings

sessions[]:

  * type: array of strings


### `GET` /api/v1/ilmsessionfacets/{id}.{_format} ###

_Get a IlmSessionFacet._

#### Requirements ####

**id**

**_format**

  - Requirement: xml|json|html

#### Response ####

id:

  * type: integer

learnerGroups[]:

  * type: array of strings

instructorGroups[]:

  * type: array of strings

instructors[]:

  * type: array of strings

learners[]:

  * type: array of strings

sessions[]:

  * type: array of strings


### `PUT` /api/v1/ilmsessionfacets/{id}.{_format} ###

_Update a IlmSessionFacet entity._

#### Requirements ####

**_format**

  - Requirement: xml|json|html
**id**


#### Parameters ####

ilios_corebundle_ilmsessionfacet_form_type:

  * type: object (IlmSessionFacetType)
  * required: true

ilios_corebundle_ilmsessionfacet_form_type[hours]:

  * type: float
  * required: true

ilios_corebundle_ilmsessionfacet_form_type[dueDate]:

  * type: date
  * required: true

ilios_corebundle_ilmsessionfacet_form_type[learnerGroups]:

  * type: choice
  * required: false

ilios_corebundle_ilmsessionfacet_form_type[instructorGroups]:

  * type: choice
  * required: false

ilios_corebundle_ilmsessionfacet_form_type[instructors]:

  * type: choice
  * required: false

ilios_corebundle_ilmsessionfacet_form_type[learners]:

  * type: choice
  * required: false

#### Response ####

id:

  * type: integer

learnerGroups[]:

  * type: array of strings

instructorGroups[]:

  * type: array of strings

instructors[]:

  * type: array of strings

learners[]:

  * type: array of strings

sessions[]:

  * type: array of strings


### `DELETE` /api/v1/ilmsessionfacets/{id}.{_format} ###

_Delete a IlmSessionFacet entity._

#### Requirements ####

**id**

**_format**

  - Requirement: xml|json|html


## /api/v1/ingestionexceptions ##

### `GET` /api/v1/ingestionexceptions.{_format} ###

_Get all IngestionException._

Get all IngestionException.

#### Requirements ####

**_format**

  - Requirement: xml|json|html

#### Filters ####

offset:

  * Requirement: \d+
  * Description: Offset from which to start listing notes.

limit:

  * Requirement: \d+
  * Description: How many notes to return.
  * Default: 20

order_by:

  * Requirement: 
  * Description: Order by fields. Must be an array ie. &order_by[name]=ASC&order_by[description]=DESC

filters:

  * Requirement: 
  * Description: Filter by fields. Must be an array ie. &filters[id]=3

#### Response ####

id:

  * type: string

user:

  * type: string
  * description: Used as primary key.


### `POST` /api/v1/ingestionexceptions.{_format} ###

_Create a IngestionException._

Create a IngestionException.

#### Requirements ####

**_format**

  - Requirement: xml|json|html

#### Parameters ####

ilios_corebundle_ingestionexception_form_type:

  * type: object (IngestionExceptionType)
  * required: true

ilios_corebundle_ingestionexception_form_type[ingestedWideUid]:

  * type: string
  * required: false

ilios_corebundle_ingestionexception_form_type[user]:

  * type: choice
  * required: false

#### Response ####

id:

  * type: string

user:

  * type: string
  * description: Used as primary key.


## /api/v1/ingestionexceptions/{id} ##

### `GET` /api/v1/ingestionexceptions/{id}.{_format} ###

_Get a IngestionException._

#### Requirements ####

**user**

  - Description: IngestionException identifier.
**_format**

  - Requirement: xml|json|html
**id**


#### Response ####

id:

  * type: string

user:

  * type: string
  * description: Used as primary key.


### `PATCH` /api/v1/ingestionexceptions/{id}.{_format} ###

_Partial Update to a IngestionException._

Partial Update to a IngestionException.

#### Requirements ####

**user**

  - Description: IngestionException identifier.
**_format**

  - Requirement: xml|json|html
**id**


#### Parameters ####

ilios_corebundle_ingestionexception_form_type:

  * type: object (IngestionExceptionType)
  * required: true

ilios_corebundle_ingestionexception_form_type[ingestedWideUid]:

  * type: string
  * required: false

ilios_corebundle_ingestionexception_form_type[user]:

  * type: choice
  * required: false

#### Response ####

id:

  * type: string

user:

  * type: string
  * description: Used as primary key.


### `PUT` /api/v1/ingestionexceptions/{id}.{_format} ###

_Update a IngestionException entity._

#### Requirements ####

**_format**

  - Requirement: xml|json|html
**id**


#### Parameters ####

ilios_corebundle_ingestionexception_form_type:

  * type: object (IngestionExceptionType)
  * required: true

ilios_corebundle_ingestionexception_form_type[ingestedWideUid]:

  * type: string
  * required: false

ilios_corebundle_ingestionexception_form_type[user]:

  * type: choice
  * required: false

#### Response ####

id:

  * type: string

user:

  * type: string
  * description: Used as primary key.


### `DELETE` /api/v1/ingestionexceptions/{id}.{_format} ###

_Delete a IngestionException entity._

#### Requirements ####

**user**

  - Description: IngestionException identifier
**_format**

  - Requirement: xml|json|html
**id**



## /api/v1/instructionhours ##

### `GET` /api/v1/instructionhours.{_format} ###

_Get all InstructionHours._

Get all InstructionHours.

#### Requirements ####

**_format**

  - Requirement: xml|json|html

#### Filters ####

offset:

  * Requirement: \d+
  * Description: Offset from which to start listing notes.

limit:

  * Requirement: \d+
  * Description: How many notes to return.
  * Default: 20

order_by:

  * Requirement: 
  * Description: Order by fields. Must be an array ie. &order_by[name]=ASC&order_by[description]=DESC

filters:

  * Requirement: 
  * Description: Filter by fields. Must be an array ie. &filters[id]=3

#### Response ####

id:

  * type: integer

user:

  * type: string
  * description: original annotation: ORM\Column(name="user_id", type="integer")

session:

  * type: string
  * description: original annotation: ORM\Column(name="session_id", type="integer")


### `POST` /api/v1/instructionhours.{_format} ###

_Create a InstructionHours._

Create a InstructionHours.

#### Requirements ####

**_format**

  - Requirement: xml|json|html

#### Parameters ####

ilios_corebundle_instructionhours_form_type:

  * type: object (InstructionHoursType)
  * required: true

ilios_corebundle_instructionhours_form_type[generationTimeStamp]:

  * type: datetime
  * required: true

ilios_corebundle_instructionhours_form_type[hoursAccrued]:

  * type: integer
  * required: true

ilios_corebundle_instructionhours_form_type[modified]:

  * type: boolean
  * required: true

ilios_corebundle_instructionhours_form_type[modificationTimeStamp]:

  * type: datetime
  * required: true

ilios_corebundle_instructionhours_form_type[user]:

  * type: choice
  * required: false

ilios_corebundle_instructionhours_form_type[session]:

  * type: choice
  * required: false

#### Response ####

id:

  * type: integer

user:

  * type: string
  * description: original annotation: ORM\Column(name="user_id", type="integer")

session:

  * type: string
  * description: original annotation: ORM\Column(name="session_id", type="integer")


## /api/v1/instructionhours/{id} ##

### `PATCH` /api/v1/instructionhours/{id}.{_format} ###

_Partial Update to a InstructionHours._

Partial Update to a InstructionHours.

#### Requirements ####

**id**

  - Type: integer
  - Description: InstructionHours identifier.
**_format**

  - Requirement: xml|json|html

#### Parameters ####

ilios_corebundle_instructionhours_form_type:

  * type: object (InstructionHoursType)
  * required: true

ilios_corebundle_instructionhours_form_type[generationTimeStamp]:

  * type: datetime
  * required: true

ilios_corebundle_instructionhours_form_type[hoursAccrued]:

  * type: integer
  * required: true

ilios_corebundle_instructionhours_form_type[modified]:

  * type: boolean
  * required: true

ilios_corebundle_instructionhours_form_type[modificationTimeStamp]:

  * type: datetime
  * required: true

ilios_corebundle_instructionhours_form_type[user]:

  * type: choice
  * required: false

ilios_corebundle_instructionhours_form_type[session]:

  * type: choice
  * required: false

#### Response ####

id:

  * type: integer

user:

  * type: string
  * description: original annotation: ORM\Column(name="user_id", type="integer")

session:

  * type: string
  * description: original annotation: ORM\Column(name="session_id", type="integer")


### `GET` /api/v1/instructionhours/{id}.{_format} ###

_Get a InstructionHours._

#### Requirements ####

**id**

**_format**

  - Requirement: xml|json|html

#### Response ####

id:

  * type: integer

user:

  * type: string
  * description: original annotation: ORM\Column(name="user_id", type="integer")

session:

  * type: string
  * description: original annotation: ORM\Column(name="session_id", type="integer")


### `PUT` /api/v1/instructionhours/{id}.{_format} ###

_Update a InstructionHours entity._

#### Requirements ####

**_format**

  - Requirement: xml|json|html
**id**


#### Parameters ####

ilios_corebundle_instructionhours_form_type:

  * type: object (InstructionHoursType)
  * required: true

ilios_corebundle_instructionhours_form_type[generationTimeStamp]:

  * type: datetime
  * required: true

ilios_corebundle_instructionhours_form_type[hoursAccrued]:

  * type: integer
  * required: true

ilios_corebundle_instructionhours_form_type[modified]:

  * type: boolean
  * required: true

ilios_corebundle_instructionhours_form_type[modificationTimeStamp]:

  * type: datetime
  * required: true

ilios_corebundle_instructionhours_form_type[user]:

  * type: choice
  * required: false

ilios_corebundle_instructionhours_form_type[session]:

  * type: choice
  * required: false

#### Response ####

id:

  * type: integer

user:

  * type: string
  * description: original annotation: ORM\Column(name="user_id", type="integer")

session:

  * type: string
  * description: original annotation: ORM\Column(name="session_id", type="integer")


### `DELETE` /api/v1/instructionhours/{id}.{_format} ###

_Delete a InstructionHours entity._

#### Requirements ####

**id**

**_format**

  - Requirement: xml|json|html


## /api/v1/instructorgroups ##

### `GET` /api/v1/instructorgroups.{_format} ###

_Get all InstructorGroup._

Get all InstructorGroup.

#### Requirements ####

**_format**

  - Requirement: xml|json|html

#### Filters ####

offset:

  * Requirement: \d+
  * Description: Offset from which to start listing notes.

limit:

  * Requirement: \d+
  * Description: How many notes to return.
  * Default: 20

order_by:

  * Requirement: 
  * Description: Order by fields. Must be an array ie. &order_by[name]=ASC&order_by[description]=DESC

filters:

  * Requirement: 
  * Description: Filter by fields. Must be an array ie. &filters[id]=3

#### Response ####

id:

  * type: integer

school:

  * type: string
  * description: original annotation: ORM\Column(name="school_id", type="integer")

learnerGroups[]:

  * type: array of strings

ilmSessions[]:

  * type: array of strings

users[]:

  * type: array of strings

offerings[]:

  * type: array of strings


### `POST` /api/v1/instructorgroups.{_format} ###

_Create a InstructorGroup._

Create a InstructorGroup.

#### Requirements ####

**_format**

  - Requirement: xml|json|html

#### Parameters ####

ilios_corebundle_instructorgroup_form_type:

  * type: object (InstructorGroupType)
  * required: true

ilios_corebundle_instructorgroup_form_type[title]:

  * type: string
  * required: true

ilios_corebundle_instructorgroup_form_type[school]:

  * type: choice
  * required: false

ilios_corebundle_instructorgroup_form_type[groups]:

  * type: choice
  * required: false

ilios_corebundle_instructorgroup_form_type[ilmSessionFacets]:

  * type: choice
  * required: false

ilios_corebundle_instructorgroup_form_type[users]:

  * type: choice
  * required: false

ilios_corebundle_instructorgroup_form_type[offerings]:

  * type: choice
  * required: false

#### Response ####

id:

  * type: integer

school:

  * type: string
  * description: original annotation: ORM\Column(name="school_id", type="integer")

learnerGroups[]:

  * type: array of strings

ilmSessions[]:

  * type: array of strings

users[]:

  * type: array of strings

offerings[]:

  * type: array of strings


## /api/v1/instructorgroups/{id} ##

### `PATCH` /api/v1/instructorgroups/{id}.{_format} ###

_Partial Update to a InstructorGroup._

Partial Update to a InstructorGroup.

#### Requirements ####

**id**

  - Type: integer
  - Description: InstructorGroup identifier.
**_format**

  - Requirement: xml|json|html

#### Parameters ####

ilios_corebundle_instructorgroup_form_type:

  * type: object (InstructorGroupType)
  * required: true

ilios_corebundle_instructorgroup_form_type[title]:

  * type: string
  * required: true

ilios_corebundle_instructorgroup_form_type[school]:

  * type: choice
  * required: false

ilios_corebundle_instructorgroup_form_type[groups]:

  * type: choice
  * required: false

ilios_corebundle_instructorgroup_form_type[ilmSessionFacets]:

  * type: choice
  * required: false

ilios_corebundle_instructorgroup_form_type[users]:

  * type: choice
  * required: false

ilios_corebundle_instructorgroup_form_type[offerings]:

  * type: choice
  * required: false

#### Response ####

id:

  * type: integer

school:

  * type: string
  * description: original annotation: ORM\Column(name="school_id", type="integer")

learnerGroups[]:

  * type: array of strings

ilmSessions[]:

  * type: array of strings

users[]:

  * type: array of strings

offerings[]:

  * type: array of strings


### `GET` /api/v1/instructorgroups/{id}.{_format} ###

_Get a InstructorGroup._

#### Requirements ####

**id**

**_format**

  - Requirement: xml|json|html

#### Response ####

id:

  * type: integer

school:

  * type: string
  * description: original annotation: ORM\Column(name="school_id", type="integer")

learnerGroups[]:

  * type: array of strings

ilmSessions[]:

  * type: array of strings

users[]:

  * type: array of strings

offerings[]:

  * type: array of strings


### `PUT` /api/v1/instructorgroups/{id}.{_format} ###

_Update a InstructorGroup entity._

#### Requirements ####

**_format**

  - Requirement: xml|json|html
**id**


#### Parameters ####

ilios_corebundle_instructorgroup_form_type:

  * type: object (InstructorGroupType)
  * required: true

ilios_corebundle_instructorgroup_form_type[title]:

  * type: string
  * required: true

ilios_corebundle_instructorgroup_form_type[school]:

  * type: choice
  * required: false

ilios_corebundle_instructorgroup_form_type[groups]:

  * type: choice
  * required: false

ilios_corebundle_instructorgroup_form_type[ilmSessionFacets]:

  * type: choice
  * required: false

ilios_corebundle_instructorgroup_form_type[users]:

  * type: choice
  * required: false

ilios_corebundle_instructorgroup_form_type[offerings]:

  * type: choice
  * required: false

#### Response ####

id:

  * type: integer

school:

  * type: string
  * description: original annotation: ORM\Column(name="school_id", type="integer")

learnerGroups[]:

  * type: array of strings

ilmSessions[]:

  * type: array of strings

users[]:

  * type: array of strings

offerings[]:

  * type: array of strings


### `DELETE` /api/v1/instructorgroups/{id}.{_format} ###

_Delete a InstructorGroup entity._

#### Requirements ####

**id**

**_format**

  - Requirement: xml|json|html


## /api/v1/learnergroups ##

### `GET` /api/v1/learnergroups.{_format} ###

_Get all LearnerGroup._

Get all LearnerGroup.

#### Requirements ####

**_format**

  - Requirement: xml|json|html

#### Filters ####

offset:

  * Requirement: \d+
  * Description: Offset from which to start listing notes.

limit:

  * Requirement: \d+
  * Description: How many notes to return.
  * Default: 20

order_by:

  * Requirement: 
  * Description: Order by fields. Must be an array ie. &order_by[name]=ASC&order_by[description]=DESC

filters:

  * Requirement: 
  * Description: Filter by fields. Must be an array ie. &filters[id]=3

#### Response ####

id:

  * type: integer

title:

  * type: string

location:

  * type: string

cohort:

  * type: string

parent:

  * type: string

children[]:

  * type: array of strings

ilmSessions[]:

  * type: array of strings

offerings[]:

  * type: array of strings

instructors:

  * type: string

instructorGroups[]:

  * type: array of strings

users[]:

  * type: array of strings

instructorUsers[]:

  * type: array of strings


### `POST` /api/v1/learnergroups.{_format} ###

_Create a LearnerGroup._

Create a LearnerGroup.

#### Requirements ####

**_format**

  - Requirement: xml|json|html

#### Parameters ####

ilios_corebundle_learnergroup_form_type:

  * type: object (LearnerGroupType)
  * required: true

ilios_corebundle_learnergroup_form_type[title]:

  * type: string
  * required: true

ilios_corebundle_learnergroup_form_type[location]:

  * type: string
  * required: false

ilios_corebundle_learnergroup_form_type[instructors]:

  * type: string
  * required: false

ilios_corebundle_learnergroup_form_type[cohort]:

  * type: choice
  * required: false

ilios_corebundle_learnergroup_form_type[parent]:

  * type: choice
  * required: false

ilios_corebundle_learnergroup_form_type[ilmSessions]:

  * type: choice
  * required: false

ilios_corebundle_learnergroup_form_type[offerings]:

  * type: choice
  * required: false

ilios_corebundle_learnergroup_form_type[instructorGroups]:

  * type: choice
  * required: false

ilios_corebundle_learnergroup_form_type[users]:

  * type: choice
  * required: false

ilios_corebundle_learnergroup_form_type[instructorUsers]:

  * type: choice
  * required: false

#### Response ####

id:

  * type: integer

title:

  * type: string

location:

  * type: string

cohort:

  * type: string

parent:

  * type: string

children[]:

  * type: array of strings

ilmSessions[]:

  * type: array of strings

offerings[]:

  * type: array of strings

instructors:

  * type: string

instructorGroups[]:

  * type: array of strings

users[]:

  * type: array of strings

instructorUsers[]:

  * type: array of strings


## /api/v1/learnergroups/{id} ##

### `PATCH` /api/v1/learnergroups/{id}.{_format} ###

_Partial Update to a LearnerGroup._

Partial Update to a LearnerGroup.

#### Requirements ####

**id**

  - Type: integer
  - Description: LearnerGroup identifier.
**_format**

  - Requirement: xml|json|html

#### Parameters ####

ilios_corebundle_learnergroup_form_type:

  * type: object (LearnerGroupType)
  * required: true

ilios_corebundle_learnergroup_form_type[title]:

  * type: string
  * required: true

ilios_corebundle_learnergroup_form_type[location]:

  * type: string
  * required: false

ilios_corebundle_learnergroup_form_type[instructors]:

  * type: string
  * required: false

ilios_corebundle_learnergroup_form_type[cohort]:

  * type: choice
  * required: false

ilios_corebundle_learnergroup_form_type[parent]:

  * type: choice
  * required: false

ilios_corebundle_learnergroup_form_type[ilmSessions]:

  * type: choice
  * required: false

ilios_corebundle_learnergroup_form_type[offerings]:

  * type: choice
  * required: false

ilios_corebundle_learnergroup_form_type[instructorGroups]:

  * type: choice
  * required: false

ilios_corebundle_learnergroup_form_type[users]:

  * type: choice
  * required: false

ilios_corebundle_learnergroup_form_type[instructorUsers]:

  * type: choice
  * required: false

#### Response ####

id:

  * type: integer

title:

  * type: string

location:

  * type: string

cohort:

  * type: string

parent:

  * type: string

children[]:

  * type: array of strings

ilmSessions[]:

  * type: array of strings

offerings[]:

  * type: array of strings

instructors:

  * type: string

instructorGroups[]:

  * type: array of strings

users[]:

  * type: array of strings

instructorUsers[]:

  * type: array of strings


### `GET` /api/v1/learnergroups/{id}.{_format} ###

_Get a LearnerGroup._

#### Requirements ####

**id**

**_format**

  - Requirement: xml|json|html

#### Response ####

id:

  * type: integer

title:

  * type: string

location:

  * type: string

cohort:

  * type: string

parent:

  * type: string

children[]:

  * type: array of strings

ilmSessions[]:

  * type: array of strings

offerings[]:

  * type: array of strings

instructors:

  * type: string

instructorGroups[]:

  * type: array of strings

users[]:

  * type: array of strings

instructorUsers[]:

  * type: array of strings


### `PUT` /api/v1/learnergroups/{id}.{_format} ###

_Update a LearnerGroup entity._

#### Requirements ####

**_format**

  - Requirement: xml|json|html
**id**


#### Parameters ####

ilios_corebundle_learnergroup_form_type:

  * type: object (LearnerGroupType)
  * required: true

ilios_corebundle_learnergroup_form_type[title]:

  * type: string
  * required: true

ilios_corebundle_learnergroup_form_type[location]:

  * type: string
  * required: false

ilios_corebundle_learnergroup_form_type[instructors]:

  * type: string
  * required: false

ilios_corebundle_learnergroup_form_type[cohort]:

  * type: choice
  * required: false

ilios_corebundle_learnergroup_form_type[parent]:

  * type: choice
  * required: false

ilios_corebundle_learnergroup_form_type[ilmSessions]:

  * type: choice
  * required: false

ilios_corebundle_learnergroup_form_type[offerings]:

  * type: choice
  * required: false

ilios_corebundle_learnergroup_form_type[instructorGroups]:

  * type: choice
  * required: false

ilios_corebundle_learnergroup_form_type[users]:

  * type: choice
  * required: false

ilios_corebundle_learnergroup_form_type[instructorUsers]:

  * type: choice
  * required: false

#### Response ####

id:

  * type: integer

title:

  * type: string

location:

  * type: string

cohort:

  * type: string

parent:

  * type: string

children[]:

  * type: array of strings

ilmSessions[]:

  * type: array of strings

offerings[]:

  * type: array of strings

instructors:

  * type: string

instructorGroups[]:

  * type: array of strings

users[]:

  * type: array of strings

instructorUsers[]:

  * type: array of strings


### `DELETE` /api/v1/learnergroups/{id}.{_format} ###

_Delete a LearnerGroup entity._

#### Requirements ####

**id**

**_format**

  - Requirement: xml|json|html


## /api/v1/learningmaterials ##

### `GET` /api/v1/learningmaterials.{_format} ###

_Get all LearningMaterial._

Get all LearningMaterial.

#### Requirements ####

**_format**

  - Requirement: xml|json|html

#### Filters ####

offset:

  * Requirement: \d+
  * Description: Offset from which to start listing notes.

limit:

  * Requirement: \d+
  * Description: How many notes to return.
  * Default: 20

order_by:

  * Requirement: 
  * Description: Order by fields. Must be an array ie. &order_by[name]=ASC&order_by[description]=DESC

filters:

  * Requirement: 
  * Description: Filter by fields. Must be an array ie. &filters[id]=3

#### Response ####

id:

  * type: integer

title:

  * type: string

description:

  * type: string

uploadDate:

  * type: object (datetime)

originalAuthor:

  * type: string
  * description: renamed Asset Creator

token:

  * type: string

userRole:

  * type: string

status:

  * type: string

owningUser:

  * type: string

courseLearningMaterials[]:

  * type: array of strings


### `POST` /api/v1/learningmaterials.{_format} ###

_Create a LearningMaterial._

Create a LearningMaterial.

#### Requirements ####

**_format**

  - Requirement: xml|json|html

#### Parameters ####

ilios_corebundle_learningmaterial_form_type:

  * type: object (LearningMaterialType)
  * required: true

ilios_corebundle_learningmaterial_form_type[title]:

  * type: string
  * required: true

ilios_corebundle_learningmaterial_form_type[description]:

  * type: string
  * required: true

ilios_corebundle_learningmaterial_form_type[uploadDate]:

  * type: datetime
  * required: true

ilios_corebundle_learningmaterial_form_type[originalAuthor]:

  * type: string
  * required: false

ilios_corebundle_learningmaterial_form_type[token]:

  * type: string
  * required: false

ilios_corebundle_learningmaterial_form_type[userRole]:

  * type: choice
  * required: false

ilios_corebundle_learningmaterial_form_type[status]:

  * type: choice
  * required: false

ilios_corebundle_learningmaterial_form_type[owningUser]:

  * type: choice
  * required: false

#### Response ####

id:

  * type: integer

title:

  * type: string

description:

  * type: string

uploadDate:

  * type: object (datetime)

originalAuthor:

  * type: string
  * description: renamed Asset Creator

token:

  * type: string

userRole:

  * type: string

status:

  * type: string

owningUser:

  * type: string

courseLearningMaterials[]:

  * type: array of strings


## /api/v1/learningmaterials/{id} ##

### `PATCH` /api/v1/learningmaterials/{id}.{_format} ###

_Partial Update to a LearningMaterial._

Partial Update to a LearningMaterial.

#### Requirements ####

**id**

  - Type: integer
  - Description: LearningMaterial identifier.
**_format**

  - Requirement: xml|json|html

#### Parameters ####

ilios_corebundle_learningmaterial_form_type:

  * type: object (LearningMaterialType)
  * required: true

ilios_corebundle_learningmaterial_form_type[title]:

  * type: string
  * required: true

ilios_corebundle_learningmaterial_form_type[description]:

  * type: string
  * required: true

ilios_corebundle_learningmaterial_form_type[uploadDate]:

  * type: datetime
  * required: true

ilios_corebundle_learningmaterial_form_type[originalAuthor]:

  * type: string
  * required: false

ilios_corebundle_learningmaterial_form_type[token]:

  * type: string
  * required: false

ilios_corebundle_learningmaterial_form_type[userRole]:

  * type: choice
  * required: false

ilios_corebundle_learningmaterial_form_type[status]:

  * type: choice
  * required: false

ilios_corebundle_learningmaterial_form_type[owningUser]:

  * type: choice
  * required: false

#### Response ####

id:

  * type: integer

title:

  * type: string

description:

  * type: string

uploadDate:

  * type: object (datetime)

originalAuthor:

  * type: string
  * description: renamed Asset Creator

token:

  * type: string

userRole:

  * type: string

status:

  * type: string

owningUser:

  * type: string

courseLearningMaterials[]:

  * type: array of strings


### `GET` /api/v1/learningmaterials/{id}.{_format} ###

_Get a LearningMaterial._

#### Requirements ####

**id**

**_format**

  - Requirement: xml|json|html

#### Response ####

id:

  * type: integer

title:

  * type: string

description:

  * type: string

uploadDate:

  * type: object (datetime)

originalAuthor:

  * type: string
  * description: renamed Asset Creator

token:

  * type: string

userRole:

  * type: string

status:

  * type: string

owningUser:

  * type: string

courseLearningMaterials[]:

  * type: array of strings


### `PUT` /api/v1/learningmaterials/{id}.{_format} ###

_Update a LearningMaterial entity._

#### Requirements ####

**_format**

  - Requirement: xml|json|html
**id**


#### Parameters ####

ilios_corebundle_learningmaterial_form_type:

  * type: object (LearningMaterialType)
  * required: true

ilios_corebundle_learningmaterial_form_type[title]:

  * type: string
  * required: true

ilios_corebundle_learningmaterial_form_type[description]:

  * type: string
  * required: true

ilios_corebundle_learningmaterial_form_type[uploadDate]:

  * type: datetime
  * required: true

ilios_corebundle_learningmaterial_form_type[originalAuthor]:

  * type: string
  * required: false

ilios_corebundle_learningmaterial_form_type[token]:

  * type: string
  * required: false

ilios_corebundle_learningmaterial_form_type[userRole]:

  * type: choice
  * required: false

ilios_corebundle_learningmaterial_form_type[status]:

  * type: choice
  * required: false

ilios_corebundle_learningmaterial_form_type[owningUser]:

  * type: choice
  * required: false

#### Response ####

id:

  * type: integer

title:

  * type: string

description:

  * type: string

uploadDate:

  * type: object (datetime)

originalAuthor:

  * type: string
  * description: renamed Asset Creator

token:

  * type: string

userRole:

  * type: string

status:

  * type: string

owningUser:

  * type: string

courseLearningMaterials[]:

  * type: array of strings


### `DELETE` /api/v1/learningmaterials/{id}.{_format} ###

_Delete a LearningMaterial entity._

#### Requirements ####

**id**

**_format**

  - Requirement: xml|json|html


## /api/v1/learningmaterialstatuses ##

### `GET` /api/v1/learningmaterialstatuses.{_format} ###

_Get all LearningMaterialStatus._

Get all LearningMaterialStatus.

#### Requirements ####

**_format**

  - Requirement: xml|json|html

#### Filters ####

offset:

  * Requirement: \d+
  * Description: Offset from which to start listing notes.

limit:

  * Requirement: \d+
  * Description: How many notes to return.
  * Default: 20

order_by:

  * Requirement: 
  * Description: Order by fields. Must be an array ie. &order_by[name]=ASC&order_by[description]=DESC

filters:

  * Requirement: 
  * Description: Filter by fields. Must be an array ie. &filters[id]=3

#### Response ####

id:

  * type: integer

title:

  * type: string

learningMaterials[]:

  * type: array of strings


### `POST` /api/v1/learningmaterialstatuses.{_format} ###

_Create a LearningMaterialStatus._

Create a LearningMaterialStatus.

#### Requirements ####

**_format**

  - Requirement: xml|json|html

#### Parameters ####

ilios_corebundle_learningmaterialstatus_form_type:

  * type: object (LearningMaterialStatusType)
  * required: true

ilios_corebundle_learningmaterialstatus_form_type[title]:

  * type: string
  * required: true

#### Response ####

id:

  * type: integer

title:

  * type: string

learningMaterials[]:

  * type: array of strings


## /api/v1/learningmaterialstatuses/{id} ##

### `GET` /api/v1/learningmaterialstatuses/{id}.{_format} ###

_Get a LearningMaterialStatus._

#### Requirements ####

**id**

**_format**

  - Requirement: xml|json|html

#### Response ####

id:

  * type: integer

title:

  * type: string

learningMaterials[]:

  * type: array of strings


### `PATCH` /api/v1/learningmaterialstatuses/{id}.{_format} ###

_Partial Update to a LearningMaterialStatus._

Partial Update to a LearningMaterialStatus.

#### Requirements ####

**id**

  - Type: integer
  - Description: LearningMaterialStatus identifier.
**_format**

  - Requirement: xml|json|html

#### Parameters ####

ilios_corebundle_learningmaterialstatus_form_type:

  * type: object (LearningMaterialStatusType)
  * required: true

ilios_corebundle_learningmaterialstatus_form_type[title]:

  * type: string
  * required: true

#### Response ####

id:

  * type: integer

title:

  * type: string

learningMaterials[]:

  * type: array of strings


### `PUT` /api/v1/learningmaterialstatuses/{id}.{_format} ###

_Update a LearningMaterialStatus entity._

#### Requirements ####

**_format**

  - Requirement: xml|json|html
**id**


#### Parameters ####

ilios_corebundle_learningmaterialstatus_form_type:

  * type: object (LearningMaterialStatusType)
  * required: true

ilios_corebundle_learningmaterialstatus_form_type[title]:

  * type: string
  * required: true

#### Response ####

id:

  * type: integer

title:

  * type: string

learningMaterials[]:

  * type: array of strings


### `DELETE` /api/v1/learningmaterialstatuses/{id}.{_format} ###

_Delete a LearningMaterialStatus entity._

#### Requirements ####

**id**

**_format**

  - Requirement: xml|json|html


## /api/v1/learningmaterialuserroles ##

### `GET` /api/v1/learningmaterialuserroles.{_format} ###

_Get all LearningMaterialUserRole._

Get all LearningMaterialUserRole.

#### Requirements ####

**_format**

  - Requirement: xml|json|html

#### Filters ####

offset:

  * Requirement: \d+
  * Description: Offset from which to start listing notes.

limit:

  * Requirement: \d+
  * Description: How many notes to return.
  * Default: 20

order_by:

  * Requirement: 
  * Description: Order by fields. Must be an array ie. &order_by[name]=ASC&order_by[description]=DESC

filters:

  * Requirement: 
  * Description: Filter by fields. Must be an array ie. &filters[id]=3

#### Response ####

id:

  * type: integer

title:

  * type: string

learningMaterials[]:

  * type: array of strings


### `POST` /api/v1/learningmaterialuserroles.{_format} ###

_Create a LearningMaterialUserRole._

Create a LearningMaterialUserRole.

#### Requirements ####

**_format**

  - Requirement: xml|json|html

#### Parameters ####

ilios_corebundle_learningmaterialuserrole_form_type:

  * type: object (LearningMaterialUserRoleType)
  * required: true

ilios_corebundle_learningmaterialuserrole_form_type[title]:

  * type: string
  * required: true

#### Response ####

id:

  * type: integer

title:

  * type: string

learningMaterials[]:

  * type: array of strings


## /api/v1/learningmaterialuserroles/{id} ##

### `PATCH` /api/v1/learningmaterialuserroles/{id}.{_format} ###

_Partial Update to a LearningMaterialUserRole._

Partial Update to a LearningMaterialUserRole.

#### Requirements ####

**id**

  - Type: integer
  - Description: LearningMaterialUserRole identifier.
**_format**

  - Requirement: xml|json|html

#### Parameters ####

ilios_corebundle_learningmaterialuserrole_form_type:

  * type: object (LearningMaterialUserRoleType)
  * required: true

ilios_corebundle_learningmaterialuserrole_form_type[title]:

  * type: string
  * required: true

#### Response ####

id:

  * type: integer

title:

  * type: string

learningMaterials[]:

  * type: array of strings


### `GET` /api/v1/learningmaterialuserroles/{id}.{_format} ###

_Get a LearningMaterialUserRole._

#### Requirements ####

**id**

**_format**

  - Requirement: xml|json|html

#### Response ####

id:

  * type: integer

title:

  * type: string

learningMaterials[]:

  * type: array of strings


### `PUT` /api/v1/learningmaterialuserroles/{id}.{_format} ###

_Update a LearningMaterialUserRole entity._

#### Requirements ####

**_format**

  - Requirement: xml|json|html
**id**


#### Parameters ####

ilios_corebundle_learningmaterialuserrole_form_type:

  * type: object (LearningMaterialUserRoleType)
  * required: true

ilios_corebundle_learningmaterialuserrole_form_type[title]:

  * type: string
  * required: true

#### Response ####

id:

  * type: integer

title:

  * type: string

learningMaterials[]:

  * type: array of strings


### `DELETE` /api/v1/learningmaterialuserroles/{id}.{_format} ###

_Delete a LearningMaterialUserRole entity._

#### Requirements ####

**id**

**_format**

  - Requirement: xml|json|html


## /api/v1/meshconcepts ##

### `GET` /api/v1/meshconcepts.{_format} ###

_Get all MeshConcept._

Get all MeshConcept.

#### Requirements ####

**_format**

  - Requirement: xml|json|html

#### Filters ####

offset:

  * Requirement: \d+
  * Description: Offset from which to start listing notes.

limit:

  * Requirement: \d+
  * Description: How many notes to return.
  * Default: 20

order_by:

  * Requirement: 
  * Description: Order by fields. Must be an array ie. &order_by[name]=ASC&order_by[description]=DESC

filters:

  * Requirement: 
  * Description: Filter by fields. Must be an array ie. &filters[id]=3

#### Response ####

id:

  * type: string

descriptors[]:

  * type: array of strings


### `POST` /api/v1/meshconcepts.{_format} ###

_Create a MeshConcept._

Create a MeshConcept.

#### Requirements ####

**_format**

  - Requirement: xml|json|html

#### Parameters ####

ilios_corebundle_meshconcept_form_type:

  * type: object (MeshConceptType)
  * required: true

ilios_corebundle_meshconcept_form_type[meshConceptUid]:

  * type: string
  * required: false

ilios_corebundle_meshconcept_form_type[name]:

  * type: string
  * required: true

ilios_corebundle_meshconcept_form_type[umlsUid]:

  * type: string
  * required: true

ilios_corebundle_meshconcept_form_type[preferred]:

  * type: boolean
  * required: true

ilios_corebundle_meshconcept_form_type[scopeNote]:

  * type: string
  * required: false

ilios_corebundle_meshconcept_form_type[casn1Name]:

  * type: string
  * required: false

ilios_corebundle_meshconcept_form_type[registryNumber]:

  * type: string
  * required: false

ilios_corebundle_meshconcept_form_type[createdAt]:

  * type: datetime
  * required: true

ilios_corebundle_meshconcept_form_type[updatedAt]:

  * type: datetime
  * required: true

ilios_corebundle_meshconcept_form_type[meshTerms]:

  * type: choice
  * required: false

ilios_corebundle_meshconcept_form_type[descriptors]:

  * type: choice
  * required: false

#### Response ####

id:

  * type: string

descriptors[]:

  * type: array of strings


## /api/v1/meshconcepts/{id} ##

### `PATCH` /api/v1/meshconcepts/{id}.{_format} ###

_Partial Update to a MeshConcept._

Partial Update to a MeshConcept.

#### Requirements ####

**id**

  - Requirement: \w+
  - Type: string
  - Description: MeshConcept identifier.
**_format**

  - Requirement: xml|json|html

#### Parameters ####

ilios_corebundle_meshconcept_form_type:

  * type: object (MeshConceptType)
  * required: true

ilios_corebundle_meshconcept_form_type[meshConceptUid]:

  * type: string
  * required: false

ilios_corebundle_meshconcept_form_type[name]:

  * type: string
  * required: true

ilios_corebundle_meshconcept_form_type[umlsUid]:

  * type: string
  * required: true

ilios_corebundle_meshconcept_form_type[preferred]:

  * type: boolean
  * required: true

ilios_corebundle_meshconcept_form_type[scopeNote]:

  * type: string
  * required: false

ilios_corebundle_meshconcept_form_type[casn1Name]:

  * type: string
  * required: false

ilios_corebundle_meshconcept_form_type[registryNumber]:

  * type: string
  * required: false

ilios_corebundle_meshconcept_form_type[createdAt]:

  * type: datetime
  * required: true

ilios_corebundle_meshconcept_form_type[updatedAt]:

  * type: datetime
  * required: true

ilios_corebundle_meshconcept_form_type[meshTerms]:

  * type: choice
  * required: false

ilios_corebundle_meshconcept_form_type[descriptors]:

  * type: choice
  * required: false

#### Response ####

id:

  * type: string

descriptors[]:

  * type: array of strings


### `GET` /api/v1/meshconcepts/{id}.{_format} ###

_Get a MeshConcept._

#### Requirements ####

**id**

  - Requirement: \w+
**_format**

  - Requirement: xml|json|html

#### Response ####

id:

  * type: string

descriptors[]:

  * type: array of strings


### `PUT` /api/v1/meshconcepts/{id}.{_format} ###

_Update a MeshConcept entity._

#### Requirements ####

**_format**

  - Requirement: xml|json|html
**id**


#### Parameters ####

ilios_corebundle_meshconcept_form_type:

  * type: object (MeshConceptType)
  * required: true

ilios_corebundle_meshconcept_form_type[meshConceptUid]:

  * type: string
  * required: false

ilios_corebundle_meshconcept_form_type[name]:

  * type: string
  * required: true

ilios_corebundle_meshconcept_form_type[umlsUid]:

  * type: string
  * required: true

ilios_corebundle_meshconcept_form_type[preferred]:

  * type: boolean
  * required: true

ilios_corebundle_meshconcept_form_type[scopeNote]:

  * type: string
  * required: false

ilios_corebundle_meshconcept_form_type[casn1Name]:

  * type: string
  * required: false

ilios_corebundle_meshconcept_form_type[registryNumber]:

  * type: string
  * required: false

ilios_corebundle_meshconcept_form_type[createdAt]:

  * type: datetime
  * required: true

ilios_corebundle_meshconcept_form_type[updatedAt]:

  * type: datetime
  * required: true

ilios_corebundle_meshconcept_form_type[meshTerms]:

  * type: choice
  * required: false

ilios_corebundle_meshconcept_form_type[descriptors]:

  * type: choice
  * required: false

#### Response ####

id:

  * type: string

descriptors[]:

  * type: array of strings


### `DELETE` /api/v1/meshconcepts/{id}.{_format} ###

_Delete a MeshConcept entity._

#### Requirements ####

**id**

  - Requirement: \w+
**_format**

  - Requirement: xml|json|html


## /api/v1/meshdescriptors ##

### `GET` /api/v1/meshdescriptors.{_format} ###

_Get all MeshDescriptor._

Get all MeshDescriptor.

#### Requirements ####

**_format**

  - Requirement: xml|json|html

#### Filters ####

offset:

  * Requirement: \d+
  * Description: Offset from which to start listing notes.

limit:

  * Requirement: \d+
  * Description: How many notes to return.
  * Default: 20

order_by:

  * Requirement: 
  * Description: Order by fields. Must be an array ie. &order_by[name]=ASC&order_by[description]=DESC

filters:

  * Requirement: 
  * Description: Filter by fields. Must be an array ie. &filters[id]=3

#### Response ####

id:

  * type: string

name:

  * type: string

annotation:

  * type: string

createdAt:

  * type: object (datetime)

updatedAt:

  * type: object (datetime)

courses[]:

  * type: array of strings

objectives[]:

  * type: array of strings

sessions[]:

  * type: array of strings

concepts[]:

  * type: array of strings

qualifiers[]:

  * type: array of strings

sessionLearningMaterials[]:

  * type: array of strings

courseLearningMaterials[]:

  * type: array of strings

previousIndexing:

  * type: string


### `POST` /api/v1/meshdescriptors.{_format} ###

_Create a MeshDescriptor._

Create a MeshDescriptor.

#### Requirements ####

**_format**

  - Requirement: xml|json|html

#### Parameters ####

ilios_corebundle_meshdescriptor_form_type:

  * type: object (MeshDescriptorType)
  * required: true

ilios_corebundle_meshdescriptor_form_type[id]:

  * type: string
  * required: true

ilios_corebundle_meshdescriptor_form_type[name]:

  * type: string
  * required: true

ilios_corebundle_meshdescriptor_form_type[annotation]:

  * type: string
  * required: false

ilios_corebundle_meshdescriptor_form_type[createdAt]:

  * type: datetime
  * required: true

ilios_corebundle_meshdescriptor_form_type[updatedAt]:

  * type: datetime
  * required: true

ilios_corebundle_meshdescriptor_form_type[courses]:

  * type: choice
  * required: false

ilios_corebundle_meshdescriptor_form_type[objectives]:

  * type: choice
  * required: false

ilios_corebundle_meshdescriptor_form_type[sessions]:

  * type: choice
  * required: false

ilios_corebundle_meshdescriptor_form_type[concepts]:

  * type: choice
  * required: false

ilios_corebundle_meshdescriptor_form_type[qualifiers]:

  * type: choice
  * required: false

ilios_corebundle_meshdescriptor_form_type[sessionLearningMaterials]:

  * type: choice
  * required: false

ilios_corebundle_meshdescriptor_form_type[courseLearningMaterials]:

  * type: choice
  * required: false

ilios_corebundle_meshdescriptor_form_type[previousIndexing]:

  * type: choice
  * required: false

#### Response ####

id:

  * type: string

name:

  * type: string

annotation:

  * type: string

createdAt:

  * type: object (datetime)

updatedAt:

  * type: object (datetime)

courses[]:

  * type: array of strings

objectives[]:

  * type: array of strings

sessions[]:

  * type: array of strings

concepts[]:

  * type: array of strings

qualifiers[]:

  * type: array of strings

sessionLearningMaterials[]:

  * type: array of strings

courseLearningMaterials[]:

  * type: array of strings

previousIndexing:

  * type: string


## /api/v1/meshdescriptors/{id} ##

### `PATCH` /api/v1/meshdescriptors/{id}.{_format} ###

_Partial Update to a MeshDescriptor._

Partial Update to a MeshDescriptor.

#### Requirements ####

**id**

  - Requirement: \w+
  - Type: string
  - Description: MeshDescriptor identifier.
**_format**

  - Requirement: xml|json|html

#### Parameters ####

ilios_corebundle_meshdescriptor_form_type:

  * type: object (MeshDescriptorType)
  * required: true

ilios_corebundle_meshdescriptor_form_type[id]:

  * type: string
  * required: true

ilios_corebundle_meshdescriptor_form_type[name]:

  * type: string
  * required: true

ilios_corebundle_meshdescriptor_form_type[annotation]:

  * type: string
  * required: false

ilios_corebundle_meshdescriptor_form_type[createdAt]:

  * type: datetime
  * required: true

ilios_corebundle_meshdescriptor_form_type[updatedAt]:

  * type: datetime
  * required: true

ilios_corebundle_meshdescriptor_form_type[courses]:

  * type: choice
  * required: false

ilios_corebundle_meshdescriptor_form_type[objectives]:

  * type: choice
  * required: false

ilios_corebundle_meshdescriptor_form_type[sessions]:

  * type: choice
  * required: false

ilios_corebundle_meshdescriptor_form_type[concepts]:

  * type: choice
  * required: false

ilios_corebundle_meshdescriptor_form_type[qualifiers]:

  * type: choice
  * required: false

ilios_corebundle_meshdescriptor_form_type[sessionLearningMaterials]:

  * type: choice
  * required: false

ilios_corebundle_meshdescriptor_form_type[courseLearningMaterials]:

  * type: choice
  * required: false

ilios_corebundle_meshdescriptor_form_type[previousIndexing]:

  * type: choice
  * required: false

#### Response ####

id:

  * type: string

name:

  * type: string

annotation:

  * type: string

createdAt:

  * type: object (datetime)

updatedAt:

  * type: object (datetime)

courses[]:

  * type: array of strings

objectives[]:

  * type: array of strings

sessions[]:

  * type: array of strings

concepts[]:

  * type: array of strings

qualifiers[]:

  * type: array of strings

sessionLearningMaterials[]:

  * type: array of strings

courseLearningMaterials[]:

  * type: array of strings

previousIndexing:

  * type: string


### `GET` /api/v1/meshdescriptors/{id}.{_format} ###

_Get a MeshDescriptor._

#### Requirements ####

**id**

  - Requirement: \w+
**_format**

  - Requirement: xml|json|html

#### Response ####

id:

  * type: string

name:

  * type: string

annotation:

  * type: string

createdAt:

  * type: object (datetime)

updatedAt:

  * type: object (datetime)

courses[]:

  * type: array of strings

objectives[]:

  * type: array of strings

sessions[]:

  * type: array of strings

concepts[]:

  * type: array of strings

qualifiers[]:

  * type: array of strings

sessionLearningMaterials[]:

  * type: array of strings

courseLearningMaterials[]:

  * type: array of strings

previousIndexing:

  * type: string


### `PUT` /api/v1/meshdescriptors/{id}.{_format} ###

_Update a MeshDescriptor entity._

#### Requirements ####

**_format**

  - Requirement: xml|json|html
**id**


#### Parameters ####

ilios_corebundle_meshdescriptor_form_type:

  * type: object (MeshDescriptorType)
  * required: true

ilios_corebundle_meshdescriptor_form_type[id]:

  * type: string
  * required: true

ilios_corebundle_meshdescriptor_form_type[name]:

  * type: string
  * required: true

ilios_corebundle_meshdescriptor_form_type[annotation]:

  * type: string
  * required: false

ilios_corebundle_meshdescriptor_form_type[createdAt]:

  * type: datetime
  * required: true

ilios_corebundle_meshdescriptor_form_type[updatedAt]:

  * type: datetime
  * required: true

ilios_corebundle_meshdescriptor_form_type[courses]:

  * type: choice
  * required: false

ilios_corebundle_meshdescriptor_form_type[objectives]:

  * type: choice
  * required: false

ilios_corebundle_meshdescriptor_form_type[sessions]:

  * type: choice
  * required: false

ilios_corebundle_meshdescriptor_form_type[concepts]:

  * type: choice
  * required: false

ilios_corebundle_meshdescriptor_form_type[qualifiers]:

  * type: choice
  * required: false

ilios_corebundle_meshdescriptor_form_type[sessionLearningMaterials]:

  * type: choice
  * required: false

ilios_corebundle_meshdescriptor_form_type[courseLearningMaterials]:

  * type: choice
  * required: false

ilios_corebundle_meshdescriptor_form_type[previousIndexing]:

  * type: choice
  * required: false

#### Response ####

id:

  * type: string

name:

  * type: string

annotation:

  * type: string

createdAt:

  * type: object (datetime)

updatedAt:

  * type: object (datetime)

courses[]:

  * type: array of strings

objectives[]:

  * type: array of strings

sessions[]:

  * type: array of strings

concepts[]:

  * type: array of strings

qualifiers[]:

  * type: array of strings

sessionLearningMaterials[]:

  * type: array of strings

courseLearningMaterials[]:

  * type: array of strings

previousIndexing:

  * type: string


### `DELETE` /api/v1/meshdescriptors/{id}.{_format} ###

_Delete a MeshDescriptor entity._

#### Requirements ####

**id**

  - Requirement: \w+
**_format**

  - Requirement: xml|json|html


## /api/v1/meshpreviousindexings ##

### `GET` /api/v1/meshpreviousindexings.{_format} ###

_Get all MeshPreviousIndexing._

Get all MeshPreviousIndexing.

#### Requirements ####

**_format**

  - Requirement: xml|json|html

#### Filters ####

offset:

  * Requirement: \d+
  * Description: Offset from which to start listing notes.

limit:

  * Requirement: \d+
  * Description: How many notes to return.
  * Default: 20

order_by:

  * Requirement: 
  * Description: Order by fields. Must be an array ie. &order_by[name]=ASC&order_by[description]=DESC

filters:

  * Requirement: 
  * Description: Filter by fields. Must be an array ie. &filters[id]=3

#### Response ####

descriptor:

  * type: string


### `POST` /api/v1/meshpreviousindexings.{_format} ###

_Create a MeshPreviousIndexing._

Create a MeshPreviousIndexing.

#### Requirements ####

**_format**

  - Requirement: xml|json|html

#### Parameters ####

ilios_corebundle_meshpreviousindexing_form_type:

  * type: object (MeshPreviousIndexingType)
  * required: true

ilios_corebundle_meshpreviousindexing_form_type[previousIndexing]:

  * type: string
  * required: true

ilios_corebundle_meshpreviousindexing_form_type[descriptor]:

  * type: choice
  * required: false

#### Response ####

descriptor:

  * type: string


## /api/v1/meshpreviousindexings/{id} ##

### `PATCH` /api/v1/meshpreviousindexings/{id}.{_format} ###

_Partial Update to a MeshPreviousIndexing._

Partial Update to a MeshPreviousIndexing.

#### Requirements ####

**descriptor**

  - Description: MeshPreviousIndexing identifier.
**_format**

  - Requirement: xml|json|html
**id**


#### Parameters ####

ilios_corebundle_meshpreviousindexing_form_type:

  * type: object (MeshPreviousIndexingType)
  * required: true

ilios_corebundle_meshpreviousindexing_form_type[previousIndexing]:

  * type: string
  * required: true

ilios_corebundle_meshpreviousindexing_form_type[descriptor]:

  * type: choice
  * required: false

#### Response ####

descriptor:

  * type: string


### `GET` /api/v1/meshpreviousindexings/{id}.{_format} ###

_Get a MeshPreviousIndexing._

#### Requirements ####

**descriptor**

  - Description: MeshPreviousIndexing identifier.
**_format**

  - Requirement: xml|json|html
**id**


#### Response ####

descriptor:

  * type: string


### `PUT` /api/v1/meshpreviousindexings/{id}.{_format} ###

_Update a MeshPreviousIndexing entity._

#### Requirements ####

**_format**

  - Requirement: xml|json|html
**id**


#### Parameters ####

ilios_corebundle_meshpreviousindexing_form_type:

  * type: object (MeshPreviousIndexingType)
  * required: true

ilios_corebundle_meshpreviousindexing_form_type[previousIndexing]:

  * type: string
  * required: true

ilios_corebundle_meshpreviousindexing_form_type[descriptor]:

  * type: choice
  * required: false

#### Response ####

descriptor:

  * type: string


### `DELETE` /api/v1/meshpreviousindexings/{id}.{_format} ###

_Delete a MeshPreviousIndexing entity._

#### Requirements ####

**descriptor**

  - Description: MeshPreviousIndexing identifier
**_format**

  - Requirement: xml|json|html
**id**



## /api/v1/meshqualifiers ##

### `GET` /api/v1/meshqualifiers.{_format} ###

_Get all MeshQualifier._

Get all MeshQualifier.

#### Requirements ####

**_format**

  - Requirement: xml|json|html

#### Filters ####

offset:

  * Requirement: \d+
  * Description: Offset from which to start listing notes.

limit:

  * Requirement: \d+
  * Description: How many notes to return.
  * Default: 20

order_by:

  * Requirement: 
  * Description: Order by fields. Must be an array ie. &order_by[name]=ASC&order_by[description]=DESC

filters:

  * Requirement: 
  * Description: Filter by fields. Must be an array ie. &filters[id]=3

#### Response ####

id:

  * type: string

descriptors[]:

  * type: array of strings


### `POST` /api/v1/meshqualifiers.{_format} ###

_Create a MeshQualifier._

Create a MeshQualifier.

#### Requirements ####

**_format**

  - Requirement: xml|json|html

#### Parameters ####

ilios_corebundle_meshqualifier_form_type:

  * type: object (MeshQualifierType)
  * required: true

ilios_corebundle_meshqualifier_form_type[name]:

  * type: string
  * required: true

ilios_corebundle_meshqualifier_form_type[meshQualifierUid]:

  * type: string
  * required: false

ilios_corebundle_meshqualifier_form_type[createdAt]:

  * type: datetime
  * required: true

ilios_corebundle_meshqualifier_form_type[updatedAt]:

  * type: datetime
  * required: true

ilios_corebundle_meshqualifier_form_type[descriptors]:

  * type: choice
  * required: false

#### Response ####

id:

  * type: string

descriptors[]:

  * type: array of strings


## /api/v1/meshqualifiers/{id} ##

### `GET` /api/v1/meshqualifiers/{id}.{_format} ###

_Get a MeshQualifier._

#### Requirements ####

**id**

  - Requirement: \w+
**_format**

  - Requirement: xml|json|html

#### Response ####

id:

  * type: string

descriptors[]:

  * type: array of strings


### `PATCH` /api/v1/meshqualifiers/{id}.{_format} ###

_Partial Update to a MeshQualifier._

Partial Update to a MeshQualifier.

#### Requirements ####

**id**

  - Requirement: \w+
  - Type: string
  - Description: MeshQualifier identifier.
**_format**

  - Requirement: xml|json|html

#### Parameters ####

ilios_corebundle_meshqualifier_form_type:

  * type: object (MeshQualifierType)
  * required: true

ilios_corebundle_meshqualifier_form_type[name]:

  * type: string
  * required: true

ilios_corebundle_meshqualifier_form_type[meshQualifierUid]:

  * type: string
  * required: false

ilios_corebundle_meshqualifier_form_type[createdAt]:

  * type: datetime
  * required: true

ilios_corebundle_meshqualifier_form_type[updatedAt]:

  * type: datetime
  * required: true

ilios_corebundle_meshqualifier_form_type[descriptors]:

  * type: choice
  * required: false

#### Response ####

id:

  * type: string

descriptors[]:

  * type: array of strings


### `PUT` /api/v1/meshqualifiers/{id}.{_format} ###

_Update a MeshQualifier entity._

#### Requirements ####

**_format**

  - Requirement: xml|json|html
**id**


#### Parameters ####

ilios_corebundle_meshqualifier_form_type:

  * type: object (MeshQualifierType)
  * required: true

ilios_corebundle_meshqualifier_form_type[name]:

  * type: string
  * required: true

ilios_corebundle_meshqualifier_form_type[meshQualifierUid]:

  * type: string
  * required: false

ilios_corebundle_meshqualifier_form_type[createdAt]:

  * type: datetime
  * required: true

ilios_corebundle_meshqualifier_form_type[updatedAt]:

  * type: datetime
  * required: true

ilios_corebundle_meshqualifier_form_type[descriptors]:

  * type: choice
  * required: false

#### Response ####

id:

  * type: string

descriptors[]:

  * type: array of strings


### `DELETE` /api/v1/meshqualifiers/{id}.{_format} ###

_Delete a MeshQualifier entity._

#### Requirements ####

**id**

  - Requirement: \w+
**_format**

  - Requirement: xml|json|html


## /api/v1/meshsemantictypes ##

### `GET` /api/v1/meshsemantictypes.{_format} ###

_Get all MeshSemanticType._

Get all MeshSemanticType.

#### Requirements ####

**_format**

  - Requirement: xml|json|html

#### Filters ####

offset:

  * Requirement: \d+
  * Description: Offset from which to start listing notes.

limit:

  * Requirement: \d+
  * Description: How many notes to return.
  * Default: 20

order_by:

  * Requirement: 
  * Description: Order by fields. Must be an array ie. &order_by[name]=ASC&order_by[description]=DESC

filters:

  * Requirement: 
  * Description: Filter by fields. Must be an array ie. &filters[id]=3

#### Response ####

id:

  * type: string


### `POST` /api/v1/meshsemantictypes.{_format} ###

_Create a MeshSemanticType._

Create a MeshSemanticType.

#### Requirements ####

**_format**

  - Requirement: xml|json|html

#### Parameters ####

ilios_corebundle_meshsemantictype_form_type:

  * type: object (MeshSemanticTypeType)
  * required: true

ilios_corebundle_meshsemantictype_form_type[meshSemanticTypeUid]:

  * type: string
  * required: false

ilios_corebundle_meshsemantictype_form_type[name]:

  * type: string
  * required: true

ilios_corebundle_meshsemantictype_form_type[createdAt]:

  * type: datetime
  * required: true

ilios_corebundle_meshsemantictype_form_type[updatedAt]:

  * type: datetime
  * required: true

#### Response ####

id:

  * type: string


## /api/v1/meshsemantictypes/{id} ##

### `PATCH` /api/v1/meshsemantictypes/{id}.{_format} ###

_Partial Update to a MeshSemanticType._

Partial Update to a MeshSemanticType.

#### Requirements ####

**id**

  - Requirement: \w+
  - Type: string
  - Description: MeshSemanticType identifier.
**_format**

  - Requirement: xml|json|html

#### Parameters ####

ilios_corebundle_meshsemantictype_form_type:

  * type: object (MeshSemanticTypeType)
  * required: true

ilios_corebundle_meshsemantictype_form_type[meshSemanticTypeUid]:

  * type: string
  * required: false

ilios_corebundle_meshsemantictype_form_type[name]:

  * type: string
  * required: true

ilios_corebundle_meshsemantictype_form_type[createdAt]:

  * type: datetime
  * required: true

ilios_corebundle_meshsemantictype_form_type[updatedAt]:

  * type: datetime
  * required: true

#### Response ####

id:

  * type: string


### `GET` /api/v1/meshsemantictypes/{id}.{_format} ###

_Get a MeshSemanticType._

#### Requirements ####

**id**

  - Requirement: \w+
**_format**

  - Requirement: xml|json|html

#### Response ####

id:

  * type: string


### `PUT` /api/v1/meshsemantictypes/{id}.{_format} ###

_Update a MeshSemanticType entity._

#### Requirements ####

**_format**

  - Requirement: xml|json|html
**id**


#### Parameters ####

ilios_corebundle_meshsemantictype_form_type:

  * type: object (MeshSemanticTypeType)
  * required: true

ilios_corebundle_meshsemantictype_form_type[meshSemanticTypeUid]:

  * type: string
  * required: false

ilios_corebundle_meshsemantictype_form_type[name]:

  * type: string
  * required: true

ilios_corebundle_meshsemantictype_form_type[createdAt]:

  * type: datetime
  * required: true

ilios_corebundle_meshsemantictype_form_type[updatedAt]:

  * type: datetime
  * required: true

#### Response ####

id:

  * type: string


### `DELETE` /api/v1/meshsemantictypes/{id}.{_format} ###

_Delete a MeshSemanticType entity._

#### Requirements ####

**id**

  - Requirement: \w+
**_format**

  - Requirement: xml|json|html


## /api/v1/meshterms ##

### `GET` /api/v1/meshterms.{_format} ###

_Get all MeshTerm._

Get all MeshTerm.

#### Requirements ####

**_format**

  - Requirement: xml|json|html

#### Filters ####

offset:

  * Requirement: \d+
  * Description: Offset from which to start listing notes.

limit:

  * Requirement: \d+
  * Description: How many notes to return.
  * Default: 20

order_by:

  * Requirement: 
  * Description: Order by fields. Must be an array ie. &order_by[name]=ASC&order_by[description]=DESC

filters:

  * Requirement: 
  * Description: Filter by fields. Must be an array ie. &filters[id]=3

#### Response ####

id:

  * type: string

name:

  * type: string


### `POST` /api/v1/meshterms.{_format} ###

_Create a MeshTerm._

Create a MeshTerm.

#### Requirements ####

**_format**

  - Requirement: xml|json|html

#### Parameters ####

ilios_corebundle_meshterm_form_type:

  * type: object (MeshTermType)
  * required: true

ilios_corebundle_meshterm_form_type[meshTermUid]:

  * type: string
  * required: false

ilios_corebundle_meshterm_form_type[name]:

  * type: string
  * required: true

ilios_corebundle_meshterm_form_type[lexicalTag]:

  * type: string
  * required: false

ilios_corebundle_meshterm_form_type[conceptPreferred]:

  * type: boolean
  * required: false

ilios_corebundle_meshterm_form_type[recordPreferred]:

  * type: boolean
  * required: false

ilios_corebundle_meshterm_form_type[permuted]:

  * type: boolean
  * required: false

ilios_corebundle_meshterm_form_type[print]:

  * type: boolean
  * required: false

ilios_corebundle_meshterm_form_type[createdAt]:

  * type: datetime
  * required: true

ilios_corebundle_meshterm_form_type[updatedAt]:

  * type: datetime
  * required: true

ilios_corebundle_meshterm_form_type[meshConcepts]:

  * type: choice
  * required: false

#### Response ####

id:

  * type: string

name:

  * type: string


## /api/v1/meshterms/{id} ##

### `GET` /api/v1/meshterms/{id}.{_format} ###

_Get a MeshTerm._

#### Requirements ####

**meshTermUid**

  - Requirement: \w+
  - Type: string
  - Description: MeshTerm identifier.
**_format**

  - Requirement: xml|json|html
**id**


#### Response ####

id:

  * type: string

name:

  * type: string


### `PATCH` /api/v1/meshterms/{id}.{_format} ###

_Partial Update to a MeshTerm._

Partial Update to a MeshTerm.

#### Requirements ####

**meshTermUid**

  - Requirement: \w+
  - Type: string
  - Description: MeshTerm identifier.
**_format**

  - Requirement: xml|json|html
**id**


#### Parameters ####

ilios_corebundle_meshterm_form_type:

  * type: object (MeshTermType)
  * required: true

ilios_corebundle_meshterm_form_type[meshTermUid]:

  * type: string
  * required: false

ilios_corebundle_meshterm_form_type[name]:

  * type: string
  * required: true

ilios_corebundle_meshterm_form_type[lexicalTag]:

  * type: string
  * required: false

ilios_corebundle_meshterm_form_type[conceptPreferred]:

  * type: boolean
  * required: false

ilios_corebundle_meshterm_form_type[recordPreferred]:

  * type: boolean
  * required: false

ilios_corebundle_meshterm_form_type[permuted]:

  * type: boolean
  * required: false

ilios_corebundle_meshterm_form_type[print]:

  * type: boolean
  * required: false

ilios_corebundle_meshterm_form_type[createdAt]:

  * type: datetime
  * required: true

ilios_corebundle_meshterm_form_type[updatedAt]:

  * type: datetime
  * required: true

ilios_corebundle_meshterm_form_type[meshConcepts]:

  * type: choice
  * required: false

#### Response ####

id:

  * type: string

name:

  * type: string


### `PUT` /api/v1/meshterms/{id}.{_format} ###

_Update a MeshTerm entity._

#### Requirements ####

**_format**

  - Requirement: xml|json|html
**id**


#### Parameters ####

ilios_corebundle_meshterm_form_type:

  * type: object (MeshTermType)
  * required: true

ilios_corebundle_meshterm_form_type[meshTermUid]:

  * type: string
  * required: false

ilios_corebundle_meshterm_form_type[name]:

  * type: string
  * required: true

ilios_corebundle_meshterm_form_type[lexicalTag]:

  * type: string
  * required: false

ilios_corebundle_meshterm_form_type[conceptPreferred]:

  * type: boolean
  * required: false

ilios_corebundle_meshterm_form_type[recordPreferred]:

  * type: boolean
  * required: false

ilios_corebundle_meshterm_form_type[permuted]:

  * type: boolean
  * required: false

ilios_corebundle_meshterm_form_type[print]:

  * type: boolean
  * required: false

ilios_corebundle_meshterm_form_type[createdAt]:

  * type: datetime
  * required: true

ilios_corebundle_meshterm_form_type[updatedAt]:

  * type: datetime
  * required: true

ilios_corebundle_meshterm_form_type[meshConcepts]:

  * type: choice
  * required: false

#### Response ####

id:

  * type: string

name:

  * type: string


### `DELETE` /api/v1/meshterms/{id}.{_format} ###

_Delete a MeshTerm entity._

#### Requirements ####

**meshTermUid**

  - Requirement: \w+
  - Type: string
  - Description: MeshTerm identifier
**_format**

  - Requirement: xml|json|html
**id**



## /api/v1/meshuserselections ##

### `GET` /api/v1/meshuserselections.{_format} ###

_Get all MeshUserSelection._

Get all MeshUserSelection.

#### Requirements ####

**_format**

  - Requirement: xml|json|html

#### Filters ####

offset:

  * Requirement: \d+
  * Description: Offset from which to start listing notes.

limit:

  * Requirement: \d+
  * Description: How many notes to return.
  * Default: 20

order_by:

  * Requirement: 
  * Description: Order by fields. Must be an array ie. &order_by[name]=ASC&order_by[description]=DESC

filters:

  * Requirement: 
  * Description: Filter by fields. Must be an array ie. &filters[id]=3

#### Response ####

id:

  * type: integer

meshDescriptor:

  * type: string


### `POST` /api/v1/meshuserselections.{_format} ###

_Create a MeshUserSelection._

Create a MeshUserSelection.

#### Requirements ####

**_format**

  - Requirement: xml|json|html

#### Parameters ####

ilios_corebundle_meshuserselection_form_type:

  * type: object (MeshUserSelectionType)
  * required: true

ilios_corebundle_meshuserselection_form_type[searchPhrase]:

  * type: string
  * required: false

ilios_corebundle_meshuserselection_form_type[meshDescriptor]:

  * type: choice
  * required: false

#### Response ####

id:

  * type: integer

meshDescriptor:

  * type: string


## /api/v1/meshuserselections/{id} ##

### `GET` /api/v1/meshuserselections/{id}.{_format} ###

_Get a MeshUserSelection._

#### Requirements ####

**id**

**_format**

  - Requirement: xml|json|html

#### Response ####

id:

  * type: integer

meshDescriptor:

  * type: string


### `PATCH` /api/v1/meshuserselections/{id}.{_format} ###

_Partial Update to a MeshUserSelection._

Partial Update to a MeshUserSelection.

#### Requirements ####

**id**

  - Type: integer
  - Description: MeshUserSelection identifier.
**_format**

  - Requirement: xml|json|html

#### Parameters ####

ilios_corebundle_meshuserselection_form_type:

  * type: object (MeshUserSelectionType)
  * required: true

ilios_corebundle_meshuserselection_form_type[searchPhrase]:

  * type: string
  * required: false

ilios_corebundle_meshuserselection_form_type[meshDescriptor]:

  * type: choice
  * required: false

#### Response ####

id:

  * type: integer

meshDescriptor:

  * type: string


### `PUT` /api/v1/meshuserselections/{id}.{_format} ###

_Update a MeshUserSelection entity._

#### Requirements ####

**_format**

  - Requirement: xml|json|html
**id**


#### Parameters ####

ilios_corebundle_meshuserselection_form_type:

  * type: object (MeshUserSelectionType)
  * required: true

ilios_corebundle_meshuserselection_form_type[searchPhrase]:

  * type: string
  * required: false

ilios_corebundle_meshuserselection_form_type[meshDescriptor]:

  * type: choice
  * required: false

#### Response ####

id:

  * type: integer

meshDescriptor:

  * type: string


### `DELETE` /api/v1/meshuserselections/{id}.{_format} ###

_Delete a MeshUserSelection entity._

#### Requirements ####

**id**

**_format**

  - Requirement: xml|json|html


## /api/v1/objectives ##

### `GET` /api/v1/objectives.{_format} ###

_Get all Objective._

Get all Objective.

#### Requirements ####

**_format**

  - Requirement: xml|json|html

#### Filters ####

offset:

  * Requirement: \d+
  * Description: Offset from which to start listing notes.

limit:

  * Requirement: \d+
  * Description: How many notes to return.
  * Default: 20

order_by:

  * Requirement: 
  * Description: Order by fields. Must be an array ie. &order_by[name]=ASC&order_by[description]=DESC

filters:

  * Requirement: 
  * Description: Filter by fields. Must be an array ie. &filters[id]=3

#### Response ####

id:

  * type: integer

title:

  * type: string

competency:

  * type: string

courses[]:

  * type: array of strings

programYears[]:

  * type: array of strings

sessions[]:

  * type: array of strings

parents[]:

  * type: array of strings

children[]:

  * type: array of strings

meshDescriptors[]:

  * type: array of strings


### `POST` /api/v1/objectives.{_format} ###

_Create a Objective._

Create a Objective.

#### Requirements ####

**_format**

  - Requirement: xml|json|html

#### Parameters ####

ilios_corebundle_objective_form_type:

  * type: object (ObjectiveType)
  * required: true

ilios_corebundle_objective_form_type[title]:

  * type: string
  * required: true

ilios_corebundle_objective_form_type[competency]:

  * type: choice
  * required: false

ilios_corebundle_objective_form_type[courses]:

  * type: choice
  * required: false

ilios_corebundle_objective_form_type[programYears]:

  * type: choice
  * required: false

ilios_corebundle_objective_form_type[sessions]:

  * type: choice
  * required: false

ilios_corebundle_objective_form_type[parents]:

  * type: choice
  * required: false

ilios_corebundle_objective_form_type[children]:

  * type: choice
  * required: false

ilios_corebundle_objective_form_type[meshDescriptors]:

  * type: choice
  * required: false

#### Response ####

id:

  * type: integer

title:

  * type: string

competency:

  * type: string

courses[]:

  * type: array of strings

programYears[]:

  * type: array of strings

sessions[]:

  * type: array of strings

parents[]:

  * type: array of strings

children[]:

  * type: array of strings

meshDescriptors[]:

  * type: array of strings


## /api/v1/objectives/{id} ##

### `PATCH` /api/v1/objectives/{id}.{_format} ###

_Partial Update to a Objective._

Partial Update to a Objective.

#### Requirements ####

**id**

  - Type: integer
  - Description: Objective identifier.
**_format**

  - Requirement: xml|json|html

#### Parameters ####

ilios_corebundle_objective_form_type:

  * type: object (ObjectiveType)
  * required: true

ilios_corebundle_objective_form_type[title]:

  * type: string
  * required: true

ilios_corebundle_objective_form_type[competency]:

  * type: choice
  * required: false

ilios_corebundle_objective_form_type[courses]:

  * type: choice
  * required: false

ilios_corebundle_objective_form_type[programYears]:

  * type: choice
  * required: false

ilios_corebundle_objective_form_type[sessions]:

  * type: choice
  * required: false

ilios_corebundle_objective_form_type[parents]:

  * type: choice
  * required: false

ilios_corebundle_objective_form_type[children]:

  * type: choice
  * required: false

ilios_corebundle_objective_form_type[meshDescriptors]:

  * type: choice
  * required: false

#### Response ####

id:

  * type: integer

title:

  * type: string

competency:

  * type: string

courses[]:

  * type: array of strings

programYears[]:

  * type: array of strings

sessions[]:

  * type: array of strings

parents[]:

  * type: array of strings

children[]:

  * type: array of strings

meshDescriptors[]:

  * type: array of strings


### `GET` /api/v1/objectives/{id}.{_format} ###

_Get a Objective._

#### Requirements ####

**id**

**_format**

  - Requirement: xml|json|html

#### Response ####

id:

  * type: integer

title:

  * type: string

competency:

  * type: string

courses[]:

  * type: array of strings

programYears[]:

  * type: array of strings

sessions[]:

  * type: array of strings

parents[]:

  * type: array of strings

children[]:

  * type: array of strings

meshDescriptors[]:

  * type: array of strings


### `PUT` /api/v1/objectives/{id}.{_format} ###

_Update a Objective entity._

#### Requirements ####

**_format**

  - Requirement: xml|json|html
**id**


#### Parameters ####

ilios_corebundle_objective_form_type:

  * type: object (ObjectiveType)
  * required: true

ilios_corebundle_objective_form_type[title]:

  * type: string
  * required: true

ilios_corebundle_objective_form_type[competency]:

  * type: choice
  * required: false

ilios_corebundle_objective_form_type[courses]:

  * type: choice
  * required: false

ilios_corebundle_objective_form_type[programYears]:

  * type: choice
  * required: false

ilios_corebundle_objective_form_type[sessions]:

  * type: choice
  * required: false

ilios_corebundle_objective_form_type[parents]:

  * type: choice
  * required: false

ilios_corebundle_objective_form_type[children]:

  * type: choice
  * required: false

ilios_corebundle_objective_form_type[meshDescriptors]:

  * type: choice
  * required: false

#### Response ####

id:

  * type: integer

title:

  * type: string

competency:

  * type: string

courses[]:

  * type: array of strings

programYears[]:

  * type: array of strings

sessions[]:

  * type: array of strings

parents[]:

  * type: array of strings

children[]:

  * type: array of strings

meshDescriptors[]:

  * type: array of strings


### `DELETE` /api/v1/objectives/{id}.{_format} ###

_Delete a Objective entity._

#### Requirements ####

**id**

**_format**

  - Requirement: xml|json|html


## /api/v1/offerings ##

### `GET` /api/v1/offerings.{_format} ###

_Get all Offering._

Get all Offering.

#### Requirements ####

**_format**

  - Requirement: xml|json|html

#### Filters ####

offset:

  * Requirement: \d+
  * Description: Offset from which to start listing notes.

limit:

  * Requirement: \d+
  * Description: How many notes to return.
  * Default: 20

order_by:

  * Requirement: 
  * Description: Order by fields. Must be an array ie. &order_by[name]=ASC&order_by[description]=DESC

filters:

  * Requirement: 
  * Description: Filter by fields. Must be an array ie. &filters[id]=3

#### Response ####

id:

  * type: integer

room:

  * type: string

startDate:

  * type: object (datetime)

endDate:

  * type: object (datetime)

deleted:

  * type: boolean

lastUpdatedOn:

  * type: object (datetime)

session:

  * type: string

learnerGroups[]:

  * type: array of strings

publishEvent:

  * type: string

instructorGroups[]:

  * type: array of strings

users[]:

  * type: array of strings

recurringEvents[]:

  * type: array of strings


### `POST` /api/v1/offerings.{_format} ###

_Create a Offering._

Create a Offering.

#### Requirements ####

**_format**

  - Requirement: xml|json|html

#### Parameters ####

ilios_corebundle_offering_form_type:

  * type: object (OfferingType)
  * required: true

ilios_corebundle_offering_form_type[room]:

  * type: string
  * required: true

ilios_corebundle_offering_form_type[startDate]:

  * type: datetime
  * required: true

ilios_corebundle_offering_form_type[endDate]:

  * type: datetime
  * required: true

ilios_corebundle_offering_form_type[deleted]:

  * type: boolean
  * required: true

ilios_corebundle_offering_form_type[lastUpdatedOn]:

  * type: datetime
  * required: true

ilios_corebundle_offering_form_type[session]:

  * type: choice
  * required: false

ilios_corebundle_offering_form_type[groups]:

  * type: choice
  * required: false

ilios_corebundle_offering_form_type[publishEvent]:

  * type: choice
  * required: false

ilios_corebundle_offering_form_type[instructorGroups]:

  * type: choice
  * required: false

ilios_corebundle_offering_form_type[users]:

  * type: choice
  * required: false

ilios_corebundle_offering_form_type[recurringEvents]:

  * type: choice
  * required: false

#### Response ####

id:

  * type: integer

room:

  * type: string

startDate:

  * type: object (datetime)

endDate:

  * type: object (datetime)

deleted:

  * type: boolean

lastUpdatedOn:

  * type: object (datetime)

session:

  * type: string

learnerGroups[]:

  * type: array of strings

publishEvent:

  * type: string

instructorGroups[]:

  * type: array of strings

users[]:

  * type: array of strings

recurringEvents[]:

  * type: array of strings


## /api/v1/offerings/{id} ##

### `PATCH` /api/v1/offerings/{id}.{_format} ###

_Partial Update to a Offering._

Partial Update to a Offering.

#### Requirements ####

**id**

  - Type: integer
  - Description: Offering identifier.
**_format**

  - Requirement: xml|json|html

#### Parameters ####

ilios_corebundle_offering_form_type:

  * type: object (OfferingType)
  * required: true

ilios_corebundle_offering_form_type[room]:

  * type: string
  * required: true

ilios_corebundle_offering_form_type[startDate]:

  * type: datetime
  * required: true

ilios_corebundle_offering_form_type[endDate]:

  * type: datetime
  * required: true

ilios_corebundle_offering_form_type[deleted]:

  * type: boolean
  * required: true

ilios_corebundle_offering_form_type[lastUpdatedOn]:

  * type: datetime
  * required: true

ilios_corebundle_offering_form_type[session]:

  * type: choice
  * required: false

ilios_corebundle_offering_form_type[groups]:

  * type: choice
  * required: false

ilios_corebundle_offering_form_type[publishEvent]:

  * type: choice
  * required: false

ilios_corebundle_offering_form_type[instructorGroups]:

  * type: choice
  * required: false

ilios_corebundle_offering_form_type[users]:

  * type: choice
  * required: false

ilios_corebundle_offering_form_type[recurringEvents]:

  * type: choice
  * required: false

#### Response ####

id:

  * type: integer

room:

  * type: string

startDate:

  * type: object (datetime)

endDate:

  * type: object (datetime)

deleted:

  * type: boolean

lastUpdatedOn:

  * type: object (datetime)

session:

  * type: string

learnerGroups[]:

  * type: array of strings

publishEvent:

  * type: string

instructorGroups[]:

  * type: array of strings

users[]:

  * type: array of strings

recurringEvents[]:

  * type: array of strings


### `GET` /api/v1/offerings/{id}.{_format} ###

_Get a Offering._

#### Requirements ####

**id**

**_format**

  - Requirement: xml|json|html

#### Response ####

id:

  * type: integer

room:

  * type: string

startDate:

  * type: object (datetime)

endDate:

  * type: object (datetime)

deleted:

  * type: boolean

lastUpdatedOn:

  * type: object (datetime)

session:

  * type: string

learnerGroups[]:

  * type: array of strings

publishEvent:

  * type: string

instructorGroups[]:

  * type: array of strings

users[]:

  * type: array of strings

recurringEvents[]:

  * type: array of strings


### `PUT` /api/v1/offerings/{id}.{_format} ###

_Update a Offering entity._

#### Requirements ####

**_format**

  - Requirement: xml|json|html
**id**


#### Parameters ####

ilios_corebundle_offering_form_type:

  * type: object (OfferingType)
  * required: true

ilios_corebundle_offering_form_type[room]:

  * type: string
  * required: true

ilios_corebundle_offering_form_type[startDate]:

  * type: datetime
  * required: true

ilios_corebundle_offering_form_type[endDate]:

  * type: datetime
  * required: true

ilios_corebundle_offering_form_type[deleted]:

  * type: boolean
  * required: true

ilios_corebundle_offering_form_type[lastUpdatedOn]:

  * type: datetime
  * required: true

ilios_corebundle_offering_form_type[session]:

  * type: choice
  * required: false

ilios_corebundle_offering_form_type[groups]:

  * type: choice
  * required: false

ilios_corebundle_offering_form_type[publishEvent]:

  * type: choice
  * required: false

ilios_corebundle_offering_form_type[instructorGroups]:

  * type: choice
  * required: false

ilios_corebundle_offering_form_type[users]:

  * type: choice
  * required: false

ilios_corebundle_offering_form_type[recurringEvents]:

  * type: choice
  * required: false

#### Response ####

id:

  * type: integer

room:

  * type: string

startDate:

  * type: object (datetime)

endDate:

  * type: object (datetime)

deleted:

  * type: boolean

lastUpdatedOn:

  * type: object (datetime)

session:

  * type: string

learnerGroups[]:

  * type: array of strings

publishEvent:

  * type: string

instructorGroups[]:

  * type: array of strings

users[]:

  * type: array of strings

recurringEvents[]:

  * type: array of strings


### `DELETE` /api/v1/offerings/{id}.{_format} ###

_Delete a Offering entity._

#### Requirements ####

**id**

**_format**

  - Requirement: xml|json|html


## /api/v1/permissions ##

### `GET` /api/v1/permissions.{_format} ###

_Get all Permission._

Get all Permission.

#### Requirements ####

**_format**

  - Requirement: xml|json|html

#### Filters ####

offset:

  * Requirement: \d+
  * Description: Offset from which to start listing notes.

limit:

  * Requirement: \d+
  * Description: How many notes to return.
  * Default: 20

order_by:

  * Requirement: 
  * Description: Order by fields. Must be an array ie. &order_by[name]=ASC&order_by[description]=DESC

filters:

  * Requirement: 
  * Description: Filter by fields. Must be an array ie. &filters[id]=3

#### Response ####

id:

  * type: integer

user:

  * type: string


### `POST` /api/v1/permissions.{_format} ###

_Create a Permission._

Create a Permission.

#### Requirements ####

**_format**

  - Requirement: xml|json|html

#### Parameters ####

ilios_corebundle_permission_form_type:

  * type: object (PermissionType)
  * required: true

ilios_corebundle_permission_form_type[canRead]:

  * type: boolean
  * required: true

ilios_corebundle_permission_form_type[canWrite]:

  * type: boolean
  * required: true

ilios_corebundle_permission_form_type[tableRowId]:

  * type: integer
  * required: false

ilios_corebundle_permission_form_type[tableName]:

  * type: string
  * required: true

ilios_corebundle_permission_form_type[user]:

  * type: choice
  * required: false

#### Response ####

id:

  * type: integer

user:

  * type: string


## /api/v1/permissions/{id} ##

### `GET` /api/v1/permissions/{id}.{_format} ###

_Get a Permission._

#### Requirements ####

**permissionId**

  - Type: integer
  - Description: Permission identifier.
**_format**

  - Requirement: xml|json|html
**id**


#### Response ####

id:

  * type: integer

user:

  * type: string


### `PATCH` /api/v1/permissions/{id}.{_format} ###

_Partial Update to a Permission._

Partial Update to a Permission.

#### Requirements ####

**permissionId**

  - Type: integer
  - Description: Permission identifier.
**_format**

  - Requirement: xml|json|html
**id**


#### Parameters ####

ilios_corebundle_permission_form_type:

  * type: object (PermissionType)
  * required: true

ilios_corebundle_permission_form_type[canRead]:

  * type: boolean
  * required: true

ilios_corebundle_permission_form_type[canWrite]:

  * type: boolean
  * required: true

ilios_corebundle_permission_form_type[tableRowId]:

  * type: integer
  * required: false

ilios_corebundle_permission_form_type[tableName]:

  * type: string
  * required: true

ilios_corebundle_permission_form_type[user]:

  * type: choice
  * required: false

#### Response ####

id:

  * type: integer

user:

  * type: string


### `PUT` /api/v1/permissions/{id}.{_format} ###

_Update a Permission entity._

#### Requirements ####

**_format**

  - Requirement: xml|json|html
**id**


#### Parameters ####

ilios_corebundle_permission_form_type:

  * type: object (PermissionType)
  * required: true

ilios_corebundle_permission_form_type[canRead]:

  * type: boolean
  * required: true

ilios_corebundle_permission_form_type[canWrite]:

  * type: boolean
  * required: true

ilios_corebundle_permission_form_type[tableRowId]:

  * type: integer
  * required: false

ilios_corebundle_permission_form_type[tableName]:

  * type: string
  * required: true

ilios_corebundle_permission_form_type[user]:

  * type: choice
  * required: false

#### Response ####

id:

  * type: integer

user:

  * type: string


### `DELETE` /api/v1/permissions/{id}.{_format} ###

_Delete a Permission entity._

#### Requirements ####

**permissionId**

  - Type: integer
  - Description: Permission identifier
**_format**

  - Requirement: xml|json|html
**id**



## /api/v1/programs ##

### `GET` /api/v1/programs.{_format} ###

_Get all Program._

Get all Program.

#### Requirements ####

**_format**

  - Requirement: xml|json|html

#### Filters ####

offset:

  * Requirement: \d+
  * Description: Offset from which to start listing notes.

limit:

  * Requirement: \d+
  * Description: How many notes to return.
  * Default: 20

order_by:

  * Requirement: 
  * Description: Order by fields. Must be an array ie. &order_by[name]=ASC&order_by[description]=DESC

filters:

  * Requirement: 
  * Description: Filter by fields. Must be an array ie. &filters[id]=3

#### Response ####

id:

  * type: integer

title:

  * type: string

shortTitle:

  * type: string

duration:

  * type: integer

deleted:

  * type: boolean

publishedAsTbd:

  * type: boolean

publishEvent:

  * type: string

owningSchool:

  * type: string

programYears[]:

  * type: array of strings

curriculumInventoryReports[]:

  * type: array of strings


### `POST` /api/v1/programs.{_format} ###

_Create a Program._

Create a Program.

#### Requirements ####

**_format**

  - Requirement: xml|json|html

#### Parameters ####

ilios_corebundle_program_form_type:

  * type: object (ProgramType)
  * required: true

ilios_corebundle_program_form_type[title]:

  * type: string
  * required: false

ilios_corebundle_program_form_type[shortTitle]:

  * type: string
  * required: true

ilios_corebundle_program_form_type[duration]:

  * type: integer
  * required: true

ilios_corebundle_program_form_type[deleted]:

  * type: boolean
  * required: true

ilios_corebundle_program_form_type[publishedAsTbd]:

  * type: boolean
  * required: true

ilios_corebundle_program_form_type[publishEvent]:

  * type: choice
  * required: false

ilios_corebundle_program_form_type[owningSchool]:

  * type: choice
  * required: false

#### Response ####

id:

  * type: integer

title:

  * type: string

shortTitle:

  * type: string

duration:

  * type: integer

deleted:

  * type: boolean

publishedAsTbd:

  * type: boolean

publishEvent:

  * type: string

owningSchool:

  * type: string

programYears[]:

  * type: array of strings

curriculumInventoryReports[]:

  * type: array of strings


## /api/v1/programs/{id} ##

### `GET` /api/v1/programs/{id}.{_format} ###

_Get a Program._

#### Requirements ####

**id**

**_format**

  - Requirement: xml|json|html

#### Response ####

id:

  * type: integer

title:

  * type: string

shortTitle:

  * type: string

duration:

  * type: integer

deleted:

  * type: boolean

publishedAsTbd:

  * type: boolean

publishEvent:

  * type: string

owningSchool:

  * type: string

programYears[]:

  * type: array of strings

curriculumInventoryReports[]:

  * type: array of strings


### `PATCH` /api/v1/programs/{id}.{_format} ###

_Partial Update to a Program._

Partial Update to a Program.

#### Requirements ####

**id**

  - Type: integer
  - Description: Program identifier.
**_format**

  - Requirement: xml|json|html

#### Parameters ####

ilios_corebundle_program_form_type:

  * type: object (ProgramType)
  * required: true

ilios_corebundle_program_form_type[title]:

  * type: string
  * required: false

ilios_corebundle_program_form_type[shortTitle]:

  * type: string
  * required: true

ilios_corebundle_program_form_type[duration]:

  * type: integer
  * required: true

ilios_corebundle_program_form_type[deleted]:

  * type: boolean
  * required: true

ilios_corebundle_program_form_type[publishedAsTbd]:

  * type: boolean
  * required: true

ilios_corebundle_program_form_type[publishEvent]:

  * type: choice
  * required: false

ilios_corebundle_program_form_type[owningSchool]:

  * type: choice
  * required: false

#### Response ####

id:

  * type: integer

title:

  * type: string

shortTitle:

  * type: string

duration:

  * type: integer

deleted:

  * type: boolean

publishedAsTbd:

  * type: boolean

publishEvent:

  * type: string

owningSchool:

  * type: string

programYears[]:

  * type: array of strings

curriculumInventoryReports[]:

  * type: array of strings


### `PUT` /api/v1/programs/{id}.{_format} ###

_Update a Program entity._

#### Requirements ####

**_format**

  - Requirement: xml|json|html
**id**


#### Parameters ####

ilios_corebundle_program_form_type:

  * type: object (ProgramType)
  * required: true

ilios_corebundle_program_form_type[title]:

  * type: string
  * required: false

ilios_corebundle_program_form_type[shortTitle]:

  * type: string
  * required: true

ilios_corebundle_program_form_type[duration]:

  * type: integer
  * required: true

ilios_corebundle_program_form_type[deleted]:

  * type: boolean
  * required: true

ilios_corebundle_program_form_type[publishedAsTbd]:

  * type: boolean
  * required: true

ilios_corebundle_program_form_type[publishEvent]:

  * type: choice
  * required: false

ilios_corebundle_program_form_type[owningSchool]:

  * type: choice
  * required: false

#### Response ####

id:

  * type: integer

title:

  * type: string

shortTitle:

  * type: string

duration:

  * type: integer

deleted:

  * type: boolean

publishedAsTbd:

  * type: boolean

publishEvent:

  * type: string

owningSchool:

  * type: string

programYears[]:

  * type: array of strings

curriculumInventoryReports[]:

  * type: array of strings


### `DELETE` /api/v1/programs/{id}.{_format} ###

_Delete a Program entity._

#### Requirements ####

**id**

**_format**

  - Requirement: xml|json|html


## /api/v1/programyears ##

### `GET` /api/v1/programyears.{_format} ###

_Get all ProgramYear._

Get all ProgramYear.

#### Requirements ####

**_format**

  - Requirement: xml|json|html

#### Filters ####

offset:

  * Requirement: \d+
  * Description: Offset from which to start listing notes.

limit:

  * Requirement: \d+
  * Description: How many notes to return.
  * Default: 20

order_by:

  * Requirement: 
  * Description: Order by fields. Must be an array ie. &order_by[name]=ASC&order_by[description]=DESC

filters:

  * Requirement: 
  * Description: Filter by fields. Must be an array ie. &filters[id]=3

#### Response ####

id:

  * type: integer

startYear:

  * type: string

deleted:

  * type: boolean

locked:

  * type: boolean

archived:

  * type: boolean

publishedAsTbd:

  * type: boolean

program:

  * type: string

cohort:

  * type: string

directors[]:

  * type: array of strings

competencies[]:

  * type: array of strings

disciplines[]:

  * type: array of strings

objectives[]:

  * type: array of strings

publishEvent:

  * type: string


### `POST` /api/v1/programyears.{_format} ###

_Create a ProgramYear._

Create a ProgramYear.

#### Requirements ####

**_format**

  - Requirement: xml|json|html

#### Parameters ####

ilios_corebundle_programyear_form_type:

  * type: object (ProgramYearType)
  * required: true

ilios_corebundle_programyear_form_type[startYear]:

  * type: integer
  * required: true

ilios_corebundle_programyear_form_type[deleted]:

  * type: boolean
  * required: true

ilios_corebundle_programyear_form_type[locked]:

  * type: boolean
  * required: true

ilios_corebundle_programyear_form_type[archived]:

  * type: boolean
  * required: true

ilios_corebundle_programyear_form_type[publishedAsTbd]:

  * type: boolean
  * required: true

ilios_corebundle_programyear_form_type[program]:

  * type: choice
  * required: false

ilios_corebundle_programyear_form_type[cohort]:

  * type: choice
  * required: false

ilios_corebundle_programyear_form_type[directors]:

  * type: choice
  * required: false

ilios_corebundle_programyear_form_type[competencies]:

  * type: choice
  * required: false

ilios_corebundle_programyear_form_type[disciplines]:

  * type: choice
  * required: false

ilios_corebundle_programyear_form_type[objectives]:

  * type: choice
  * required: false

ilios_corebundle_programyear_form_type[publishEvent]:

  * type: choice
  * required: false

#### Response ####

id:

  * type: integer

startYear:

  * type: string

deleted:

  * type: boolean

locked:

  * type: boolean

archived:

  * type: boolean

publishedAsTbd:

  * type: boolean

program:

  * type: string

cohort:

  * type: string

directors[]:

  * type: array of strings

competencies[]:

  * type: array of strings

disciplines[]:

  * type: array of strings

objectives[]:

  * type: array of strings

publishEvent:

  * type: string


## /api/v1/programyears/{id} ##

### `GET` /api/v1/programyears/{id}.{_format} ###

_Get a ProgramYear._

#### Requirements ####

**id**

**_format**

  - Requirement: xml|json|html

#### Response ####

id:

  * type: integer

startYear:

  * type: string

deleted:

  * type: boolean

locked:

  * type: boolean

archived:

  * type: boolean

publishedAsTbd:

  * type: boolean

program:

  * type: string

cohort:

  * type: string

directors[]:

  * type: array of strings

competencies[]:

  * type: array of strings

disciplines[]:

  * type: array of strings

objectives[]:

  * type: array of strings

publishEvent:

  * type: string


### `PATCH` /api/v1/programyears/{id}.{_format} ###

_Partial Update to a ProgramYear._

Partial Update to a ProgramYear.

#### Requirements ####

**id**

  - Type: integer
  - Description: ProgramYear identifier.
**_format**

  - Requirement: xml|json|html

#### Parameters ####

ilios_corebundle_programyear_form_type:

  * type: object (ProgramYearType)
  * required: true

ilios_corebundle_programyear_form_type[startYear]:

  * type: integer
  * required: true

ilios_corebundle_programyear_form_type[deleted]:

  * type: boolean
  * required: true

ilios_corebundle_programyear_form_type[locked]:

  * type: boolean
  * required: true

ilios_corebundle_programyear_form_type[archived]:

  * type: boolean
  * required: true

ilios_corebundle_programyear_form_type[publishedAsTbd]:

  * type: boolean
  * required: true

ilios_corebundle_programyear_form_type[program]:

  * type: choice
  * required: false

ilios_corebundle_programyear_form_type[cohort]:

  * type: choice
  * required: false

ilios_corebundle_programyear_form_type[directors]:

  * type: choice
  * required: false

ilios_corebundle_programyear_form_type[competencies]:

  * type: choice
  * required: false

ilios_corebundle_programyear_form_type[disciplines]:

  * type: choice
  * required: false

ilios_corebundle_programyear_form_type[objectives]:

  * type: choice
  * required: false

ilios_corebundle_programyear_form_type[publishEvent]:

  * type: choice
  * required: false

#### Response ####

id:

  * type: integer

startYear:

  * type: string

deleted:

  * type: boolean

locked:

  * type: boolean

archived:

  * type: boolean

publishedAsTbd:

  * type: boolean

program:

  * type: string

cohort:

  * type: string

directors[]:

  * type: array of strings

competencies[]:

  * type: array of strings

disciplines[]:

  * type: array of strings

objectives[]:

  * type: array of strings

publishEvent:

  * type: string


### `PUT` /api/v1/programyears/{id}.{_format} ###

_Update a ProgramYear entity._

#### Requirements ####

**_format**

  - Requirement: xml|json|html
**id**


#### Parameters ####

ilios_corebundle_programyear_form_type:

  * type: object (ProgramYearType)
  * required: true

ilios_corebundle_programyear_form_type[startYear]:

  * type: integer
  * required: true

ilios_corebundle_programyear_form_type[deleted]:

  * type: boolean
  * required: true

ilios_corebundle_programyear_form_type[locked]:

  * type: boolean
  * required: true

ilios_corebundle_programyear_form_type[archived]:

  * type: boolean
  * required: true

ilios_corebundle_programyear_form_type[publishedAsTbd]:

  * type: boolean
  * required: true

ilios_corebundle_programyear_form_type[program]:

  * type: choice
  * required: false

ilios_corebundle_programyear_form_type[cohort]:

  * type: choice
  * required: false

ilios_corebundle_programyear_form_type[directors]:

  * type: choice
  * required: false

ilios_corebundle_programyear_form_type[competencies]:

  * type: choice
  * required: false

ilios_corebundle_programyear_form_type[disciplines]:

  * type: choice
  * required: false

ilios_corebundle_programyear_form_type[objectives]:

  * type: choice
  * required: false

ilios_corebundle_programyear_form_type[publishEvent]:

  * type: choice
  * required: false

#### Response ####

id:

  * type: integer

startYear:

  * type: string

deleted:

  * type: boolean

locked:

  * type: boolean

archived:

  * type: boolean

publishedAsTbd:

  * type: boolean

program:

  * type: string

cohort:

  * type: string

directors[]:

  * type: array of strings

competencies[]:

  * type: array of strings

disciplines[]:

  * type: array of strings

objectives[]:

  * type: array of strings

publishEvent:

  * type: string


### `DELETE` /api/v1/programyears/{id}.{_format} ###

_Delete a ProgramYear entity._

#### Requirements ####

**id**

**_format**

  - Requirement: xml|json|html


## /api/v1/programyearstewards ##

### `GET` /api/v1/programyearstewards.{_format} ###

_Get all ProgramYearSteward._

Get all ProgramYearSteward.

#### Requirements ####

**_format**

  - Requirement: xml|json|html

#### Filters ####

offset:

  * Requirement: \d+
  * Description: Offset from which to start listing notes.

limit:

  * Requirement: \d+
  * Description: How many notes to return.
  * Default: 20

order_by:

  * Requirement: 
  * Description: Order by fields. Must be an array ie. &order_by[name]=ASC&order_by[description]=DESC

filters:

  * Requirement: 
  * Description: Filter by fields. Must be an array ie. &filters[id]=3

#### Response ####

id:

  * type: integer

department:

  * type: string

programYear:

  * type: string

school:

  * type: string


### `POST` /api/v1/programyearstewards.{_format} ###

_Create a ProgramYearSteward._

Create a ProgramYearSteward.

#### Requirements ####

**_format**

  - Requirement: xml|json|html

#### Parameters ####

ilios_corebundle_programyearsteward_form_type:

  * type: object (ProgramYearStewardType)
  * required: true

ilios_corebundle_programyearsteward_form_type[department]:

  * type: choice
  * required: false

ilios_corebundle_programyearsteward_form_type[programYear]:

  * type: choice
  * required: false

ilios_corebundle_programyearsteward_form_type[school]:

  * type: choice
  * required: false

#### Response ####

id:

  * type: integer

department:

  * type: string

programYear:

  * type: string

school:

  * type: string


## /api/v1/programyearstewards/{id} ##

### `GET` /api/v1/programyearstewards/{id}.{_format} ###

_Get a ProgramYearSteward._

#### Requirements ####

**id**

**_format**

  - Requirement: xml|json|html

#### Response ####

id:

  * type: integer

department:

  * type: string

programYear:

  * type: string

school:

  * type: string


### `PATCH` /api/v1/programyearstewards/{id}.{_format} ###

_Partial Update to a ProgramYearSteward._

Partial Update to a ProgramYearSteward.

#### Requirements ####

**id**

  - Type: integer
  - Description: ProgramYearSteward identifier.
**_format**

  - Requirement: xml|json|html

#### Parameters ####

ilios_corebundle_programyearsteward_form_type:

  * type: object (ProgramYearStewardType)
  * required: true

ilios_corebundle_programyearsteward_form_type[department]:

  * type: choice
  * required: false

ilios_corebundle_programyearsteward_form_type[programYear]:

  * type: choice
  * required: false

ilios_corebundle_programyearsteward_form_type[school]:

  * type: choice
  * required: false

#### Response ####

id:

  * type: integer

department:

  * type: string

programYear:

  * type: string

school:

  * type: string


### `PUT` /api/v1/programyearstewards/{id}.{_format} ###

_Update a ProgramYearSteward entity._

#### Requirements ####

**_format**

  - Requirement: xml|json|html
**id**


#### Parameters ####

ilios_corebundle_programyearsteward_form_type:

  * type: object (ProgramYearStewardType)
  * required: true

ilios_corebundle_programyearsteward_form_type[department]:

  * type: choice
  * required: false

ilios_corebundle_programyearsteward_form_type[programYear]:

  * type: choice
  * required: false

ilios_corebundle_programyearsteward_form_type[school]:

  * type: choice
  * required: false

#### Response ####

id:

  * type: integer

department:

  * type: string

programYear:

  * type: string

school:

  * type: string


### `DELETE` /api/v1/programyearstewards/{id}.{_format} ###

_Delete a ProgramYearSteward entity._

#### Requirements ####

**id**

**_format**

  - Requirement: xml|json|html


## /api/v1/publishevents ##

### `GET` /api/v1/publishevents.{_format} ###

_Get all PublishEvent._

Get all PublishEvent.

#### Requirements ####

**_format**

  - Requirement: xml|json|html

#### Filters ####

offset:

  * Requirement: \d+
  * Description: Offset from which to start listing notes.

limit:

  * Requirement: \d+
  * Description: How many notes to return.
  * Default: 20

order_by:

  * Requirement: 
  * Description: Order by fields. Must be an array ie. &order_by[name]=ASC&order_by[description]=DESC

filters:

  * Requirement: 
  * Description: Filter by fields. Must be an array ie. &filters[id]=3

#### Response ####

id:

  * type: integer

administrator:

  * type: string

sessions[]:

  * type: array of strings

courses[]:

  * type: array of strings


### `POST` /api/v1/publishevents.{_format} ###

_Create a PublishEvent._

Create a PublishEvent.

#### Requirements ####

**_format**

  - Requirement: xml|json|html

#### Parameters ####

ilios_corebundle_publishevent_form_type:

  * type: object (PublishEventType)
  * required: true

ilios_corebundle_publishevent_form_type[machineIp]:

  * type: string
  * required: true

ilios_corebundle_publishevent_form_type[timeStamp]:

  * type: datetime
  * required: true

ilios_corebundle_publishevent_form_type[tableName]:

  * type: string
  * required: true

ilios_corebundle_publishevent_form_type[tableRowId]:

  * type: integer
  * required: true

ilios_corebundle_publishevent_form_type[administrator]:

  * type: choice
  * required: false

#### Response ####

id:

  * type: integer

administrator:

  * type: string

sessions[]:

  * type: array of strings

courses[]:

  * type: array of strings


## /api/v1/publishevents/{id} ##

### `PATCH` /api/v1/publishevents/{id}.{_format} ###

_Partial Update to a PublishEvent._

Partial Update to a PublishEvent.

#### Requirements ####

**id**

  - Type: integer
  - Description: PublishEvent identifier.
**_format**

  - Requirement: xml|json|html

#### Parameters ####

ilios_corebundle_publishevent_form_type:

  * type: object (PublishEventType)
  * required: true

ilios_corebundle_publishevent_form_type[machineIp]:

  * type: string
  * required: true

ilios_corebundle_publishevent_form_type[timeStamp]:

  * type: datetime
  * required: true

ilios_corebundle_publishevent_form_type[tableName]:

  * type: string
  * required: true

ilios_corebundle_publishevent_form_type[tableRowId]:

  * type: integer
  * required: true

ilios_corebundle_publishevent_form_type[administrator]:

  * type: choice
  * required: false

#### Response ####

id:

  * type: integer

administrator:

  * type: string

sessions[]:

  * type: array of strings

courses[]:

  * type: array of strings


### `GET` /api/v1/publishevents/{id}.{_format} ###

_Get a PublishEvent._

#### Requirements ####

**id**

**_format**

  - Requirement: xml|json|html

#### Response ####

id:

  * type: integer

administrator:

  * type: string

sessions[]:

  * type: array of strings

courses[]:

  * type: array of strings


### `PUT` /api/v1/publishevents/{id}.{_format} ###

_Update a PublishEvent entity._

#### Requirements ####

**_format**

  - Requirement: xml|json|html
**id**


#### Parameters ####

ilios_corebundle_publishevent_form_type:

  * type: object (PublishEventType)
  * required: true

ilios_corebundle_publishevent_form_type[machineIp]:

  * type: string
  * required: true

ilios_corebundle_publishevent_form_type[timeStamp]:

  * type: datetime
  * required: true

ilios_corebundle_publishevent_form_type[tableName]:

  * type: string
  * required: true

ilios_corebundle_publishevent_form_type[tableRowId]:

  * type: integer
  * required: true

ilios_corebundle_publishevent_form_type[administrator]:

  * type: choice
  * required: false

#### Response ####

id:

  * type: integer

administrator:

  * type: string

sessions[]:

  * type: array of strings

courses[]:

  * type: array of strings


### `DELETE` /api/v1/publishevents/{id}.{_format} ###

_Delete a PublishEvent entity._

#### Requirements ####

**id**

**_format**

  - Requirement: xml|json|html


## /api/v1/recurringevents ##

### `GET` /api/v1/recurringevents.{_format} ###

_Get all RecurringEvent._

Get all RecurringEvent.

#### Requirements ####

**_format**

  - Requirement: xml|json|html

#### Filters ####

offset:

  * Requirement: \d+
  * Description: Offset from which to start listing notes.

limit:

  * Requirement: \d+
  * Description: How many notes to return.
  * Default: 20

order_by:

  * Requirement: 
  * Description: Order by fields. Must be an array ie. &order_by[name]=ASC&order_by[description]=DESC

filters:

  * Requirement: 
  * Description: Filter by fields. Must be an array ie. &filters[id]=3

#### Response ####

id:

  * type: integer

previousRecurringEvent:

  * type: string

nextRecurringEvent:

  * type: string

offerings[]:

  * type: array of strings


### `POST` /api/v1/recurringevents.{_format} ###

_Create a RecurringEvent._

Create a RecurringEvent.

#### Requirements ####

**_format**

  - Requirement: xml|json|html

#### Parameters ####

ilios_corebundle_recurringevent_form_type:

  * type: object (RecurringEventType)
  * required: true

ilios_corebundle_recurringevent_form_type[onSunday]:

  * type: boolean
  * required: true

ilios_corebundle_recurringevent_form_type[onMonday]:

  * type: boolean
  * required: true

ilios_corebundle_recurringevent_form_type[onTuesday]:

  * type: boolean
  * required: true

ilios_corebundle_recurringevent_form_type[onWednesday]:

  * type: boolean
  * required: true

ilios_corebundle_recurringevent_form_type[onThursday]:

  * type: boolean
  * required: true

ilios_corebundle_recurringevent_form_type[onFriday]:

  * type: boolean
  * required: true

ilios_corebundle_recurringevent_form_type[onSaturday]:

  * type: boolean
  * required: true

ilios_corebundle_recurringevent_form_type[endDate]:

  * type: datetime
  * required: true

ilios_corebundle_recurringevent_form_type[repetitionCount]:

  * type: integer
  * required: false

ilios_corebundle_recurringevent_form_type[previousRecurringEvent]:

  * type: choice
  * required: false

ilios_corebundle_recurringevent_form_type[nextRecurringEvent]:

  * type: choice
  * required: false

ilios_corebundle_recurringevent_form_type[offerings]:

  * type: choice
  * required: false

#### Response ####

id:

  * type: integer

previousRecurringEvent:

  * type: string

nextRecurringEvent:

  * type: string

offerings[]:

  * type: array of strings


## /api/v1/recurringevents/{id} ##

### `GET` /api/v1/recurringevents/{id}.{_format} ###

_Get a RecurringEvent._

#### Requirements ####

**id**

**_format**

  - Requirement: xml|json|html

#### Response ####

id:

  * type: integer

previousRecurringEvent:

  * type: string

nextRecurringEvent:

  * type: string

offerings[]:

  * type: array of strings


### `PATCH` /api/v1/recurringevents/{id}.{_format} ###

_Partial Update to a RecurringEvent._

Partial Update to a RecurringEvent.

#### Requirements ####

**id**

  - Type: integer
  - Description: RecurringEvent identifier.
**_format**

  - Requirement: xml|json|html

#### Parameters ####

ilios_corebundle_recurringevent_form_type:

  * type: object (RecurringEventType)
  * required: true

ilios_corebundle_recurringevent_form_type[onSunday]:

  * type: boolean
  * required: true

ilios_corebundle_recurringevent_form_type[onMonday]:

  * type: boolean
  * required: true

ilios_corebundle_recurringevent_form_type[onTuesday]:

  * type: boolean
  * required: true

ilios_corebundle_recurringevent_form_type[onWednesday]:

  * type: boolean
  * required: true

ilios_corebundle_recurringevent_form_type[onThursday]:

  * type: boolean
  * required: true

ilios_corebundle_recurringevent_form_type[onFriday]:

  * type: boolean
  * required: true

ilios_corebundle_recurringevent_form_type[onSaturday]:

  * type: boolean
  * required: true

ilios_corebundle_recurringevent_form_type[endDate]:

  * type: datetime
  * required: true

ilios_corebundle_recurringevent_form_type[repetitionCount]:

  * type: integer
  * required: false

ilios_corebundle_recurringevent_form_type[previousRecurringEvent]:

  * type: choice
  * required: false

ilios_corebundle_recurringevent_form_type[nextRecurringEvent]:

  * type: choice
  * required: false

ilios_corebundle_recurringevent_form_type[offerings]:

  * type: choice
  * required: false

#### Response ####

id:

  * type: integer

previousRecurringEvent:

  * type: string

nextRecurringEvent:

  * type: string

offerings[]:

  * type: array of strings


### `PUT` /api/v1/recurringevents/{id}.{_format} ###

_Update a RecurringEvent entity._

#### Requirements ####

**_format**

  - Requirement: xml|json|html
**id**


#### Parameters ####

ilios_corebundle_recurringevent_form_type:

  * type: object (RecurringEventType)
  * required: true

ilios_corebundle_recurringevent_form_type[onSunday]:

  * type: boolean
  * required: true

ilios_corebundle_recurringevent_form_type[onMonday]:

  * type: boolean
  * required: true

ilios_corebundle_recurringevent_form_type[onTuesday]:

  * type: boolean
  * required: true

ilios_corebundle_recurringevent_form_type[onWednesday]:

  * type: boolean
  * required: true

ilios_corebundle_recurringevent_form_type[onThursday]:

  * type: boolean
  * required: true

ilios_corebundle_recurringevent_form_type[onFriday]:

  * type: boolean
  * required: true

ilios_corebundle_recurringevent_form_type[onSaturday]:

  * type: boolean
  * required: true

ilios_corebundle_recurringevent_form_type[endDate]:

  * type: datetime
  * required: true

ilios_corebundle_recurringevent_form_type[repetitionCount]:

  * type: integer
  * required: false

ilios_corebundle_recurringevent_form_type[previousRecurringEvent]:

  * type: choice
  * required: false

ilios_corebundle_recurringevent_form_type[nextRecurringEvent]:

  * type: choice
  * required: false

ilios_corebundle_recurringevent_form_type[offerings]:

  * type: choice
  * required: false

#### Response ####

id:

  * type: integer

previousRecurringEvent:

  * type: string

nextRecurringEvent:

  * type: string

offerings[]:

  * type: array of strings


### `DELETE` /api/v1/recurringevents/{id}.{_format} ###

_Delete a RecurringEvent entity._

#### Requirements ####

**id**

**_format**

  - Requirement: xml|json|html


## /api/v1/reportpovalues ##

### `GET` /api/v1/reportpovalues.{_format} ###

_Get all ReportPoValue._

Get all ReportPoValue.

#### Requirements ####

**_format**

  - Requirement: xml|json|html

#### Filters ####

offset:

  * Requirement: \d+
  * Description: Offset from which to start listing notes.

limit:

  * Requirement: \d+
  * Description: How many notes to return.
  * Default: 20

order_by:

  * Requirement: 
  * Description: Order by fields. Must be an array ie. &order_by[name]=ASC&order_by[description]=DESC

filters:

  * Requirement: 
  * Description: Filter by fields. Must be an array ie. &filters[id]=3

#### Response ####

report:

  * type: string


### `POST` /api/v1/reportpovalues.{_format} ###

_Create a ReportPoValue._

Create a ReportPoValue.

#### Requirements ####

**_format**

  - Requirement: xml|json|html

#### Parameters ####

ilios_corebundle_reportpovalue_form_type:

  * type: object (ReportPoValueType)
  * required: true

ilios_corebundle_reportpovalue_form_type[prepositionalObjectTableRowId]:

  * type: string
  * required: true

ilios_corebundle_reportpovalue_form_type[deleted]:

  * type: boolean
  * required: true

ilios_corebundle_reportpovalue_form_type[report]:

  * type: choice
  * required: false

#### Response ####

report:

  * type: string


## /api/v1/reportpovalues/{id} ##

### `GET` /api/v1/reportpovalues/{id}.{_format} ###

_Get a ReportPoValue._

#### Requirements ####

**report**

  - Description: ReportPoValue identifier.
**_format**

  - Requirement: xml|json|html
**id**


#### Response ####

report:

  * type: string


### `PATCH` /api/v1/reportpovalues/{id}.{_format} ###

_Partial Update to a ReportPoValue._

Partial Update to a ReportPoValue.

#### Requirements ####

**report**

  - Description: ReportPoValue identifier.
**_format**

  - Requirement: xml|json|html
**id**


#### Parameters ####

ilios_corebundle_reportpovalue_form_type:

  * type: object (ReportPoValueType)
  * required: true

ilios_corebundle_reportpovalue_form_type[prepositionalObjectTableRowId]:

  * type: string
  * required: true

ilios_corebundle_reportpovalue_form_type[deleted]:

  * type: boolean
  * required: true

ilios_corebundle_reportpovalue_form_type[report]:

  * type: choice
  * required: false

#### Response ####

report:

  * type: string


### `PUT` /api/v1/reportpovalues/{id}.{_format} ###

_Update a ReportPoValue entity._

#### Requirements ####

**_format**

  - Requirement: xml|json|html
**id**


#### Parameters ####

ilios_corebundle_reportpovalue_form_type:

  * type: object (ReportPoValueType)
  * required: true

ilios_corebundle_reportpovalue_form_type[prepositionalObjectTableRowId]:

  * type: string
  * required: true

ilios_corebundle_reportpovalue_form_type[deleted]:

  * type: boolean
  * required: true

ilios_corebundle_reportpovalue_form_type[report]:

  * type: choice
  * required: false

#### Response ####

report:

  * type: string


### `DELETE` /api/v1/reportpovalues/{id}.{_format} ###

_Delete a ReportPoValue entity._

#### Requirements ####

**report**

  - Description: ReportPoValue identifier
**_format**

  - Requirement: xml|json|html
**id**



## /api/v1/reports ##

### `GET` /api/v1/reports.{_format} ###

_Get all Report._

Get all Report.

#### Requirements ####

**_format**

  - Requirement: xml|json|html

#### Filters ####

offset:

  * Requirement: \d+
  * Description: Offset from which to start listing notes.

limit:

  * Requirement: \d+
  * Description: How many notes to return.
  * Default: 20

order_by:

  * Requirement: 
  * Description: Order by fields. Must be an array ie. &order_by[name]=ASC&order_by[description]=DESC

filters:

  * Requirement: 
  * Description: Filter by fields. Must be an array ie. &filters[id]=3

#### Response ####

id:

  * type: integer

user:

  * type: string

poValue:

  * type: string


### `POST` /api/v1/reports.{_format} ###

_Create a Report._

Create a Report.

#### Requirements ####

**_format**

  - Requirement: xml|json|html

#### Parameters ####

ilios_corebundle_report_form_type:

  * type: object (ReportType)
  * required: true

ilios_corebundle_report_form_type[title]:

  * type: string
  * required: false

ilios_corebundle_report_form_type[creationDate]:

  * type: datetime
  * required: true

ilios_corebundle_report_form_type[subject]:

  * type: string
  * required: true

ilios_corebundle_report_form_type[prepositionalObject]:

  * type: string
  * required: false

ilios_corebundle_report_form_type[deleted]:

  * type: boolean
  * required: true

ilios_corebundle_report_form_type[user]:

  * type: choice
  * required: false

ilios_corebundle_report_form_type[poValue]:

  * type: choice
  * required: false

#### Response ####

id:

  * type: integer

user:

  * type: string

poValue:

  * type: string


## /api/v1/reports/{id} ##

### `PATCH` /api/v1/reports/{id}.{_format} ###

_Partial Update to a Report._

Partial Update to a Report.

#### Requirements ####

**id**

  - Type: integer
  - Description: Report identifier.
**_format**

  - Requirement: xml|json|html

#### Parameters ####

ilios_corebundle_report_form_type:

  * type: object (ReportType)
  * required: true

ilios_corebundle_report_form_type[title]:

  * type: string
  * required: false

ilios_corebundle_report_form_type[creationDate]:

  * type: datetime
  * required: true

ilios_corebundle_report_form_type[subject]:

  * type: string
  * required: true

ilios_corebundle_report_form_type[prepositionalObject]:

  * type: string
  * required: false

ilios_corebundle_report_form_type[deleted]:

  * type: boolean
  * required: true

ilios_corebundle_report_form_type[user]:

  * type: choice
  * required: false

ilios_corebundle_report_form_type[poValue]:

  * type: choice
  * required: false

#### Response ####

id:

  * type: integer

user:

  * type: string

poValue:

  * type: string


### `GET` /api/v1/reports/{id}.{_format} ###

_Get a Report._

#### Requirements ####

**id**

**_format**

  - Requirement: xml|json|html

#### Response ####

id:

  * type: integer

user:

  * type: string

poValue:

  * type: string


### `PUT` /api/v1/reports/{id}.{_format} ###

_Update a Report entity._

#### Requirements ####

**_format**

  - Requirement: xml|json|html
**id**


#### Parameters ####

ilios_corebundle_report_form_type:

  * type: object (ReportType)
  * required: true

ilios_corebundle_report_form_type[title]:

  * type: string
  * required: false

ilios_corebundle_report_form_type[creationDate]:

  * type: datetime
  * required: true

ilios_corebundle_report_form_type[subject]:

  * type: string
  * required: true

ilios_corebundle_report_form_type[prepositionalObject]:

  * type: string
  * required: false

ilios_corebundle_report_form_type[deleted]:

  * type: boolean
  * required: true

ilios_corebundle_report_form_type[user]:

  * type: choice
  * required: false

ilios_corebundle_report_form_type[poValue]:

  * type: choice
  * required: false

#### Response ####

id:

  * type: integer

user:

  * type: string

poValue:

  * type: string


### `DELETE` /api/v1/reports/{id}.{_format} ###

_Delete a Report entity._

#### Requirements ####

**id**

**_format**

  - Requirement: xml|json|html


## /api/v1/schools ##

### `GET` /api/v1/schools.{_format} ###

_Get all School._

Get all School.

#### Requirements ####

**_format**

  - Requirement: xml|json|html

#### Filters ####

offset:

  * Requirement: \d+
  * Description: Offset from which to start listing notes.

limit:

  * Requirement: \d+
  * Description: How many notes to return.
  * Default: 20

order_by:

  * Requirement: 
  * Description: Order by fields. Must be an array ie. &order_by[name]=ASC&order_by[description]=DESC

filters:

  * Requirement: 
  * Description: Filter by fields. Must be an array ie. &filters[id]=3

#### Response ####

id:

  * type: integer

title:

  * type: string

iliosAdministratorEmail:

  * type: string

deleted:

  * type: boolean

changeAlertRecipients:

  * type: string

alerts[]:

  * type: array of strings

competencies[]:

  * type: array of strings

courses[]:

  * type: array of strings

programs[]:

  * type: array of strings

departments[]:

  * type: array of strings

disciplines[]:

  * type: array of strings

instructorGroups[]:

  * type: array of strings

curriculumInventoryInsitution:

  * type: string

sessionTypes[]:

  * type: array of strings


### `POST` /api/v1/schools.{_format} ###

_Create a School._

Create a School.

#### Requirements ####

**_format**

  - Requirement: xml|json|html

#### Parameters ####

ilios_corebundle_school_form_type:

  * type: object (SchoolType)
  * required: true

ilios_corebundle_school_form_type[title]:

  * type: string
  * required: true

ilios_corebundle_school_form_type[templatePrefix]:

  * type: string
  * required: false

ilios_corebundle_school_form_type[iliosAdministratorEmail]:

  * type: string
  * required: true

ilios_corebundle_school_form_type[deleted]:

  * type: boolean
  * required: true

ilios_corebundle_school_form_type[changeAlertRecipients]:

  * type: string
  * required: false

ilios_corebundle_school_form_type[alerts]:

  * type: choice
  * required: false

ilios_corebundle_school_form_type[curriculumInventoryInsitution]:

  * type: choice
  * required: false

#### Response ####

id:

  * type: integer

title:

  * type: string

iliosAdministratorEmail:

  * type: string

deleted:

  * type: boolean

changeAlertRecipients:

  * type: string

alerts[]:

  * type: array of strings

competencies[]:

  * type: array of strings

courses[]:

  * type: array of strings

programs[]:

  * type: array of strings

departments[]:

  * type: array of strings

disciplines[]:

  * type: array of strings

instructorGroups[]:

  * type: array of strings

curriculumInventoryInsitution:

  * type: string

sessionTypes[]:

  * type: array of strings


## /api/v1/schools/{id} ##

### `PATCH` /api/v1/schools/{id}.{_format} ###

_Partial Update to a School._

Partial Update to a School.

#### Requirements ####

**id**

  - Type: integer
  - Description: School identifier.
**_format**

  - Requirement: xml|json|html

#### Parameters ####

ilios_corebundle_school_form_type:

  * type: object (SchoolType)
  * required: true

ilios_corebundle_school_form_type[title]:

  * type: string
  * required: true

ilios_corebundle_school_form_type[templatePrefix]:

  * type: string
  * required: false

ilios_corebundle_school_form_type[iliosAdministratorEmail]:

  * type: string
  * required: true

ilios_corebundle_school_form_type[deleted]:

  * type: boolean
  * required: true

ilios_corebundle_school_form_type[changeAlertRecipients]:

  * type: string
  * required: false

ilios_corebundle_school_form_type[alerts]:

  * type: choice
  * required: false

ilios_corebundle_school_form_type[curriculumInventoryInsitution]:

  * type: choice
  * required: false

#### Response ####

id:

  * type: integer

title:

  * type: string

iliosAdministratorEmail:

  * type: string

deleted:

  * type: boolean

changeAlertRecipients:

  * type: string

alerts[]:

  * type: array of strings

competencies[]:

  * type: array of strings

courses[]:

  * type: array of strings

programs[]:

  * type: array of strings

departments[]:

  * type: array of strings

disciplines[]:

  * type: array of strings

instructorGroups[]:

  * type: array of strings

curriculumInventoryInsitution:

  * type: string

sessionTypes[]:

  * type: array of strings


### `GET` /api/v1/schools/{id}.{_format} ###

_Get a School._

#### Requirements ####

**id**

**_format**

  - Requirement: xml|json|html

#### Response ####

id:

  * type: integer

title:

  * type: string

iliosAdministratorEmail:

  * type: string

deleted:

  * type: boolean

changeAlertRecipients:

  * type: string

alerts[]:

  * type: array of strings

competencies[]:

  * type: array of strings

courses[]:

  * type: array of strings

programs[]:

  * type: array of strings

departments[]:

  * type: array of strings

disciplines[]:

  * type: array of strings

instructorGroups[]:

  * type: array of strings

curriculumInventoryInsitution:

  * type: string

sessionTypes[]:

  * type: array of strings


### `PUT` /api/v1/schools/{id}.{_format} ###

_Update a School entity._

#### Requirements ####

**_format**

  - Requirement: xml|json|html
**id**


#### Parameters ####

ilios_corebundle_school_form_type:

  * type: object (SchoolType)
  * required: true

ilios_corebundle_school_form_type[title]:

  * type: string
  * required: true

ilios_corebundle_school_form_type[templatePrefix]:

  * type: string
  * required: false

ilios_corebundle_school_form_type[iliosAdministratorEmail]:

  * type: string
  * required: true

ilios_corebundle_school_form_type[deleted]:

  * type: boolean
  * required: true

ilios_corebundle_school_form_type[changeAlertRecipients]:

  * type: string
  * required: false

ilios_corebundle_school_form_type[alerts]:

  * type: choice
  * required: false

ilios_corebundle_school_form_type[curriculumInventoryInsitution]:

  * type: choice
  * required: false

#### Response ####

id:

  * type: integer

title:

  * type: string

iliosAdministratorEmail:

  * type: string

deleted:

  * type: boolean

changeAlertRecipients:

  * type: string

alerts[]:

  * type: array of strings

competencies[]:

  * type: array of strings

courses[]:

  * type: array of strings

programs[]:

  * type: array of strings

departments[]:

  * type: array of strings

disciplines[]:

  * type: array of strings

instructorGroups[]:

  * type: array of strings

curriculumInventoryInsitution:

  * type: string

sessionTypes[]:

  * type: array of strings


### `DELETE` /api/v1/schools/{id}.{_format} ###

_Delete a School entity._

#### Requirements ####

**id**

**_format**

  - Requirement: xml|json|html


## /api/v1/sessiondescriptions ##

### `GET` /api/v1/sessiondescriptions.{_format} ###

_Get all SessionDescription._

Get all SessionDescription.

#### Requirements ####

**_format**

  - Requirement: xml|json|html

#### Filters ####

offset:

  * Requirement: \d+
  * Description: Offset from which to start listing notes.

limit:

  * Requirement: \d+
  * Description: How many notes to return.
  * Default: 20

order_by:

  * Requirement: 
  * Description: Order by fields. Must be an array ie. &order_by[name]=ASC&order_by[description]=DESC

filters:

  * Requirement: 
  * Description: Filter by fields. Must be an array ie. &filters[id]=3

#### Response ####

session:

  * type: string


### `POST` /api/v1/sessiondescriptions.{_format} ###

_Create a SessionDescription._

Create a SessionDescription.

#### Requirements ####

**_format**

  - Requirement: xml|json|html

#### Parameters ####

ilios_corebundle_sessiondescription_form_type:

  * type: object (SessionDescriptionType)
  * required: true

ilios_corebundle_sessiondescription_form_type[description]:

  * type: string
  * required: false

ilios_corebundle_sessiondescription_form_type[session]:

  * type: choice
  * required: false

#### Response ####

session:

  * type: string


## /api/v1/sessiondescriptions/{id} ##

### `PATCH` /api/v1/sessiondescriptions/{id}.{_format} ###

_Partial Update to a SessionDescription._

Partial Update to a SessionDescription.

#### Requirements ####

**session**

  - Description: SessionDescription identifier.
**_format**

  - Requirement: xml|json|html
**id**


#### Parameters ####

ilios_corebundle_sessiondescription_form_type:

  * type: object (SessionDescriptionType)
  * required: true

ilios_corebundle_sessiondescription_form_type[description]:

  * type: string
  * required: false

ilios_corebundle_sessiondescription_form_type[session]:

  * type: choice
  * required: false

#### Response ####

session:

  * type: string


### `GET` /api/v1/sessiondescriptions/{id}.{_format} ###

_Get a SessionDescription._

#### Requirements ####

**session**

  - Description: SessionDescription identifier.
**_format**

  - Requirement: xml|json|html
**id**


#### Response ####

session:

  * type: string


### `PUT` /api/v1/sessiondescriptions/{id}.{_format} ###

_Update a SessionDescription entity._

#### Requirements ####

**_format**

  - Requirement: xml|json|html
**id**


#### Parameters ####

ilios_corebundle_sessiondescription_form_type:

  * type: object (SessionDescriptionType)
  * required: true

ilios_corebundle_sessiondescription_form_type[description]:

  * type: string
  * required: false

ilios_corebundle_sessiondescription_form_type[session]:

  * type: choice
  * required: false

#### Response ####

session:

  * type: string


### `DELETE` /api/v1/sessiondescriptions/{id}.{_format} ###

_Delete a SessionDescription entity._

#### Requirements ####

**session**

  - Description: SessionDescription identifier
**_format**

  - Requirement: xml|json|html
**id**



## /api/v1/sessionlearningmaterials ##

### `GET` /api/v1/sessionlearningmaterials.{_format} ###

_Get all SessionLearningMaterial._

Get all SessionLearningMaterial.

#### Requirements ####

**_format**

  - Requirement: xml|json|html

#### Filters ####

offset:

  * Requirement: \d+
  * Description: Offset from which to start listing notes.

limit:

  * Requirement: \d+
  * Description: How many notes to return.
  * Default: 20

order_by:

  * Requirement: 
  * Description: Order by fields. Must be an array ie. &order_by[name]=ASC&order_by[description]=DESC

filters:

  * Requirement: 
  * Description: Filter by fields. Must be an array ie. &filters[id]=3

#### Response ####

id:

  * type: integer

session:

  * type: string

learningMaterial:

  * type: string

meshDescriptors[]:

  * type: array of strings


### `POST` /api/v1/sessionlearningmaterials.{_format} ###

_Create a SessionLearningMaterial._

Create a SessionLearningMaterial.

#### Requirements ####

**_format**

  - Requirement: xml|json|html

#### Parameters ####

ilios_corebundle_sessionlearningmaterial_form_type:

  * type: object (SessionLearningMaterialType)
  * required: true

ilios_corebundle_sessionlearningmaterial_form_type[notes]:

  * type: string
  * required: false

ilios_corebundle_sessionlearningmaterial_form_type[required]:

  * type: boolean
  * required: true

ilios_corebundle_sessionlearningmaterial_form_type[notesArePublic]:

  * type: boolean
  * required: true

ilios_corebundle_sessionlearningmaterial_form_type[session]:

  * type: choice
  * required: false

ilios_corebundle_sessionlearningmaterial_form_type[learningMaterial]:

  * type: choice
  * required: false

ilios_corebundle_sessionlearningmaterial_form_type[meshDescriptors]:

  * type: choice
  * required: false

#### Response ####

id:

  * type: integer

session:

  * type: string

learningMaterial:

  * type: string

meshDescriptors[]:

  * type: array of strings


## /api/v1/sessionlearningmaterials/{id} ##

### `PATCH` /api/v1/sessionlearningmaterials/{id}.{_format} ###

_Partial Update to a SessionLearningMaterial._

Partial Update to a SessionLearningMaterial.

#### Requirements ####

**id**

  - Type: integer
  - Description: SessionLearningMaterial identifier.
**_format**

  - Requirement: xml|json|html

#### Parameters ####

ilios_corebundle_sessionlearningmaterial_form_type:

  * type: object (SessionLearningMaterialType)
  * required: true

ilios_corebundle_sessionlearningmaterial_form_type[notes]:

  * type: string
  * required: false

ilios_corebundle_sessionlearningmaterial_form_type[required]:

  * type: boolean
  * required: true

ilios_corebundle_sessionlearningmaterial_form_type[notesArePublic]:

  * type: boolean
  * required: true

ilios_corebundle_sessionlearningmaterial_form_type[session]:

  * type: choice
  * required: false

ilios_corebundle_sessionlearningmaterial_form_type[learningMaterial]:

  * type: choice
  * required: false

ilios_corebundle_sessionlearningmaterial_form_type[meshDescriptors]:

  * type: choice
  * required: false

#### Response ####

id:

  * type: integer

session:

  * type: string

learningMaterial:

  * type: string

meshDescriptors[]:

  * type: array of strings


### `GET` /api/v1/sessionlearningmaterials/{id}.{_format} ###

_Get a SessionLearningMaterial._

#### Requirements ####

**id**

**_format**

  - Requirement: xml|json|html

#### Response ####

id:

  * type: integer

session:

  * type: string

learningMaterial:

  * type: string

meshDescriptors[]:

  * type: array of strings


### `PUT` /api/v1/sessionlearningmaterials/{id}.{_format} ###

_Update a SessionLearningMaterial entity._

#### Requirements ####

**_format**

  - Requirement: xml|json|html
**id**


#### Parameters ####

ilios_corebundle_sessionlearningmaterial_form_type:

  * type: object (SessionLearningMaterialType)
  * required: true

ilios_corebundle_sessionlearningmaterial_form_type[notes]:

  * type: string
  * required: false

ilios_corebundle_sessionlearningmaterial_form_type[required]:

  * type: boolean
  * required: true

ilios_corebundle_sessionlearningmaterial_form_type[notesArePublic]:

  * type: boolean
  * required: true

ilios_corebundle_sessionlearningmaterial_form_type[session]:

  * type: choice
  * required: false

ilios_corebundle_sessionlearningmaterial_form_type[learningMaterial]:

  * type: choice
  * required: false

ilios_corebundle_sessionlearningmaterial_form_type[meshDescriptors]:

  * type: choice
  * required: false

#### Response ####

id:

  * type: integer

session:

  * type: string

learningMaterial:

  * type: string

meshDescriptors[]:

  * type: array of strings


### `DELETE` /api/v1/sessionlearningmaterials/{id}.{_format} ###

_Delete a SessionLearningMaterial entity._

#### Requirements ####

**id**

**_format**

  - Requirement: xml|json|html


## /api/v1/sessions ##

### `GET` /api/v1/sessions.{_format} ###

_Get all Session._

Get all Session.

#### Requirements ####

**_format**

  - Requirement: xml|json|html

#### Filters ####

offset:

  * Requirement: \d+
  * Description: Offset from which to start listing notes.

limit:

  * Requirement: \d+
  * Description: How many notes to return.
  * Default: 20

order_by:

  * Requirement: 
  * Description: Order by fields. Must be an array ie. &order_by[name]=ASC&order_by[description]=DESC

filters:

  * Requirement: 
  * Description: Filter by fields. Must be an array ie. &filters[id]=3

#### Response ####

id:

  * type: integer

title:

  * type: string

attireRequired:

  * type: boolean

equipmentRequired:

  * type: boolean

supplemental:

  * type: boolean

deleted:

  * type: boolean

publishedAsTbd:

  * type: boolean

lastUpdatedOn:

  * type: DateTime

sessionType:

  * type: string

course:

  * type: string

ilmSessionFacet:

  * type: string

disciplines[]:

  * type: array of strings

objectives[]:

  * type: array of strings

meshDescriptors[]:

  * type: array of strings

publishEvent:

  * type: string

sessionDescription:

  * type: string

sessionLearningMaterials[]:

  * type: array of strings

instructionHours[]:

  * type: array of strings

offerings[]:

  * type: array of strings


### `POST` /api/v1/sessions.{_format} ###

_Create a Session._

Create a Session.

#### Requirements ####

**_format**

  - Requirement: xml|json|html

#### Parameters ####

ilios_corebundle_session_form_type:

  * type: object (SessionType)
  * required: true

ilios_corebundle_session_form_type[title]:

  * type: string
  * required: false

ilios_corebundle_session_form_type[attireRequired]:

  * type: boolean
  * required: true

ilios_corebundle_session_form_type[equipmentRequired]:

  * type: boolean
  * required: true

ilios_corebundle_session_form_type[supplemental]:

  * type: boolean
  * required: true

ilios_corebundle_session_form_type[deleted]:

  * type: boolean
  * required: true

ilios_corebundle_session_form_type[publishedAsTbd]:

  * type: boolean
  * required: true

ilios_corebundle_session_form_type[lastUpdatedOn]:

  * type: datetime
  * required: true

ilios_corebundle_session_form_type[sessionType]:

  * type: choice
  * required: false

ilios_corebundle_session_form_type[course]:

  * type: choice
  * required: false

ilios_corebundle_session_form_type[ilmSessionFacet]:

  * type: choice
  * required: false

ilios_corebundle_session_form_type[disciplines]:

  * type: choice
  * required: false

ilios_corebundle_session_form_type[objectives]:

  * type: choice
  * required: false

ilios_corebundle_session_form_type[meshDescriptors]:

  * type: choice
  * required: false

ilios_corebundle_session_form_type[publishEvent]:

  * type: choice
  * required: false

ilios_corebundle_session_form_type[sessionDescription]:

  * type: choice
  * required: false

#### Response ####

id:

  * type: integer

title:

  * type: string

attireRequired:

  * type: boolean

equipmentRequired:

  * type: boolean

supplemental:

  * type: boolean

deleted:

  * type: boolean

publishedAsTbd:

  * type: boolean

lastUpdatedOn:

  * type: DateTime

sessionType:

  * type: string

course:

  * type: string

ilmSessionFacet:

  * type: string

disciplines[]:

  * type: array of strings

objectives[]:

  * type: array of strings

meshDescriptors[]:

  * type: array of strings

publishEvent:

  * type: string

sessionDescription:

  * type: string

sessionLearningMaterials[]:

  * type: array of strings

instructionHours[]:

  * type: array of strings

offerings[]:

  * type: array of strings


## /api/v1/sessions/{id} ##

### `GET` /api/v1/sessions/{id}.{_format} ###

_Get a Session._

#### Requirements ####

**id**

**_format**

  - Requirement: xml|json|html

#### Response ####

id:

  * type: integer

title:

  * type: string

attireRequired:

  * type: boolean

equipmentRequired:

  * type: boolean

supplemental:

  * type: boolean

deleted:

  * type: boolean

publishedAsTbd:

  * type: boolean

lastUpdatedOn:

  * type: DateTime

sessionType:

  * type: string

course:

  * type: string

ilmSessionFacet:

  * type: string

disciplines[]:

  * type: array of strings

objectives[]:

  * type: array of strings

meshDescriptors[]:

  * type: array of strings

publishEvent:

  * type: string

sessionDescription:

  * type: string

sessionLearningMaterials[]:

  * type: array of strings

instructionHours[]:

  * type: array of strings

offerings[]:

  * type: array of strings


### `PATCH` /api/v1/sessions/{id}.{_format} ###

_Partial Update to a Session._

Partial Update to a Session.

#### Requirements ####

**id**

  - Type: integer
  - Description: Session identifier.
**_format**

  - Requirement: xml|json|html

#### Parameters ####

ilios_corebundle_session_form_type:

  * type: object (SessionType)
  * required: true

ilios_corebundle_session_form_type[title]:

  * type: string
  * required: false

ilios_corebundle_session_form_type[attireRequired]:

  * type: boolean
  * required: true

ilios_corebundle_session_form_type[equipmentRequired]:

  * type: boolean
  * required: true

ilios_corebundle_session_form_type[supplemental]:

  * type: boolean
  * required: true

ilios_corebundle_session_form_type[deleted]:

  * type: boolean
  * required: true

ilios_corebundle_session_form_type[publishedAsTbd]:

  * type: boolean
  * required: true

ilios_corebundle_session_form_type[lastUpdatedOn]:

  * type: datetime
  * required: true

ilios_corebundle_session_form_type[sessionType]:

  * type: choice
  * required: false

ilios_corebundle_session_form_type[course]:

  * type: choice
  * required: false

ilios_corebundle_session_form_type[ilmSessionFacet]:

  * type: choice
  * required: false

ilios_corebundle_session_form_type[disciplines]:

  * type: choice
  * required: false

ilios_corebundle_session_form_type[objectives]:

  * type: choice
  * required: false

ilios_corebundle_session_form_type[meshDescriptors]:

  * type: choice
  * required: false

ilios_corebundle_session_form_type[publishEvent]:

  * type: choice
  * required: false

ilios_corebundle_session_form_type[sessionDescription]:

  * type: choice
  * required: false

#### Response ####

id:

  * type: integer

title:

  * type: string

attireRequired:

  * type: boolean

equipmentRequired:

  * type: boolean

supplemental:

  * type: boolean

deleted:

  * type: boolean

publishedAsTbd:

  * type: boolean

lastUpdatedOn:

  * type: DateTime

sessionType:

  * type: string

course:

  * type: string

ilmSessionFacet:

  * type: string

disciplines[]:

  * type: array of strings

objectives[]:

  * type: array of strings

meshDescriptors[]:

  * type: array of strings

publishEvent:

  * type: string

sessionDescription:

  * type: string

sessionLearningMaterials[]:

  * type: array of strings

instructionHours[]:

  * type: array of strings

offerings[]:

  * type: array of strings


### `PUT` /api/v1/sessions/{id}.{_format} ###

_Update a Session entity._

#### Requirements ####

**_format**

  - Requirement: xml|json|html
**id**


#### Parameters ####

ilios_corebundle_session_form_type:

  * type: object (SessionType)
  * required: true

ilios_corebundle_session_form_type[title]:

  * type: string
  * required: false

ilios_corebundle_session_form_type[attireRequired]:

  * type: boolean
  * required: true

ilios_corebundle_session_form_type[equipmentRequired]:

  * type: boolean
  * required: true

ilios_corebundle_session_form_type[supplemental]:

  * type: boolean
  * required: true

ilios_corebundle_session_form_type[deleted]:

  * type: boolean
  * required: true

ilios_corebundle_session_form_type[publishedAsTbd]:

  * type: boolean
  * required: true

ilios_corebundle_session_form_type[lastUpdatedOn]:

  * type: datetime
  * required: true

ilios_corebundle_session_form_type[sessionType]:

  * type: choice
  * required: false

ilios_corebundle_session_form_type[course]:

  * type: choice
  * required: false

ilios_corebundle_session_form_type[ilmSessionFacet]:

  * type: choice
  * required: false

ilios_corebundle_session_form_type[disciplines]:

  * type: choice
  * required: false

ilios_corebundle_session_form_type[objectives]:

  * type: choice
  * required: false

ilios_corebundle_session_form_type[meshDescriptors]:

  * type: choice
  * required: false

ilios_corebundle_session_form_type[publishEvent]:

  * type: choice
  * required: false

ilios_corebundle_session_form_type[sessionDescription]:

  * type: choice
  * required: false

#### Response ####

id:

  * type: integer

title:

  * type: string

attireRequired:

  * type: boolean

equipmentRequired:

  * type: boolean

supplemental:

  * type: boolean

deleted:

  * type: boolean

publishedAsTbd:

  * type: boolean

lastUpdatedOn:

  * type: DateTime

sessionType:

  * type: string

course:

  * type: string

ilmSessionFacet:

  * type: string

disciplines[]:

  * type: array of strings

objectives[]:

  * type: array of strings

meshDescriptors[]:

  * type: array of strings

publishEvent:

  * type: string

sessionDescription:

  * type: string

sessionLearningMaterials[]:

  * type: array of strings

instructionHours[]:

  * type: array of strings

offerings[]:

  * type: array of strings


### `DELETE` /api/v1/sessions/{id}.{_format} ###

_Delete a Session entity._

#### Requirements ####

**id**

**_format**

  - Requirement: xml|json|html


## /api/v1/sessiontypes ##

### `GET` /api/v1/sessiontypes.{_format} ###

_Get all SessionType._

Get all SessionType.

#### Requirements ####

**_format**

  - Requirement: xml|json|html

#### Filters ####

offset:

  * Requirement: \d+
  * Description: Offset from which to start listing notes.

limit:

  * Requirement: \d+
  * Description: How many notes to return.
  * Default: 20

order_by:

  * Requirement: 
  * Description: Order by fields. Must be an array ie. &order_by[name]=ASC&order_by[description]=DESC

filters:

  * Requirement: 
  * Description: Filter by fields. Must be an array ie. &filters[id]=3

#### Response ####

id:

  * type: integer

assessmentOption:

  * type: string

owningSchool:

  * type: string

aamcMethods[]:

  * type: array of strings

sessions[]:

  * type: array of strings


### `POST` /api/v1/sessiontypes.{_format} ###

_Create a SessionType._

Create a SessionType.

#### Requirements ####

**_format**

  - Requirement: xml|json|html

#### Parameters ####

ilios_corebundle_sessiontype_form_type:

  * type: object (SessionTypeType)
  * required: true

ilios_corebundle_sessiontype_form_type[title]:

  * type: string
  * required: true

ilios_corebundle_sessiontype_form_type[sessionTypeCssClass]:

  * type: string
  * required: false

ilios_corebundle_sessiontype_form_type[assessment]:

  * type: boolean
  * required: true

ilios_corebundle_sessiontype_form_type[assessmentOption]:

  * type: choice
  * required: false

ilios_corebundle_sessiontype_form_type[owningSchool]:

  * type: choice
  * required: false

ilios_corebundle_sessiontype_form_type[aamcMethods]:

  * type: choice
  * required: false

#### Response ####

id:

  * type: integer

assessmentOption:

  * type: string

owningSchool:

  * type: string

aamcMethods[]:

  * type: array of strings

sessions[]:

  * type: array of strings


## /api/v1/sessiontypes/{id} ##

### `GET` /api/v1/sessiontypes/{id}.{_format} ###

_Get a SessionType._

#### Requirements ####

**id**

**_format**

  - Requirement: xml|json|html

#### Response ####

id:

  * type: integer

assessmentOption:

  * type: string

owningSchool:

  * type: string

aamcMethods[]:

  * type: array of strings

sessions[]:

  * type: array of strings


### `PATCH` /api/v1/sessiontypes/{id}.{_format} ###

_Partial Update to a SessionType._

Partial Update to a SessionType.

#### Requirements ####

**id**

  - Type: integer
  - Description: SessionType identifier.
**_format**

  - Requirement: xml|json|html

#### Parameters ####

ilios_corebundle_sessiontype_form_type:

  * type: object (SessionTypeType)
  * required: true

ilios_corebundle_sessiontype_form_type[title]:

  * type: string
  * required: true

ilios_corebundle_sessiontype_form_type[sessionTypeCssClass]:

  * type: string
  * required: false

ilios_corebundle_sessiontype_form_type[assessment]:

  * type: boolean
  * required: true

ilios_corebundle_sessiontype_form_type[assessmentOption]:

  * type: choice
  * required: false

ilios_corebundle_sessiontype_form_type[owningSchool]:

  * type: choice
  * required: false

ilios_corebundle_sessiontype_form_type[aamcMethods]:

  * type: choice
  * required: false

#### Response ####

id:

  * type: integer

assessmentOption:

  * type: string

owningSchool:

  * type: string

aamcMethods[]:

  * type: array of strings

sessions[]:

  * type: array of strings


### `PUT` /api/v1/sessiontypes/{id}.{_format} ###

_Update a SessionType entity._

#### Requirements ####

**_format**

  - Requirement: xml|json|html
**id**


#### Parameters ####

ilios_corebundle_sessiontype_form_type:

  * type: object (SessionTypeType)
  * required: true

ilios_corebundle_sessiontype_form_type[title]:

  * type: string
  * required: true

ilios_corebundle_sessiontype_form_type[sessionTypeCssClass]:

  * type: string
  * required: false

ilios_corebundle_sessiontype_form_type[assessment]:

  * type: boolean
  * required: true

ilios_corebundle_sessiontype_form_type[assessmentOption]:

  * type: choice
  * required: false

ilios_corebundle_sessiontype_form_type[owningSchool]:

  * type: choice
  * required: false

ilios_corebundle_sessiontype_form_type[aamcMethods]:

  * type: choice
  * required: false

#### Response ####

id:

  * type: integer

assessmentOption:

  * type: string

owningSchool:

  * type: string

aamcMethods[]:

  * type: array of strings

sessions[]:

  * type: array of strings


### `DELETE` /api/v1/sessiontypes/{id}.{_format} ###

_Delete a SessionType entity._

#### Requirements ####

**id**

**_format**

  - Requirement: xml|json|html


## /api/v1/usermadereminders ##

### `GET` /api/v1/usermadereminders.{_format} ###

_Get all UserMadeReminder._

Get all UserMadeReminder.

#### Requirements ####

**_format**

  - Requirement: xml|json|html

#### Filters ####

offset:

  * Requirement: \d+
  * Description: Offset from which to start listing notes.

limit:

  * Requirement: \d+
  * Description: How many notes to return.
  * Default: 20

order_by:

  * Requirement: 
  * Description: Order by fields. Must be an array ie. &order_by[name]=ASC&order_by[description]=DESC

filters:

  * Requirement: 
  * Description: Filter by fields. Must be an array ie. &filters[id]=3

#### Response ####

id:

  * type: integer

user:

  * type: string


### `POST` /api/v1/usermadereminders.{_format} ###

_Create a UserMadeReminder._

Create a UserMadeReminder.

#### Requirements ####

**_format**

  - Requirement: xml|json|html

#### Parameters ####

ilios_corebundle_usermadereminder_form_type:

  * type: object (UserMadeReminderType)
  * required: true

ilios_corebundle_usermadereminder_form_type[note]:

  * type: string
  * required: true

ilios_corebundle_usermadereminder_form_type[creationDate]:

  * type: datetime
  * required: true

ilios_corebundle_usermadereminder_form_type[dueDate]:

  * type: datetime
  * required: true

ilios_corebundle_usermadereminder_form_type[closed]:

  * type: boolean
  * required: true

ilios_corebundle_usermadereminder_form_type[user]:

  * type: choice
  * required: false

#### Response ####

id:

  * type: integer

user:

  * type: string


## /api/v1/usermadereminders/{id} ##

### `PATCH` /api/v1/usermadereminders/{id}.{_format} ###

_Partial Update to a UserMadeReminder._

Partial Update to a UserMadeReminder.

#### Requirements ####

**id**

  - Type: integer
  - Description: UserMadeReminder identifier.
**_format**

  - Requirement: xml|json|html

#### Parameters ####

ilios_corebundle_usermadereminder_form_type:

  * type: object (UserMadeReminderType)
  * required: true

ilios_corebundle_usermadereminder_form_type[note]:

  * type: string
  * required: true

ilios_corebundle_usermadereminder_form_type[creationDate]:

  * type: datetime
  * required: true

ilios_corebundle_usermadereminder_form_type[dueDate]:

  * type: datetime
  * required: true

ilios_corebundle_usermadereminder_form_type[closed]:

  * type: boolean
  * required: true

ilios_corebundle_usermadereminder_form_type[user]:

  * type: choice
  * required: false

#### Response ####

id:

  * type: integer

user:

  * type: string


### `GET` /api/v1/usermadereminders/{id}.{_format} ###

_Get a UserMadeReminder._

#### Requirements ####

**id**

**_format**

  - Requirement: xml|json|html

#### Response ####

id:

  * type: integer

user:

  * type: string


### `PUT` /api/v1/usermadereminders/{id}.{_format} ###

_Update a UserMadeReminder entity._

#### Requirements ####

**_format**

  - Requirement: xml|json|html
**id**


#### Parameters ####

ilios_corebundle_usermadereminder_form_type:

  * type: object (UserMadeReminderType)
  * required: true

ilios_corebundle_usermadereminder_form_type[note]:

  * type: string
  * required: true

ilios_corebundle_usermadereminder_form_type[creationDate]:

  * type: datetime
  * required: true

ilios_corebundle_usermadereminder_form_type[dueDate]:

  * type: datetime
  * required: true

ilios_corebundle_usermadereminder_form_type[closed]:

  * type: boolean
  * required: true

ilios_corebundle_usermadereminder_form_type[user]:

  * type: choice
  * required: false

#### Response ####

id:

  * type: integer

user:

  * type: string


### `DELETE` /api/v1/usermadereminders/{id}.{_format} ###

_Delete a UserMadeReminder entity._

#### Requirements ####

**id**

**_format**

  - Requirement: xml|json|html


## /api/v1/userroles ##

### `GET` /api/v1/userroles.{_format} ###

_Get all UserRole._

Get all UserRole.

#### Requirements ####

**_format**

  - Requirement: xml|json|html

#### Filters ####

offset:

  * Requirement: \d+
  * Description: Offset from which to start listing notes.

limit:

  * Requirement: \d+
  * Description: How many notes to return.
  * Default: 20

order_by:

  * Requirement: 
  * Description: Order by fields. Must be an array ie. &order_by[name]=ASC&order_by[description]=DESC

filters:

  * Requirement: 
  * Description: Filter by fields. Must be an array ie. &filters[id]=3

#### Response ####

id:

  * type: integer

users[]:

  * type: array of strings


### `POST` /api/v1/userroles.{_format} ###

_Create a UserRole._

Create a UserRole.

#### Requirements ####

**_format**

  - Requirement: xml|json|html

#### Parameters ####

ilios_corebundle_userrole_form_type:

  * type: object (UserRoleType)
  * required: true

ilios_corebundle_userrole_form_type[title]:

  * type: string
  * required: true

ilios_corebundle_userrole_form_type[users]:

  * type: choice
  * required: false

#### Response ####

id:

  * type: integer

users[]:

  * type: array of strings


## /api/v1/userroles/{id} ##

### `PATCH` /api/v1/userroles/{id}.{_format} ###

_Partial Update to a UserRole._

Partial Update to a UserRole.

#### Requirements ####

**id**

  - Type: integer
  - Description: UserRole identifier.
**_format**

  - Requirement: xml|json|html

#### Parameters ####

ilios_corebundle_userrole_form_type:

  * type: object (UserRoleType)
  * required: true

ilios_corebundle_userrole_form_type[title]:

  * type: string
  * required: true

ilios_corebundle_userrole_form_type[users]:

  * type: choice
  * required: false

#### Response ####

id:

  * type: integer

users[]:

  * type: array of strings


### `GET` /api/v1/userroles/{id}.{_format} ###

_Get a UserRole._

#### Requirements ####

**id**

**_format**

  - Requirement: xml|json|html

#### Response ####

id:

  * type: integer

users[]:

  * type: array of strings


### `PUT` /api/v1/userroles/{id}.{_format} ###

_Update a UserRole entity._

#### Requirements ####

**_format**

  - Requirement: xml|json|html
**id**


#### Parameters ####

ilios_corebundle_userrole_form_type:

  * type: object (UserRoleType)
  * required: true

ilios_corebundle_userrole_form_type[title]:

  * type: string
  * required: true

ilios_corebundle_userrole_form_type[users]:

  * type: choice
  * required: false

#### Response ####

id:

  * type: integer

users[]:

  * type: array of strings


### `DELETE` /api/v1/userroles/{id}.{_format} ###

_Delete a UserRole entity._

#### Requirements ####

**id**

**_format**

  - Requirement: xml|json|html


## /api/v1/users ##

### `GET` /api/v1/users.{_format} ###

_Get all User._

Get all User.

#### Requirements ####

**_format**

  - Requirement: xml|json|html

#### Filters ####

offset:

  * Requirement: \d+
  * Description: Offset from which to start listing notes.

limit:

  * Requirement: \d+
  * Description: How many notes to return.
  * Default: 20

order_by:

  * Requirement: 
  * Description: Order by fields. Must be an array ie. &order_by[name]=ASC&order_by[description]=DESC

filters:

  * Requirement: 
  * Description: Filter by fields. Must be an array ie. &filters[id]=3

#### Response ####

id:

  * type: integer

lastName:

  * type: string

firstName:

  * type: string

middleName:

  * type: string

email:

  * type: string

learningMaterials[]:

  * type: array of strings

publishEvents[]:

  * type: array of strings

reports[]:

  * type: array of strings

primarySchool:

  * type: string

directedCourses[]:

  * type: array of strings

learnerGroups[]:

  * type: array of strings

instructorUserGroups[]:

  * type: array of strings

instructorGroups[]:

  * type: array of strings

instructorIlmSessions[]:

  * type: array of strings

learnerIlmSessions[]:

  * type: array of strings

offerings[]:

  * type: array of strings

programYears[]:

  * type: array of strings

instructionHours[]:

  * type: array of strings

alerts[]:

  * type: array of strings

roles[]:

  * type: array of strings


### `POST` /api/v1/users.{_format} ###

_Create a User._

Create a User.

#### Requirements ####

**_format**

  - Requirement: xml|json|html

#### Parameters ####

ilios_corebundle_user_form_type:

  * type: object (UserType)
  * required: true

ilios_corebundle_user_form_type[lastName]:

  * type: string
  * required: true

ilios_corebundle_user_form_type[firstName]:

  * type: string
  * required: true

ilios_corebundle_user_form_type[middleName]:

  * type: string
  * required: false

ilios_corebundle_user_form_type[phone]:

  * type: string
  * required: false

ilios_corebundle_user_form_type[email]:

  * type: string
  * required: true

ilios_corebundle_user_form_type[addedViaIlios]:

  * type: boolean
  * required: true

ilios_corebundle_user_form_type[enabled]:

  * type: boolean
  * required: true

ilios_corebundle_user_form_type[ucUid]:

  * type: string
  * required: false

ilios_corebundle_user_form_type[otherId]:

  * type: string
  * required: false

ilios_corebundle_user_form_type[examined]:

  * type: boolean
  * required: true

ilios_corebundle_user_form_type[userSyncIgnore]:

  * type: boolean
  * required: true

ilios_corebundle_user_form_type[directedCourses]:

  * type: choice
  * required: false

ilios_corebundle_user_form_type[userGroups]:

  * type: choice
  * required: false

ilios_corebundle_user_form_type[instructorUserGroups]:

  * type: choice
  * required: false

ilios_corebundle_user_form_type[instructorGroups]:

  * type: choice
  * required: false

ilios_corebundle_user_form_type[instructorIlmSessions]:

  * type: choice
  * required: false

ilios_corebundle_user_form_type[learnerIlmSessions]:

  * type: choice
  * required: false

ilios_corebundle_user_form_type[offerings]:

  * type: choice
  * required: false

ilios_corebundle_user_form_type[programYears]:

  * type: choice
  * required: false

ilios_corebundle_user_form_type[alerts]:

  * type: choice
  * required: false

ilios_corebundle_user_form_type[roles]:

  * type: choice
  * required: false

#### Response ####

id:

  * type: integer

lastName:

  * type: string

firstName:

  * type: string

middleName:

  * type: string

email:

  * type: string

learningMaterials[]:

  * type: array of strings

publishEvents[]:

  * type: array of strings

reports[]:

  * type: array of strings

primarySchool:

  * type: string

directedCourses[]:

  * type: array of strings

learnerGroups[]:

  * type: array of strings

instructorUserGroups[]:

  * type: array of strings

instructorGroups[]:

  * type: array of strings

instructorIlmSessions[]:

  * type: array of strings

learnerIlmSessions[]:

  * type: array of strings

offerings[]:

  * type: array of strings

programYears[]:

  * type: array of strings

instructionHours[]:

  * type: array of strings

alerts[]:

  * type: array of strings

roles[]:

  * type: array of strings


## /api/v1/users/{id} ##

### `PATCH` /api/v1/users/{id}.{_format} ###

_Partial Update to a User._

Partial Update to a User.

#### Requirements ####

**id**

  - Type: integer
  - Description: User identifier.
**_format**

  - Requirement: xml|json|html

#### Parameters ####

ilios_corebundle_user_form_type:

  * type: object (UserType)
  * required: true

ilios_corebundle_user_form_type[lastName]:

  * type: string
  * required: true

ilios_corebundle_user_form_type[firstName]:

  * type: string
  * required: true

ilios_corebundle_user_form_type[middleName]:

  * type: string
  * required: false

ilios_corebundle_user_form_type[phone]:

  * type: string
  * required: false

ilios_corebundle_user_form_type[email]:

  * type: string
  * required: true

ilios_corebundle_user_form_type[addedViaIlios]:

  * type: boolean
  * required: true

ilios_corebundle_user_form_type[enabled]:

  * type: boolean
  * required: true

ilios_corebundle_user_form_type[ucUid]:

  * type: string
  * required: false

ilios_corebundle_user_form_type[otherId]:

  * type: string
  * required: false

ilios_corebundle_user_form_type[examined]:

  * type: boolean
  * required: true

ilios_corebundle_user_form_type[userSyncIgnore]:

  * type: boolean
  * required: true

ilios_corebundle_user_form_type[directedCourses]:

  * type: choice
  * required: false

ilios_corebundle_user_form_type[userGroups]:

  * type: choice
  * required: false

ilios_corebundle_user_form_type[instructorUserGroups]:

  * type: choice
  * required: false

ilios_corebundle_user_form_type[instructorGroups]:

  * type: choice
  * required: false

ilios_corebundle_user_form_type[instructorIlmSessions]:

  * type: choice
  * required: false

ilios_corebundle_user_form_type[learnerIlmSessions]:

  * type: choice
  * required: false

ilios_corebundle_user_form_type[offerings]:

  * type: choice
  * required: false

ilios_corebundle_user_form_type[programYears]:

  * type: choice
  * required: false

ilios_corebundle_user_form_type[alerts]:

  * type: choice
  * required: false

ilios_corebundle_user_form_type[roles]:

  * type: choice
  * required: false

#### Response ####

id:

  * type: integer

lastName:

  * type: string

firstName:

  * type: string

middleName:

  * type: string

email:

  * type: string

learningMaterials[]:

  * type: array of strings

publishEvents[]:

  * type: array of strings

reports[]:

  * type: array of strings

primarySchool:

  * type: string

directedCourses[]:

  * type: array of strings

learnerGroups[]:

  * type: array of strings

instructorUserGroups[]:

  * type: array of strings

instructorGroups[]:

  * type: array of strings

instructorIlmSessions[]:

  * type: array of strings

learnerIlmSessions[]:

  * type: array of strings

offerings[]:

  * type: array of strings

programYears[]:

  * type: array of strings

instructionHours[]:

  * type: array of strings

alerts[]:

  * type: array of strings

roles[]:

  * type: array of strings


### `GET` /api/v1/users/{id}.{_format} ###

_Get a User._

#### Requirements ####

**id**

**_format**

  - Requirement: xml|json|html

#### Response ####

id:

  * type: integer

lastName:

  * type: string

firstName:

  * type: string

middleName:

  * type: string

email:

  * type: string

learningMaterials[]:

  * type: array of strings

publishEvents[]:

  * type: array of strings

reports[]:

  * type: array of strings

primarySchool:

  * type: string

directedCourses[]:

  * type: array of strings

learnerGroups[]:

  * type: array of strings

instructorUserGroups[]:

  * type: array of strings

instructorGroups[]:

  * type: array of strings

instructorIlmSessions[]:

  * type: array of strings

learnerIlmSessions[]:

  * type: array of strings

offerings[]:

  * type: array of strings

programYears[]:

  * type: array of strings

instructionHours[]:

  * type: array of strings

alerts[]:

  * type: array of strings

roles[]:

  * type: array of strings


### `PUT` /api/v1/users/{id}.{_format} ###

_Update a User entity._

#### Requirements ####

**_format**

  - Requirement: xml|json|html
**id**


#### Parameters ####

ilios_corebundle_user_form_type:

  * type: object (UserType)
  * required: true

ilios_corebundle_user_form_type[lastName]:

  * type: string
  * required: true

ilios_corebundle_user_form_type[firstName]:

  * type: string
  * required: true

ilios_corebundle_user_form_type[middleName]:

  * type: string
  * required: false

ilios_corebundle_user_form_type[phone]:

  * type: string
  * required: false

ilios_corebundle_user_form_type[email]:

  * type: string
  * required: true

ilios_corebundle_user_form_type[addedViaIlios]:

  * type: boolean
  * required: true

ilios_corebundle_user_form_type[enabled]:

  * type: boolean
  * required: true

ilios_corebundle_user_form_type[ucUid]:

  * type: string
  * required: false

ilios_corebundle_user_form_type[otherId]:

  * type: string
  * required: false

ilios_corebundle_user_form_type[examined]:

  * type: boolean
  * required: true

ilios_corebundle_user_form_type[userSyncIgnore]:

  * type: boolean
  * required: true

ilios_corebundle_user_form_type[directedCourses]:

  * type: choice
  * required: false

ilios_corebundle_user_form_type[userGroups]:

  * type: choice
  * required: false

ilios_corebundle_user_form_type[instructorUserGroups]:

  * type: choice
  * required: false

ilios_corebundle_user_form_type[instructorGroups]:

  * type: choice
  * required: false

ilios_corebundle_user_form_type[instructorIlmSessions]:

  * type: choice
  * required: false

ilios_corebundle_user_form_type[learnerIlmSessions]:

  * type: choice
  * required: false

ilios_corebundle_user_form_type[offerings]:

  * type: choice
  * required: false

ilios_corebundle_user_form_type[programYears]:

  * type: choice
  * required: false

ilios_corebundle_user_form_type[alerts]:

  * type: choice
  * required: false

ilios_corebundle_user_form_type[roles]:

  * type: choice
  * required: false

#### Response ####

id:

  * type: integer

lastName:

  * type: string

firstName:

  * type: string

middleName:

  * type: string

email:

  * type: string

learningMaterials[]:

  * type: array of strings

publishEvents[]:

  * type: array of strings

reports[]:

  * type: array of strings

primarySchool:

  * type: string

directedCourses[]:

  * type: array of strings

learnerGroups[]:

  * type: array of strings

instructorUserGroups[]:

  * type: array of strings

instructorGroups[]:

  * type: array of strings

instructorIlmSessions[]:

  * type: array of strings

learnerIlmSessions[]:

  * type: array of strings

offerings[]:

  * type: array of strings

programYears[]:

  * type: array of strings

instructionHours[]:

  * type: array of strings

alerts[]:

  * type: array of strings

roles[]:

  * type: array of strings


### `DELETE` /api/v1/users/{id}.{_format} ###

_Delete a User entity._

#### Requirements ####

**id**

**_format**

  - Requirement: xml|json|html