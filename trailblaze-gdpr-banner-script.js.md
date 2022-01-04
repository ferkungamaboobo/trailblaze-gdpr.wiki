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
    * `removeBanner()`: Remove the GDPR banner
    * `getGtmUserIDCookie()`: Get the `gtmUserId` cookie and push to the GTM DataLayer a matching `user_id` and `crm_id` variable
    * `gtagConsentGranted()`: Grant tracking consent
    * Console reports `Yes Granted:` and the full `document.cookie`

When a user clicks **No** on the GDPR banner, the following functions run:
* Console reports `No`
* `removeBanner()`: Remove the GDPR banner
* `clearAllCookies()`: Clear all cookies

When a user clicks **Yes** on the GDPR banner, the following functions run:
* Console reports `Yes`
* `removeBanner()`: Remove the GDPR banner
* `setGtmUserIDCookie()`: Set a `gtmUserId` cookie and push to the GTM dataLayer a matching `user_id` and `crm_id` variable
* `gtagConsentGranted()`: Grant tracking consent
* `setYesCookie()`: Set a `consentYes` cookie

## Functions
### `removeBanner()`
When this function runs, the following actions occur:
* Remove the banner
* Console reports `Banner Removed`

### `gtagConsentDefault()`
When this function runs, the following actions occur:
* Set the GTM `ads_data_redaction` setting to `true`
* Console reports `Ads Data Redaction Set to True`

### `gtagConsentGranted()`
When this function runs, the following actions occur:
* Update the GTM `consent` settings to:
  * 'ad_storage': 'granted'
  * 'analytics_storage': 'granted'
  * 'functionality_storage': 'granted'
  * 'personalization_storage': 'granted'
  * 'security_storage': 'granted'
* Console reports `Consent Updated to Granted`
* Set the GTM `ads_data_redaction` setting to `false`
* Console reports `Ads Data Redaction Set to False`
* Push to the GTM dataLayer a `consent_granted` event

### `clearAllCookies()`
This function is from https://stackoverflow.com/a/33366171.

For all cookies on the hostname, it sets the expiry of the cookie to 1/1/1970 at 1 second past midnight GMT, immediately expiring all cookies.

### `setYesCookie()`
When this function runs, the following actions occur:
* Create a `consentYes` cookie with a 30-day expiry
* Console reports `Yes Cookie Set`

### `random128hex()`
This function is from https://gist.github.com/thejoshwolfe/4651921

Create 8 random 16-bit hexadecimal numbers, then join them to create a UUID for use in the `gtmUserId` cookie and the `user_id` and `crm_id` GTM dataLayer pushes.

### `getCookie()`
This function is from https://stackoverflow.com/a/49224652

Split the cookie by `;`, then split the cookie by `=`, and then return what's after the `=` for a given cookie name.

### `setGtmUserIDCookie()`
When this function runs, the following actions occur:
* Create a UUID using `random128Hex()` and set it to a string
* Push that UUID to the GTM dataLayer as a `user_id` and `crm_id`
* Console reports `User ID Set`

### `getGtmUserIDCookie()`
When this function runs, the following actions occur:
* If the `gtmUserID` cookie is found, push that cookie to the GTM dataLayer as a `user_id` and `crm_id`
* If not, run `setGtmUserIDCookie()`