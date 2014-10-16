Since the PSR-1 and 2 were created there have been a few edge-cases that were missed out. These are style guide questions that have fallen through the cracks and were not addressed in any of the existing PSR's.

Some of these items may be added as errata, and when they do they can be removed from the list.

Others will remain on, as considerations for an eventual new style-guide. As the FIG moves towards a deprecate/replace workflow, PSRs will eventually be replaced, and one day we'll have another that replaces PSR-2. All existing errata will be added, and these new considerations will be taken into account too.

* "All PHP files MUST end with a single blank line" actually means a single newline character (clarified by @pmjones, but not sure where)
* Where do opening braces for functions go? (not methods, not closures) [ML](https://groups.google.com/forum/#!topic/php-fig/L-vmcSG4phM)
* Interfaces extending multiple interfaces [ML](https://groups.google.com/forum/#!topic/php-fig/EAtkRv2xqZc)
* Should "if ( ! " be an exception to the rule ([ML](https://groups.google.com/forum/?fromgroups=#!topic/php-fig/TRpoq0kdrZk))
* Add finally to try, catch [PR](https://github.com/php-fig/fig-standards/pull/321/files)
* Add chained variable declarations [ML](https://groups.google.com/forum/#!topic/php-fig/JS5Z8fVqLSI)