<a name="top" />

[**HOME**](Home) > [**GUIDE FOR ANALYSTS**](Guide-for-analysts) > [**Responders**](Responders-for-analysts) > [**Urban Airship Responder user guide**](Urban-Airship-Responder-user-guide)

_See also:_ [[Urban Airship Responder setup guide]]

<a name="overview" />
## 1. Overview

This Sauna responder lets you export device-level data from your event warehouse and upload this data to [Urban Airship] [urban-airship] ready for push notifications and other customer messaging.

<a name="responder-actions" />
## 2. Responder actions

Currently this responder supports one actions:

| File landing path for Sauna     | Action performed in Optimizely |
|---------------------------------|--------------------------------|
| `com.urbanairship/static_lists` | Upload a static list (batch)   |

<a name="targeting-list" />
### 2.1 Upload one or more targeting lists (batch)

<a name="2-1-overview" />
#### 2.1.1 Overview

This responder path lets you export device-level data from your event warehouse and upload these to Urban Airship as one or more [static lists] [static-list-api] for push notifications.

Urban Airship supports lists which identify devices for messaging based on:

1. The type of identifier you wish to upload
2. The value of identifier you wish to upload

For more information on static lists, see the [Urban Airship tutorial] [static-list-tutorial].

<a name="2-1-file-landing-path" />
#### 2.1.2 File landing path

The format for the path where files should land is:

    <sauna_landing_root>/com.urbanairship/static_lists/v1/tsv:*/<sub_folders/...>

Notes on this:

* Your `<sauna_landing_root>` will be an S3 bucket/path or local folder as appropriate
* `com.urbanairship/static_lists` specifies our responder action
* This is `v1`, version 1, of this responder path
* Currently `tsv` (for tab-separated values) is the only supported input format
* Currently your files must all the fields required by the [static lists API] [static-lists-api], hence the `tsv:*`
* You can add as many sub-folders as required to prevent clashes with other Sauna users in your organization

<a name="2-1-file-input-format" />
#### 2.1.3 File input format

At the responder path, you must upload files which contain:

* Tab (`\t`)-separated values encoded in double quotation marks (`"`)
* Rows separated by newlines (`\n`)

Fields should be as follows:

    "<application_key>"\t"<list_name>"\t"<identifier_type>"\t"<identifier>"\n

Where:

* `<application_key>` is the unique identifier for your application project ID, e.g. `xxx`
* `<list_name>` is the name of your existing static list, e.g. `List_1`
* `<identifier_type>` is the type of this identifier, one of `alias`, `named_user`, `ios_channel`, `android_channel`, or `amazon_channel`
* `<identifier>` is the associated identifier you want to send to

[urban-airship]: http://urbanairship.com/
[static-list-api]: http://docs.urbanairship.com/api/ua.html#static-lists
[static-list-tutorial]: http://docs.urbanairship.com/topic-guides/static-lists-api.html
