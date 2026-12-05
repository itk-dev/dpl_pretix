# Development

We use <https://github.com/ddev/ddev-drupal-contrib>

``` shell name=ddev-start
ddev start
ddev poser
ddev symlink-project
# Detect expected Drupal and PHP versions.
ddev config --update
```

<https://github.com/danskernesdigitalebibliotek/dpl-web> is added as a Git submodule in `dpl-web`.

```shell
git submodule update --remote
```

## `composer.json`

We need all repositories from `https://github.com/danskernesdigitalebibliotek/dpl-web/blob/develop/cms/composer.json`.

<https://getcomposer.org/doc/03-cli.md#repository--repo>

``` shell name=composer-set-repositories
ddev composer config --append repositories.drupal composer https://packages.drupal.org/8
ddev composer config --append repositories.asset composer https://asset-packagist.org

ddev composer config --append repositories.packages/fbs-client '{
    "type": "path",
    "url": "dpl-web/cms/packages/fbs-client",
    "options": {
        "versions": {
            "danskernesdigitalebibliotek/fbs-client": "dev-main"
        }
    }
}'
ddev composer config --append repositories.packages/cms-api '{
    "type": "path",
    "url": "dpl-web/cms/packages/cms-api",
    "options": {
        "versions": {
            "danskernesdigitalebibliotek/cms-api": "dev-main"
        }
    }
}'

ddev composer config --append repositories.dpl-web/cms path dpl-web/cms/

ddev composer config repositories | jq
```

A symlink, `patches -> dpl-web/cms/patches`, secures that
[composer-patches](https://github.com/cweagans/composer-patches) can find the patches referenced from
[`dpl-web/cms/composer.json`](./dpl-web/cms/composer.json).
