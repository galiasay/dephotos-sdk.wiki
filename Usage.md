## Regular Client
### User Resource
Authentication of API client by specified username and password returning a unique session identifier. Only for api key owner.  
[**Api Doc**](https://api.depositphotos.com/doc2/#/post~dp~command~login~and~dp~apikey~dp~login~user~dp~login~password)

```php
$request = new LoginRequest('username', 'password');
$response = $client->user()->login($request);

echo $responce->getSessionId();
echo $response->getUserId();
```

API client logout.  
[**Api Doc**](https://api.depositphotos.com/doc2/#/post~dp~command~logout~and~dp~apikey~dp~session~id)
```php
$request = new LogoutRequest('sessionId');
$client->user()->logout($request);
```

Send password recovery email to user.  
[**Api Doc**](https://api.depositphotos.com/doc2/#/post~dp~command~recoverpassword~and~dp~apikey~dp~login~user~dp~login~email)
```php
$request = new RecoverPasswordRequest('username', 'example@mail.com');
$client->user()->recoverPassword($request);
```

Renew session expiration timestamp for current logged in user.  
[**Api Doc**](https://api.depositphotos.com/doc2/#/post~dp~command~renewsession)
```php
$request = new RenewSessionRequest('sessionId');
$responce = $client->user()->renewSession($request);

echo $responce->getSessionId();
echo $response->getUserId();
```

Register a new user by username, email and password.  
[**Api Doc**](https://api.depositphotos.com/doc2/#/post~dp~command~registernewuser)
```php
$request = new RegisterNewUserRequest('username', 'password', 'example@mail.com');
$responce = $client->user()->registerNewUser($request);

echo $response->getUserId();
```

Change user's password.  
[**Api Doc**](https://api.depositphotos.com/doc2/#/post~dp~command~changepassword~and~dp~apikey~dp~session~id~dp~old~password~dp~new~password)
```php
$request = new ChangePasswordRequest('sessionId', 'oldPassword', 'newPassword');
$client->user()->changePassword($request);
```

Retrieve information about active subscriptions and available credits.  
[**Api Doc**](https://api.depositphotos.com/doc2/#/post~dp~command~availablefunds~and~dp~apikey~dp~session~id~dp~datetime~format)
```php
$request = new AvailableFundsRequest('sessionId');
$responce = $client->user()->availableFunds($request);

echo $response->getBalance();
echo $response->getCreditsAvailable();
echo $response->getCreditsExpire();
echo $response->getSubscriptionDownloadsTodayAvailable();
echo $response->getLeftBonusFiles();
echo $response->getBalance();
...
```

Update user information.  
[**Api Doc**](https://api.depositphotos.com/doc2/#/post~dp~command~updateuser~and~dp~apikey~dp~session~id~dp~email~dp~first~name~dp~last~name~dp~username~dp~gender~dp~address~dp~city~dp~state~dp~zip~dp~country~dp~timezone~dp~phone~dp~news~dp~company~dp~business~name~dp~business~phone~dp~website~dp~facebook~dp~occupation~dp~biography~dp~industry)
```php
$request = new UpdateUserRequest('sessionId');
$request->setFirstName('Firstname');
$request->setLasttName('Lasttname');
$client->user()->updateUser($request);
```

Returns user information.  
[**Api Doc**](https://api.depositphotos.com/doc2/#/post~dp~command~getuserdata~and~dp~apikey~dp~session~id~dp~user~id~dp~datetime~format)
```php
$request = new GetUserDataRequest('sessionId');
$responce = $client->user()->getUserData($request);

echo $response->getBalance();
echo $response->getStatus();
echo $response->getUsername();
echo $response->getEmail();
...
```

### Lightbox Resource
Create lightbox.  
[**Api Doc**](https://api.depositphotos.com/doc2/#/post~dp~command~createlightbox~and~dp~apikey~dp~session~id~dp~lightbox~public~dp~lightbox~title~dp~lightbox~description~dp~lightbox~keywords)
```php
$request = new CreateLightboxRequest('sessionId', 'Title', 'Description');
$responce = $client->lightbox()->createLightbox($request);

echo $response->getId();
echo $response->getTitle();
echo $response->getDescription();
...
```

Retrieve the existing lightboxes with their parameters in list form.  
[**Api Doc**] (https://api.depositphotos.com/doc2/#/post~dp~command~getlightbox~and~dp~apikey~dp~limit~dp~offset~dp~lightbox~id~dp~datetime~format)

```php
$request = new GetLightboxRequest(123);
$responce = $client->lightbox()->getLightbox($request);

echo $response->getId();
echo $response->getTitle();
echo $response->getDescription();
...
```

Update the title, description, and/or public status of a lightbox.  
[**Api Doc**](https://api.depositphotos.com/doc2/#/post~dp~command~updatelightbox)

```php
$request = new UpdateLightboxRequest('sessionId', 123, 'New Title');
$responce = $client->lightbox()->updateLightbox($request);

echo $response->getId();
echo $response->getTitle();
echo $response->getDescription();
...
```

Delete lightbox.  
[**Api Doc**](https://api.depositphotos.com/doc2/#/post~dp~command~removelightbox~and~dp~apikey~dp~session~id~dp~lightbox~id)

```php
$request = new RemoveLightboxRequest('sessionId', 123);
$client->lightbox()->removeLightbox($request);
```

Add item to lightbox.  
[**Api Doc**](https://api.depositphotos.com/doc2/#/post~dp~command~addtolightbox~and~dp~apikey~dp~session~id~dp~lightbox~id~dp~media~id)

```php
$request = new AddToLightboxRequest('sessionId', 123, 1234);
$responce = $client->lightbox()->addToLightbox($request);

var_dump($response->getItems());
```

Delete item from lightbox.  
[**Api Doc**](https://api.depositphotos.com/doc2/#/post~dp~command~createlightbox~and~dp~apikey~dp~session~id~dp~lightbox~id~dp~media~id)
```php
$request = new RemoveFromLightboxRequest('sessionId', 123, 1234);
$client->lightbox()->removeFromLightbox($request);
```

### Purchase Resource
Debit a certain ammount from account and retrieve a link to purchased item.  
[**Api Doc**](https://api.depositphotos.com/doc2/#/post~dp~command~getmedia~and~dp~apikey~dp~session~id~dp~media~id~dp~media~option~dp~media~license~dp~subscription~id)
```php
$request = new GetMediaRequest('sessionId', 1, 'm', 'standard');
$responce = $client->purchase()->getMedia($request);

echo $response->getDownloadLink();
echo $response->getLicenseId();
echo $response->getMethod();
...
```

Return a link to download a previously purchased image.  
[**Api Doc**](https://api.depositphotos.com/doc2/#/post~dp~command~redownload~and~dp~apikey~dp~session~id~dp~license~id~dp~subaccount~id~dp~subaccount~license~id)
```php
$request = new ReDownloadRequest('sessionId', 1, 'm', 'standard');
$responce = $client->purchase()->reDownload($request);

echo $response->getDownloadLink();
echo $response->getLicenseId();
echo $response->getMethod();
...
```

### Search Resource
Retrieve list of items that meet the search criteria.  
[**Api Doc**](https://api.depositphotos.com/doc2/#/post~dp~command~search~dp~apikey~dp~domain~dp~search~query~dp~search~sort~dp~search~limit~dp~search~offset~dp~search~color~dp~search~nudity~dp~illustration~dp~search~user~dp~search~username~dp~search~date1~dp~search~date2~dp~search~orientation~dp~search~imagesize~dp~exclude~keywords~dp~search~photo~dp~search~vector~dp~search~video~dp~search~editorial~dp~tracking~url~dp~country~excluded~dp~full~info~dp~watermark~dp~translate~items~dp~lang~dp~search~correction~dp~search~height~dp~search~width~dp~search~max~height~dp~search~max~width~dp~search~dimension~units~dp~image~url~dp~search~gender~dp~search~age~dp~search~race~dp~search~quantity~dp~item~permission~dp~unlimited~essential)
```php
$request = new SearchRequest('cat', 10, 0);
$responce = $client->search()->search($request);

echo $response->getCount();
echo $response->getHash();
var_dump($response->getItems());
```

Retrieve all media related to specified item (model, similar, and/or serie) in list form.  
[**Api Doc**](https://api.depositphotos.com/doc2/#/post~dp~command~getrelated~and~dp~apikey~dp~related~type~dp~search~item~id~dp~lang~dp~offset~dp~limit)
```php
$request = new GetRelatedRequest(1234, 'similar', 10, 0);
$responce = $client->search()->getRelated($request);

echo $response->getCount();
var_dump($response->getItems());
```

Retrieve all hints (suggestions) for search string or its part.  
[**Api Doc**](https://api.depositphotos.com/doc2/#/post~dp~command~searchhint~and~dp~apikey~dp~search~prefix~dp~language)
```php
$request = new SearchHintsRequest('cat', 'en');
$responce = $client->search()->searchHints($request);

var_dump($response->getHints());
```

Retrieve all information about the media item.  
[**Api Doc**](https://api.depositphotos.com/doc2/#/post~dp~command~getmediadata~and~dp~apikey~dp~full~similar~dp~media~id~dp~domain~dp~datetime~format~dp~translate~items~dp~country~excluded~dp~lang~dp~search~layout)
```php
$request = new GetMediaDataRequest(1234);
$responce = $client->search()->getMediaData($request);

var_dump($response->getItem());
var_dump($response->getSizes());
var_dump($response->getSimilar());
```

### Legals Resource
Retrieve available legal documents in list form.  
[**Api Doc**](https://api.depositphotos.com/doc2/#/post)
```php
$request = new GetLegalsListRequest();
$responce = $client->legals()->getLegalsList($request);

var_dump($response->getLegals());
```

Retrieve requested document.  
[**Api Doc**](https://api.depositphotos.com/doc2/#/post~dp~command~getlegaldocument~and~dp~apikey~dp~legal~name~dp~lang)
```php
$request = new GetLegalDocumentRequest('terms-of-use');
$responce = $client->legals()->getLegalDocument($request);

echo $response->getDocument();
```

### Tools Resource
API access to an AI-powered tool for automated removal of backgrounds from JPG and PNG images. The algorithms recognize an image’s background and foreground, and creates a PNG file with an object on a transparent background.

To integrate the tool with your product and start processing images on your website, select an API plan with a monthly limit of images that meets your needs.  
[**Api Doc**](https://api.depositphotos.com/doc2/#/post~dp~command~removebg)
```php
$request = new RemoveBgRequest('sessionId', new Url('http://path/to/image'));
$responce = $client->tools()->removeBg($request);

echo $response->getWidth();
echo $response->getHeight();
echo $response->getContent();
```


## Corporate
### Subaccount Resource
Create a reseller's subaccount within an account that has an active plan, from which the file licenses will be purchased.  
[**Api Doc**](https://api.depositphotos.com/doc2/#/post~dp~command~createsubaccount)
```php
$request = new CreateSubAccountRequest('sessionId', 'example@mail.com', 'John', 'Doe');
$responce = $client->subAccount()->createSubAccount($request);

echo $response->getSubAccountId();
```

Update some information pertaining to a specific subaccount.  
[**Api Doc**](https://api.depositphotos.com/doc2/#/post~dp~command~updatesubaccount)
```php
$request = new UpdateSubAccountRequest('sessionId', 123);
$request->setEmail('newExample@mail.com')
$responce = $client->subAccount()->updateSubAccount($request);

echo $response->getSubAccountId();
```

Delete a reseller's subaccount.  
[**Api Doc**](https://api.depositphotos.com/doc2/#/post~dp~command~deletesubaccount)
```php
$request = new DeleteSubAccountRequest('sessionId', 123);
$responce = $client->subAccount()->deleteSubAccount($request);

echo $response->getSubAccountId();
```

Retrieve a list of a subaccount’s credit status.  
[**Api Doc**](https://api.depositphotos.com/doc2/#/post~dp~command~getcreditstatus)
```php
$request = new GetCreditStatusRequest('sessionId', 123);
$responce = $client->subAccount()->getCreditStatus($request);

echo $response->getCreditsAmount();
echo $response->getSubscriptionAmount();
echo $response->getInvoiceAmount();
echo $response->getFilesAmount();
```

Retrieve data for a reseller subaccount.  
[**Api Doc**](https://api.depositphotos.com/doc2/#/post~dp~command~getsubaccountdata)
```php
$request = new GetSubAccountDataRequest('sessionId', 123);
$responce = $client->subAccount()->getSubAccountData($request);

echo $response->getCreditsAmount();
echo $response->getSubscriptionAmount();
echo $response->getInvoiceAmount();
echo $response->getFilesAmount();
var_dump($response->getSubscriptions());
```

Retrieve a list of purchases made by a subaccount.  
[**Api Doc**](https://api.depositphotos.com/doc2/#/post~dp~command~getsubaccountpurchases)
```php
$request = new GetSubAccountPurchasesRequest('sessionId', 123, 10, 0);
$responce = $client->subAccount()->getSubAccountPurchases($request);

var_dump($response->getPurchases());
```

Retrieve a list of reseller subaccounts.  
[**Api Doc**](https://api.depositphotos.com/doc2/#/post~dp~command~getsubaccounts)
```php
$request = new GetSubAccountsRequest('sessionId', 10, 0);
$responce = $client->subAccount()->getSubAccounts($request);

echo $response->getCount();
var_dump($response->getSubAccounts());
```

## Enterprise
### User Resource

Authentication of the application user by specified username and password which returns a unique session identifier.  
[**Api Doc**](https://api.depositphotos.com/doc/classes/Controllers.Libs.User.html#method_loginEnterpriseAction)
```php
$request = new LoginRequest('username', 'password');
$response = $client->user()->login($request);

echo $responce->getSessionId();
echo $response->getUserId();
```

Logout method.  
[**Api Doc**](https://api.depositphotos.com/doc/classes/Controllers.Libs.User.html#method_logoutAction)
```php
$request = new LogoutRequest('sessionId');
$client->user()->logout($request);
```

Change enterprise user password by admin.  
[**Api Doc**](https://api.depositphotos.com/doc/classes/Controllers.Libs.User.html#method_changePasswordEnterpriseUserByAdminAction)
```php
$request = new ChangePasswordRequest('sessionId', 123, 'newPassword');
$client->user()->changePassword($request);
```

Returns enterprise user information.  
[**Api Doc**](https://api.depositphotos.com/doc/classes/Controllers.Libs.User.html#method_getEnterpriseUserDataAction)
```php
$request = new GetUserDataRequest('sessionId');
$response = $client->user()->getUserData($request);

echo $response->getId();
echo $response->getUsername();
echo $response->getEmail();
...
```

Returns list of Enterprise users linked to the group of current user.  
[**Api Doc**](https://api.depositphotos.com/doc/classes/Controllers.Libs.User.html#method_getUsersFromGroupAction)
```php
$request = new GetUsersFromGroupRequest('sessionId', 10, 0);
$response = $client->user()->getUsersFromGroup($request);

echo $response->getCount();
var_dump($response->getUsers());
```

Updates enterprise user information.  
[**Api Doc**](https://api.depositphotos.com/doc/classes/Controllers.Libs.User.html#method_updateEnterpriseUserAction)
The [***updateUser***]() method accepts the  [***UpdateUserRequest***]() and will return the  [***UpdateUserResponse***]()
```php
$request = new UpdateUserRequest('sessionId', 123, 'newExample@mail.com');
$response = $client->user()->updateUser($request);

echo $response->getId();
echo $response->getUsername();
echo $response->getEmail();
...
``` 

Deletes enterprise user. Group admin permissions required.  
[**Api Doc**](https://api.depositphotos.com/doc/classes/Controllers.Libs.User.html#method_deleteEnterpriseUserAction)
The [***deleteUser***]() method accepts the  [***DeleteUserRequest***]() and will return the  [***DeleteUserResponse***]()
```php
$request = new DeleteUserRequest('sessionId', 123, 'newExample@mail.com');
$client->user()->deleteUser($request);
``` 

Move Enterprise user from one group to another within the same structure.  
[**Api Doc**](https://api.depositphotos.com/doc/classes/Controllers.Libs.Enterprise.html#method_moveEnterpriseUserAction)
The [***moveUser***]() method accepts the  [***MoveUserRequest***]() and will return the  [***MoveUserResponse***]()
```php
$request = new MoveUserRequest('sessionId', 123, 124);
$client->user()->moveUser($request);
``` 

Registration new enterprise user application by specified username, email and password.  
[**Api Doc**](https://api.depositphotos.com/doc/classes/Controllers.Libs.Enterprise.html#method_registerEnterpriseSubaccountAction)
The [***registerSubAccount***]() method accepts the  [***RegisterSubAccountRequest***]() and will return the  [***RegisterSubAccountResponse***]()
```php
$request = new RegisterSubAccountRequest('sessionId', 'username', 'example@mail.com', 'password');
$response = $client->user()->registerSubAccount($request);

echo $response->getUserId();
``` 

Returns enterprise user's group id.  
[**Api Doc**](https://api.depositphotos.com/doc/classes/Controllers.Libs.Enterprise.html#method_getUserEnterpriseGroupAction)
The [***getGroup***]() method accepts the  [***GetGroupRequest***]() and will return the  [***GetGroupResponse***]()
```php
$request = new GetGroupRequest('sessionId');
$response = $client->user()->getGroup($request);

echo $response->getGroupId();
echo $response->getBalance();
echo $response->isPostPayment();
...
``` 

Returns enterprise user's group list.  
[**Api Doc**](https://api.depositphotos.com/doc/classes/Controllers.Libs.Enterprise.html#method_getUserEnterpriseStructureAction)
The [***getStructure***]() method accepts the  [***GetStructureRequest***]() and will return the  [***GetStructureResponse***]()
```php
$request = new GetStructureRequest('sessionId');
$response = $client->user()->getStructure($request);

echo $response->getCount();
var_dump($response->getGroups());
...
``` 

### Purchase Resource
Returns a link to complimentary download file for enterprises users only.  
[**Api Doc**](https://api.depositphotos.com/doc/classes/Controllers.Libs.Purchase.html#method_getDownloadLinkAction)
```php
$request = new GetDownloadUrlRequest('sessionId', 123, 'l');
$response = $client->purchase()->getDownloadUrl($request);

echo $response->getDownloadUrl();
``` 

License an items for user.  
[**Api Doc**](https://api.depositphotos.com/doc/classes/Controllers.Libs.Purchase.html#method_licenseItemAction)
```php
$request = new LicenseItemRequest('sessionId', [new LicensingInfo([123], 'l', 1245)]);
$request->setIsbn('isbn');
$response = $client->purchase()->licenseItem($request);

var_dump($response->getResult());
``` 

Returns all licensed items for the current enterprise user's group.  
[**Api Doc**](https://api.depositphotos.com/doc/classes/Controllers.Libs.Enterprise.html#method_getLicensedItemsAction)
The [***getLicensedItems***]() method accepts the  [***GetLicensedItemsRequest***]() and will return the  [***GetLicensedItemsResponse***]()
```php
$request = new GetLicensedItemsRequest('sessionId', 10);
$response = $client->purchase()->getLicensedItems($request);

echo $response->getCount();
var_dump($response->getItems());
``` 

### License Resource
Returns list licenses of group.  
[**Api Doc**](https://api.depositphotos.com/doc/classes/Controllers.Libs.License.html#method_getLicenseOfGroupAction)
The [***getLicenseOfGroup***]() method accepts the  [***GetLicensedItemsRequest***]() and will return the  [***GetLicenseOfGroupResponse***]()
```php
$request = new GetLicenseOfGroupRequest('sessionId');
$response = $client->license()->getLicenseOfGroup($request);

echo $response->getCount();
var_dump($response->getLicenses());
``` 

Get license info for transaction.  
[**Api Doc**](https://api.depositphotos.com/doc/classes/Controllers.Libs.License.html#method_getTransactionLicenseInfoAction)
The [***getTransactionLicenseInfo***]() method accepts the  [***GetTransactionLicenseInfoRequest***]() and will return the  [***GetTransactionLicenseInfoResponse***]()
```php
$request = new GetTransactionLicenseInfoRequest('sessionId', 123);
$response = $client->license()->getTransactionLicenseInfo($request);

var_dump($response->getLicense());
var_dump($response->getTransaction());
var_dump($response->getItem());
var_dump($response->getFrom());
var_dump($response->getTo());
``` 

Transfers license from current user to another user.  
[**Api Doc**](https://api.depositphotos.com/doc/classes/Controllers.Libs.Enterprise.html#method_transferEnterpriseLicenseAction)
The [***transferLicense***]() method accepts the  [***TransferLicenseRequest***]() and will return the  [***GetTransactionLicenseInfoResponse***]()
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

Returns transferred licenses for the current enterprise user's group.  
[**Api Doc**](https://api.depositphotos.com/doc/classes/Controllers.Libs.Enterprise.html#method_getTransferredLicensesAction)
The [***getTransferredLicenses***]() method accepts the  [***GetTransferredLicensesRequest***]() and will return the  [***GetTransferredLicensesResponse***]()
```php
$request = new GetTransferredLicensesRequest('sessionId', 10, 0, 'paid');
$response = $client->license()->getTransferredLicenses($request);

echo $response->getCount();
var_dump($response->getTransactions());
``` 

### Item Resource
Returns a link to complimentary download file for enterprises users only.  
[**Api Doc**](https://api.depositphotos.com/doc/classes/Controllers.Libs.Purchase.html#method_complimentaryDownloadAction)
The [***complimentaryDownload***]() method accepts the  [***ComplimentaryDownloadRequest***]() and will return the  [***ComplimentaryDownloadResponse***]()
```php
$request = new ComplimentaryDownloadRequest('sessionId', 123, 'xl');
$response = $client->license()->complimentaryDownload($request);

echo $response->getDownloadUrl();
``` 

Returns all complimentary downloads for current enterprise user's group.  
[**Api Doc**](https://api.depositphotos.com/doc/classes/Controllers.Libs.Enterprise.html#method_getGroupCompDownloadsAction)
The [***getGroupCompDownloads***]() method accepts the  [***GetGroupCompDownloadsRequest***]() and will return the  [***GetGroupCompDownloadsResponse***]()
```php
$request = new GetGroupCompDownloadsRequest('sessionId', 10, 0, 'unpaid');
$response = $client->license()->getGroupCompDownloads($request);

echo $response->getCount();
var_dump($response->getDownloads());
``` 

### Invoice Resource
Create Item transactions invoice for the enterprise user.  
[**Api Doc**](https://api.depositphotos.com/doc/classes/Controllers.Libs.Enterprise.html#method_createEnterpriseInvoiceAction)
The [***createInvoice***]() method accepts the  [***CreateInvoiceRequest***]() and will return the  [***CreateInvoiceResponse***]()
```php
$request = new CreateInvoiceRequest('sessionId', [123]);
$response = $client->invoice()->createInvoice($request);

echo $response->getInvoiceId();
``` 

Returns detailed information on the invoice.  
[**Api Doc**](https://api.depositphotos.com/doc/classes/Controllers.Libs.Enterprise.html#method_getEnterpriseInvoiceAction)
The [***getInvoice***]() method accepts the  [***GetInvoiceRequest***]() and will return the  [***GetInvoiceResponse***]()
```php
$request = new GetInvoiceRequest('sessionId', 123);
$response = $client->invoice()->getInvoice($request);

echo $response->getId();
echo $response->getNumber();
echo $response->getState();
echo $response->getTotal();
...
``` 

Enterprise group invoices count.  
[**Api Doc**](https://api.depositphotos.com/doc/classes/Controllers.Libs.Enterprise.html#method_getEnterpriseInvoiceCountAction)
The [***getInvoiceCount***]() method accepts the  [***GetInvoiceCountRequest***]() and will return the  [***GetInvoiceCountResponse***]()
```php
$request = new GetInvoiceCountRequest('sessionId', 'paid');
$response = $client->invoice()->getInvoiceCount($request);

echo $response->getCount();
``` 

Lists enterprise invoices of group.  
[**Api Doc**](https://api.depositphotos.com/doc/classes/Controllers.Libs.Enterprise.html#method_getEnterpriseInvoiceListAction)
The [***getInvoiceList***]() method accepts the  [***GetInvoiceListRequest***]() and will return the  [***GetInvoiceListResponse***]()
```php
$request = new GetInvoiceListRequest('sessionId', 10, 0, 'paid');
$response = $client->invoice()->getInvoiceList($request);

var_dump($response->getInvoices());
``` 

### Statistics Resource
Get user enterprise statistics by dates.  
[**Api Doc**](https://api.depositphotos.com/doc/classes/Controllers.Libs.Enterprise.html#method_getEnterpriseStatisticsDatesAction)
The [***getStatistics***]() method accepts the  [***GetStatisticsRequest***]() and will return the  [***GetStatisticsResponse***]()
```php
$request = new GetStatisticsRequest('sessionId', new DateTime('2022-01-01'), new DateTime('2022-02-01'), 10, 0);
$response $client->statistics()->getStatistics($request);

echo $response->getCount();
var_dump($response->getStatistics());
``` 

What items were downloaded, licensed or transferred by user id during start date - end date.  
[**Api Doc**](https://api.depositphotos.com/doc/classes/Controllers.Libs.Enterprise.html#method_getEnterpriseStatisticsItemsAction)
The [***getItemStatistics***]() method accepts the  [***GetItemStatisticsRequest***]() and will return the  [***GetItemStatisticsResponse***]()
```php
$request = new GetItemStatisticsRequest('sessionId', 123, new DateTime('2022-01-01'), new DateTime('2022-02-01'), 10, 0);
$response = $client->statistics()->getItemStatistics($request);

echo $response->getCount();
var_dump($response->getStatistics());
``` 

Get user enterprise statistics by dates (total).  
[**Api Doc**](https://api.depositphotos.com/doc/classes/Controllers.Libs.Enterprise.html#method_getEnterpriseStatisticsTotalAction)
The [***getTotalStatistics***]() method accepts the  [***GetTotalStatisticsRequest***]() and will return the  [***GetTotalStatisticsResponse***]()
```php
$request = new GetTotalStatisticsRequest('sessionId', new DateTime('2022-01-01'), new DateTime('2022-02-01'), 10, 0);
$response = $client->statistics()->getTotalStatistics($request);

echo $response->getComps();
echo $response->getLicensed();
echo $response->getTransferred();
``` 