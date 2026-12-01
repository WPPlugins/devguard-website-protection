=== DevGuard ===
Contributors: devguard, arsarsars1
Tags: security, protection, licensing, invoice lock, domain lock
Requires at least: 5.6
Tested up to: 7.1
Requires PHP: 7.4
Stable tag: 1.0.0
License: MIT
License URI: https://opensource.org/licenses/MIT

Protect client websites with remote project locking, invoice milestone autolock enforcement, and domain allowlisting.

== Description ==

DevGuard Website Protection provides agencies, freelance web developers, and contractors with automated protection for client websites.

* **Remote Project Lock**: Lock delinquent or unauthorized deployments instantly from the DevGuard Portal.
* **Domain Lock**: Restrict website execution to authorized hostnames and wildcards (`*.client-site.com`), preventing unauthorized staging clones and domain scraping.
* **HTTP 503 Maintenance Response**: When a site is locked to public visitors, the plugin serves a standard HTTP 503 Service Unavailable response with a `Retry-After` header and `X-Robots-Tag: noindex` directive. This informs search engine crawlers that the site is temporarily undergoing maintenance so crawlers avoid indexing the temporary lock screen.
* **Administrator Bypass Guarantee**: Logged-in WordPress administrators are never locked out of WordPress. An admin notice banner alerts them that public visitors are seeing the lock page.
* **Fail-Safe Open**: Network timeouts or API outages will never break client sites.
* **Zero Bloat**: Lightweight PHP implementation with zero external dependencies.

== External services ==

This plugin connects to the DevGuard API service (https://api.devguard.uk) to query remote project lock status, allowed domain policies, and active project settings.

* **What the service is and what it is used for**: DevGuard is a remote project governance and client site protection platform. The plugin queries the DevGuard API to verify whether the client project is currently unlocked, locked due to overdue milestones/invoices, or restricted by domain allowlist rules.
* **What data is sent and when**: When a public visitor requests a page on the website (and the local WordPress transient status cache has expired), the plugin makes an HTTP GET request to `https://api.devguard.uk/api/v1/projects/{projectId}/public-status`. The data transmitted includes:
    1. The project identifier (`projectId`) configured in plugin settings.
    2. The HTTP Host header (`domain`) of the incoming request (used strictly to validate against configured domain allowlists).
    3. The optional Project SDK key (`X-DevGuard-Key`) if configured by the site administrator.
    No visitor IP addresses, personal data, user credentials, or WordPress database records are ever sent to DevGuard. Status responses are cached locally in WordPress transients (default 60 seconds) to minimize outbound network requests.
* **Service Provider and Policies**:
    * Service Provider: DevGuard Security (https://devguard.uk)
    * Terms of Service: https://devguard.uk/terms
    * Privacy Policy: https://devguard.uk/privacy

== Installation ==

1. Upload the `devguard` folder to the `/wp-content/plugins/` directory, or install the `.zip` file via WordPress Admin > Plugins > Add New > Upload Plugin.
2. Activate the plugin through the 'Plugins' menu in WordPress.
3. Navigate to **Settings > DevGuard** in the WordPress admin panel.
4. Enter your DevGuard **Project ID** (obtained from your project dashboard on https://devguard.uk).
5. (Optional) Enter your **Project SDK Key** if your project requires authenticated status queries.
6. Click **Save DevGuard Settings**. The Connection Status box will update to show whether the site is connected and active.

== Frequently Asked Questions ==

= How do I find my Project ID? =
Log in to the DevGuard Portal at https://devguard.uk, open your project dashboard, and copy the Project ID displayed in the project overview header.

= Will I be locked out if the site is locked? =
No. Logged-in administrators with `manage_options` capability always have bypass access and will see a warning notice instead.

= What happens if the DevGuard API is unreachable? =
By default, the plugin operates in `failSafe: open` mode, granting access so visitor traffic is never blocked.

= Can I configure settings in wp-config.php? =
Yes. You can define `DEVGUARD_PROJECT_ID`, `DEVGUARD_SDK_KEY`, `DEVGUARD_API_URL`, `DEVGUARD_CACHE_TTL`, and `DEVGUARD_FAIL_SAFE` constants in `wp-config.php`.

== Changelog ==

= 1.0.0 =
* Initial release of DevGuard Website Protection for WordPress.
* Remote project lock enforcement and invoice autolock support.
* Domain allowlisting with wildcard match.
* Admin notice bypass and Transients API caching.
* Full disclosure of external DevGuard API services and policies.
