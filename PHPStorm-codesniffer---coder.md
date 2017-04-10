**Codesniffer + coder**
Installeer via composer lokaal global (bijv in je homedir):

`composer global require squizlabs/php_codesniffer=* `
`composer global require drupal/coder`

drupal/coder bevat 2 folders:
* Drupal
* DrupalPractice

Deze moet je kopieren of symlinken zodat ze in de codesniffer "Standards" folder komen te staan.
Voorbeeld: /Users/albert/.composer/vendor/squizlabs/php_codesniffer/CodeSniffer/Standards 

Vervolgens kan je in phpstorm via: Languages & Frameworks → PHP → Code Sniffer het pad opgeven:
Voorbeeld: /Users/albert/.composer/vendor/squizlabs/php_codesniffer/scripts/phpcs

Vervolgens in phpstorm via: Editor → Inspections → PHP Code sniffer validation instellen dat hij op "Drupal" staat.

blog artikel: http://justdrupal.com/php-code-sniffer-in-phpstorm-for-drupal
