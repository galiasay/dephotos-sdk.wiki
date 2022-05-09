## Usage Summary
To use the Depositphotos SDK, you need to create a client object (Regular, Corporate, or Enterprise). Each client has its own set of resources to which access is granted. Resource objects have methods corresponding to each available operation. A method accepts a request object containing the parameters to be transferred. Requesting the method executes the corresponding operation and returns the response object.

## Resources
Each resource object is a single Depositphotos resource (for example, user, item, lightbox). They contain methods that can be executed on them.

## Requests and Responses
For sending requests, the SDK allows you to work with objects for both the request and the response.
The information needed for the request is set by passing parameters for the object you create.
Below is an example of creating a request object for authorization:
```php
use Depositphotos\SDK\Client;
use Depositphotos\SDK\Resource\Regular\User\Request\LoginRequest;

$client = Client::createRegularClient('apiKey');
$request = new LoginRequest('username', 'password');
```

The result of a resource operation request is a response object containing data returned by the API. The type and contents of the object depend on the requested operation.
The above example will be handled by the following code:
```php
$response = $client->user()->login($request);
echo $response->getSessionId();
```

## Exceptions
All exceptions that might occur in HTTP with the SDK client extend the Depositphotos\SDK\Exception\ClientException class and contain the request (Psr\Http\Message\RequestInterface) and response (Psr\Http\Message\ResponseInterface) objects, if it was received.

Below is a list of possible exceptions:
* `Depositphotos\SDK\Exception\AuthenticationException`
* `Depositphotos\SDK\Exception\InternalErrorException`
* `Depositphotos\SDK\Exception\InvalidApiKeyException`
* `Depositphotos\SDK\Exception\InvalidParamException`
* `Depositphotos\SDK\Exception\InvalidSessionException`
* `Depositphotos\SDK\Exception\ItemNotFoundException`
* `Depositphotos\SDK\Exception\NotAllowedApiTypeException`
* `Depositphotos\SDK\Exception\NotAllowedValueException`
* `Depositphotos\SDK\Exception\UndefinedCommandException`
* `Depositphotos\SDK\Exception\ClientException`

## Custom HTTP Client
The SDK uses Guzzle as the default HTTP-client, but you can connect your own HTTP-client. To do this you need to implement Psr\Http\Client\ClientInterface and pass the object to the client:
```php
$customClient = new CustomClient();
$httpConfigurator = new HttpConfigurator('apiKey', $customClient);
$client = new Client($httpConfigurator);
```
