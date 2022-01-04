You can view the source at https://github.com/ferkungamaboobo/trailblaze-gdpr/blob/main/trailblaze-gdpr/gdpr-banner/trailblaze-gdpr-banner-script.js.

## User Path

When the script loads, the following functions happen:
* Console reports `banner script loaded`
* `gtagConsentDefault()`
  * Google Tag Manager is set to redact ads data
  * Console reports `Ads Data Redaction Set to True`
* `gdprBannerButtonEvents()`
  * Click Event listeners are set on the **Yes** and **No** buttons in the GDPR banner
* `yesCookieSet()`
  * If there is a `consentYes` cookie set in `document.cookie`:
    * Remove the GDPR banner
    * Get the `gtmUserId` cookie and push to the GTM DataLayer a matching `user_id` and `crm_id` variable
    * Grant tracking consent
    * Console reports `Yes Granted:` and the full `document.cookie`

When a user clicks **No** on the GDPR banner, the following functions run:
* Console reports `No`
* Remove the GDPR banner
* Clear all cookies

When a user clicks **Yes** on the GDPR banner, the following functions run:
* Console reports `Yes`
* Remove the GDPR banner
* Set a `gtmUserId` cookie and push to the GTM DataLayer a matching `user_id` and `crm_id` variable
* Grant tracking consent
* Set a `consentYes` cookie

## Functions