=== WEN Logo Slider ===
Contributors: WEN Solutions
Donate link: http://wensolutions.com
Tags: carousel, logo, slider, image carousel, logo carousel, logo showcase, logo slide, logo slide show, logo slider, logo slideshow, responsive,
Requires at least: 5.9
Tested up to: 7.2
Requires PHP: 7.4
Stable tag: 3.8
License: GPLv2 or later
License URI: http://www.gnu.org/licenses/gpl-2.0.html

Simple responsive logo slider for your WordPress site

== Description ==

<h3>WEN Logo Slider</h3>
WEN Logo Slider by WEN Solutions, is a simple solution for carousel-based affiliation , in mind, but can be used and extended to a wide variety of purpose for responsive, beautiful display of slideshow. It comes with standard options that gives the admin control over the look and feel of the slider.

**Features**

* Fully Responsive slider
* Simple and easy to use
* External link for each slide
* Options for slide speed, transition delay, number of logos per slide
* Show/hide navigation arrow in slider
* Option to specify image size
* Uses WordPress Media Library to upload images
* Easy re-ordering of images ( drag-drop )
* Option for random ordering of images
* Multiple slideshows
* Powered by [Slick](http://kenwheeler.github.io/slick/)


Plugin : [Homepage](http://wensolutions.com/plugins/wen-logo-slider/)
If you like this plugin, please [rate and review](https://wordpress.org/support/plugin/wen-logo-slider/reviews). If you have any question, suggestion or issue, please [post here](http://wordpress.org/support/plugin/wen-logo-slider).


== Installation ==

= Using The WordPress Dashboard =

1. Navigate to the 'Add New' in the plugins dashboard
2. Search for `wen-logo-slider`
3. Click `Install Now`
4. Activate the plugin on the Plugin dashboard

= Uploading in WordPress Dashboard =

1. Navigate to the 'Add New' in the plugins dashboard
2. Navigate to the 'Upload' area
3. Select `wen-logo-slider.zip` from your computer
4. Click 'Install Now'
5. Activate the plugin in the Plugin dashboard

= Using FTP =

1. Download `wen-logo-slider.zip`
2. Extract the `wen-logo-slider` directory to your computer
3. Upload the `wen-logo-slider` directory to the `/wp-content/plugins/` directory
4. Activate the plugin in the Plugin dashboard


== Frequently Asked Questions ==

= There is something cool you could add... =

Nice, make a post on the [Support Forum](http://wordpress.org/support/plugin/wen-logo-slider "WEN Logo Slider Support") and let us know. We are always looking for ways to improve our plugins.

== Screenshots ==

1. Slider page
2. Display slider in front-end

== Changelog ==

= 3.8 - Dec 03 2026 =
* Fixed a stored cross-site scripting (XSS) issue in the slider settings by sanitizing all values on save and forcing numeric slider options to integers on output. Reported by Brandon Tarr (VulnCheck).
* Restricted the title heading tag to H1-H6.
* Fixed the slider failing to start on setups that run the shortcode output through the content formatter, which previously broke the inline script.
* Compatibility testing with WordPress version 7.2.

= 3.7 - Sept 18 2026 =
* Fixed a security issue by adding required escaping for missing variables.
* Compatibility testing with WordPress version 7.1.

= 3.6 - Apr 05 2026 =
* Fix: missing_direct_file_access_protection
* Fix: WordPress.Security.EscapeOutput.OutputNotEscaped
* Compatibility tested upto WordPress 7.0

= 3.5 - Dec 28 2025 =
* Fix: Cross Site Scripting (XSS) reported by Nabil Irawan
* Fix: Internationalize issue
* Fix: badly_named_files for image
* Compatibility tested upto WordPress 6.9

= 3.4.0 - Sep 13 2024 =
* Fix: Slider glitch issue
* Compatibility tested upto WordPress 6.6

= 3.3.0 - Apr 15 2024 =
* Fix: Plugin general errors
* Fix: Plugin security errors
* Compatibility tested upto WordPress 6.5

= 3.2.0 - Jan 16 2024 =
* Compatibility tested upto WordPress 6.2

= 3.1 - Jul 07 2023 =
* Fix: Slider arrow CSS issue
* Fix: Slider dot CSS issue

= 3.0 - Jun 23 2022 =
* Compatibility tested upto WordPress 6.0

Enhancement:

* Have two different settings one for specific slider and another settings for all sliders.
* Show Slider Title option for show/hide slider title.
* Title size option for title size of slider.
* Have Auto Play option to play slider in auto run mode or not.
* Pause on hover option for slider images to provide option for pause on hover.
* Center Mode option for creating a center mode of slider.
* Caption position option for changing caption position of slider.
* Random Order to specify whether order slider images in random order or not.
* Enable Mobile Option for specifying image resolution of images in slider for mobile device.
* Image Per Slide in option for managing image resolution number in mobile device.
* Image Size option for managing size of image in sliders.
* Loop Slide option for managing looping of slider images.
* Mouse Dragging specify images in slider are mouse draggable or not.
* Slide Direction Right to Left option specifies direction for slider images.
* Lazy Load specify whether lazy load a slider or not.
* Pagination option for managing slider images pagination.
* Pagination Type option for managing slider images pagination type like numeric, simple, thumb.
* Navigation Arrow option for deciding whether to show navigation arrow or not.
* Navigation Type option for selecting the navigation type arrow.
* Hide Arrow in Mobile option for hiding arrow of slider in mobile device.

= 2.0.8 - Dec 03 2019 =
* Compatibility tested upto WordPress 5.3

= 2.0.7 =
* Compatibility testing

= 2.0.6 =
* Compatibility testing

= 2.0.5 =
* Admin Layout Updated
* Slick Version upgraded to 1.8.0
* Fixes : Publish slider goes to draft
* Fixes : Minor Design issue
* Fixes : Fixed issue of Next/Prev button not displaying
* Compatibility tested upto WordPress 5.2.2

= 2.0.4 =
* Added action hooks "wen_logo_slider_before_slides" & "wen_logo_slider_after_slides".

= 2.0.3 =
* Tab implement for Slides, Settings and uses
* Upgrade, Documentation, Help and Review section added
* Settings Split into General and Advance Settings

= 2.0.2 =
* Fix: Fixed mulitple slider issue on one page

= 2.0.1 =
* Fix: Minor UI fixings

= 2.0.0 =
* Feature: Owl carousel replaced by Slick
* Feature: Numeric validation on input fields like Slider Delay, Transition Time and Images per Slide
* Feature: Title for slides is not compulsory as on previous verison. Title can be kept empty
* Feature: Some minor CSS fixes

= 1.0.1 =
* Feature: Enable random order for images display
* Feature: Stop slider on mouse hover
* Feature: Alt tag for images
* Feature: Default tooltip for images (uses image title)
* Fix: Minor bug fixes

= 1.0.0 =
* Initial release


== Upgrade Notice ==
= 3.0 =
3.0 is a major update so it is important that you make backups.