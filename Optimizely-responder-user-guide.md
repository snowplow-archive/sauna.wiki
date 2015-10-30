<a name="top" />

[**HOME**](Home) > [**GUIDE FOR ANALYSTS**](Setting-up-Snowplow) > [**Responders**](Responders-for-analysts) > [**Optimizely responder user guide**](Optimizely responder user guide)

_See also:_ [Optimizely responder setup guide](Optimizely responder setup guide)

## Contents

- 1. [Overview](#overview)
- 2. [Responder actions](#responder-actions)
  - 2.1 [Tracker compatibility](#compatibility)  
  - 2.2 [Dependencies](#dependencies)
- 3. [Setup](#setup)
  - 3.1 [CocoaPods](#cocoapods)
  - 3.2 [Manual setup](#manual_setup)

<a name="overview" />
## 1. Overview

This Sauna responder lets you export user-level data from your event warehouse and upload these to [Optimizely] [optimizely] as a [targeting list] [optimizely-targeting-lists-tutorial] for A/B testing.

<a name="responder-actions" />
## 2. Responder actions

Currently this responder only supports one action:

| File landing path for Sauna      | Action performed in Optimizely                                  |
|----------------------------------|-----------------------------------------------------------------|
| `com.optimizely/targeting_lists` | [Create/update Targeting List] [optimizely-targeting-lists-api] |

### 2.1 Create/update Targeting List

#### 2.1.1 Overview

This responder path lets you export user-level data from your event warehouse and upload these to Optimizely as a [targeting list] [optimizely-targeting-lists-tutorial] for A/B testing.

Optimizely supports lists which identify users for targeting based on:

1. A cookie
2. A query string
3. A zip code

#### 2.1.2 File landing path

The format for the path where files should land is:

    <sauna root>/com.optimizely/targeting_lists/tsv:*/<sub-folders/..>

Notes on this:

* Your `<sauna root>` will be an S3 bucket/path or local folder as appropriate
* Currently `tsv` (for tab-separated values) is the only supported input format
* Currently you must specify all fields in the TSV, per the `:*`
* You can add as many sub-folders as required to prevent clashes with other Sauna users

#### 2.1.3 File input format

At the responder path, you must upload files which take the following format:

    "<project_id>"\t"<name>"\t"<description>"\t"<list_type>"\t"<key_fields>"\t"<list_contents>"\n

Where:

*
*
*
*

#### 2.1.4 Response algorithm

Sauna will take the file(s) found at the file landing path and convert them into call(s) to the Optimizely XXX API.

All lines which relate to a given `project-id` `list-name` and `cookie-name` pair will translate into a single API call.





#### 2.1.5 Troubleshooting

If you attempt to use more than one `<cookie name>` against the same `<xxx>`, the response will fail and trigger an incident. All rows will be checked, so in this case *no* lists will have been created in Optimizely.

If you attempt to send more than XXX bytes against a single list, the response will fail and trigger an incident for each list which failed. In other words, some lists may process through fine.

#### 2.1.6 Usage examples

##### 2.1.6.1 Local folder

Assuming that your Sauna root is set to ``: 

File example:

    dec_ab_group    acme_user_cookie    123
    dec_ab_group    acme_user_cookie    456
    dec_ab_group    acme_user_cookie    789
    jan_ab_group    acme_user_cookie    abc
    jan_ab_group    acme_user_cookie    456
    jan_ab_group    acme_user_cookie    def

##### 2.1.6.2 Redshift UNLOAD

Redshift example:

```sql
UNLOAD FROM xxx BLAH
```

##### 2.1.6.3 Implementation

To come.

From the file example above, the following calls to Optimizely would be made:

```
$ curl xxx
```


[optimizely]: https://www.optimizely.com/
[optimizely-targeting-lists-tutorial]: https://help.optimizely.com/hc/en-us/articles/206197347-Uploaded-Audience-Targeting-Create-audiences-based-on-lists-of-data
[optimizely-targeting-lists-api]: http://developers.optimizely.com/rest/reference/index.html#create-list
