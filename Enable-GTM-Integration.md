## Implementation
1. Navigate to "Google Tag Manager Settings" under the "GDPR Settings" settings page.
1. Check the box that says **Enable GTM Integration**
1. Enter the code after the "GTM" from the GTM container ID in the "GTM Container ID" field.

## Caveats
* This will not validate the Container ID.
* Do not include the "GTM" in the "GTM Container ID" field.
* This revokes consent by default in the HTML of the page. The consent is only granted via JavaScript functions later.
* There are additional actions to take to have GTM work correctly. Please see the Configuring Tag Manager [wiki page](https://github.com/ferkungamaboobo/trailblaze-gdpr/wiki/Configuring-Tag-Manager).


***

## Code Output

The code connects with `wp_head` and `wp_footer`.

### Adds:

#### GTM `<head>` Code to `wp_head`
	<script>
		// Define dataLayer and the gtag function.
		window.dataLayer = window.dataLayer || [];
		function gtag(){dataLayer.push(arguments);}
		\r\n";
		// Default ad_storage to 'denied'.
		gtag('consent', 'default', {
			'ad_storage': 'denied',
			'analytics_storage': 'denied',
			'functionality_storage': 'denied',
			'personalization_storage': 'denied',
			'security_storage': 'denied'
		});
	</script>
	
	<!-- Google Tag Manager -->
	<script>(function(w,d,s,l,i){w[l]=w[l]||[];w[l].push({'gtm.start':
	new Date().getTime(),event:'gtm.js'});var f=d.getElementsByTagName(s)[0],
	j=d.createElement(s),dl=l!='dataLayer'?'&l='+l:'';j.async=true;j.src=
	'https://www.googletagmanager.com/gtm.js?id='+i+dl;f.parentNode.insertBefore(j,f);
	})(window,document,'script','dataLayer','GTM-4LPH4NM');</script>
	 <!-- End Google Tag Manager -->



#### GTM `<body>` Code to `wp_footer`

	<!-- Google Tag Manager (noscript) -->
	<noscript><iframe src="https://www.googletagmanager.com/ns.html?id=GTM-GTM-4LPH4NM" "height="0" width="0" style="display:none;visibility:hidden"></iframe></noscript>
	<!-- End Google Tag Manager (noscript) -->

***

## Link to file on GitHub

https://github.com/ferkungamaboobo/trailblaze-gdpr/blob/main/trailblaze-gdpr/google-tag-manager-integration/google-tag-manager-integration.php