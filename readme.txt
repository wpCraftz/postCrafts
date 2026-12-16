=== PostCrafts - Advanced Post Blocks to Highlight, Summarize and Beautifully Organize Your Posts ===
Contributors: faisalahmed29
Tags: post grid, post list, gutenberg blocks, recent posts, ajax pagination
Requires at least: 5.6
Tested up to: 7.2
Requires PHP: 7.4
Stable tag: 1.1.0
License: GPLv3
License URI: http://www.gnu.org/licenses/gpl-3.0.html

Post Grid and Post List blocks with an advanced query builder, AJAX pagination, responsive layout controls and excerpt settings.

== Description ==

PostCrafts adds two blocks to the block editor, Post Grid and Post List, for showing your latest, featured or hand-picked posts on any page. Build the query, style the cards and pick a pagination style, all from the block sidebar, with a live preview that matches the front end.

= Features =

- 2 blocks: Post Grid and Post List
- Advanced query builder
- AJAX pagination: numbered pages, Load More and arrows
- Responsive layout and spacing controls
- Color and typography controls for cards and pagination
- Excerpt customization

= Advanced Query Builder =

Choose exactly which posts each block shows, and in what order.

- Show posts from categories
- Show posts with tags
- Combine categories and tags with AND / OR
- Include or exclude categories and tags
- Pick specific posts and drag them into any order
- Sort by date or title, ascending or descending
- Ignore sticky posts, so they are not pinned to the top
- Exclude the current post

= AJAX Pagination =

Three pagination styles that load posts without reloading the page:

- Numbered pagination
- Load More button
- Previous / next arrows

Pagination is keyboard accessible and has screen reader labels. Set its alignment, text color, background color or gradient, and border radius.

= Layout and Styles =

- Columns, column gap and row gap, set separately for desktop, tablet and mobile
- Category, title, title hover, meta and excerpt colors
- Responsive title font size

= Excerpt Settings =

Show or hide the excerpt and set its length in words. Manual excerpts are used when a post has one.

= Author =

Developed by [wpCraftz](https://wpcraftz.com/).

= Liked PostCrafts? =

- Join our [Facebook Group](https://www.facebook.com/groups/postcrafts/).
- Learn from our tutorials on our [YouTube Channel](https://www.youtube.com/@wpcraftz).

= Translations =

PostCrafts is translation-ready. You can translate it on [translate.wordpress.org](https://translate.wordpress.org/projects/wp-plugins/postcrafts/).

== Installation ==

= Minimum Requirements =

* WordPress 5.6 or greater
* PHP 7.4 or greater

= Automatic installation =

1. In your WordPress dashboard, go to Plugins > Add New.
2. Search for "PostCrafts".
3. Click "Install Now", then "Activate".

= Manual installation =

1. Download the plugin from the WordPress plugin directory and unzip it.
2. Upload the `postcrafts` folder to your site's `wp-content/plugins/` directory, by FTP or your hosting file manager.
3. Activate the plugin from Plugins > Installed Plugins.

= Usage =

1. Edit a page or post with the block editor.
2. Add the "Post Grid" or "Post List" block from the "Advanced Post Blocks" category.
3. Set up the query, layout, pagination and styles in the block sidebar.

= Upgrading =

Automatic updates work for this plugin. If you have modified the plugin's files, back them up before updating.

== Frequently Asked Questions ==

= Is this a block editor (Gutenberg) plugin? =

Yes. PostCrafts adds dynamic post blocks to the block editor. They always show your current posts on the page.

= Does it work with the Classic Editor? =

No. The blocks need the block editor, which is included in WordPress 5.6 and later.

= Can I show specific posts in a custom order? =

Yes. Click "Select Posts" in the query builder, choose your posts, then use "Sort Posts" to drag them into the order you want.

= Where can I request features or report bugs? =

Please open a topic on the plugin's WordPress.org support forum.

== Screenshots ==

1. Post List block: arrange your posts in a list view.
2. Post Grid block: display posts in a responsive grid.
3. Advanced post selection: hand-pick and reorder specific posts.
4. Query builder: filter by category and tag, sort and exclude posts.
5. Styles: color the category, title, meta and excerpt.

== Changelog ==

= 1.1.0 - 14 October 2026 =

- New: Styles tab with category, title, title hover, meta and excerpt colors and a responsive title font size
- New: Keyboard-accessible pagination with screen reader labels
- New: Post picker search matches titles; selection can be cancelled
- Fix: Security hardening for AJAX pagination, saved block CSS and the style REST endpoint
- Fix: Load More no longer loads posts twice on a double click and disables after the last page
- Fix: Numbered pagination with four pages
- Fix: Excerpt words no longer run together; manual excerpts are used
- Fix: "Exclude current post" now applies in the editor, the first page and AJAX pages
- Fix: Blocks inside Group/Columns get their styles and settings on AJAX pages
- Fix: Placeholder shown for posts with a missing featured image
- Fix: Activation and translations load from the plugin root
- Update: Editor preview matches the front end
- Update: Removed the empty PostCrafts admin page
- Update: Removed site-wide excerpt length/"more" filters
- Update: Tested up to WordPress 7.2

= 0.2.0 - 29 April 2024 =

- Update: Range component UI/UX
- Update: Excerpt default length

= 0.1.2 - 09 April 2024 =

- Fix: Pagination issue when max page is less than 3

= 0.1.1 - 09 April 2024 =

- New: Responsive Settings
- New: Unit Settings
- New: Range Field
- Fix: Excerpt length issue in editor

= 0.1.0 - 03 April 2024 =

- New: Ajax Pagination
- New: Excerpt Settings


= 0.0.2 - 06 Mar 2024 =

- Update: Block Icons
- Update: Editor CSS


= 0.0.1 - 21 Feb 2024 =

* Alpha release

== Upgrade Notice ==

= 1.1.0 =
Security and pagination fixes. Note: with "Exclude current post" off (the default), a block on a single post now includes that post; theme excerpts outside PostCrafts blocks use WordPress's default "more" text.
