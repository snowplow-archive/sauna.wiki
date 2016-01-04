<a name="top" />

[**HOME**](Home) > [**GUIDE FOR ANALYSTS**](Guide-for-analysts) > [**Responders**](Responders-for-analysts) > [**SendGrid responder user guide**](SendGrid-responder-user-guide)

_See also:_ [SendGrid responder setup guide](SendGrid-responder-setup-guide)

## Contents

- 1. [Overview](#overview)
- 2. [Responder actions](#responder-actions)
  - 2.1 [Upload recipients (batch)](#upload-recipients)
    - 2.1.1 [Overview](#2-1-overview)
    - 2.1.2 [File landing path](#2-1-file-landing-path)
    - 2.1.3 [File input format](#2-1-file-input-format)
    - 2.1.4 [Response algorithm](#2-1-response-algorithm)
      - 2.1.4.1 [Splitting into groups of 1,000](#2-1-grouping)
      - 2.1.4.2 [Making the POST request](#2-1-post)
      - 2.1.4.3 [Respecting rate-limiting](#2-1-rate-limiting)
      - 2.1.4.3 [Handling failed recipients](#2-1-failures)
    - 2.1.5 [Troubleshooting](#2-1-troubleshooting)
    - 2.1.6 [Usage examples](#2-1-usage-examples)
      - 2.1.6.1 [Our custom fields](#2-1-our-custom-fields)
      - 2.1.6.2 [Local folder](#2-1-local-folder)
      - 2.1.6.3 [Redshift UNLOAD](#2-1-redshift-unload)
      - 2.1.6.4 [Implementation](#2-1-implementation)

<a name="overview" />
## 1. Overview

This Sauna responder lets you export user-level data from your event warehouse and upload this data to [SendGrid] [sendgrid] for use in email marketing.

<a name="responder-actions" />
## 2. Responder actions

Currently this responder only supports one action:

| File landing path for Sauna         | Action performed in SendGrid                     |
|-------------------------------------|--------------------------------------------------|
| `com.sendgrid.contactdb/recipients` | Upload recipients using the Contacts API (batch) |

<a name="upload-recipients" />
### 2.1 Upload recipients (batch)

<a name="2-1-overview" />
#### 2.1.1 Overview

This responder path lets you upload email recipients into the SendGrid [Contacts Database] [sendgrid-contacts], which is part of the SendGrid [Marketing Campaigns] [sendgrid-marketing-campaigns] suite. This responder path uses the SendGrid [Contacts API] [sendgrid-contacts-api].

<a name="2-1-file-landing-path" />
#### 2.2.1 File landing path

The format for the path where files should land is:

    <sauna_landing_root>/com.sendgrid.contactdb/recipients/v1/tsv:<attribute_1>,<attribute_2>,<attribute_3>,.../<sub_folders/...>

Notes on this:

* Your `<sauna_landing_root>` will be an S3 bucket/path or local folder as appropriate
* `com.sendgrid.contactdb/recipients` specifies our responder action
* This is `v1`, version 1, of this responder path
* Currently `tsv` (for tab-separated values) is the only supported input format
* Because the SendGrid [Contacts Database] [sendgrid-contacts], lets you define custom fields, you must list each of the fields you want to upload after the `tsv:` prefix. You must include the `email` field
* You can add as many sub-folders as required to prevent clashes with other Sauna users in your organization

<a name="2-1-file-input-format" />
#### 2.2.3 File input format

At the responder path, you must upload files which contain:

* Tab (`\t`)-separated values encoded in double quotation marks (`"`)
* Rows separated by newlines (`\n`)

Fields should be as follows:

    "<attribute_1>"\t"<attribute_2>"\t"<attribute_3>"\t"<...>"\n

Where:

* The order of `<attribute>`s exactly matches the order given in your `tsv:` file landing path
* The value for each `<attribute>` exactly matches the datatype in your datasource configuration
* One of the columns must be for the `email` (it doesn't have to be the first column however)

<a name="2-1-response-algorithm" />
#### 2.1.4 Response algorithm

Sauna will take the file(s) found at the file landing path and:

1. Split each file and split it into groups of 1,000 recipients
2. For each group, perform a `POST` request to the `v3/contactdb/recipients` API endpoint
3. Transparently respect SendGrid rate limiting
4. Parse the SendGrid response to identify any failed rows and record those to the `<sauna_failure_path>` (out of scope for Sauna v1)

Let's go through each of these steps in turn:

<a name="2-1-grouping" />
##### 2.1.4.1 Splitting into groups of 1,000

Sauna will split each file into groups of 1,000 email recipients.

<a name="2-1-post" />
##### 2.1.4.2 Making the POST request

Sauna will make a `POST` request for each group to the `v3/contactdb/recipients` API endpoint.

To format the fields correctly in the `POST` body, Sauna will first make a `GET` request to the `v3/contactdb/custom_fields` endpoint. This will yield the type information for each custom field, which Sauna will then use to correctly format the recipient `POST` requests.

<a name="2-1-rate-limiting" />
##### 2.1.4.3 Respecting rate-limiting

SendGrid only allows 3 `POST` requests to the recipients endpoint every 2 seconds, making an effective maximum upload rate of 1,500 recipients per second. Sauna will respect this rate-limit, performing backoff-and-retry for failed `POST`s.

<a name="2-1-failures" />
##### 2.1.4.4 Handling failed recipients

SendGrid's response to each `POST` request reports on any failures in the group, providing their index in the uploaded group and the associated error message. Handling this is out of scope of Sauna v1.

<a name="2-1-troubleshooting" />
#### 2.1.5 Troubleshooting

Make sure that your listing of attributes in your file landing path exactly matches the column order of your exported data.

Don't attempt to reformat your timestamps into the format of the attribute's datetime; leave it as-is and Sauna will handle the conversion.

Remember that Sauna can only upload 1,500 recipients per second, so a large batch of recipients could take some minutes to complete.

<a name="2-2-usage-examples" />
#### 2.2.6 Usage examples

<a name="2-2-our-custom-fields" />
##### 2.2.6.1 Our custom fields

Let's imagine that we have configured the following custom fields in SendGrid:

| Name             | Datatype |
|------------------|----------|
| `birthday`       | `date`   |
| `middle_name`    | `text`   |
| `favorite_numer` | `number` |
| `when_promoted`  | `date`   |
| `city`           | `text`   |

Let's now populate this datasource using Sauna.

<a name="2-2-local-folder" />
##### 2.2.6.2 Local folder

To come

<a name="2-1-redshift-unload" />
##### 2.1.6.3 Redshift UNLOAD

To come

<a name="2-1-implementation" />
##### 2.1.6.4 Implementation

To come

[sendgrid]: https://sendgrid.com/
[sendgrid-contacts-api]: https://sendgrid.com/docs/API_Reference/Web_API_v3/Marketing_Campaigns/contactdb.html
[sendgrid-marketing-campaigns]: https://sendgrid.com/docs/User_Guide/Marketing_Campaigns/index.html
[sendgrid-contacts]: https://sendgrid.com/docs/User_Guide/Marketing_Campaigns/contacts.html
