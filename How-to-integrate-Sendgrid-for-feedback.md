![feedback](https://github.com/vibrant-data-labs/openmappr/raw/master/docs/images/feedback.png)

There is a small feedback widget in the lower right corner of OpenMappr.  To start receiving emails from this widget, you must perform the following steps.

### Set up a Sendgrid API
First you must create a [Sendgrid](https://sendgrid.com/) account. Then go [here](https://app.sendgrid.com/settings/api_keys) to add an API key.
### Configure OpenMappr settings
To use the API key you just created, add the following lines to your `.env` and fill in the values.
```
EMAIL_TO=
EMAIL_FROM=
SENDGRID_API_KEY=
```
And then restart the docker-compose stack, depending on which docker-compose file you are using.

Congratulations! Your users can now send feedback.