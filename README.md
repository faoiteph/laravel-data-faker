# EXygnus Data Faker

## 1. Introduction:

This module allows you to generate fake data that can be populated into the database during development for testing purposes.

Features:

* Users can create customers.

* Users can create categories.

* Users can create products, including Simple, Virtual, Downloadable, and Configurable types.

## 2. Requirements:

* **EXygnus**: Any Versions

## 3. Installation:

```sh
composer require exygnus/laravel-datafaker
```

* Run the following commands to complete the setup

```sh
php artisan config:cache
php artisan queue:batches-table
php artisan migrate
```

* You can start using the module by running the command below:

```sh
php artisan exygnus:fake
```
-> Select suitable option to create records.
