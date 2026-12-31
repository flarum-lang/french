# French language pack for [Flarum](https://flarum.org/)

[![Latest Stable Version](https://img.shields.io/packagist/v/flarum-lang/french?color=success&label=stable)](https://packagist.org/packages/flarum-lang/french)
[![License](https://img.shields.io/packagist/l/flarum-lang/french)](https://packagist.org/packages/flarum-lang/french)
[![Total Downloads](https://img.shields.io/packagist/dt/flarum-lang/french)](https://packagist.org/packages/flarum-lang/french/stats)
[![Monthly Downloads](https://img.shields.io/packagist/dm/flarum-lang/french)](https://packagist.org/packages/flarum-lang/french/stats)

French translations for Flarum and popular extensions ([full list](#translation-status)). Requires Flarum <!-- flarum-version-start -->`2.0.0`<!-- flarum-version-stop --> or newer.

[Lire en français](https://github.com/flarum-lang/french/blob/5.x/README-fr.md)

<!-- flarum-lines-start -->

You are viewing the language pack for **Flarum 2.x**. You can check which version your forum uses on the dashboard of the admin panel.

Does your forum use Flarum 1.x? [Go to the language pack for Flarum 1.x](https://github.com/flarum-lang/french/tree/master).

<!-- flarum-lines-stop -->


## Translating

**[Translate to French on Weblate](https://weblate.rob006.net/languages/fr/flarum2/)**

Translations are made on Weblate, no coding or Git knowledge is needed. You can also open a pull request in [rob006-software/flarum-translations](https://github.com/rob006-software/flarum-translations/tree/flarum2) (`flarum2` branch, `translations/fr/` directory). Do not edit translation files in this repository, they are generated and your changes would be overwritten.


## Maintainers

<!-- maintainers-start -->

This language pack is maintained by [@Wlork](https://github.com/Wlork). New versions are published after a maintainer approves them, or automatically after about a week if nobody responds.

<!-- maintainers-stop -->


## Installation

With [Composer](https://getcomposer.org/), in the directory of your forum:

<!-- install-command-start -->

```console
composer require "flarum-lang/french:*"
```

<!-- install-command-stop -->

With [Extension Manager](https://github.com/flarum/extension-manager): find `flarum-lang/french` in the admin panel and install it.

Then enable the language pack in the admin panel. You can make it the default language on the *Basics* page.


## Updating

```console
composer update flarum-lang/french
php flarum cache:clear
```

Extension Manager clears the cache by itself.


## Unstable version

The unstable version has the newest translations, before they are reviewed and released. Install it with Composer:

<!-- unstable-command-start -->

```console
composer require "flarum-lang/french:4.x-dev|5.x-dev"
php flarum cache:clear
```

<!-- unstable-command-stop -->

To go back to stable releases, run the command from [Installation](#installation) and clear the cache.


## Problems and suggestions

Report them in [GitHub issues](https://github.com/flarum-lang/french/issues) or on the [forum](https://discuss.flarum.org/d/615).


## Translation status

### Flarum core

| Component | Status |
| --- | --- |
| [Core](https://github.com/flarum/flarum-core) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/core/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/core/fr/) |
| Validation | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/validation/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/validation/fr/) |

### Official extensions

<!-- flarum-extensions-list-start -->

| Extension | Status |
| --- | --- |
| [`flarum/akismet`](https://github.com/flarum/akismet) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/flarum-akismet/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-akismet/fr/) |
| [`flarum/approval`](https://github.com/flarum/approval) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/flarum-approval/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-approval/fr/) |
| [`flarum/audit`](https://github.com/flarum/audit) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/flarum-audit/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-audit/fr/) |
| [`flarum/bbcode`](https://github.com/flarum/bbcode) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/flarum-bbcode/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-bbcode/fr/) |
| [`flarum/deck`](https://github.com/flarum/deck) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/flarum-deck/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-deck/fr/) |
| [`flarum/emoji`](https://github.com/flarum/emoji) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/flarum-emoji/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-emoji/fr/) |
| [`flarum/extension-manager`](https://github.com/flarum/extension-manager) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/flarum-extension-manager/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-extension-manager/fr/) |
| [`flarum/flags`](https://github.com/flarum/flags) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/flarum-flags/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-flags/fr/) |
| [`flarum/gdpr`](https://github.com/flarum/gdpr) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/flarum-gdpr/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-gdpr/fr/) |
| [`flarum/likes`](https://github.com/flarum/likes) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/flarum-likes/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-likes/fr/) |
| [`flarum/lock`](https://github.com/flarum/lock) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/flarum-lock/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-lock/fr/) |
| [`flarum/markdown`](https://github.com/flarum/markdown) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/flarum-markdown/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-markdown/fr/) |
| [`flarum/mentions`](https://github.com/flarum/mentions) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/flarum-mentions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-mentions/fr/) |
| [`flarum/messages`](https://github.com/flarum/messages) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/flarum-messages/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-messages/fr/) |
| [`flarum/nicknames`](https://github.com/flarum/nicknames) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/flarum-nicknames/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-nicknames/fr/) |
| [`flarum/pusher`](https://github.com/flarum/pusher) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/flarum-pusher/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-pusher/fr/) |
| [`flarum/realtime`](https://github.com/flarum/realtime) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/flarum-realtime/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-realtime/fr/) |
| [`flarum/statistics`](https://github.com/flarum/statistics) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/flarum-statistics/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-statistics/fr/) |
| [`flarum/sticky`](https://github.com/flarum/sticky) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/flarum-sticky/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-sticky/fr/) |
| [`flarum/subscriptions`](https://github.com/flarum/subscriptions) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/flarum-subscriptions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-subscriptions/fr/) |
| [`flarum/suspend`](https://github.com/flarum/suspend) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/flarum-suspend/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-suspend/fr/) |
| [`flarum/tags`](https://github.com/flarum/tags) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/flarum-tags/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-tags/fr/) |

<!-- flarum-extensions-list-stop -->

### Friends of Flarum extensions

<!-- fof-extensions-list-start -->

| Extension | Status |
| --- | --- |
| [`fof/amazon-affiliation`](https://github.com/FriendsOfFlarum/amazon-affiliation) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/fof-amazon-affiliation/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-amazon-affiliation/fr/) |
| [`fof/analytics`](https://github.com/FriendsOfFlarum/analytics) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/fof-analytics/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-analytics/fr/) |
| [`fof/anti-spam`](https://github.com/FriendsOfFlarum/anti-spam) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/fof-anti-spam/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-anti-spam/fr/) |
| [`fof/author-change`](https://github.com/FriendsOfFlarum/author-change) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/fof-author-change/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-author-change/fr/) |
| [`fof/badges`](https://github.com/FriendsOfFlarum/badges) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/fof-badges/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-badges/fr/) |
| [`fof/ban-ips`](https://github.com/FriendsOfFlarum/ban-ips) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/fof-ban-ips/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-ban-ips/fr/) |
| [`fof/best-answer`](https://github.com/FriendsOfFlarum/best-answer) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/fof-best-answer/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-best-answer/fr/) |
| [`fof/blog`](https://github.com/FriendsOfFlarum/blog) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/fof-blog/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-blog/fr/) |
| [`fof/bookmarks`](https://github.com/FriendsOfFlarum/bookmarks) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/fof-bookmarks/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-bookmarks/fr/) |
| [`fof/brevo-mail`](https://github.com/FriendsOfFlarum/brevo-mail) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/fof-brevo-mail/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-brevo-mail/fr/) |
| [`fof/byobu`](https://github.com/FriendsOfFlarum/byobu) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/fof-byobu/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-byobu/fr/) |
| [`fof/categories`](https://github.com/FriendsOfFlarum/categories) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/fof-categories/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-categories/fr/) |
| [`fof/checklist`](https://github.com/FriendsOfFlarum/checklist) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/fof-checklist/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-checklist/fr/) |
| [`fof/clockwork`](https://github.com/FriendsOfFlarum/clockwork) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/fof-clockwork/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-clockwork/fr/) |
| [`fof/cookie-consent`](https://github.com/FriendsOfFlarum/cookie-consent) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/fof-cookie-consent/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-cookie-consent/fr/) |
| [`fof/default-group`](https://github.com/FriendsOfFlarum/default-group) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/fof-default-group/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-default-group/fr/) |
| [`fof/default-user-preferences`](https://github.com/FriendsOfFlarum/default-user-preferences) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/fof-default-user-preferences/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-default-user-preferences/fr/) |
| [`fof/discussion-language`](https://github.com/FriendsOfFlarum/discussion-language) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/fof-discussion-language/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-discussion-language/fr/) |
| [`fof/discussion-templates`](https://github.com/FriendsOfFlarum/discussion-templates) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/fof-discussion-templates/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-discussion-templates/fr/) |
| [`fof/discussion-thumbnail`](https://github.com/FriendsOfFlarum/discussion-thumbnail) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/fof-discussion-thumbnail/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-discussion-thumbnail/fr/) |
| [`fof/discussion-views`](https://github.com/FriendsOfFlarum/discussion-views) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/fof-discussion-views/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-discussion-views/fr/) |
| [`fof/disposable-emails`](https://github.com/FriendsOfFlarum/disposable-emails) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/fof-disposable-emails/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-disposable-emails/fr/) |
| [`fof/doorman`](https://github.com/FriendsOfFlarum/doorman) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/fof-doorman/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-doorman/fr/) |
| [`fof/drafts`](https://github.com/FriendsOfFlarum/drafts) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/fof-drafts/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-drafts/fr/) |
| [`fof/filter`](https://github.com/FriendsOfFlarum/filter) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/fof-filter/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-filter/fr/) |
| [`fof/first-post-approval`](https://github.com/FriendsOfFlarum/first-post-approval) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/fof-first-post-approval/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-first-post-approval/fr/) |
| [`fof/follow-tags`](https://github.com/FriendsOfFlarum/follow-tags) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/fof-follow-tags/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-follow-tags/fr/) |
| [`fof/formatting`](https://github.com/FriendsOfFlarum/formatting) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/fof-formatting/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-formatting/fr/) |
| [`fof/forum-statistics-widget`](https://github.com/FriendsOfFlarum/forum-statistics-widget) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/fof-forum-statistics-widget/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-forum-statistics-widget/fr/) |
| [`fof/forum-stats-widget`](https://github.com/FriendsOfFlarum/forum-stats-widget) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/fof-forum-stats-widget/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-forum-stats-widget/fr/) |
| [`fof/forum-widgets-core`](https://github.com/FriendsOfFlarum/forum-widgets-core) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/fof-forum-widgets-core/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-forum-widgets-core/fr/) |
| [`fof/frontpage`](https://github.com/FriendsOfFlarum/frontpage) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/fof-frontpage/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-frontpage/fr/) |
| [`fof/gamification`](https://github.com/FriendsOfFlarum/gamification) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/fof-gamification/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-gamification/fr/) |
| [`fof/geoip`](https://github.com/FriendsOfFlarum/geoip) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/fof-geoip/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-geoip/fr/) |
| [`fof/github-sponsors`](https://github.com/FriendsOfFlarum/github-sponsors) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/fof-github-sponsors/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-github-sponsors/fr/) |
| [`fof/horizon`](https://github.com/FriendsOfFlarum/horizon) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/fof-horizon/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-horizon/fr/) |
| [`fof/html-errors`](https://github.com/FriendsOfFlarum/html-errors) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/fof-html-errors/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-html-errors/fr/) |
| [`fof/ignore-users`](https://github.com/FriendsOfFlarum/ignore-users) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/fof-ignore-users/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-ignore-users/fr/) |
| [`fof/impersonate`](https://github.com/FriendsOfFlarum/impersonate) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/fof-impersonate/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-impersonate/fr/) |
| [`fof/linguist`](https://github.com/FriendsOfFlarum/linguist) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/fof-linguist/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-linguist/fr/) |
| [`fof/links`](https://github.com/FriendsOfFlarum/links) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/fof-links/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-links/fr/) |
| [`fof/mailing`](https://github.com/FriendsOfFlarum/mailing) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/fof-mailing/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-mailing/fr/) |
| [`fof/mark-unread`](https://github.com/FriendsOfFlarum/mark-unread) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/fof-mark-unread/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-mark-unread/fr/) |
| [`fof/mason`](https://github.com/FriendsOfFlarum/mason) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/fof-mason/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-mason/fr/) |
| [`fof/masquerade`](https://github.com/FriendsOfFlarum/masquerade) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/fof-masquerade/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-masquerade/fr/) |
| [`fof/merge-discussions`](https://github.com/FriendsOfFlarum/merge-discussions) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/fof-merge-discussions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-merge-discussions/fr/) |
| [`fof/moderator-notes`](https://github.com/FriendsOfFlarum/moderator-notes) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/fof-moderator-notes/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-moderator-notes/fr/) |
| [`fof/moderator-warnings`](https://github.com/FriendsOfFlarum/moderator-warnings) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/fof-moderator-warnings/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-moderator-warnings/fr/) |
| [`fof/move-posts`](https://github.com/FriendsOfFlarum/move-posts) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/fof-move-posts/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-move-posts/fr/) |
| [`fof/news-widget`](https://github.com/FriendsOfFlarum/news-widget) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/fof-news-widget/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-news-widget/fr/) |
| [`fof/oauth`](https://github.com/FriendsOfFlarum/oauth) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/fof-oauth/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-oauth/fr/) |
| [`fof/online-users-widget`](https://github.com/FriendsOfFlarum/online-users-widget) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/fof-online-users-widget/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-online-users-widget/fr/) |
| [`fof/open-collective`](https://github.com/FriendsOfFlarum/open-collective) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/fof-open-collective/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-open-collective/fr/) |
| [`fof/pages`](https://github.com/FriendsOfFlarum/pages) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/fof-pages/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-pages/fr/) |
| [`fof/photoswipe`](https://github.com/FriendsOfFlarum/photoswipe) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/fof-photoswipe/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-photoswipe/fr/) |
| [`fof/polls`](https://github.com/FriendsOfFlarum/polls) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/fof-polls/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-polls/fr/) |
| [`fof/prevent-necrobumping`](https://github.com/FriendsOfFlarum/prevent-necrobumping) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/fof-prevent-necrobumping/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-prevent-necrobumping/fr/) |
| [`fof/profile-image-crop`](https://github.com/FriendsOfFlarum/profile-image-crop) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/fof-profile-image-crop/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-profile-image-crop/fr/) |
| [`fof/pwa`](https://github.com/FriendsOfFlarum/pwa) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/fof-pwa/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-pwa/fr/) |
| [`fof/pwned-passwords`](https://github.com/FriendsOfFlarum/pwned-passwords) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/fof-pwned-passwords/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-pwned-passwords/fr/) |
| [`fof/reactions`](https://github.com/FriendsOfFlarum/reactions) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/fof-reactions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-reactions/fr/) |
| [`fof/recaptcha`](https://github.com/FriendsOfFlarum/recaptcha) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/fof-recaptcha/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-recaptcha/fr/) |
| [`fof/rich-text`](https://github.com/FriendsOfFlarum/rich-text) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/fof-rich-text/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-rich-text/fr/) |
| [`fof/secure-https`](https://github.com/FriendsOfFlarum/secure-https) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/fof-secure-https/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-secure-https/fr/) |
| [`fof/sentry`](https://github.com/FriendsOfFlarum/sentry) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/fof-sentry/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-sentry/fr/) |
| [`fof/seo`](https://github.com/FriendsOfFlarum/seo) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/fof-seo/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-seo/fr/) |
| [`fof/share-social`](https://github.com/FriendsOfFlarum/share-social) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/fof-share-social/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-share-social/fr/) |
| [`fof/signature`](https://github.com/FriendsOfFlarum/signature) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/fof-signature/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-signature/fr/) |
| [`fof/sitemap`](https://github.com/FriendsOfFlarum/sitemap) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/fof-sitemap/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-sitemap/fr/) |
| [`fof/socialprofile`](https://github.com/FriendsOfFlarum/socialprofile) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/fof-socialprofile/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-socialprofile/fr/) |
| [`fof/split`](https://github.com/FriendsOfFlarum/split) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/fof-split/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-split/fr/) |
| [`fof/subscribed`](https://github.com/FriendsOfFlarum/subscribed) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/fof-subscribed/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-subscribed/fr/) |
| [`fof/synopsis`](https://github.com/FriendsOfFlarum/synopsis) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/fof-synopsis/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-synopsis/fr/) |
| [`fof/terms`](https://github.com/FriendsOfFlarum/terms) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/fof-terms/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-terms/fr/) |
| [`fof/top-posters-widget`](https://github.com/FriendsOfFlarum/top-posters-widget) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/fof-top-posters-widget/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-top-posters-widget/fr/) |
| [`fof/upload`](https://github.com/FriendsOfFlarum/upload) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/fof-upload/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-upload/fr/) |
| [`fof/user-bio`](https://github.com/FriendsOfFlarum/user-bio) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/fof-user-bio/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-user-bio/fr/) |
| [`fof/user-directory`](https://github.com/FriendsOfFlarum/user-directory) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/fof-user-directory/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-user-directory/fr/) |
| [`fof/usercard-stats`](https://github.com/FriendsOfFlarum/usercard-stats) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/fof-usercard-stats/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-usercard-stats/fr/) |
| [`fof/username-request`](https://github.com/FriendsOfFlarum/username-request) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/fof-username-request/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-username-request/fr/) |
| [`fof/webhooks`](https://github.com/FriendsOfFlarum/webhooks) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/fof-webhooks/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-webhooks/fr/) |

<!-- fof-extensions-list-stop -->

### Community extensions

<!-- various-extensions-list-start -->

| Extension | Status |
| --- | --- |
| [`acpl/flarum-lscache`](https://github.com/android-com-pl/flarum-lscache) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/acpl-lscache/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/acpl-lscache/fr/) |
| [`acpl/mobile-tab`](https://github.com/android-com-pl/mobile-tab) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/acpl-mobile-tab/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/acpl-mobile-tab/fr/) |
| [`acpl/my-tags`](https://github.com/android-com-pl/my-tags) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/acpl-my-tags/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/acpl-my-tags/fr/) |
| [`clarkwinkelmann/flarum-ext-likes-received`](https://github.com/clarkwinkelmann/flarum-ext-likes-received) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/clarkwinkelmann-likes-received/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/clarkwinkelmann-likes-received/fr/) |
| [`clarkwinkelmann/flarum-ext-popular-discussion-badge`](https://github.com/clarkwinkelmann/flarum-ext-popular-discussion-badge) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/clarkwinkelmann-popular-discussion-badge/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/clarkwinkelmann-popular-discussion-badge/fr/) |
| [`clarkwinkelmann/flarum-ext-prominent-post-numbers`](https://github.com/clarkwinkelmann/flarum-ext-prominent-post-numbers) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/clarkwinkelmann-prominent-post-numbers/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/clarkwinkelmann-prominent-post-numbers/fr/) |
| [`clarkwinkelmann/flarum-ext-selective-mediaembed`](https://github.com/clarkwinkelmann/flarum-ext-selective-mediaembed) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/clarkwinkelmann-selective-mediaembed/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/clarkwinkelmann-selective-mediaembed/fr/) |
| [`clarkwinkelmann/flarum-ext-who-read`](https://github.com/clarkwinkelmann/flarum-ext-who-read) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/clarkwinkelmann-who-read/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/clarkwinkelmann-who-read/fr/) |
| [`dashzeveg/flarum-custom-head`](https://github.com/dashzeveg/flarum-custom-head) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/dashzeveg-custom-head/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/dashzeveg-custom-head/fr/) |
| [`datitisev/flarum-post-galleries`](https://github.com/dsevillamartin/flarum-post-galleries) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/datitisev-post-galleries/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datitisev-post-galleries/fr/) |
| [`datlechin/flarum-bbcode-hide-content`](https://github.com/datlechin/flarum-bbcode-hide-content) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/datlechin-bbcode-hide-content/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-bbcode-hide-content/fr/) |
| [`datlechin/flarum-birthdays`](https://github.com/datlechin/flarum-birthdays) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/datlechin-birthdays/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-birthdays/fr/) |
| [`datlechin/flarum-copy-links`](https://github.com/datlechin/flarum-copy-links) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/datlechin-copy-links/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-copy-links/fr/) |
| [`datlechin/flarum-discussion-overview`](https://github.com/datlechin/flarum-discussion-overview) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/datlechin-discussion-overview/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-discussion-overview/fr/) |
| [`datlechin/flarum-keyboard-shortcuts`](https://github.com/datlechin/flarum-keyboard-shortcuts) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/datlechin-keyboard-shortcuts/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-keyboard-shortcuts/fr/) |
| [`datlechin/flarum-link-preview`](https://github.com/datlechin/flarum-link-preview) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/datlechin-link-preview/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-link-preview/fr/) |
| [`datlechin/flarum-mermaid`](https://github.com/datlechin/flarum-mermaid) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/datlechin-mermaid/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-mermaid/fr/) |
| [`datlechin/flarum-more-discussions`](https://github.com/datlechin/flarum-more-discussions) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/datlechin-more-discussions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-more-discussions/fr/) |
| [`datlechin/flarum-oauth-envato`](https://github.com/datlechin/flarum-oauth-envato) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/datlechin-oauth-envato/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-oauth-envato/fr/) |
| [`datlechin/flarum-oauth-spotify`](https://github.com/datlechin/flarum-oauth-spotify) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/datlechin-oauth-spotify/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-oauth-spotify/fr/) |
| [`datlechin/flarum-posted-on`](https://github.com/datlechin/flarum-posted-on) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/datlechin-posted-on/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-posted-on/fr/) |
| [`datlechin/flarum-pronouns`](https://github.com/datlechin/flarum-pronouns) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/datlechin-pronouns/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-pronouns/fr/) |
| [`datlechin/flarum-scroll-buttons`](https://github.com/datlechin/flarum-scroll-buttons) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/datlechin-scroll-buttons/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-scroll-buttons/fr/) |
| [`datlechin/flarum-signup-button`](https://github.com/datlechin/flarum-signup-button) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/datlechin-signup-button/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-signup-button/fr/) |
| [`datlechin/flarum-silent-edit`](https://github.com/datlechin/flarum-silent-edit) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/datlechin-silent-edit/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-silent-edit/fr/) |
| [`datlechin/flarum-simple-tour-guide`](https://github.com/datlechin/flarum-simple-tour-guide) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/datlechin-simple-tour-guide/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-simple-tour-guide/fr/) |
| [`datlechin/flarum-tag-passwords`](https://github.com/datlechin/flarum-tag-passwords) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/datlechin-tag-passwords/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-tag-passwords/fr/) |
| [`datlechin/flarum-title-length`](https://github.com/datlechin/flarum-title-length) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/datlechin-title-length/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-title-length/fr/) |
| [`ekumanov/flarum-ext-forum-widgets`](https://github.com/ekumanov/flarum-ext-forum-stats-widget) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/ekumanov-forum-widgets/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ekumanov-forum-widgets/fr/) |
| [`ekumanov/flarum-ext-inline-audio`](https://github.com/ekumanov/flarum-ext-inline-audio) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/ekumanov-inline-audio/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ekumanov-inline-audio/fr/) |
| [`ekumanov/flarum-ext-markdown-tables`](https://github.com/ekumanov/flarum-ext-markdown-tables) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/ekumanov-markdown-tables/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ekumanov-markdown-tables/fr/) |
| [`ekumanov/flarum-ext-new-posts-notice`](https://github.com/ekumanov/flarum-ext-new-posts-notice) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/ekumanov-new-posts-notice/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ekumanov-new-posts-notice/fr/) |
| [`ekumanov/flarum-ext-post-search`](https://github.com/ekumanov/flarum-ext-post-search) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/ekumanov-post-search/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ekumanov-post-search/fr/) |
| [`ernestdefoe/cross-references`](https://github.com/ernestdefoe/cross-references) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/ernestdefoe-cross-references/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ernestdefoe-cross-references/fr/) |
| [`ernestdefoe/gatehouse`](https://github.com/ernestdefoe/gatehouse) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/ernestdefoe-gatehouse/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ernestdefoe-gatehouse/fr/) |
| [`ernestdefoe/masthead`](https://github.com/ernestdefoe/masthead) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/ernestdefoe-masthead/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ernestdefoe-masthead/fr/) |
| [`ernestdefoe/skylight`](https://github.com/ernestdefoe/skylight) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/ernestdefoe-skylight/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ernestdefoe-skylight/fr/) |
| [`ernestdefoe/theme-toggle`](https://github.com/ernestdefoe/theme-toggle) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/ernestdefoe-theme-toggle/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ernestdefoe-theme-toggle/fr/) |
| [`ffans/geetest`](https://github.com/FFans/geetest) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/ffans-geetest/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ffans-geetest/fr/) |
| [`ffans/threadmarks`](https://github.com/FFans/threadmarks) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/ffans-threadmarks/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ffans-threadmarks/fr/) |
| [`flectar/flarum-turnstile`](https://github.com/flectar/flarum-ext-turnstile) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/flectar-turnstile/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flectar-turnstile/fr/) |
| [`forumaker/magicbb`](https://github.com/forumaker/magicbb) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/forumaker-magicbb/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/forumaker-magicbb/fr/) |
| [`forumaker/magicread`](https://github.com/forumaker/magicread) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/forumaker-magicread/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/forumaker-magicread/fr/) |
| [`forumaker/profile-cover`](https://github.com/forumaker/Profile-Cover) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/forumaker-profile-cover/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/forumaker-profile-cover/fr/) |
| [`forumaker/statser`](https://github.com/forumaker/Statser) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/forumaker-statser/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/forumaker-statser/fr/) |
| [`forumaker/steam-oauth`](https://github.com/forumaker/Steam-Oauth) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/forumaker-steam-oauth/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/forumaker-steam-oauth/fr/) |
| [`glowingblue/password-strength`](https://github.com/glowingblue/flarum-ext-password-strength) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/glowingblue-password-strength/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/glowingblue-password-strength/fr/) |
| [`huoxin/auto-follow-discussion`](https://github.com/huoxin233/flarum-ext-auto-follow-discussion) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/huoxin-auto-follow-discussion/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/huoxin-auto-follow-discussion/fr/) |
| [`huoxin/relative-url`](https://github.com/huoxin233/flarum-ext-relative-url) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/huoxin-relative-url/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/huoxin-relative-url/fr/) |
| [`huseyinfiliz/awards`](https://github.com/huseyinfiliz/awards) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/huseyinfiliz-awards/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/huseyinfiliz-awards/fr/) |
| [`huseyinfiliz/bump`](https://github.com/huseyinfiliz/bump) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/huseyinfiliz-bump/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/huseyinfiliz-bump/fr/) |
| [`huseyinfiliz/discussion-ban`](https://github.com/huseyinfiliz/discussion-ban) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/huseyinfiliz-discussion-ban/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/huseyinfiliz-discussion-ban/fr/) |
| [`huseyinfiliz/flarum-diff`](https://github.com/huseyinfiliz/flarum-diff) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/huseyinfiliz-diff/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/huseyinfiliz-diff/fr/) |
| [`huseyinfiliz/guest`](https://github.com/huseyinfiliz/guest) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/huseyinfiliz-guest/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/huseyinfiliz-guest/fr/) |
| [`huseyinfiliz/modern-footer`](https://github.com/huseyinfiliz/modern-footer) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/huseyinfiliz-modern-footer/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/huseyinfiliz-modern-footer/fr/) |
| [`huseyinfiliz/notificationhub`](https://github.com/huseyinfiliz/notificationhub) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/huseyinfiliz-notificationhub/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/huseyinfiliz-notificationhub/fr/) |
| [`huseyinfiliz/private-profile`](https://github.com/huseyinfiliz/private-profile) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/huseyinfiliz-private-profile/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/huseyinfiliz-private-profile/fr/) |
| [`huseyinfiliz/simple-dark-mode`](https://github.com/huseyinfiliz/simple-dark-mode) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/huseyinfiliz-simple-dark-mode/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/huseyinfiliz-simple-dark-mode/fr/) |
| [`huseyinfiliz/sort-changer`](https://github.com/huseyinfiliz/sort-changer) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/huseyinfiliz-sort-changer/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/huseyinfiliz-sort-changer/fr/) |
| [`huseyinfiliz/stickiest`](https://github.com/huseyinfiliz/stickiest) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/huseyinfiliz-stickiest/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/huseyinfiliz-stickiest/fr/) |
| [`huseyinfiliz/sticky-title`](https://github.com/huseyinfiliz/sticky-title) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/huseyinfiliz-sticky-title/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/huseyinfiliz-sticky-title/fr/) |
| [`ianm/boring-avatars`](https://github.com/imorland/flarum-ext-boring-avatars) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/ianm-boring-avatars/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ianm-boring-avatars/fr/) |
| [`ianm/follow-users`](https://github.com/imorland/follow-users) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/ianm-follow-users/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ianm-follow-users/fr/) |
| [`ianm/gravatar`](https://github.com/imorland/gravatar) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/ianm-gravatar/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ianm-gravatar/fr/) |
| [`ianm/html-head`](https://github.com/imorland/html-head) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/ianm-html-head/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ianm-html-head/fr/) |
| [`ianm/log-viewer`](https://github.com/imorland/flarum-ext-log-viewer) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/ianm-log-viewer/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ianm-log-viewer/fr/) |
| [`ianm/oauth-amazon`](https://github.com/imorland/flarum-ext-oauth-amazon) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/ianm-oauth-amazon/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ianm-oauth-amazon/fr/) |
| [`ianm/oauth-reddit`](https://github.com/imorland/flarum-ext-oauth-reddit) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/ianm-oauth-reddit/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ianm-oauth-reddit/fr/) |
| [`ianm/oauth-twitch`](https://github.com/imorland/flarum-ext-oauth-twitch) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/ianm-oauth-twitch/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ianm-oauth-twitch/fr/) |
| [`ianm/online-guests`](https://github.com/imorland/flarum-ext-online-guests-widget) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/ianm-online-guests/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ianm-online-guests/fr/) |
| [`ianm/syndication`](https://github.com/imorland/syndication) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/ianm-syndication/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ianm-syndication/fr/) |
| [`ianm/twofactor`](https://github.com/imorland/flarum-ext-twofactor) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/ianm-twofactor/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ianm-twofactor/fr/) |
| [`import-ai/flarum-webhook-notification`](https://github.com/import-ai/flarum-webhook-notification) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/import-ai-webhook-notification/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/import-ai-webhook-notification/fr/) |
| [`jslirola/flarum-ext-login2seeplus`](https://github.com/jslirola/flarum-ext-login2seeplus) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/jslirola-login2seeplus/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/jslirola-login2seeplus/fr/) |
| [`justoverclock/flarum-ext-welcomebox`](https://github.com/justoverclockl/flarum-ext-welcomebox) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/justoverclock-welcomebox/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/justoverclock-welcomebox/fr/) |
| [`kbexit/auto-verify`](https://linkrobins.com/KBExit/flarum-auto-verify.git) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/kbexit-auto-verify/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/kbexit-auto-verify/fr/) |
| [`kbexit/clipboard`](https://linkrobins.com/KBExit/flarum-clipboard.git) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/kbexit-clipboard/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/kbexit-clipboard/fr/) |
| [`kbexit/countdown-widget`](https://linkrobins.com/KBExit/flarum-countdown-widget.git) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/kbexit-countdown-widget/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/kbexit-countdown-widget/fr/) |
| [`kbexit/font-sizer`](https://linkrobins.com/KBExit/flarum-font-sizer.git) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/kbexit-font-sizer/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/kbexit-font-sizer/fr/) |
| [`kbexit/html-widget`](https://linkrobins.com/KBExit/flarum-html-widget.git) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/kbexit-html-widget/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/kbexit-html-widget/fr/) |
| [`kbexit/markdown-widget`](https://linkrobins.com/KBExit/flarum-markdown-widget.git) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/kbexit-markdown-widget/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/kbexit-markdown-widget/fr/) |
| [`kbexit/op`](https://linkrobins.com/KBExit/flarum-op.git) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/kbexit-op/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/kbexit-op/fr/) |
| [`kbexit/referral`](https://linkrobins.com/KBExit/flarum-referral.git) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/kbexit-referral/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/kbexit-referral/fr/) |
| [`kbexit/shoutbox`](https://linkrobins.com/KBExit/flarum-shoutbox.git) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/kbexit-shoutbox/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/kbexit-shoutbox/fr/) |
| [`kbexit/support`](https://linkrobins.com/KBExit/flarum-support.git) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/kbexit-support/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/kbexit-support/fr/) |
| [`kbexit/toc`](https://linkrobins.com/KBExit/flarum-toc.git) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/kbexit-toc/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/kbexit-toc/fr/) |
| [`kbexit/warble`](https://linkrobins.com/KBExit/flarum-warble.git) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/kbexit-warble/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/kbexit-warble/fr/) |
| [`maicol07/flarum-ext-sso`](https://github.com/maicol07/flarum-ext-sso) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/maicol07-sso/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/maicol07-sso/fr/) |
| [`michaelbelgium/flarum-ai-autoreply`](https://github.com/MichaelBelgium/flarum-ai-autoreply) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/michaelbelgium-ai-autoreply/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/michaelbelgium-ai-autoreply/fr/) |
| [`michaelbelgium/flarum-discussion-views`](https://github.com/MichaelBelgium/flarum-discussion-views) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/michaelbelgium-discussion-views/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/michaelbelgium-discussion-views/fr/) |
| [`michaelbelgium/flarum-profile-views`](https://github.com/MichaelBelgium/flarum-profile-views) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/michaelbelgium-profile-views/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/michaelbelgium-profile-views/fr/) |
| [`michaelbelgium/mybb-to-flarum`](https://github.com/MichaelBelgium/mybb_to_flarum) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/michaelbelgium-mybb-to-flarum/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/michaelbelgium-mybb-to-flarum/fr/) |
| [`migratetoflarum/fake-data`](https://github.com/migratetoflarum/fake-data) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/migratetoflarum-fake-data/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/migratetoflarum-fake-data/fr/) |
| [`pianotell/flarum-ext-flamoji`](https://github.com/PrimateCoder/flarum-flamoji) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/pianotell-flamoji/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/pianotell-flamoji/fr/) |
| [`quasimo/flarum-ext-llms-txt`](https://github.com/Quasimo/flarum-ext-llms-txt) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/quasimo-llms-txt/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/quasimo-llms-txt/fr/) |
| [`ralkage/flarum-ext-cap-captcha`](https://github.com/Ralkage/flarum-ext-cap-captcha) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/ralkage-cap-captcha/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ralkage-cap-captcha/fr/) |
| [`ralkage/flarum-ext-word-censor`](https://github.com/Ralkage/flarum-ext-word-censor) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/ralkage-word-censor/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ralkage-word-censor/fr/) |
| [`ralkage/flarum-ext-word-counter`](https://github.com/Ralkage/flarum-ext-word-counter) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/ralkage-word-counter/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ralkage-word-counter/fr/) |
| [`ralkage/flarum-hcaptcha`](https://github.com/Ralkage/flarum-hcaptcha) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/ralkage-hcaptcha/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ralkage-hcaptcha/fr/) |
| [`ramon/auth-modals`](https://github.com/ram0ng1/auth-modals) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/ramon-auth-modals/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ramon-auth-modals/fr/) |
| [`ramon/avocado`](https://github.com/ram0ng1/avocado) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/ramon-avocado/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ramon-avocado/fr/) |
| [`ramon/canela`](https://github.com/ram0ng1/canela) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/ramon-canela/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ramon-canela/fr/) |
| [`ramon/guest-cta`](https://github.com/ram0ng1/guest-cta) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/ramon-guest-cta/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ramon-guest-cta/fr/) |
| [`resofire/mobile-search`](https://github.com/ResofireV2/mobile-search) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/resofire-mobile-search/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/resofire-mobile-search/fr/) |
| [`rob006/flarum-ext-last-post-avatar`](https://github.com/rob006-software/flarum-ext-last-post-avatar) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/rob006-last-post-avatar/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/rob006-last-post-avatar/fr/) |
| [`shebaoting/flarum-dependency-collector`](https://github.com/shebaoting/flarum-dependency-collector) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/shebaoting-dependency-collector/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/shebaoting-dependency-collector/fr/) |
| [`shebaoting/flarum-money`](https://github.com/shebaoting/flarum-money) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/shebaoting-money/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/shebaoting-money/fr/) |
| [`shebaoting/flarum-repost`](https://github.com/shebaoting/flarum-repost) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/shebaoting-repost/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/shebaoting-repost/fr/) |
| [`sycho/flarum-advanced-extension-categories`](https://github.com/SychO9/flarum-advanced-extension-categories) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/sycho-advanced-extension-categories/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/sycho-advanced-extension-categories/fr/) |
| [`sycho/flarum-github-milestone`](https://github.com/SychO9/flarum-github-milestone) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/sycho-github-milestone/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/sycho-github-milestone/fr/) |
| [`sycho/flarum-move-posts`](https://github.com/SychO9/flarum-move-posts) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/sycho-move-posts/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/sycho-move-posts/fr/) |
| [`sycho/flarum-private-facade`](https://github.com/SychO9/flarum-private-facade) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/sycho-private-facade/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/sycho-private-facade/fr/) |
| [`sycho/flarum-profile-cover`](https://github.com/SychO9/flarum-profile-cover) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/sycho-profile-cover/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/sycho-profile-cover/fr/) |
| [`tpokorra/flarum-ext-post-notification`](https://github.com/tpokorra/flarum-ext-post-notification) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/tpokorra-post-notification/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/tpokorra-post-notification/fr/) |
| [`vlssu/flarum-cravatar`](https://github.com/vlssu/flarum-cravatar) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/vlssu-cravatar/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/vlssu-cravatar/fr/) |
| [`yippy/flarum-ext-auth-ldap`](https://github.com/Yippy/flarum-ext-auth-ldap) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/yippy-auth-ldap/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/yippy-auth-ldap/fr/) |
| [`yippy/flarum-tag-with-themes`](https://github.com/Yippy/flarum-tag-with-themes) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/yippy-tag-with-themes/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/yippy-tag-with-themes/fr/) |

<!-- various-extensions-list-stop -->

### Premium extensions

<!-- premium-extensions-list-start -->

| Extension | Status |
| --- | --- |
| [`datitisev/flarum-backup`](https://flarum.org/extension/datitisev/flarum-backup) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/datitisev-backup/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datitisev-backup/fr/) |
| [`justoverclock/related-discussions`](https://flarum.org/extension/justoverclock/related-discussions) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fr/justoverclock-related-discussions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/justoverclock-related-discussions/fr/) |

<!-- premium-extensions-list-stop -->


## Credits

This language pack is part of the [Flarum translations collective](https://github.com/rob006-software/flarum-translations).

Translations of dates come from [Day.js](https://github.com/iamkun/dayjs/blob/v1.11.23/src/locale/fr.js).
