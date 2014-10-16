Since the PSR-1 and 2 were created there have been a few edge-cases that were missed out. These are style guide questions that have fallen through the cracks and were not addressed in any of the existing PSR's.

It's not clear if they will go into another PSR, be added as amendments (probably not) or listed as Errata. Discussions are happening about how amendments will be made (if at all) so this is a list of issues or threads that have raised these questions for consideration in the future.

* "All PHP files MUST end with a single blank line" actually means a single newline character (clarified by @pmjones, but not sure where)
* Where do opening braces for functions go? (not methods, not closures) [ML](https://groups.google.com/forum/#!topic/php-fig/L-vmcSG4phM)
* Interfaces extending multiple interfaces [ML](https://groups.google.com/forum/#!topic/php-fig/EAtkRv2xqZc)
* Should "if ( ! " be an exception to the rule ([ML](https://groups.google.com/forum/?fromgroups=#!topic/php-fig/TRpoq0kdrZk))
* Add finally to try, catch [PR](https://github.com/php-fig/fig-standards/pull/321/files)
* Add chained variable declarations [ML](https://groups.google.com/forum/#!topic/php-fig/JS5Z8fVqLSI)