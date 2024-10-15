# Airbnb module

Airbnb scrapping module. Exported objects and functions:

**Classes:**
- `AirbnbScrapper`: Class responsible for scraping Airbnb listing pages
- `ListingData`: Class containing the data from an Airbnb listing

**Exceptions:**
 - `BrowserNotSupported`: Exception raised when trying to initialize a browser that is not supported
 - `NullBrowserSession`: Exception raised when trying to use a browser session that does not exist

# AirbnbScrapper

```python
class AirbnbScrapper()
```

Class responsible for scraping Airbnb listing pages

**Attributes**:

- `logger` _logging.Logger_ - logger instance for the class
- `browser_name` _str_ - Name of the browser to use
- `browser_args` _Tuple[str]_ - Arguments to pass to the browser when initialized
- `browser` _WebDriver_ - Selenium driver
- `results` _List[BeautifulSoup]_ - List containing the raw airbnb pages
- `listings` _List[ListingData]_ - List containing the data of the listings

#### extract

```python
def extract(url=AIRBNB_URL, filename: str = None, **kwargs) -> None
```

Extract the data from an Airbnb page and save it in a csv file

**Arguments**:

- `url`: The url of the page to extract data from
- `filename`: The name for the csv file
- `kwargs`: Additional arguments to pass to the scraping function. Possible arguments are:
- load_time: Time in seconds to wait for the pages to load
- click_time: Time in seconds to wait after clicking the 'Next page' button
- css_next_page: CSS classname of the 'Next page' button
- css_listings: CSS classname of the individual listings in a page
- url_selector: Selector (html tag & attributes) to get the url of a listing
- host_selector: Selector (html tag & attributes) to get the host information of a listing
- css_hostname: CSS classname of the hostname of a listing
- css_permit: CSS classname of the tourism's lodging permit of a listing
- csv_headers: Headers of the csv file

#### extract\_soup

```python
def extract_soup(url: str, load_time: int, click_time: int,
                 css_next_page: str) -> None
```

Extracts the all the result pages for the Airbnb website

**Arguments**:

- `url`: Airbnb search URL from which to extract the pages
- `load_time`: Time in seconds to wait for the page to load
- `click_time`: Time in seconds to wait after clicking the 'Next page' button
- `css_next_page`: CSS classname of the 'Next page' button

#### scrape\_listings\_links

```python
def scrape_listings_links(css_listings: str, url_selector: Dict) -> List[str]
```

Scrapes the results of the Airbnb listings page to get the links to the individual listings

**Arguments**:

- `css_listings`: CSS class of the individual listings
- `url_selector`: Selector for the URL contained in the listing HTML tag

**Returns**:

List of links to the individual listings

#### extract\_listing\_data

```python
def extract_listing_data(load_time: int,
                         host_selector: Dict,
                         css_hostname,
                         css_permit,
                         listings: List[str] = None) -> List[ListingData]
```

Extracts the data from the listings

**Arguments**:

- `load_time`: Time in seconds to wait for the page to load
- `host_selector`: Selector to get the host info
- `css_hostname`: CSS classname for the host username
- `css_permit`: CSS classname for the tourism's lodging permit
- `listings`: List of URLs of the listings

**Returns**:

A list containing the data from the listings

#### to\_csv

```python
def to_csv(headers: List[str], filename: str = None) -> None
```

Save the listings to a csv file

**Arguments**:

- `headers`: Header names for the file
- `filename`: Name of the csv file (yyyy-mm-dd_listings.csv as default)

#### open

```python
def open() -> None
```

Initializes Selenium browser

#### close

```python
def close() -> None
```

Explicitly close the browser session.

#### \_\_enter\_\_

```python
def __enter__() -> "AirbnbScrapper"
```

Start the resource when entering a context.

#### \_\_exit\_\_

```python
def __exit__(exc_type, exc_value, traceback) -> None
```

Ensure the browser closes when the context ends.

# Exceptions

Exceptions and warnings raised by the package

## BrowserNotSupported

```python
class BrowserNotSupported(Exception)
```

Exception raised when a browser is not supported

**Attributes**:

- `message` - Explanation of the exception (optional)

## NullBrowserSession

```python
class NullBrowserSession(Exception)
```

Exception raised when trying to interact with an empty browser session

**Attributes**:

- `message` - Explanation of the exception (optional)

<a id="airbnb.types"></a>

# airbnb.types

<a id="airbnb.types.ListingData"></a>

# Auxiliary types

## ListingData

```python
@dataclass
class ListingData()
```

Class representing the relevant data for an Airbnb listing

**Attributes**:

- `url` _str_ - URL of the Airbnb listing
- `host` _str_ - Username of the host of the Airbnb listing
- `permit` _str_ - Tourism's lodging permit of the Airbnb listing

#### to\_list

```python
def to_list() -> List[str]
```

Converts the data to a list of strings

**Returns**:

List of strings containing the data ['url', 'host', 'permit']

## Browser

Supported browsers

## WebDriver

Supported selenium drivers

# Utils

#### start\_selenium

```python
def start_selenium(browser: Browser, arguments: Tuple[str]) -> WebDriver
```

Initializes a webdriver object

**Arguments**:

- `browser`: The browser to use
- `arguments`: The arguments to pass to the browser

**Returns**:

A webdriver object for the given browser

<a id="airbnb.vars"></a>

# Constants

Global constants used in the module

#### AIRBNB\_URL

Airbnb URL to scrape

#### CSS\_LISTINGS

CSS classname of airbnb listings

#### URL\_SELECTOR

Selector to get the url of the listings

#### CSS\_NEXT\_PAGE

CSS classname of the next page button in the listings page

#### CSS\_PERMIT

CSS classname of a listing's tourism lodging permit

#### HOST\_SELECTOR

Selector to get the host information

#### CSS\_HOSTNAME

CSS classname of a listing's host username

#### CSV\_HEADERS

Headers for the csv file with the data

