## Implementation
1. Navigate to "GDPR Banner Settings" under the "GDPR Settings" settings page.
1. Check the box that says **Enable GDPR Banner**

## Caveats
* This creates elements on every page
* If using Elementor, the styling uses `var(--e-global-color-primary)` and `var(--e-global-color-accent`) as the first option in the color stack.


***

## Code Output

The code connects with `wp_footer`, `wp_enqueue_scripts` in the header, and `wp_enqueue_scripts` in the footer.

### Adds:

#### Banner HTML to `wp_footer`

	<div id="gdpr"><div>
		<h2><span>Would you like to enable cookies?</span></h2>
		<div><button id="gdpr-yes">Yes</button><button id="gdpr-no">No</button></div>
	</div></div>

#### CSS Stylesheet to `wp_enqueue_scripts` in the header

	<link rel='stylesheet' id='trailblaze-gdpr-banner-css'  href='https://domain.com/wp-content/plugins/trailblaze-gdpr/gdpr-banner/trailblaze-gdpr-banner-styles.css?ver=5.8.2' type='text/css' media='all' />

This file can be viewed at (https://github.com/ferkungamaboobo/trailblaze-gdpr/blob/main/trailblaze-gdpr/gdpr-banner/trailblaze-gdpr-banner-styles.css).

#### Javascript File to `wp_enqueue_scripts` in the footer

	<script type='text/javascript' src='https://domain.com/wp-content/plugins/trailblaze-gdpr/gdpr-banner/trailblaze-gdpr-banner-script.js' id='trailblaze_gdpr_banner_script-js'></script>

This file can be viewed at https://github.com/ferkungamaboobo/trailblaze-gdpr/blob/main/trailblaze-gdpr/gdpr-banner/trailblaze-gdpr-banner-script.js.

The scripts are explained at the script's [Wiki page](https://github.com/ferkungamaboobo/trailblaze-gdpr/wiki/trailblaze-gdpr-banner-script.js)

***

## Link to file on GitHub

https://github.com/ferkungamaboobo/trailblaze-gdpr/blob/main/trailblaze-gdpr/gdpr-banner/gdpr-banner.php