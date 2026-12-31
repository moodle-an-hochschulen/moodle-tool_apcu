moodle-tool_apcu
================

Changes
-------

### Unreleased

* 2026-12-31 - Align README.md and SECURITY.md with our organization's revised documentation standards.

### v5.3-r2

* 2026-11-02 - Bugfix: Keep the sticky header row of the user cache list below the fixed navbar and move the host status diagrams below the other host status information if the main region is too narrow.
* 2026-11-02 - Bugfix: Keep the view of the APCu management GUI (including the sort order) after a write operation and show an error message if a write operation did not succeed, including PHPUnit tests.
* 2026-11-02 - Bugfix: Check all request sources for write operations of the APCu management GUI and add the sesskey to write operation links robustly, including PHPUnit tests.
* 2026-11-02 - Bugfix: Detect a failed download of the APCu management GUI file correctly, including further PHPUnit tests for the locallib.php helper functions.
* 2026-11-02 - Bugfix: Integrate the APCu management GUI into the page flow instead of showing it in a fixed-height box with its own vertical scrollbar.

* 2026-11-01 - Improvement: Protect the write operations of the APCu management GUI (clearing the cache and deleting user cache entries) against cross-site request forgery with a sesskey check and redirect after these write operations, including PHPUnit and Behat tests.
* 2026-11-01 - Improvement: Guard the processing of the APCu management GUI output against empty output and missing body or style tags, including PHPUnit tests for this processing.
* 2026-11-01 - Improvement: Pin the APCu management GUI file download to a particular upstream commit and verify the file with a SHA-256 checksum before using it, including PHPUnit tests for this verification.

### v5.3-r1

* 2026-10-20 - Upgrade: Adapt the APCu GUI colours to the Boost dark colour mode.
* 2026-10-20 - Upgrade: Adopt changes from MDL-81935 and use new \core_admin\setting\tree\externalpage class.
* 2026-10-05 - Prepare compatibility for Moodle 5.3.

### v5.2-r1

* 2026-04-20 - Prepare compatibility for Moodle 5.2.

### v5.1-r1

* 2025-10-26 - Prepare compatibility for Moodle 5.1.

### v5.0-r3

* 2025-10-31 - Improvement: On CLI, do not add HTML tags to the plugin's installation messages, resolves #5

### v5.0-r2

* 2025-10-15 - Make codechecker happy again
* 2025-10-15 - Tests: Switch Github actions workflows to reusable workflows by Moodle an Hochschulen e.V.

### v5.0-r1

* 2025-04-14 - Prepare compatibility for Moodle 5.0.

### v4.5-r1

* 2024-10-14 - Upgrade: Adopt changes from MDL-81960 and use new \core\url class
* 2024-10-14 - Upgrade: Adopt changes from MDL-81920 and use new \core\lang_string class.
* 2024-10-07 - Prepare compatibility for Moodle 4.5.

### v4.4-r1

* 2024-08-24 - Development: Rename master branch to main, please update your clones.
* 2024-08-20 - Prepare compatibility for Moodle 4.4.

### v4.3-r3

* 2024-08-11 - Add section for scheduled tasks to README
* 2024-08-11 - Updated Moodle Plugin CI to latest upstream recommendations

### v4.3-r2

* 2024-08-06 - Remove close button from notification banner and show the installer notifications in CLI as well, resolves #2.
* 2024-08-06 - Move apc.php to Moodledata to ease using the plugin on Moodle instances with immutable / non-writeable Moodle codebases, resolves #4.

### v4.3-r1

* 2023-10-20 - Prepare compatibility for Moodle 4.3.

### v4.2-r1

* 2023-09-01 - Prepare compatibility for Moodle 4.2.

### v4.1-r2

* 2023-10-14 - Add automated release to moodle.org/plugins
* 2023-10-14 - Make codechecker happy again
* 2023-10-10 - Updated Moodle Plugin CI to latest upstream recommendations
* 2023-04-30 - Tests: Updated Moodle Plugin CI to use PHP 8.1 and Postgres 13 from Moodle 4.1 on.

### v4.1-r1

* 2023-01-21 - Prepare compatibility for Moodle 4.1.
* 2022-11-28 - Updated Moodle Plugin CI to latest upstream recommendations

### v4.0-r1

* 2022-07-12 - Prepare compatibility for Moodle 4.0.

### v3.11-r3

* 2022-07-10 - Add Visual checks section to UPGRADE.md
* 2022-07-10 - Add Capabilities section to README.md

### v3.11-r2

* 2022-06-26 - Make codechecker happy again
* 2022-06-26 - Updated Moodle Plugin CI to latest upstream recommendations
* 2022-06-26 - Add UPGRADE.md as internal upgrade documentation
* 2022-06-26 - Update maintainers and copyrights in README.md.

### v3.11-r1

* 2021-12-08 - Prepare compatibility for Moodle 3.11.

### v3.10-r2

* 2021-09-29 - Replace the deprecated print_error() function with a Moodle exception
* 2021-02-05 - Move Moodle Plugin CI from Travis CI to Github actions

### v3.10-r1

* 2021-01-09 - Prepare compatibility for Moodle 3.10.
* 2021-01-06 - Change in Moodle release support:
               For the time being, this plugin is maintained for the most recent LTS release of Moodle as well as the most recent major release of Moodle.
               Bugfixes are backported to the LTS release. However, new features and improvements are not necessarily backported to the LTS release.
* 2021-01-06 - Improvement: Declare which major stable version of Moodle this plugin supports (see MDL-59562 for details).

### v3.9-r1

* 2020-09-28 - Prepare compatibility for Moodle 3.9.

### v3.8-r1

* 2020-09-28 - Prepare compatibility for Moodle 3.8.

### v3.7-r2

* 2020-09-29 - Remove the APCu GUI file from the plugin codebase as this is a requirement for approval of the plugin on moodle.org/plugins.
               A download and store mechanism was implemented and runs during installation and upgrade of this plugin. If this mechanism fails, the administrator is informed what he has to do to get the plugin up and running (again).
* 2020-09-28 - Remove hardcoded admin directory in paths.

### v3.7-r1

* 2020-05-03 - Initial version
