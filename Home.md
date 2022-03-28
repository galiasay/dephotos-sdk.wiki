## Usage Summary
Для использования Depositphotos SDK, необходимо создать объект клиента (`Regular`, `Corporate` or `Enterprise`). Каждый клиент имеет свой набор ресурсов, для которых предоставлен доступ. Объекты ресурсов имеют методы, соответствующие каждой доступной операции. Метод принимает объект запроса, содержащий параметры, которые необходимо передать. Вызов метода выполняет соответствующую операцию и возвращает объект ответа.

## Resources
Каждый ресурсный объект представляет собой один ресурс Depositphots (например: `user`, `item`, `lightbox`). Они содержат методы, которые можно над ними выполнить.

## Requests and Responses
Для отправки запросов, SDK позволяет работать с объектами как для запроса, так и для ответа.  
Информация, необходимая для запроса, устанавливается путем передачи параметров для объекта, который вы создаете.  
Ниже приведен пример создания объекта запроса для авторизации:

```php
use Depositphotos\SDK\Client;
use Depositphotos\SDK\Resource\Regular\User\Request\LoginRequest;

$client = Client::createRegularClient('apiKey');
$request = new LoginRequest('username', 'password');
```

Результатом вызова операции ресурса является объект ответа, содержащий данные, возвращаемые API. Тип и содержимое объекта зависят от вызванной операции.  
Приведенный выше пример будет обрабатываться кодом, показанным ниже:

```php
$response = $client->user()->login($request);
echo $response->getSessionId();
```

## Exceptions
Все ислючения, которые могут быть выброшены HTTP клиентом SDK, расширряют класс `Depositphotos\SDK\Exception\ClientException`, и содержат объекты запроса (`Psr\Http\Message\RequestInterface`) и ответа (`Psr\Http\Message\ResponseInterface`), если он был получен.

Ниже перечислен список возможных исключечений:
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
SDK использует [**Guzzle**](https://docs.guzzlephp.org/) в качестве HTTP-клиента по умолчанию, но вы можете подключить свой собственный HTTP-клиент. Для этого необходимо реализовать интерфейс `Psr\Http\Client\ClientInterface` и передать объект клиенту:
```php
$customClient = new CustomClient();
$httpConfigurator = new HttpConfigurator('apiKey', 'https://api.depositphotos.com', $customClient);
$client = new Client($httpConfigurator);
```
