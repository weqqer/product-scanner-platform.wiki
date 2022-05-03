## Introduction
The program is Laravel based. It doesn't need a database, after cloning you only need to configure your .env file (base: '.env-own.example'):

**Required ENV variables:**
* APP_URL: the domain for this platform
* PRODUCT_SCANNER_API_LINK: the link where an instance of the 'Product Scanner API' is placed
* PRODUCT_SCANNER_API_KEY: your API user key which permits you to use the 'Product Scanner API'

## Routes, Controllers
The program only uses the routes/web.php for route management. All the routes are handled by CashRegisterController.
We get datas from the Product Scanner API, and also send datas to it. This connection is handled by ProductScannerApiController.

## CashRegisterController

### Properties
**protected $scan_token**: during the scanning process, the token (identifier) of the scanning is stored into a session variable. If this session variable exists, the program stores it into this property (in the __construct()).

### Helping methods
**storeScanToken($scan_token)** and **forgetScanToken()** help to handle the scan_token (both session variable and controller property).

### Page (view) handling methods

**home()**: The starting page. If $scan_token property is set it will redirect the user to the scanning process page (with an error message).

**scan()**: The scanning process page. If $scan_token property is NOT set it will redirect the user to the starting pagee (with an error message).

**scanDetails($scan_token)** The details of scanning page. It is independent from the previous two pages, because it can be accessed any time with a $scan_token provided in the URL. If the token of the scanning is invalid or the scanning session can't be shown (doesn't belongs to the API user or doesn't exists) the will redirect the user to the starting pagee (with an error message).

### Process methods

**startScanning()**: Called after user clicks on the button on the starting page. Tries to start a scanning session: if it succeeds, it stores the token and redirects to the scanning process page. If it fails, it redirects to the starting page (with an error message).

**scanProduct(Request $request)**: Called (via AJAX!) after user clicks on the scan button on the scanning process page. Tries to scan the product (after validating the received datas). It returns with a JSON response: if the scanning was successful, it gives back the datas to update the table on the scanning process page, otherwise it gives back an error message key which the AJAX call can handle.

**endScanning()**: Called after user clicks on the button on the scanning process page. Tries to end the scanning session. if it succeeds, it removes the scanning token from the session and the property and redirects to the details page. If it fails, it redirects to the scanning process page (with an error message).

## ProductScannerApiController

It is instanced in the CashRegisterController where at least one API call is needed.

### Properties

**private $api_link** and **private $api_key**: both are stored in the __construct() from the environment variables.

### Helping methods

**curlGet($url, $variables = [])** and curlPost($url, $variables = [])**: They initialize a new cURL session (with GET or POST method), and returns the json decoded response. The API connection methods (listed below) are called with one of these.

**hasResponseApiError($response)**: You are able to check the received JSON response if it has an API provided error (the connection and response storing was successful, but the API didn't give back the waited result - e.g. at least one required parameter is missing).
Note: Before you use this method you have to be sure that it is a valid array created from a JSON response!

### API connection methods

**getProductList($order_by = NULL, $price_min = NULL, $price_max = NULL)**: Get a list (optionally filtered) of products available.

**startScanning()**: Initialize a new scanning session.

**scanProduct($scan_token, $product_ean, $product_quantity = 1)**: Scan a product - aka. adding it to the scanning session (cart).

**endScanning($scan_token)**: End the given scanning session.