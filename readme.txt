=== The Events Calendar Extension: Open external links in a new tab ===
Contributors: theeventscalendar
Donate link: https://evnt.is/29
Tags: events, calendar
Requires at least: 5.6
Tested up to: 6.7
Requires PHP: 7.4
Stable tag: 1.0.2
License: GPL version 3 or any later version
License URI: https://www.gnu.org/licenses/gpl-3.0.html

Open event links in a new tab.

== Description ==

This extension allows you to set all event website, venue website, organizer website and event content links to open in a new tab. 
These are controllable by type under Events -> Settings -> Display -> Advanced Template Settings.

== Installation ==

Install and activate like any other plugin!

* You can upload the plugin zip file via the *Plugins ‣ Add New* screen
* You can unzip the plugin and then upload to your plugin directory (typically _wp-content/plugins_) via FTP
* Once it has been installed or uploaded, simply visit the main plugin list and activate it

== Frequently Asked Questions ==

= Where can I find more extensions? =

Please visit our [extension library](https://theeventscalendar.com/extensions/) to learn about our complete range of extensions for The Events Calendar and its associated plugins.

= What if I experience problems? =

We're always interested in your feedback and our [Help Desk](https://support.theeventscalendar.com/) are the best place to flag any issues. Do note, however, that the degree of support we provide for extensions like this one tends to be very limited.

== Changelog ==

= [1.0.2] 2026-08-21 =

* Fix - Compatibility with PHP 8.0, 8.1, 8.2, 8.3, and 8.4+.
* Fix - Resolve dynamic property deprecation in PHP 8.2+.
* Fix - Ensure type safety with `in_array()` and array functions in PHP 8.0+.
* Fix - Support numeric post ID arguments passed by The Events Calendar filters.
* Enhance - Use WordPress 6.2+ `WP_HTML_Tag_Processor` for robust HTML content link handling.

= [1.0.1] 2021-07-30 =

* Fix - Make sure external links open in a new tab instead of local links

= [1.0.0] 2020-04-09 =

* Initial release
