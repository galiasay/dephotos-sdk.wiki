## User Resource

Authentication of the application user by specified username and password which returns a unique session identifier.  
[**View API Doc**](https://api.depositphotos.com/doc/classes/Controllers.Libs.User.html#method_loginEnterpriseAction)  
The `login` method accepts the  [***LoginRequest***](https://github.com/galiasay/dephotos-sdk/blob/master/src/Resource/Enterprise/User/Request/LoginRequest.php) and will return the  [***LoginResponse***](https://github.com/galiasay/dephotos-sdk/blob/master/src/Resource/Enterprise/User/Response/LoginResponse.php).
```php
$request = new LoginRequest('username', 'password');
$response = $client->user()->login($request);

echo $responce->getSessionId();
echo $response->getUserId();
```
***

Logout method.  
[**View API Doc**](https://api.depositphotos.com/doc/classes/Controllers.Libs.User.html#method_logoutAction)  
The `logout` method accepts the  [***LogoutRequest***](https://github.com/galiasay/dephotos-sdk/blob/master/src/Resource/Enterprise/User/Request/LogoutRequest.php).
```php
$request = new LogoutRequest('sessionId');
$client->user()->logout($request);
```
***

Change enterprise user password by admin.  
[**View API Doc**](https://api.depositphotos.com/doc/classes/Controllers.Libs.User.html#method_changePasswordEnterpriseUserByAdminAction)  
The `changePassword` method accepts the  [***ChangePasswordRequest***](https://github.com/galiasay/dephotos-sdk/blob/master/src/Resource/Enterprise/User/Request/ChangePasswordRequest.php).
```php
$request = new ChangePasswordRequest('sessionId', 123, 'newPassword');
$client->user()->changePassword($request);
```
***

Returns enterprise user information.  
[**View API Doc**](https://api.depositphotos.com/doc/classes/Controllers.Libs.User.html#method_getEnterpriseUserDataAction)  
The `getUserData` method accepts the  [***GetUserDataRequest***](https://github.com/galiasay/dephotos-sdk/blob/master/src/Resource/Enterprise/User/Request/GetUserDataRequest.php) and will return the  [***GetUserDataResponse***](https://github.com/galiasay/dephotos-sdk/blob/master/src/Resource/Enterprise/User/Response/GetUserDataResponse.php).
```php
$request = new GetUserDataRequest('sessionId');
$response = $client->user()->getUserData($request);

echo $response->getId();
echo $response->getUsername();
echo $response->getEmail();
...
```
***

Returns list of Enterprise users linked to the group of current user.  
[**View API Doc**](https://api.depositphotos.com/doc/classes/Controllers.Libs.User.html#method_getUsersFromGroupAction)  
The `getUsersFromGroup` method accepts the  [***GetUsersFromGroupRequest***](https://github.com/galiasay/dephotos-sdk/blob/master/src/Resource/Enterprise/User/Request/GetUsersFromGroupRequest.php) and will return the  [***GetUsersFromGroupResponse***](https://github.com/galiasay/dephotos-sdk/blob/master/src/Resource/Enterprise/User/Response/GetUsersFromGroupResponse.php).
```php
$request = new GetUsersFromGroupRequest('sessionId', 10, 0);
$response = $client->user()->getUsersFromGroup($request);

echo $response->getCount();
var_dump($response->getUsers());
```
***

Updates enterprise user information.  
[**View API Doc**](https://api.depositphotos.com/doc/classes/Controllers.Libs.User.html#method_updateEnterpriseUserAction)  
The `updateUser` method accepts the  [***UpdateUserRequest***](https://github.com/galiasay/dephotos-sdk/blob/master/src/Resource/Enterprise/User/Request/UpdateUserRequest.php) and will return the  [***UpdateUserResponse***](https://github.com/galiasay/dephotos-sdk/blob/master/src/Resource/Enterprise/User/Response/UpdateUserResponse.php).
```php
$request = new UpdateUserRequest('sessionId', 123, 'newExample@mail.com');
$response = $client->user()->updateUser($request);

echo $response->getId();
echo $response->getUsername();
echo $response->getEmail();
...
```
***

Deletes enterprise user. Group admin permissions required.  
[**View API Doc**](https://api.depositphotos.com/doc/classes/Controllers.Libs.User.html#method_deleteEnterpriseUserAction)  
The `deleteUser` method accepts the  [***DeleteUserRequest***](https://github.com/galiasay/dephotos-sdk/blob/master/src/Resource/Enterprise/User/Request/DeleteUserRequest.php).
```php
$request = new DeleteUserRequest('sessionId', 123, 'newExample@mail.com');
$client->user()->deleteUser($request);
```
***

Move Enterprise user from one group to another within the same structure.  
[**View API Doc**](https://api.depositphotos.com/doc/classes/Controllers.Libs.Enterprise.html#method_moveEnterpriseUserAction)  
The `moveUser` method accepts the  [***MoveUserRequest***](https://github.com/galiasay/dephotos-sdk/blob/master/src/Resource/Enterprise/User/Request/MoveUserRequest.php).
```php
$request = new MoveUserRequest('sessionId', 123, 124);
$client->user()->moveUser($request);
```
***

Registration new enterprise user application by specified username, email and password.  
[**View API Doc**](https://api.depositphotos.com/doc/classes/Controllers.Libs.Enterprise.html#method_registerEnterpriseSubaccountAction)  
The `registerSubAccount` method accepts the  [***RegisterSubAccountRequest***](https://github.com/galiasay/dephotos-sdk/blob/master/src/Resource/Enterprise/User/Request/RegisterSubAccountRequest.php) and will return the  [***RegisterSubAccountResponse***](https://github.com/galiasay/dephotos-sdk/blob/master/src/Resource/Enterprise/User/Response/RegisterSubAccountResponse.php).
```php
$request = new RegisterSubAccountRequest('sessionId', 'username', 'example@mail.com', 'password');
$response = $client->user()->registerSubAccount($request);

echo $response->getUserId();
```
***

Returns enterprise user's group id.  
[**View API Doc**](https://api.depositphotos.com/doc/classes/Controllers.Libs.Enterprise.html#method_getUserEnterpriseGroupAction)  
The `getGroup method accepts the  [***GetGroupRequest***](https://github.com/galiasay/dephotos-sdk/blob/master/src/Resource/Enterprise/User/Request/GetGroupRequest.php) and will return the  [***GetGroupResponse***](https://github.com/galiasay/dephotos-sdk/blob/master/src/Resource/Enterprise/User/Response/GetGroupResponse.php).
```php
$request = new GetGroupRequest('sessionId');
$response = $client->user()->getGroup($request);

echo $response->getGroupId();
echo $response->getBalance();
echo $response->isPostPayment();
...
```
***

Returns enterprise user's group list.  
[**View API Doc**](https://api.depositphotos.com/doc/classes/Controllers.Libs.Enterprise.html#method_getUserEnterpriseStructureAction)  
The `getStructure` method accepts the  [***GetStructureRequest***](https://github.com/galiasay/dephotos-sdk/blob/master/src/Resource/Enterprise/User/Request/GetStructureRequest.php) and will return the  [***GetStructureResponse***](https://github.com/galiasay/dephotos-sdk/blob/master/src/Resource/Enterprise/User/Response/GetStructureResponse.php).
```php
$request = new GetStructureRequest('sessionId');
$response = $client->user()->getStructure($request);

echo $response->getCount();
var_dump($response->getGroups());
...
```

## Purchase Resource
Returns a link to complimentary download file for enterprises users only.  
[**View API Doc**](https://api.depositphotos.com/doc/classes/Controllers.Libs.Purchase.html#method_getDownloadLinkAction)  
The `getDownloadUrl` method accepts the  [***GetDownloadUrlRequest***](https://github.com/galiasay/dephotos-sdk/blob/master/src/Resource/Enterprise/Purchase/Request/GetDownloadUrlRequest.php) and will return the  [***GetDownloadUrlResponse***](https://github.com/galiasay/dephotos-sdk/blob/master/src/Resource/Enterprise/Purchase/Response/GetDownloadUrlResponse.php).
```php
$request = new GetDownloadUrlRequest('sessionId', 123, 'l');
$response = $client->purchase()->getDownloadUrl($request);

echo $response->getDownloadUrl();
```
***

License an items for user.  
[**View API Doc**](https://api.depositphotos.com/doc/classes/Controllers.Libs.Purchase.html#method_licenseItemAction)  
The `licenseItem` method accepts the  [***LicenseItemRequest***](https://github.com/galiasay/dephotos-sdk/blob/master/src/Resource/Enterprise/Purchase/Request/LicenseItemRequest.php) and will return the  [***LicenseItemResponse***](https://github.com/galiasay/dephotos-sdk/blob/master/src/Resource/Enterprise/Purchase/Response/LicenseItemResponse.php).
```php
$request = new LicenseItemRequest('sessionId', [new LicensingInfo([123], 'l', 1245)]);
$request->setIsbn('isbn');
$response = $client->purchase()->licenseItem($request);

var_dump($response->getResult());
```
***

Returns all licensed items for the current enterprise user's group.  
[**View API Doc**](https://api.depositphotos.com/doc/classes/Controllers.Libs.Enterprise.html#method_getLicensedItemsAction)  
The `getLicensedItems` method accepts the  [***GetLicensedItemsRequest***](https://github.com/galiasay/dephotos-sdk/blob/master/src/Resource/Enterprise/Purchase/Request/GetLicensedItemsRequest.php) and will return the  [***GetLicensedItemsResponse***](https://github.com/galiasay/dephotos-sdk/blob/master/src/Resource/Enterprise/Purchase/Response/GetLicensedItemsResponse.php).
```php
$request = new GetLicensedItemsRequest('sessionId', 10);
$response = $client->purchase()->getLicensedItems($request);

echo $response->getCount();
var_dump($response->getItems());
```

## License Resource
Returns list licenses of group.  
[**View API Doc**](https://api.depositphotos.com/doc/classes/Controllers.Libs.License.html#method_getLicenseOfGroupAction)  
The `getLicenseOfGroup` method accepts the  [***GetLicenseOfGroupRequest***](https://github.com/galiasay/dephotos-sdk/blob/master/src/Resource/Enterprise/License/Request/GetLicenseOfGroupRequest.php) and will return the  [***GetLicenseOfGroupResponse***](https://github.com/galiasay/dephotos-sdk/blob/master/src/Resource/Enterprise/License/Response/GetLicenseOfGroupResponse.php).
```php
$request = new GetLicenseOfGroupRequest('sessionId');
$response = $client->license()->getLicenseOfGroup($request);

echo $response->getCount();
var_dump($response->getLicenses());
```
***

Get license info for transaction.  
[**View API Doc**](https://api.depositphotos.com/doc/classes/Controllers.Libs.License.html#method_getTransactionLicenseInfoAction)  
The `getTransactionLicenseInfo` method accepts the  [***GetTransactionLicenseInfoRequest***](https://github.com/galiasay/dephotos-sdk/blob/master/src/Resource/Enterprise/License/Request/GetTransactionLicenseInfoRequest.php) and will return the  [***GetTransactionLicenseInfoResponse***](https://github.com/galiasay/dephotos-sdk/blob/master/src/Resource/Enterprise/License/Response/GetTransactionLicenseInfoResponse.php).
```php
$request = new GetTransactionLicenseInfoRequest('sessionId', 123);
$response = $client->license()->getTransactionLicenseInfo($request);

var_dump($response->getLicense());
var_dump($response->getTransaction());
var_dump($response->getItem());
var_dump($response->getFrom());
var_dump($response->getTo());
```
***

Transfers license from current user to another user.  
[**View API Doc**](https://api.depositphotos.com/doc/classes/Controllers.Libs.Enterprise.html#method_transferEnterpriseLicenseAction)  
The `transferLicense` method accepts the  [***TransferLicenseRequest***](https://github.com/galiasay/dephotos-sdk/blob/master/src/Resource/Enterprise/License/Request/TransferLicenseRequest.php).
```php
$transactionIds = [123];
$fromLegalInfo = new LegalInfoRequest();
$fromLegalInfo
->setCompany('Depositphotos Inc.')
->setEmail('support@depositphotos.com')
->setEin('46-0588');
$toLegalInfo = new LegalInfoRequest();
$toLegalInfo
->setCompany('Company Name')
->setFullName('Name')
->setEmail('example@mail.com');

$request = new TransferLicenseRequest('sessionId', $transactionIds, $fromLegalInfo, $toLegalInfo);
$client->license()->transferLicense($request);
```
***

Returns transferred licenses for the current enterprise user's group.  
[**View API Doc**](https://api.depositphotos.com/doc/classes/Controllers.Libs.Enterprise.html#method_getTransferredLicensesAction)  
The `getTransferredLicenses` method accepts the  [***GetTransferredLicensesRequest***](https://github.com/galiasay/dephotos-sdk/blob/master/src/Resource/Enterprise/License/Request/GetTransferredLicensesRequest.php) and will return the  [***GetTransferredLicensesResponse***](https://github.com/galiasay/dephotos-sdk/blob/master/src/Resource/Enterprise/License/Response/GetTransferredLicensesResponse.php).
```php
$request = new GetTransferredLicensesRequest('sessionId', 10, 0, 'paid');
$response = $client->license()->getTransferredLicenses($request);

echo $response->getCount();
var_dump($response->getTransactions());
```

## Item Resource
Returns a link to complimentary download file for enterprises users only.  
[**View API Doc**](https://api.depositphotos.com/doc/classes/Controllers.Libs.Purchase.html#method_complimentaryDownloadAction)  
The `complimentaryDownload` method accepts the  [***ComplimentaryDownloadRequest***](https://github.com/galiasay/dephotos-sdk/blob/master/src/Resource/Enterprise/Item/Request/ComplimentaryDownloadRequest.php) and will return the  [***ComplimentaryDownloadResponse***](https://github.com/galiasay/dephotos-sdk/blob/master/src/Resource/Enterprise/Item/Response/ComplimentaryDownloadResponse.php).
```php
$request = new ComplimentaryDownloadRequest('sessionId', 123, 'xl');
$response = $client->item()->complimentaryDownload($request);

echo $response->getDownloadUrl();
```
***

Returns all complimentary downloads for current enterprise user's group.  
[**View API Doc**](https://api.depositphotos.com/doc/classes/Controllers.Libs.Enterprise.html#method_getGroupCompDownloadsAction)  
The `getGroupCompDownloads` method accepts the  [***GetGroupCompDownloadsRequest***](https://github.com/galiasay/dephotos-sdk/blob/master/src/Resource/Enterprise/Item/Request/GetGroupCompDownloadsRequest.php) and will return the  [***GetGroupCompDownloadsResponse***](https://github.com/galiasay/dephotos-sdk/blob/master/src/Resource/Enterprise/Item/Response/GetGroupCompDownloadsResponse.php).
```php
$request = new GetGroupCompDownloadsRequest('sessionId', 10, 0, 'unpaid');
$response = $client->item()->getGroupCompDownloads($request);

echo $response->getCount();
var_dump($response->getDownloads());
```

## Invoice Resource
Create Item transactions invoice for the enterprise user.  
[**View API Doc**](https://api.depositphotos.com/doc/classes/Controllers.Libs.Enterprise.html#method_createEnterpriseInvoiceAction)  
The `createInvoice` method accepts the  [***CreateInvoiceRequest***](https://github.com/galiasay/dephotos-sdk/blob/master/src/Resource/Enterprise/Invoice/Request/CreateInvoiceRequest.php) and will return the  [***CreateInvoiceResponse***](https://github.com/galiasay/dephotos-sdk/blob/master/src/Resource/Enterprise/Invoice/Response/CreateInvoiceResponse.php).
```php
$request = new CreateInvoiceRequest('sessionId', [123]);
$response = $client->invoice()->createInvoice($request);

echo $response->getInvoiceId();
```
***

Returns detailed information on the invoice.  
[**View API Doc**](https://api.depositphotos.com/doc/classes/Controllers.Libs.Enterprise.html#method_getEnterpriseInvoiceAction)  
The `getInvoice` method accepts the  [***GetInvoiceRequest***](https://github.com/galiasay/dephotos-sdk/blob/master/src/Resource/Enterprise/Invoice/Request/GetInvoiceRequest.php) and will return the  [***GetInvoiceResponse***](https://github.com/galiasay/dephotos-sdk/blob/master/src/Resource/Enterprise/Invoice/Response/GetInvoiceResponse.php).
```php
$request = new GetInvoiceRequest('sessionId', 123);
$response = $client->invoice()->getInvoice($request);

echo $response->getId();
echo $response->getNumber();
echo $response->getState();
echo $response->getTotal();
...
```
***

Enterprise group invoices count.  
[**View API Doc**](https://api.depositphotos.com/doc/classes/Controllers.Libs.Enterprise.html#method_getEnterpriseInvoiceCountAction)  
The `getInvoiceCount` method accepts the  [***GetInvoiceCountRequest***](https://github.com/galiasay/dephotos-sdk/blob/master/src/Resource/Enterprise/Invoice/Request/GetInvoiceCountRequest.php) and will return the  [***GetInvoiceCountResponse***](https://github.com/galiasay/dephotos-sdk/blob/master/src/Resource/Enterprise/Invoice/Response/GetInvoiceCountResponse.php).
```php
$request = new GetInvoiceCountRequest('sessionId', 'paid');
$response = $client->invoice()->getInvoiceCount($request);

echo $response->getCount();
```
***

Lists enterprise invoices of group.  
[**View API Doc**](https://api.depositphotos.com/doc/classes/Controllers.Libs.Enterprise.html#method_getEnterpriseInvoiceListAction)  
The `getInvoiceList` method accepts the  [***GetInvoiceListRequest***](https://github.com/galiasay/dephotos-sdk/blob/master/src/Resource/Enterprise/Invoice/Request/GetInvoiceListRequest.php) and will return the  [***GetInvoiceListResponse***](https://github.com/galiasay/dephotos-sdk/blob/master/src/Resource/Enterprise/Invoice/Response/GetInvoiceListResponse.php).
```php
$request = new GetInvoiceListRequest('sessionId', 10, 0, 'paid');
$response = $client->invoice()->getInvoiceList($request);

var_dump($response->getInvoices());
```

## Statistics Resource
Get user enterprise statistics by dates.  
[**View API Doc**](https://api.depositphotos.com/doc/classes/Controllers.Libs.Enterprise.html#method_getEnterpriseStatisticsDatesAction)  
The `getStatistics` method accepts the  [***GetStatisticsRequest***](https://github.com/galiasay/dephotos-sdk/blob/master/src/Resource/Enterprise/Statistics/Request/GetStatisticsRequest.php) and will return the  [***GetStatisticsResponse***](https://github.com/galiasay/dephotos-sdk/blob/master/src/Resource/Enterprise/Statistics/Response/GetStatisticsResponse.php).
```php
$request = new GetStatisticsRequest('sessionId', new DateTime('2022-01-01'), new DateTime('2022-02-01'), 10, 0);
$response $client->statistics()->getStatistics($request);

echo $response->getCount();
var_dump($response->getStatistics());
```
***

What items were downloaded, licensed or transferred by user id during start date - end date.  
[**View API Doc**](https://api.depositphotos.com/doc/classes/Controllers.Libs.Enterprise.html#method_getEnterpriseStatisticsItemsAction)  
The `getItemStatistics` method accepts the  [***GetItemStatisticsRequest***](https://github.com/galiasay/dephotos-sdk/blob/master/src/Resource/Enterprise/Statistics/Request/GetItemStatisticsRequest.php) and will return the  [***GetItemStatisticsResponse***](https://github.com/galiasay/dephotos-sdk/blob/master/src/Resource/Enterprise/Statistics/Response/GetItemStatisticsResponse.php).
```php
$request = new GetItemStatisticsRequest('sessionId', 123, new DateTime('2022-01-01'), new DateTime('2022-02-01'), 10, 0);
$response = $client->statistics()->getItemStatistics($request);

echo $response->getCount();
var_dump($response->getStatistics());
```
***

Get user enterprise statistics by dates (total).  
[**View API Doc**](https://api.depositphotos.com/doc/classes/Controllers.Libs.Enterprise.html#method_getEnterpriseStatisticsTotalAction)  
The `getTotalStatistics` method accepts the  [***GetTotalStatisticsRequest***](https://github.com/galiasay/dephotos-sdk/blob/master/src/Resource/Enterprise/Statistics/Request/GetTotalStatisticsRequest.php) and will return the  [***GetTotalStatisticsResponse***](https://github.com/galiasay/dephotos-sdk/blob/master/src/Resource/Enterprise/Statistics/Response/GetTotalStatisticsResponse.php).
```php
$request = new GetTotalStatisticsRequest('sessionId', new DateTime('2022-01-01'), new DateTime('2022-02-01'), 10, 0);
$response = $client->statistics()->getTotalStatistics($request);

echo $response->getComps();
echo $response->getLicensed();
echo $response->getTransferred();
```