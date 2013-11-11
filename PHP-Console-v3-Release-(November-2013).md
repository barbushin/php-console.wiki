Since 2 long years of intensive development... Google Chrome extension [PHP Console](https://chrome.google.com/webstore/detail/php-console/nfhmhhlpfleoednkpnnnkolmclajemef), was updated to new fantastic version 3.0

### New features

* Dump any type variable.
* Execute PHP code remotely.
* Protect access by password.
* Group console logs by request.
* Jump to error file:line in your text editor.
* New communication protocol.
* Copy error/debug data to clipboard.
* Options now available by click on icon in address bar.
* New [server library](https://github.com/barbushin/php-console/#php-console-server-library) with [old version adapter](https://github.com/barbushin/php-console#easy-migrate-from-phpconsole-v1x-to-v3x).

### Overview

[![Presentation video](http://i.imgur.com/Tpozztn.png)](http://www.youtube.com/watch?v=_4kG-Zrs2Io#t=53)

* Try new features on a [live demo](http://php-console.com/instance/examples) page. You will enjoy it :)
* New PHP Console extension full [features list and screenshots](https://github.com/barbushin/php-console/wiki/PHP-Console-extension-features).
* New PHP Console server library full [features list](https://github.com/barbushin/php-console/wiki/PHP-Console-server-features).

### Migration

* New PHP Console [extension](https://chrome.google.com/webstore/detail/php-console/nfhmhhlpfleoednkpnnnkolmclajemef) comes with [new server library](https://github.com/barbushin/php-console/#php-console-server-library). 
* You can migrate to new server library without any code changes, using `\PhpConsole\OldVersionAdapter`. See [instructions](https://github.com/barbushin/php-console/blob/master/README.md#easy-migrate-from-phpconsole-v1x-to-v3x).
* New server library is [PSR-0](https://github.com/php-fig/fig-standards/blob/master/accepted/PSR-0.md) and [PSR-3](https://github.com/php-fig/fig-standards/blob/master/accepted/PSR-3-logger-interface.md) compatible, so it requires **PHP > 5.3**.

> But, anyway, if you want to use old version of PHP Console extension compatible with old **PHP < 5.3** server library, you can [install it again](https://groups.google.com/forum/?hl=ru#!forum/php-console-deprecated-version). There will be no conflicts if both extension versions will be installed on your Google Chrome.

### Feedback

* If you have any problems with migration to new version, please [report feedback](https://github.com/barbushin/php-console/wiki/How-to-report-bug-or-feature).
* If you like new PHP Console version, please [rate it](https://chrome.google.com/webstore/detail/php-console/nfhmhhlpfleoednkpnnnkolmclajemef/reviews) on Google WebStore.

![Views statistics](http://goo.gl/rrZghu)