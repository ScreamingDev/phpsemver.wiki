Since 8.0.0 Drupal is following the rules for semantic versions.
They are doing a very well job so far but some releases are not flawless.
[PHPSemVer](https://github.com/sourcerer-mike/phpsemver/) likes to tell the world so everyone is prepared
and Drupal has the chance to react if there are any issues.

High five! :hand:

## Patch 8.0.2

Drupal 8.0.2 has been compared with 8.0.1
using [PHPSemVer 3.2.0](https://github.com/sourcerer-mike/phpsemver/) and the built-in Drupal rule set.
A total of 5424 files were parsed and compared
containing 86 changes.
About 1 of them (~1%) might be breaking features which should lead to a new major version:

Level | Message
------|--------------------------------------------------------------------------------------------------------------
major | Drupal\datetime\Plugin\views\sort\Date::query() removed
major | Drupal\simpletest\BrowserTestBase::runTest() removed

Removing a test is okay and doesn't count.
There are 10 more changes (~12%) which could be new features:

Level | Message
------|--------------------------------------------------------------------------------------------------------------
minor | Drupal\Core\Cache\Apcu4Backend added
minor | Drupal\Core\Cache\ApcuBackend::getIterator() added
minor | Drupal\locale\LocaleConfigManager::_getConfigManager() added
minor | Drupal\locale\LocaleConfigManager::_setConfigManager() added
minor | Drupal\migrate\Plugin\migrate\process\MenuLinkParent added
minor | Drupal\simpletest\BrowserTestBase::__sleep() added
minor | Drupal\simpletest\RouteProvider added
minor | Drupal\simpletest\TestServiceProvider::alter() added
minor | Drupal\views\Plugin\Block\ViewsExposedFilterBlock::getCacheContexts() added
minor | Drupal\views\Plugin\views\filter\BooleanOperator::_queryOperatorBoolean() added

Those are not double-checked and just parsed by [PHPSemVer](https://github.com/sourcerer-mike/phpsemver/).
Ask a human being or dev of Drupal to be absolutely clear about the changes
or read more in their announcements:
https://www.drupal.org/drupal-8.0.2

More than 74 changes (87%) seems like a patch. Nice work!