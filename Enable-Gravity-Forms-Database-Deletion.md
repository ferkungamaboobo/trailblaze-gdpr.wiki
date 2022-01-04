## Implementation
1. Navigate to "Gravity Forms Settings" under the "GDPR Settings" settings page.
1. Check the box that says **Enable Gravity Forms Database Deletion**

## Caveats
* This only works with Gravity Forms.

***

## Code Output

There is no visible code output from this. 

If the `consentYes` cookie is not set on the server level, the code connects with the `gform_after_submission` hook, adding a `delete_after_submission()` function that uses the Gravity Forms API to delete the entry for the form submission that triggered that hook.

Else, nothing runs.

For debugging, there is a commented out action added to `wp_footer` that echoes `text consentcookie not set` when the `consentYes` cookie is not set at the server level.


***

## Link to file on GitHub

https://github.com/ferkungamaboobo/trailblaze-gdpr/blob/main/trailblaze-gdpr/gravity-forms-integration/gravity-forms-integration.php