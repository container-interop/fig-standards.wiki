Since the PSR-1 and 2 were created there have been a few edge-cases that were missed out. These are style guide questions that have fallen through the cracks and were not addressed in any of the existing PSR's.

It's not clear if they will go into another PSR, be added as amendments (probably not) or listed as Errata. Discussions are happening about how amendments will be made (if at all) so this is a list of issues or threads that have raised these questions for consideration in the future.

## PSR-2

* Clarification on multi-line function calls ([#61](https://github.com/php-fig/fig-standards/issues/61), [ML](https://groups.google.com/d/msg/php-fig-cs/lmkXbO5VHWw/jlD1FVpQwIgJ) and [writeup](https://gist.github.com/philsturgeon/6320152))
* Can multi-line function calls contain empty lines if they are part of an argument, specifically a chained list of function calls ([ML](https://groups.google.com/d/msg/php-fig-cs/RwN8PH5b2Pk/hWDfA4VFgHEJ), [Vote](https://groups.google.com/forum/#!topic/php-fig/-7iArK7WZA0))
* Should "if ( ! " be an exception to the rule ([ML](https://groups.google.com/forum/?fromgroups=#!topic/php-fig/TRpoq0kdrZk))
* "All PHP files MUST end with a single blank line" actually means a single newline character (clarified by @pmjones, but not sure where)
* Where do opening braces for functions go? (not methods, not closures) [ML](https://groups.google.com/forum/#!topic/php-fig/L-vmcSG4phM)
* Interfaces extending multiple interfaces [ML](https://groups.google.com/forum/#!topic/php-fig/EAtkRv2xqZc)
* Add finally to try, catch [PR](https://github.com/php-fig/fig-standards/pull/321/files)