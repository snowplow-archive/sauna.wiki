<a name="top" />

[**HOME**](Home) > [**GUIDE FOR ANALYSTS**](Setting-up-Snowplow) > [**Responders**](Responders-for-analysts) > [**Optimizely responder user guide**](Optimizely responder user guide)

_See also:_ [Optimizely responder setup guide](Optimizely responder setup guide)

## Contents

- 1. [Overview](#overview)
- 2. [Responder actions](#responder-actions)
  - 2.1 [Create/update Targeting List](#targeting-list)  
    - 2.1.1 [Overview](#overview)
    - 2.1.2 [File landing path](#file-landing-path)
    - 2.1.3 [File input format](#file-input-format)
    - 2.1.4 [Response algorithm](#response-algorithm)
    - 2.1.5 [Troubleshooting](#troubleshooting)
    - 2.1.6 [Usage examples](#usage-examples)
      - 2.1.6.1 [Local folder](#local-folder)
      - 2.1.6.2 [Redshift UNLOAD](#redshift-unload)
      - 2.1.6.3 [Implementation](#implementation)

<a name="overview" />
## 1. Overview

This Sauna responder lets you export user-level data from your event warehouse and upload this data to [Optimizely] [optimizely] as a [targeting list] [optimizely-targeting-lists-tutorial] for A/B testing.

<a name="responder-actions" />
## 2. Responder actions

Currently this responder only supports one action:

| File landing path for Sauna      | Action performed in Optimizely                                  |
|----------------------------------|-----------------------------------------------------------------|
| `com.optimizely/targeting_lists` | [Create/update Targeting List] [optimizely-targeting-lists-api] |

<a name="targeting-list" />
### 2.1 Create/update Targeting List

<a name="overview" />
#### 2.1.1 Overview

This responder path lets you export user-level data from your event warehouse and upload these to Optimizely as a [targeting list] [optimizely-targeting-lists-tutorial] for A/B testing.

Optimizely supports lists which identify users for targeting based on:

1. A cookie
2. A query string
3. A zip/postal code

<a name="file-landing-path" />
#### 2.1.2 File landing path

The format for the path where files should land is:

    <sauna root>/com.optimizely/targeting_lists/tsv:*/<sub-folders/..>

Notes on this:

* Your `<sauna root>` will be an S3 bucket/path or local folder as appropriate
* `com.optimizely/targeting_lists` specifies our responder action
* Currently `tsv` (for tab-separated values) is the only supported input format
* Currently you must specify all fields in the TSV, per the `:*`
* You can add as many sub-folders as required to prevent clashes with other Sauna users in your organization

<a name="file-input-format" />
#### 2.1.3 File input format

At the responder path, you must upload files which contain:

* Tab (`\t`)-separated values encoded in double quotation marks (`"`)
* Rows separated by newlines (`\n`)

Fields should be as follows:

    "<project_id>"\t"<list_name>"\t"<list_description>"\t"<list_type>"\t"<key_fields>"\t"<value>"\n

Where:

* `<project_id>` is your Optimizely project ID, e.g. `456`
* `<list_name>` is the name of your targeting list (must be unique within this project), e.g. `List_1`
* `<list_description>` is the description for your list, e.g. `Description of List_1`
* `<list_type>` must be `1` for a cookie, `2` for a query string, `3` for a zip/postal code
* `<key_fields>` is a comma-separated list of cookie names (if `<list_type>` is `1`), or query parameters (if `<list_type>` is `2`) to target on. Leave empty if `<list_type>` is `3`
* `<value>` should contain a single element to add to the list

<a name="response-algorithm" />
#### 2.1.4 Response algorithm

Sauna will take the file(s) found at the file landing path and convert them into [Create/update Targeting List] [optimizely-targeting-lists-api] call(s) to the Optimizely API.

All lines which relate to a given `<project_id>` and `<list_name>` pair will translate into a single API call (with all `<values>` concatenated with commas into the underlying API's `list_content` property).

<a name="troubleshooting" />
#### 2.1.5 Troubleshooting

For a given `<project_id>` and `<list_name>` pair, the `<list_description>`, `<list_type>` and `<key_fields>` **must** be identical across all rows. Otherwise the creation of this list will fail and an incident will be triggered. Other lists will be created okay.

If you attempt to upload a single list larger than 5MB, the creation of this list will fail and trigger an incident. Other lists will be created okay.

<a name="usage-examples" />
#### 2.1.6 Usage examples

<a name="local-folder" />
##### 2.1.6.1 Local folder

Assuming that your Sauna root is set to local folder `/opt/sauna`, and the file lands in:

    /opt/sauna/com.optimizely/targeting_lists/tsv:*/marketing-team/mary/new-lists.tsv

Contents of `new-lists.tsv` are as follows:

    "456"    "dec_ab_group"    "December 2015 A/B group"    "1"    "login,signup"    "38071d80-1f03-4c50-ba94-f3daafd5a8c0"
    "456"    "dec_ab_group"    "December 2015 A/B group"    "1"    "login,signup"    "d6cf1245-352c-4fa6-acf3-f985e7c4d785"
    "456"    "dec_ab_group"    "December 2015 A/B group"    "1"    "login,signup"    "8b2e5bd6-05cf-47b9-a26c-940e9b2345ba"
    "456"    "jan_ab_group"    "January 2016 A/B group"    "3"        "90210"
    "456"    "jan_ab_group"    "January 2016 A/B group"    "3"        "10065"
    "456"    "jan_ab_group"    "January 2016 A/B group"    "3"        "07620"

Here we can see that Mary in the Marketing Department wants to create two new lists both in project `456`:

1. Mary has 3 users identified by cookies holding UUIDs to add to her `dec_ab_group` targeting list
2. Mary has 3 users identified by US zip codes to add to her `jan_ab_group` targeting list

<a name="redshift-unload" />
##### 2.1.6.2 Redshift UNLOAD

[`UNLOAD`] [unload] is a Redshift SQL command which lets you export the contents of a `SELECT` statement to Amazon S3 for further processing.

Assuming that your Sauna root is set to S3 folder `s3://my-sauna-bucket/prod` and you run the following SQL:

```sql
CREATE TABLE targeting_lists (
  project_id       varchar(256) NOT NULL,
  list_name        varchar(256) NOT NULL,
  list_description varchar(256) NOT NULL,
  list_type        smallint     NOT NULL,
  key_fields       varchar(256)     NULL,
  value            varchar(256) NOT NULL
);

INSERT INTO targeting_lists VALUES
  ('456', 'dec_ab_group', 'December 2015 A/B group', 1, 'login,signup', '38071d80-1f03-4c50-ba94-f3daafd5a8c0'),
  ('456', 'dec_ab_group', 'December 2015 A/B group', 1, 'login,signup', 'd6cf1245-352c-4fa6-acf3-f985e7c4d785'),
  ('456', 'dec_ab_group', 'December 2015 A/B group', 1, 'login,signup', '8b2e5bd6-05cf-47b9-a26c-940e9b2345ba'),
  ('456', 'jan_ab_group', 'January 2016 A/B group', 3, null, '90210'),
  ('456', 'jan_ab_group', 'January 2016 A/B group', 3, null, '10065'),
  ('456', 'jan_ab_group', 'January 2016 A/B group', 3, null, '07620');

UNLOAD ('select * from targeting_lists')
  TO 's3://my-sauna-bucket/prod/com.optimizely/targeting_lists/tsv:*/marketing-team/mary'
  CREDENTIALS 'aws_access_key_id=<access-key-id>;aws_secret_access_key=<secret-access-key>'
  DELIMITER AS '\t'
  ADDQUOTES;
```

Again, this will export Mary's two marketing lists to Amazon S3, where Sauna is waiting to detect this file landing and upload to Optimizely. 

<a name="implementation" />
##### 2.1.6.3 Implementation

From the example above, the following two `PUT` calls to Optimizely would be made, creating two new targeting lists:

```json
$ curl \
  -H "Token: abcdefghijklmnopqrstuvwxyz:123456" \
  -H "Content-Type: application/json" \
  -d '{"name":"dec_ab_group","description":"December 2015 A/B group","list_type":1,"key_fields":"login,signup","list_content":"38071d80-1f03-4c50-ba94-f3daafd5a8c0,d6cf1245-352c-4fa6-acf3-f985e7c4d785,8b2e5bd6-05cf-47b9-a26c-940e9b2345ba","format":"csv"}' \
  -X PUT "https://www.optimizelyapis.com/experiment/v1/targeting_lists/456/"
$ curl \
  -H "Token: abcdefghijklmnopqrstuvwxyz:123456" \
  -H "Content-Type: application/json" \
  -d '{"name":"jan_ab_group","description":"December 2015 A/B group","list_type":3,"key_fields":null,"list_content":"90210,10065,07620","format":"csv"}' \
  -X PUT "https://www.optimizelyapis.com/experiment/v1/targeting_lists/456/"
```

[optimizely]: https://www.optimizely.com/
[optimizely-targeting-lists-tutorial]: https://help.optimizely.com/hc/en-us/articles/206197347-Uploaded-Audience-Targeting-Create-audiences-based-on-lists-of-data
[optimizely-targeting-lists-api]: http://developers.optimizely.com/rest/reference/index.html#create-list
[unload]: http://docs.aws.amazon.com/redshift/latest/dg/r_UNLOAD.html