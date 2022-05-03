## Introduction
The program is Laravel based. It doesn't need a database, after cloning you only need to configure your .env file (base: '.env-own.example'):

**Required ENV variables:**
* APP_URL: the domain for this platform
* PRODUCT_SCANNER_API_LINK: the link where an instance of the 'Product Scanner API' is placed
* PRODUCT_SCANNER_API_KEY: your API user key which permits you to use the 'Product Scanner API'

## Routes, Controllers
The program only uses the routes/web.php for route management. All the routes are handled by CashRegisterController.
We get datas from the Product Scanner API, and also send datas to it. This connection is handled by ProductScannerApiController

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

**startScanning()**: Called after user clicks on the button on the starting page. Tries to start a scanning session: if succeeds, it stores the token and redirects to the scanning process page. If fails, it redirects to the starting pagee (with an error message).

**scanProduct(Request $request)**: Called (via AJAX!) after user clicks on the scan button on the scanning process page. Tries to scan the product (after validating the received datas). It returns with a JSON response: if the scanning was successful, it gives back the datas to update the table on the scanning process page, otherwise it gives back an error message key which the AJAX call can handle.

**endScanning()**:Called after user clicks on the button on the scanning process page.


