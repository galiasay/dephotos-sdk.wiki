## Regular Client
### User Resource
Authentication of API client by specified username and password returning a unique session identifier. Only for api key owner.  
[**View API Doc**](https://api.depositphotos.com/doc2/#/post~dp~command~login~and~dp~apikey~dp~login~user~dp~login~password)  
The `login` method accepts the  [***LoginRequest***](https://github.com/galiasay/dephotos-sdk/blob/master/src/Resource/Regular/User/Request/LoginRequest.php) and will return the  [***LoginResponse***](https://github.com/galiasay/dephotos-sdk/blob/master/src/Resource/Regular/User/Response/LoginResponse.php).

```php
$request = new LoginRequest('username', 'password');
$response = $client->user()->login($request);

echo $responce->getSessionId();
echo $response->getUserId();
```

API client logout.  
[**View  API Doc Doc**](https://api.depositphotos.com/doc2/#/post~dp~command~logout~and~dp~apikey~dp~session~id)  
The `logout` method accepts the  [***LogoutRequest***](https://github.com/galiasay/dephotos-sdk/blob/master/src/Resource/Regular/User/Request/LogoutRequest.php).
```php
$request = new LogoutRequest('sessionId');
$client->user()->logout($request);
```

Send password recovery email to user.  
[**View API Doc**](https://api.depositphotos.com/doc2/#/post~dp~command~recoverpassword~and~dp~apikey~dp~login~user~dp~login~email)  
The `recoverPassword` method accepts the  [***RecoverPasswordRequest***](https://github.com/galiasay/dephotos-sdk/blob/master/src/Resource/Regular/User/Request/RecoverPasswordRequest.php).
```php
$request = new RecoverPasswordRequest('username', 'example@mail.com');
$client->user()->recoverPassword($request);
```

Renew session expiration timestamp for current logged in user.  
[**View API Doc**](https://api.depositphotos.com/doc2/#/post~dp~command~renewsession)  
The `renewSession` method accepts the  [***RenewSessionRequest***](https://github.com/galiasay/dephotos-sdk/blob/master/src/Resource/Regular/User/Request/RenewSessionRequest.php) and will return the  [***RenewSessionResponse***](https://github.com/galiasay/dephotos-sdk/blob/master/src/Resource/Regular/User/Response/RenewSessionResponse.php).
```php
$request = new RenewSessionRequest('sessionId');
$responce = $client->user()->renewSession($request);

echo $responce->getSessionId();
echo $response->getUserId();
```

Register a new user by username, email and password.  
[**View API Doc**](https://api.depositphotos.com/doc2/#/post~dp~command~registernewuser)  
The `registerNewUser` method accepts the  [***RegisterNewUserRequest***](https://github.com/galiasay/dephotos-sdk/blob/master/src/Resource/Regular/User/Request/RegisterNewUserRequest.php) and will return the  [***RegisterNewUserResponse***](https://github.com/galiasay/dephotos-sdk/blob/master/src/Resource/Regular/User/Response/RegisterNewUserResponse.php).
```php
$request = new RegisterNewUserRequest('username', 'password', 'example@mail.com');
$responce = $client->user()->registerNewUser($request);

echo $response->getUserId();
```

Change user's password.  
[**View API Doc**](https://api.depositphotos.com/doc2/#/post~dp~command~changepassword~and~dp~apikey~dp~session~id~dp~old~password~dp~new~password)  
The `changePassword` method accepts the  [***ChangePasswordRequest***](https://github.com/galiasay/dephotos-sdk/blob/master/src/Resource/Regular/User/Request/ChangePasswordRequest.php).
```php
$request = new ChangePasswordRequest('sessionId', 'oldPassword', 'newPassword');
$client->user()->changePassword($request);
```

Retrieve information about active subscriptions and available credits.  
[**View API Doc**](https://api.depositphotos.com/doc2/#/post~dp~command~availablefunds~and~dp~apikey~dp~session~id~dp~datetime~format)  
The `availableFunds` method accepts the  [***AvailableFundsRequest***](https://github.com/galiasay/dephotos-sdk/blob/master/src/Resource/Regular/User/Request/AvailableFundsRequest.php) and will return the  [***AvailableFundsResponse***](https://github.com/galiasay/dephotos-sdk/blob/master/src/Resource/Regular/User/Response/AvailableFundsResponse.php).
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
[**View API Doc**](https://api.depositphotos.com/doc2/#/post~dp~command~updateuser~and~dp~apikey~dp~session~id~dp~email~dp~first~name~dp~last~name~dp~username~dp~gender~dp~address~dp~city~dp~state~dp~zip~dp~country~dp~timezone~dp~phone~dp~news~dp~company~dp~business~name~dp~business~phone~dp~website~dp~facebook~dp~occupation~dp~biography~dp~industry)  
The `updateUser` method accepts the  [***UpdateUserRequest***](https://github.com/galiasay/dephotos-sdk/blob/master/src/Resource/Regular/User/Request/UpdateUserRequest.php).
```php
$request = new UpdateUserRequest('sessionId');
$request->setFirstName('Firstname');
$request->setLasttName('Lasttname');
$client->user()->updateUser($request);
```

Returns user information.  
[**View API Doc**](https://api.depositphotos.com/doc2/#/post~dp~command~getuserdata~and~dp~apikey~dp~session~id~dp~user~id~dp~datetime~format)  
The `getUserData` method accepts the  [***GetUserDataRequest***](https://github.com/galiasay/dephotos-sdk/blob/master/src/Resource/Regular/User/Request/GetUserDataRequest.php) and will return the  [***GetUserDataResponse***](https://github.com/galiasay/dephotos-sdk/blob/master/src/Resource/Regular/User/Response/GetUserDataResponse.php).
```php
$request = new GetUserDataRequest('sessionId');
$responce = $client->user()->getUserData($request);

echo $response->getBalance();
echo $response->getStatus();
echo $response->getUsername();
echo $response->getEmail();
...
```

### Item Resource
Get info about files count.   
[**View API Doc**](https://api.depositphotos.com/doc2/#/post~dp~command~getfilescount~and~dp~apikey~dp~type)  
The `getFilesCount` method accepts the  [***GetFilesCountRequest***](https://github.com/galiasay/dephotos-sdk/blob/master/src/Resource/Regular/Item/Request/GetFilesCountRequest.php) and will return the  [***GetFilesCountResponse***](https://github.com/galiasay/dephotos-sdk/blob/master/src/Resource/Regular/Item/Response/GetFilesCountResponse.php).
```php
$request = new GetFilesCountRequest('image');
$response = $client->item()->getFilesCount($request);

echo $response->getCount();
...
```

Retrieve list of free files from http://depositphotos.com/free-files.html page.   
[**View API Doc**](https://api.depositphotos.com/doc2/#/post~dp~command~getfreefiles~and~dp~apikey~dp~limit~dp~offset~dp~type~dp~shuffle)  
The `getFreeFiles` method accepts the  [***GetFreeFilesRequest***](https://github.com/galiasay/dephotos-sdk/blob/master/src/Resource/Regular/Item/Request/GetFilesCountRequest.php) and will return the  [***GetFreeFilesResponse***](https://github.com/galiasay/dephotos-sdk/blob/master/src/Resource/Regular/Item/Response/GetFilesCountResponse.php).
```php
$request = new GetFreeFilesRequest(10, 0);
$response = $client->item()->getFreeFiles($request);

echo $response->getCount();
var_dump($response->getItems());
```

Check status of item(s) specified (active/inactive)..   
[**View API Doc**](https://api.depositphotos.com/doc2/#/post~dp~command~checkitemsstatus~and~dp~apikey~dp~ids)  
The `checkItemsStatus` method accepts the  [***CheckItemsStatusRequest***](https://github.com/galiasay/dephotos-sdk/blob/master/src/Resource/Item/Request/CheckItemsStatusRequest.php) and will return the  [***CheckItemsStatusResponse***](https://github.com/galiasay/dephotos-sdk/blob/master/src/Resource/Item/Response/CheckItemsStatusResponse.php).
```php
$request = new CheckItemsStatusRequest([123, 1234]);
$response = $client->item()->checkItemsStatus($request);

var_dump($response->getActive());
var_dump($response->getInactive());
```

### Lightbox Resource
Create lightbox.  
[**View API Doc**](https://api.depositphotos.com/doc2/#/post~dp~command~createlightbox~and~dp~apikey~dp~session~id~dp~lightbox~public~dp~lightbox~title~dp~lightbox~description~dp~lightbox~keywords)  
The `createLightbox` method accepts the  [***CreateLightboxRequest***](https://github.com/galiasay/dephotos-sdk/blob/master/src/Resource/Regular/Lightbox/Request/CreateLightboxRequest.php) and will return the  [***CreateLightboxResponse***](https://github.com/galiasay/dephotos-sdk/blob/master/src/Resource/Regular/Lightbox/Response/CreateLightboxResponse.php).
```php
$request = new CreateLightboxRequest('sessionId', 'Title', 'Description');
$responce = $client->lightbox()->createLightbox($request);

echo $response->getId();
echo $response->getTitle();
echo $response->getDescription();
...
```

Retrieve the existing lightboxes with their parameters in list form.  
[**View API Doc**](https://api.depositphotos.com/doc2/#/post~dp~command~getlightbox~and~dp~apikey~dp~limit~dp~offset~dp~lightbox~id~dp~datetime~format)  
The `getLightbox` method accepts the  [***GetLightboxRequest***](https://github.com/galiasay/dephotos-sdk/blob/master/src/Resource/Regular/Lightbox/Request/GetLightboxRequest.php) and will return the  [***GetLightboxResponse***](https://github.com/galiasay/dephotos-sdk/blob/master/src/Resource/Regular/Lightbox/Response/GetLightboxResponse.php).

```php
$request = new GetLightboxRequest(123);
$responce = $client->lightbox()->getLightbox($request);

echo $response->getId();
echo $response->getTitle();
echo $response->getDescription();
...
```

Update the title, description, and/or public status of a lightbox.  
[**View API Doc**](https://api.depositphotos.com/doc2/#/post~dp~command~updatelightbox)  
The `updateLightbox` method accepts the  [***UpdateLightboxRequest***](https://github.com/galiasay/dephotos-sdk/blob/master/src/Resource/Regular/Lightbox/Request/UpdateLightboxRequest.php) and will return the  [***UpdateLightboxResponse***](https://github.com/galiasay/dephotos-sdk/blob/master/src/Resource/Regular/Lightbox/Response/UpdateLightboxResponse.php).

```php
$request = new UpdateLightboxRequest('sessionId', 123, 'New Title');
$responce = $client->lightbox()->updateLightbox($request);

echo $response->getId();
echo $response->getTitle();
echo $response->getDescription();
...
```

Delete lightbox.  
[**View API Doc**](https://api.depositphotos.com/doc2/#/post~dp~command~removelightbox~and~dp~apikey~dp~session~id~dp~lightbox~id)  
The `removeLightbox` method accepts the  [***RemoveLightboxRequest***](https://github.com/galiasay/dephotos-sdk/blob/master/src/Resource/Regular/Lightbox/Request/RemoveLightboxRequest.php).

```php
$request = new RemoveLightboxRequest('sessionId', 123);
$client->lightbox()->removeLightbox($request);
```

Add item to lightbox.  
[**View API Doc**](https://api.depositphotos.com/doc2/#/post~dp~command~addtolightbox~and~dp~apikey~dp~session~id~dp~lightbox~id~dp~media~id)  
The `addToLightbox` method accepts the  [***AddToLightboxRequest***](https://github.com/galiasay/dephotos-sdk/blob/master/src/Resource/Regular/Lightbox/Request/AddToLightboxRequest.php) and will return the  [***AddToLightboxResponse***](https://github.com/galiasay/dephotos-sdk/blob/master/src/Resource/Regular/Lightbox/Response/AddToLightboxResponse.php).

```php
$request = new AddToLightboxRequest('sessionId', 123, 1234);
$responce = $client->lightbox()->addToLightbox($request);

var_dump($response->getItems());
```

Delete item from lightbox.  
[**View API Doc**](https://api.depositphotos.com/doc2/#/post~dp~command~createlightbox~and~dp~apikey~dp~session~id~dp~lightbox~id~dp~media~id)    The `removeFromLightbox` method accepts the  [***RemoveFromLightboxRequest***](https://github.com/galiasay/dephotos-sdk/blob/master/src/Resource/Regular/Lightbox/Request/).
```php
$request = new RemoveFromLightboxRequest('sessionId', 123, 1234);
$client->lightbox()->removeFromLightbox($request);
```

### Purchase Resource
Debit a certain ammount from account and retrieve a link to purchased item.  
[**View API Doc**](https://api.depositphotos.com/doc2/#/post~dp~command~getmedia~and~dp~apikey~dp~session~id~dp~media~id~dp~media~option~dp~media~license~dp~subscription~id)  
The `getMedia` method accepts the  [***GetMediaRequest***](https://github.com/galiasay/dephotos-sdk/blob/master/src/Resource/Regular/Purchase/Request/GetMediaRequest.php) and will return the  [***GetMediaResponse***](https://github.com/galiasay/dephotos-sdk/blob/master/src/Resource/Regular/Purchase/Response/GetMediaResponse.php).
```php
$request = new GetMediaRequest('sessionId', 1, 'm', 'standard');
$responce = $client->purchase()->getMedia($request);

echo $response->getDownloadLink();
echo $response->getLicenseId();
echo $response->getMethod();
...
```

Return a link to download a previously purchased image.  
[**View API Doc**](https://api.depositphotos.com/doc2/#/post~dp~command~redownload~and~dp~apikey~dp~session~id~dp~license~id~dp~subaccount~id~dp~subaccount~license~id)  
The `reDownload` method accepts the  [***ReDownloadRequest***](https://github.com/galiasay/dephotos-sdk/blob/master/src/Resource/Regular/Purchase/Request/ReDownloadRequest.php) and will return the  [***ReDownloadResponse***](https://github.com/galiasay/dephotos-sdk/blob/master/src/Resource/Regular/Purchase/Response/ReDownloadResponse.php).
```php
$request = new ReDownloadRequest('sessionId', 1, 'm', 'standard');
$responce = $client->purchase()->reDownload($request);

echo $response->getDownloadLink();
echo $response->getLicenseId();
echo $response->getMethod();
...
```

Returning a list of items purchased by the API client.  
[**View API Doc**](https://api.depositphotos.com/doc2/#/post~dp~command~getpurchases~and~dp~apikey~dp~session~id~dp~limit~dp~offset~dp~sort~field~dp~sort~type~dp~item~id~dp~size~dp~datetime~format)  
The `getPurchases` method accepts the  [***GetPurchasesRequest***](https://github.com/galiasay/dephotos-sdk/blob/master/src/Resource/Purchase/Request/GetPurchasesRequest.php) and will return the  [***GetPurchasesResponse***](https://github.com/galiasay/dephotos-sdk/blob/master/src/Resource/Purchase/Response/GetPurchasesResponse.php).
```php
$request = new GetPurchasesRequest('sessionId', 10, 0);
$responce = $client->purchase()->getPurchases($request);

echo $response->getCount();
var_dump($response->getPurchases());
```

### Search Resource
Retrieve list of items that meet the search criteria.  
[**View API Doc**](https://api.depositphotos.com/doc2/#/post~dp~command~search~dp~apikey~dp~domain~dp~search~query~dp~search~sort~dp~search~limit~dp~search~offset~dp~search~color~dp~search~nudity~dp~illustration~dp~search~user~dp~search~username~dp~search~date1~dp~search~date2~dp~search~orientation~dp~search~imagesize~dp~exclude~keywords~dp~search~photo~dp~search~vector~dp~search~video~dp~search~editorial~dp~tracking~url~dp~country~excluded~dp~full~info~dp~watermark~dp~translate~items~dp~lang~dp~search~correction~dp~search~height~dp~search~width~dp~search~max~height~dp~search~max~width~dp~search~dimension~units~dp~image~url~dp~search~gender~dp~search~age~dp~search~race~dp~search~quantity~dp~item~permission~dp~unlimited~essential)  
The `search` method accepts the  [***SearchRequest***](https://github.com/galiasay/dephotos-sdk/blob/master/src/Resource/Search/Request/SearchRequest.php) and will return the  [***SearchResponse***](https://github.com/galiasay/dephotos-sdk/blob/master/src/Resource/Search/Response/SearchResponse.php).
```php
$request = new SearchRequest('cat', 10, 0);
$responce = $client->search()->search($request);

echo $response->getCount();
echo $response->getHash();
var_dump($response->getItems());
```

Retrieve all media related to specified item (model, similar, and/or serie) in list form.  
[**View API Doc**](https://api.depositphotos.com/doc2/#/post~dp~command~getrelated~and~dp~apikey~dp~related~type~dp~search~item~id~dp~lang~dp~offset~dp~limit)  
The `getRelated` method accepts the  [***GetRelatedRequest***](https://github.com/galiasay/dephotos-sdk/blob/master/src/Resource/Search/Request/GetRelatedRequest.php) and will return the  [***GetRelatedResponse***](https://github.com/galiasay/dephotos-sdk/blob/master/src/Resource/Search/Response/GetRelatedResponse.php).
```php
$request = new GetRelatedRequest(1234, 'similar', 10, 0);
$responce = $client->search()->getRelated($request);

echo $response->getCount();
var_dump($response->getItems());
```

Retrieve all hints (suggestions) for search string or its part.  
[**View API Doc**](https://api.depositphotos.com/doc2/#/post~dp~command~searchhint~and~dp~apikey~dp~search~prefix~dp~language)  
The `searchHints` method accepts the  [***SearchHintsRequest***](https://github.com/galiasay/dephotos-sdk/blob/master/src/Resource/Search/Request/SearchHintsRequest.php) and will return the  [***SearchHintsResponse***](https://github.com/galiasay/dephotos-sdk/blob/master/src/Resource/Search/Response/SearchHintsResponse.php).
```php
$request = new SearchHintsRequest('cat', 'en');
$responce = $client->search()->searchHints($request);

var_dump($response->getHints());
```

Retrieve all information about the media item.  
[**View API Doc**](https://api.depositphotos.com/doc2/#/post~dp~command~getmediadata~and~dp~apikey~dp~full~similar~dp~media~id~dp~domain~dp~datetime~format~dp~translate~items~dp~country~excluded~dp~lang~dp~search~layout)  
The `getMediaData` method accepts the  [***GetMediaDataRequest***](https://github.com/galiasay/dephotos-sdk/blob/master/src/Resource/Search/Request/GetMediaDataRequest.php) and will return the  [***GetMediaDataResponse***](https://github.com/galiasay/dephotos-sdk/blob/master/src/Resource/Search/Response/GetMediaDataResponse.php).
```php
$request = new GetMediaDataRequest(1234);
$responce = $client->search()->getMediaData($request);

var_dump($response->getItem());
var_dump($response->getSizes());
var_dump($response->getSimilar());
```

### Legals Resource
Retrieve available legal documents in list form.  
[**View API Doc**](https://api.depositphotos.com/doc2/#/post)  
The `getLegalsList` method accepts the  [***GetLegalsListRequest***](https://github.com/galiasay/dephotos-sdk/blob/master/src/Resource/Regular/Legals/Request/GetLegalsListRequest.php) and will return the  [***GetLegalsListResponse***](https://github.com/galiasay/dephotos-sdk/blob/master/src/Resource/Regular/Legals/Response/GetLegalsListResponse.php).
```php
$request = new GetLegalsListRequest();
$responce = $client->legals()->getLegalsList($request);

var_dump($response->getLegals());
```

Retrieve requested document.  
[**View API Doc**](https://api.depositphotos.com/doc2/#/post~dp~command~getlegaldocument~and~dp~apikey~dp~legal~name~dp~lang)  
The `getLegalDocument` method accepts the  [***GetLegalDocumentRequest***](https://github.com/galiasay/dephotos-sdk/blob/master/src/Resource/Regular/Legals/Request/GetLegalDocumentRequest.php) and will return the  [***GetLegalDocumentResponse***](https://github.com/galiasay/dephotos-sdk/blob/master/src/Resource/Regular/Legals/Response/GetLegalDocumentResponse.php).
```php
$request = new GetLegalDocumentRequest('terms-of-use');
$responce = $client->legals()->getLegalDocument($request);

echo $response->getDocument();
```

### Tools Resource
API access to an AI-powered tool for automated removal of backgrounds from JPG and PNG images. The algorithms recognize an image’s background and foreground, and creates a PNG file with an object on a transparent background.

To integrate the tool with your product and start processing images on your website, select an API plan with a monthly limit of images that meets your needs.  
[**View API Doc**](https://api.depositphotos.com/doc2/#/post~dp~command~removebg)  
The `removeBg` method accepts the  [***RemoveBgRequest***](https://github.com/galiasay/dephotos-sdk/blob/master/src/Resource/Regular/Tools/Request/RemoveBgRequest.php) and will return the  [***RemoveBgResponse***](https://github.com/galiasay/dephotos-sdk/blob/master/src/Resource/Regular/Tools/Response/RemoveBgRequest.php).
```php
$request = new RemoveBgRequest('sessionId', new Url('http://path/to/image'));
$responce = $client->tools()->removeBg($request);

echo $response->getWidth();
echo $response->getHeight();
echo $response->getContent();
```

### Subaccount Resource (Corporate)
Create a reseller's subaccount within an account that has an active plan, from which the file licenses will be purchased.  
[**View API Doc**](https://api.depositphotos.com/doc2/#/post~dp~command~createsubaccount)  
The `createSubAccount` method accepts the  [***CreateSubAccountRequest***](https://github.com/galiasay/dephotos-sdk/blob/master/src/Resource/Corporate/SubAccount/Request/CreateSubAccountRequest.php) and will return the  [***CreateSubAccountResponse***](https://github.com/galiasay/dephotos-sdk/blob/master/src/Resource/Corporate/SubAccount/Response/CreateSubAccountResponse.php).
```php
$request = new CreateSubAccountRequest('sessionId', 'example@mail.com', 'John', 'Doe');
$responce = $client->subAccount()->createSubAccount($request);

echo $response->getSubAccountId();
```

Update some information pertaining to a specific subaccount.  
[**View API Doc**](https://api.depositphotos.com/doc2/#/post~dp~command~updatesubaccount)  
The `updateSubAccount` method accepts the  [***UpdateSubAccountRequest***](https://github.com/galiasay/dephotos-sdk/blob/master/src/Resource/Corporate/SubAccount/Request/UpdateSubAccountRequest.php) and will return the  [***UpdateSubAccountResponse***](https://github.com/galiasay/dephotos-sdk/blob/master/src/Resource/Corporate/SubAccount/Response/UpdateSubAccountResponse.php).
```php
$request = new UpdateSubAccountRequest('sessionId', 123);
$request->setEmail('newExample@mail.com')
$responce = $client->subAccount()->updateSubAccount($request);

echo $response->getSubAccountId();
```

Delete a reseller's subaccount.  
[**View API Doc**](https://api.depositphotos.com/doc2/#/post~dp~command~deletesubaccount)  
The `deleteSubAccount` method accepts the  [***DeleteSubAccountRequest***](https://github.com/galiasay/dephotos-sdk/blob/master/src/Resource/Corporate/SubAccount/Request/DeleteSubAccountRequest.php) and will return the  [***DeleteSubAccountResponse***](https://github.com/galiasay/dephotos-sdk/blob/master/src/Resource/Corporate/SubAccount/Response/DeleteSubAccountResponse.php).
```php
$request = new DeleteSubAccountRequest('sessionId', 123);
$responce = $client->subAccount()->deleteSubAccount($request);

echo $response->getSubAccountId();
```

Retrieve a list of a subaccount’s credit status.  
[**View API Doc**](https://api.depositphotos.com/doc2/#/post~dp~command~getcreditstatus)  
The `getCreditStatus` method accepts the  [***GetCreditStatusRequest***](https://github.com/galiasay/dephotos-sdk/blob/master/src/Resource/Corporate/SubAccount/Request/GetCreditStatusRequest.php) and will return the  [***GetCreditStatusResponse***](https://github.com/galiasay/dephotos-sdk/blob/master/src/Resource/Corporate/SubAccount/Response/GetCreditStatusResponse.php).
```php
$request = new GetCreditStatusRequest('sessionId', 123);
$responce = $client->subAccount()->getCreditStatus($request);

echo $response->getCreditsAmount();
echo $response->getSubscriptionAmount();
echo $response->getInvoiceAmount();
echo $response->getFilesAmount();
```

Retrieve data for a reseller subaccount.  
[**View API Doc**](https://api.depositphotos.com/doc2/#/post~dp~command~getsubaccountdata)  
The `getSubAccountData` method accepts the  [***GetSubAccountDataRequest***](https://github.com/galiasay/dephotos-sdk/blob/master/src/Resource/Corporate/SubAccount/Request/GetSubAccountDataRequest.php) and will return the  [***GetSubAccountDataResponse***](https://github.com/galiasay/dephotos-sdk/blob/master/src/Resource/Corporate/SubAccount/Response/GetSubAccountDataResponse.php).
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
[**View API Doc**](https://api.depositphotos.com/doc2/#/post~dp~command~getsubaccountpurchases)  
The `getSubAccountPurchases` method accepts the  [***GetSubAccountPurchasesRequest***](https://github.com/galiasay/dephotos-sdk/blob/master/src/Resource/Corporate/SubAccount/Request/GetSubAccountPurchasesRequest.php) and will return the  [***GetSubAccountPurchasesResponse***](https://github.com/galiasay/dephotos-sdk/blob/master/src/Resource/Corporate/SubAccount/Response/GetSubAccountPurchasesResponse.php).
```php
$request = new GetSubAccountPurchasesRequest('sessionId', 123, 10, 0);
$responce = $client->subAccount()->getSubAccountPurchases($request);

var_dump($response->getPurchases());
```

Retrieve a list of reseller subaccounts.  
[**View API Doc**](https://api.depositphotos.com/doc2/#/post~dp~command~getsubaccounts)  
The `getSubAccounts` method accepts the  [***GetSubAccountsRequest***](https://github.com/galiasay/dephotos-sdk/blob/master/src/Resource/Corporate/SubAccount/Request/GetSubAccountsRequest.php) and will return the  [***GetSubAccountsResponse***](https://github.com/galiasay/dephotos-sdk/blob/master/src/Resource/Corporate/SubAccount/Response/GetSubAccountsResponse.php).
```php
$request = new GetSubAccountsRequest('sessionId', 10, 0);
$responce = $client->subAccount()->getSubAccounts($request);

echo $response->getCount();
var_dump($response->getSubAccounts());
```

## Enterprise
### User Resource

Authentication of the application user by specified username and password which returns a unique session identifier.  
[**View API Doc**](https://api.depositphotos.com/doc/classes/Controllers.Libs.User.html#method_loginEnterpriseAction)  
The `login` method accepts the  [***LoginRequest***](https://github.com/galiasay/dephotos-sdk/blob/master/src/Resource/Enterprise/User/Request/LoginRequest.php) and will return the  [***LoginResponse***](https://github.com/galiasay/dephotos-sdk/blob/master/src/Resource/Enterprise/User/Response/LoginResponse.php).
```php
$request = new LoginRequest('username', 'password');
$response = $client->user()->login($request);

echo $responce->getSessionId();
echo $response->getUserId();
```

Logout method.  
[**View API Doc**](https://api.depositphotos.com/doc/classes/Controllers.Libs.User.html#method_logoutAction)  
The `logout` method accepts the  [***LogoutRequest***](https://github.com/galiasay/dephotos-sdk/blob/master/src/Resource/Enterprise/User/Request/LogoutRequest.php).
```php
$request = new LogoutRequest('sessionId');
$client->user()->logout($request);
```

Change enterprise user password by admin.  
[**View API Doc**](https://api.depositphotos.com/doc/classes/Controllers.Libs.User.html#method_changePasswordEnterpriseUserByAdminAction)  
The `changePassword` method accepts the  [***ChangePasswordRequest***](https://github.com/galiasay/dephotos-sdk/blob/master/src/Resource/Enterprise/User/Request/ChangePasswordRequest.php).
```php
$request = new ChangePasswordRequest('sessionId', 123, 'newPassword');
$client->user()->changePassword($request);
```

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

Returns list of Enterprise users linked to the group of current user.  
[**View API Doc**](https://api.depositphotos.com/doc/classes/Controllers.Libs.User.html#method_getUsersFromGroupAction)  
The `getUsersFromGroup` method accepts the  [***GetUsersFromGroupRequest***](https://github.com/galiasay/dephotos-sdk/blob/master/src/Resource/Enterprise/User/Request/GetUsersFromGroupRequest.php) and will return the  [***GetUsersFromGroupResponse***](https://github.com/galiasay/dephotos-sdk/blob/master/src/Resource/Enterprise/User/Response/GetUsersFromGroupResponse.php).
```php
$request = new GetUsersFromGroupRequest('sessionId', 10, 0);
$response = $client->user()->getUsersFromGroup($request);

echo $response->getCount();
var_dump($response->getUsers());
```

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

Deletes enterprise user. Group admin permissions required.  
[**View API Doc**](https://api.depositphotos.com/doc/classes/Controllers.Libs.User.html#method_deleteEnterpriseUserAction)  
The `deleteUser` method accepts the  [***DeleteUserRequest***](https://github.com/galiasay/dephotos-sdk/blob/master/src/Resource/Enterprise/User/Request/DeleteUserRequest.php).
```php
$request = new DeleteUserRequest('sessionId', 123, 'newExample@mail.com');
$client->user()->deleteUser($request);
```

Move Enterprise user from one group to another within the same structure.  
[**View API Doc**](https://api.depositphotos.com/doc/classes/Controllers.Libs.Enterprise.html#method_moveEnterpriseUserAction)  
The `moveUser` method accepts the  [***MoveUserRequest***](https://github.com/galiasay/dephotos-sdk/blob/master/src/Resource/Enterprise/User/Request/MoveUserRequest.php).
```php
$request = new MoveUserRequest('sessionId', 123, 124);
$client->user()->moveUser($request);
```

Registration new enterprise user application by specified username, email and password.  
[**View API Doc**](https://api.depositphotos.com/doc/classes/Controllers.Libs.Enterprise.html#method_registerEnterpriseSubaccountAction)  
The `registerSubAccount` method accepts the  [***RegisterSubAccountRequest***](https://github.com/galiasay/dephotos-sdk/blob/master/src/Resource/Enterprise/User/Request/registerSubAccount.php) and will return the  [***RegisterSubAccountResponse***](https://github.com/galiasay/dephotos-sdk/blob/master/src/Resource/Enterprise/User/Response/RegisterSubAccountResponse.php).
```php
$request = new RegisterSubAccountRequest('sessionId', 'username', 'example@mail.com', 'password');
$response = $client->user()->registerSubAccount($request);

echo $response->getUserId();
```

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

### Purchase Resource
Returns a link to complimentary download file for enterprises users only.  
[**View API Doc**](https://api.depositphotos.com/doc/classes/Controllers.Libs.Purchase.html#method_getDownloadLinkAction)  
The `getDownloadUrl` method accepts the  [***GetDownloadUrlRequest***](https://github.com/galiasay/dephotos-sdk/blob/master/src/Resource/Enterprise/Purchase/Request/GetDownloadUrlRequest.php) and will return the  [***GetDownloadUrlResponse***](https://github.com/galiasay/dephotos-sdk/blob/master/src/Resource/Enterprise/Purchase/Response/GetDownloadUrlResponse.php).
```php
$request = new GetDownloadUrlRequest('sessionId', 123, 'l');
$response = $client->purchase()->getDownloadUrl($request);

echo $response->getDownloadUrl();
```

License an items for user.  
[**View API Doc**](https://api.depositphotos.com/doc/classes/Controllers.Libs.Purchase.html#method_licenseItemAction)  
The `licenseItem` method accepts the  [***LicenseItemRequest***](https://github.com/galiasay/dephotos-sdk/blob/master/src/Resource/Enterprise/Purchase/Request/LicenseItemRequest.php) and will return the  [***LicenseItemResponse***](https://github.com/galiasay/dephotos-sdk/blob/master/src/Resource/Enterprise/Purchase/Response/LicenseItemResponse.php).
```php
$request = new LicenseItemRequest('sessionId', [new LicensingInfo([123], 'l', 1245)]);
$request->setIsbn('isbn');
$response = $client->purchase()->licenseItem($request);

var_dump($response->getResult());
```

Returns all licensed items for the current enterprise user's group.  
[**View API Doc**](https://api.depositphotos.com/doc/classes/Controllers.Libs.Enterprise.html#method_getLicensedItemsAction)  
The `getLicensedItems` method accepts the  [***GetLicensedItemsRequest***](https://github.com/galiasay/dephotos-sdk/blob/master/src/Resource/Enterprise/Purchase/Request/GetLicensedItemsRequest.php) and will return the  [***GetLicensedItemsResponse***](https://github.com/galiasay/dephotos-sdk/blob/master/src/Resource/Enterprise/Purchase/Response/GetLicensedItemsResponse.php).
```php
$request = new GetLicensedItemsRequest('sessionId', 10);
$response = $client->purchase()->getLicensedItems($request);

echo $response->getCount();
var_dump($response->getItems());
```

### License Resource
Returns list licenses of group.  
[**View API Doc**](https://api.depositphotos.com/doc/classes/Controllers.Libs.License.html#method_getLicenseOfGroupAction)  
The `getLicenseOfGroup` method accepts the  [***GetLicensedItemsRequest***](https://github.com/galiasay/dephotos-sdk/blob/master/src/Resource/Enterprise/License/Request/GetLicensedItemsRequest.php) and will return the  [***GetLicenseOfGroupResponse***](https://github.com/galiasay/dephotos-sdk/blob/master/src/Resource/Enterprise/License/Response/GetLicenseOfGroupResponse.php).
```php
$request = new GetLicenseOfGroupRequest('sessionId');
$response = $client->license()->getLicenseOfGroup($request);

echo $response->getCount();
var_dump($response->getLicenses());
```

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

Returns transferred licenses for the current enterprise user's group.  
[**View API Doc**](https://api.depositphotos.com/doc/classes/Controllers.Libs.Enterprise.html#method_getTransferredLicensesAction)  
The `getTransferredLicenses` method accepts the  [***GetTransferredLicensesRequest***](https://github.com/galiasay/dephotos-sdk/blob/master/src/Resource/Enterprise/License/Request/GetTransferredLicensesRequest.php) and will return the  [***GetTransferredLicensesResponse***](https://github.com/galiasay/dephotos-sdk/blob/master/src/Resource/Enterprise/License/Response/GetTransferredLicensesResponse.php).
```php
$request = new GetTransferredLicensesRequest('sessionId', 10, 0, 'paid');
$response = $client->license()->getTransferredLicenses($request);

echo $response->getCount();
var_dump($response->getTransactions());
```

### Item Resource
Returns a link to complimentary download file for enterprises users only.  
[**View API Doc**](https://api.depositphotos.com/doc/classes/Controllers.Libs.Purchase.html#method_complimentaryDownloadAction)  
The `complimentaryDownload` method accepts the  [***ComplimentaryDownloadRequest***](https://github.com/galiasay/dephotos-sdk/blob/master/src/Resource/Enterprise/Item/Request/ComplimentaryDownloadRequest.php) and will return the  [***ComplimentaryDownloadResponse***](https://github.com/galiasay/dephotos-sdk/blob/master/src/Resource/Enterprise/Item/Response/ComplimentaryDownloadResponse.php).
```php
$request = new ComplimentaryDownloadRequest('sessionId', 123, 'xl');
$response = $client->license()->complimentaryDownload($request);

echo $response->getDownloadUrl();
```

Returns all complimentary downloads for current enterprise user's group.  
[**View API Doc**](https://api.depositphotos.com/doc/classes/Controllers.Libs.Enterprise.html#method_getGroupCompDownloadsAction)  
The `getGroupCompDownloads` method accepts the  [***GetGroupCompDownloadsRequest***](https://github.com/galiasay/dephotos-sdk/blob/master/src/Resource/Enterprise/Item/Request/GetGroupCompDownloadsRequest.php) and will return the  [***GetGroupCompDownloadsResponse***](https://github.com/galiasay/dephotos-sdk/blob/master/src/Resource/Enterprise/Item/Response/GetGroupCompDownloadsResponse.php).
```php
$request = new GetGroupCompDownloadsRequest('sessionId', 10, 0, 'unpaid');
$response = $client->license()->getGroupCompDownloads($request);

echo $response->getCount();
var_dump($response->getDownloads());
```

### Invoice Resource
Create Item transactions invoice for the enterprise user.  
[**View API Doc**](https://api.depositphotos.com/doc/classes/Controllers.Libs.Enterprise.html#method_createEnterpriseInvoiceAction)  
The `createInvoice` method accepts the  [***CreateInvoiceRequest***](https://github.com/galiasay/dephotos-sdk/blob/master/src/Resource/Enterprise/Invoice/Request/CreateInvoiceRequest.php) and will return the  [***CreateInvoiceResponse***](https://github.com/galiasay/dephotos-sdk/blob/master/src/Resource/Enterprise/Invoice/Response/CreateInvoiceResponse.php).
```php
$request = new CreateInvoiceRequest('sessionId', [123]);
$response = $client->invoice()->createInvoice($request);

echo $response->getInvoiceId();
```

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

Enterprise group invoices count.  
[**View API Doc**](https://api.depositphotos.com/doc/classes/Controllers.Libs.Enterprise.html#method_getEnterpriseInvoiceCountAction)  
The `getInvoiceCount` method accepts the  [***GetInvoiceCountRequest***](https://github.com/galiasay/dephotos-sdk/blob/master/src/Resource/Enterprise/Invoice/Request/GetInvoiceCountRequest.php) and will return the  [***GetInvoiceCountResponse***](https://github.com/galiasay/dephotos-sdk/blob/master/src/Resource/Enterprise/Invoice/Response/GetInvoiceCountResponse.php).
```php
$request = new GetInvoiceCountRequest('sessionId', 'paid');
$response = $client->invoice()->getInvoiceCount($request);

echo $response->getCount();
```

Lists enterprise invoices of group.  
[**View API Doc**](https://api.depositphotos.com/doc/classes/Controllers.Libs.Enterprise.html#method_getEnterpriseInvoiceListAction)  
The `getInvoiceList` method accepts the  [***GetInvoiceListRequest***](https://github.com/galiasay/dephotos-sdk/blob/master/src/Resource/Enterprise/Invoice/Request/GetInvoiceListRequest.php) and will return the  [***GetInvoiceListResponse***](https://github.com/galiasay/dephotos-sdk/blob/master/src/Resource/Enterprise/Invoice/Request/GetInvoiceListResponse.php).
```php
$request = new GetInvoiceListRequest('sessionId', 10, 0, 'paid');
$response = $client->invoice()->getInvoiceList($request);

var_dump($response->getInvoices());
```

### Statistics Resource
Get user enterprise statistics by dates.  
[**View API Doc**](https://api.depositphotos.com/doc/classes/Controllers.Libs.Enterprise.html#method_getEnterpriseStatisticsDatesAction)  
The `getStatistics` method accepts the  [***GetStatisticsRequest***](https://github.com/galiasay/dephotos-sdk/blob/master/src/Resource/) and will return the  [***GetStatisticsResponse***](https://github.com/galiasay/dephotos-sdk/blob/master/src/Resource/).
```php
$request = new GetStatisticsRequest('sessionId', new DateTime('2022-01-01'), new DateTime('2022-02-01'), 10, 0);
$response $client->statistics()->getStatistics($request);

echo $response->getCount();
var_dump($response->getStatistics());
```

What items were downloaded, licensed or transferred by user id during start date - end date.  
[**View API Doc**](https://api.depositphotos.com/doc/classes/Controllers.Libs.Enterprise.html#method_getEnterpriseStatisticsItemsAction)  
The `getItemStatistics` method accepts the  [***GetItemStatisticsRequest***](https://github.com/galiasay/dephotos-sdk/blob/master/src/Resource/) and will return the  [***GetItemStatisticsResponse***](https://github.com/galiasay/dephotos-sdk/blob/master/src/Resource/).
```php
$request = new GetItemStatisticsRequest('sessionId', 123, new DateTime('2022-01-01'), new DateTime('2022-02-01'), 10, 0);
$response = $client->statistics()->getItemStatistics($request);

echo $response->getCount();
var_dump($response->getStatistics());
```

Get user enterprise statistics by dates (total).  
[**View API Doc**](https://api.depositphotos.com/doc/classes/Controllers.Libs.Enterprise.html#method_getEnterpriseStatisticsTotalAction)  
The `getTotalStatistics` method accepts the  [***GetTotalStatisticsRequest***](https://github.com/galiasay/dephotos-sdk/blob/master/src/Resource/) and will return the  [***GetTotalStatisticsResponse***](https://github.com/galiasay/dephotos-sdk/blob/master/src/Resource/).
```php
$request = new GetTotalStatisticsRequest('sessionId', new DateTime('2022-01-01'), new DateTime('2022-02-01'), 10, 0);
$response = $client->statistics()->getTotalStatistics($request);

echo $response->getComps();
echo $response->getLicensed();
echo $response->getTransferred();
```
