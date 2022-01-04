To enable all the features of the plugin a number of updates are needed for Google Tag Manager.

There is one further edit to Google Analytics required to enable all the features of the plugin. See the Configuring Google Analytics [wiki page](https://github.com/ferkungamaboobo/trailblaze-gdpr/wiki/Configuring-Google-Analytics/).

## Admin
The admin settings enable the consent settings in GTM.

### Container Settings
* Additional Settings: Enable consent overview

## Variables
The variables receive the user_id and crm_id variables for GA4 and Universal Analytics.

### CRM ID Variable
* Variable Type: Data Layer Variable
* Data Layer Variable Name: crm_id
* Data Layer Version: Version 2

### User ID Variable
* Variable Type: Data Layer Variable
* Data Layer Variable Name: user_id
* Data Layer Version: Version 2 

### Google Analytics Settings
* Custom Dimensions
  * Index: 1
    * Dimension Value: {{user_id}}
  * Index: 2
    * Dimension Value: {{crm_id}}

## Triggers
The triggers enable the consent initialization trigger (not used in the plugin) and read the `consent_granted` event as a custom event.

### Consent Initialization
* Trigger Type: Consent Initialization

### Consent Granted
* Trigger Type: Custom Event
* Event Name: consent_granted

## Changes to Tags
The changes to the tags enable consent checks, change the trigger from Pageview to Consent Granted, and enable User ID tracking for GA4.

### Google Analytics: Universal Analytics 
* Additional Consent Checks: No additional consent required
* Trigger: Consent Granted

### Google Analytics: GA4 Configuration
* Additional Consent Checks: No additional consent required
* Trigger: Consent Granted
* Fields to set
  * Field Name: user_id
    * Value: {{User ID Variable}}
* User Properties
  * Field Name: crm_id
    * Value: {{CRM ID Variable}}