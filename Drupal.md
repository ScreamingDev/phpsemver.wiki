Since 8.0.0 Drupal is following the rules for semantic versions.
They are doing a very well job so far but some releases are not flawless.
PHPSemVer likes to tell the world so everyone is prepared
and Drupal has the chance to react on the issues.

High five! :hand:

## Patch 8.0.2

Drupal 8.0.2 has been compared with 8.0.1
using PHPSemVer 3.2.0 and the built-in Drupal rule set.
A total of 5424 files were parsed and compared
containing 86 changes.
About 1 of them (~1%) might be breaking features which should lead to a new major version:

+-------+--------------------------------------------------------------------------------------------------------------+
| Level | Message                                                                                                      |
+-------+--------------------------------------------------------------------------------------------------------------+
| major | Drupal\datetime\Plugin\views\sort\Date::query() removed                                                      |
| major | Drupal\simpletest\BrowserTestBase::runTest() removed                                                         |
+-------+--------------------------------------------------------------------------------------------------------------+

Removing a test is okay and doesn't count.
There are XX more changes (/86%) which could be new features:

+-------+--------------------------------------------------------------------------------------------------------------+
| Level | Message                                                                                                      |
+-------+--------------------------------------------------------------------------------------------------------------+
| minor | Drupal\Core\Cache\Apcu4Backend added                                                                         |
| minor | Drupal\Core\Cache\ApcuBackend::getIterator() added                                                           |
| minor | Drupal\locale\LocaleConfigManager::_getConfigManager() added                                                 |
| minor | Drupal\locale\LocaleConfigManager::_setConfigManager() added                                                 |
| minor | Drupal\migrate\Plugin\migrate\process\MenuLinkParent added                                                   |
| minor | Drupal\simpletest\BrowserTestBase::__sleep() added                                                           |
| minor | Drupal\simpletest\RouteProvider added                                                                        |
| minor | Drupal\simpletest\TestServiceProvider::alter() added                                                         |
| minor | Drupal\views\Plugin\Block\ViewsExposedFilterBlock::getCacheContexts() added                                  |
| minor | Drupal\views\Plugin\views\filter\BooleanOperator::_queryOperatorBoolean() added                              |
+-------+--------------------------------------------------------------------------------------------------------------+

Those are not double-checked and just parsed by PHPSemVer.