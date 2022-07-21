To start working with the Depositphotos API, you'll need an ApiKey, which can be found at https://depositphotos.com/service/api.html.

## Requirements

* PHP 7.1 or greater
* `ext-curl`
* `ext-json`

## Installation
The Depositphotos PHP SDK can be installed through Composer.

```bash
composer require depositphotos/api-sdk-php
```

## Usage

```php
require 'vendor/autoload.php';
```

```php
use Depositphotos\SDK\Client;
use Depositphotos\SDK\Resource\Regular\User\Request\LoginRequest;

$client = Client::createRegularClient('apiKey');

$request = new LoginRequest('username', 'password');
$response = $client->user()->login($request);

echo $response->getSessionId();
```