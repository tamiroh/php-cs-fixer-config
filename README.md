# php-cs-fixer-config

A PHP CS Fixer configuration based on PSR-12. It sorts imports and standardizes PHPDoc types so reviewers can focus on what the code does. For PHPUnit tests, it favors assertions that express intent, such as `assertCount()` when checking the number of items.

## Usage

Copy the [configuration file](php-cs-fixer.dist.php) to your project root as `.php-cs-fixer.dist.php` and install the development dependencies.

```sh
composer require --dev friendsofphp/php-cs-fixer kubawerlos/php-cs-fixer-custom-fixers
```

Some rules can change behavior. Preview the changes with `vendor/bin/php-cs-fixer fix --dry-run --diff`, then apply them with `vendor/bin/php-cs-fixer fix`.
