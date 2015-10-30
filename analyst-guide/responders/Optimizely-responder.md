# Optimizely responder

## 1. Overview

This Sauna responder lets you export user-level data from your event warehouse and upload these to [Optimizely] [optimizely] as a [targeting list] [optimizely-targeting-lists-tutorial] for A/B testing.

## 2. Responder actions

Currently this responder only supports one action:

| Action                       | Sauna path                       |
|------------------------------|----------------------------------|
| Create/update Targeting List | `com.optimizely/targeting_lists` |

### 2.1 Create/update Targeting List

#### 1.1 Overview

This responder path lets you export cookie IDs from your event warehouse and submit these to Optimizely via XXX.

#### 1.2 Path format

The path format is:

    <sauna root>/com.optimizely/targeting_lists/tsv:*/<sub-folders/..>

Notes on this:

* Your `<sauna root>` will be an S3 bucket/path or local folder as appropriate
* Currently `tsv` (for tab-separated values) is the only supported input format
* Currently you must specify all fields in the TSV, per the `:*`
* You can add as many sub-folders as required to prevent clashes with other Sauna users

#### 1.2 API reference

This responder path uses the XXXX Optimizely API.

#### 1.3 Input format

At the responder path, you must upload files which take the following format:

    "<list-name>"TAB"<cookie-name>"TAB"<cookie-value>"NEWLINE

File example:

    dec_ab_group    acme_user_cookie    123
    dec_ab_group    acme_user_cookie    456
    dec_ab_group    acme_user_cookie    789
    jan_ab_group    acme_user_cookie    abc
    jan_ab_group    acme_user_cookie    456
    jan_ab_group    acme_user_cookie    def

Redshift example:

```sql
UNLOAD FROM xxx BLAH
```

#### 1.4 Response algorithm

Sauna will take the file(s) found at the responder path and convert them into call(s) to the Optimizely XXX API. All lines which relate to a given `list-name` and `cookie-name` pair will translate into a single API call.

From the file example above, the following calls to Optimizely would be made:

```
$ curl xxx
```



#### 1.5 Troubleshooting

If you attempt to use more than one `<cookie name>` against the same `<xxx>`, the response will fail and trigger an incident. All rows will be checked, so in this case *no* lists will have been created in Optimizely.

If you attempt to send more than XXX bytes against a single list, the response will fail and trigger an incident for each list which failed. In other words, some lists may process through fine.

####

#### 1.4 Example (Redshift)



## For the devopser

### Configuration

This receiver is configured by a self-describing JSON which conforms to the JSON Schema XXXX.

Here is an example:

```json

```

## Receiver paths


```
<your root>
```

[optimizely]: https://www.optimizely.com/
[optimizely-targeting-lists-tutorial]: https://help.optimizely.com/hc/en-us/articles/206197347-Uploaded-Audience-Targeting-Create-audiences-based-on-lists-of-data
[optimizely-targeting-lists-api]: http://developers.optimizely.com/rest/reference/index.html#create-list
