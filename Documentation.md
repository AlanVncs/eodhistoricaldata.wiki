<pre>
1. Getting started
    <a href="#test123">1.1 Install</a>
    1.2 Example
2. Documentation
    2.1 Setup
    2.2 Financial Data
        2.2.1 Technical Indicator
        2.2.2 Intraday Historical Data
        2.2.3 Bonds Fundamentals and Historical
        2.2.4 Calendar: Upcoming Earnings, IPOs and Splits
        2.2.5 Options Data
        2.2.6 Live Stock Prices API
        2.2.7 Fundamental Data: Stocks, ETFs, Mutual Funds, Indices
        2.2.8 Historical Splits, Dividends and Short Interest
        2.2.9 Stock Price Data (End-Of-Day Historical Data)
    2.3. Exchanges (Stock Market)
        2.3.1 Search API for Stocks, ETFs, Mutual Funds and Indices
        2.3.2 ~~Trading Hours and Market Holidays~~
        2.3.3 Bulk API for EOD, Splits and Dividends
        2.3.4 Get Exchange Symbols
</pre>

***

### 1. Getting started
#### <a name="test123">1.1 Install</a>
```
$ npm install eodhistoricaldata
```
#### 1.2 Example
```js
const eodAPI = require('eodhistoricaldata').default;
// import eodAPI from "eodhistoricaldata";

eodAPI.setup({apiToken: "OeAFFmMliFG5orCUuwAKQ8l4WWFQ67YX"});
(async () => {
	const eodRes = await eodAPI.eod("AAPL.US", {fmt: 'json', from: "2020-01-01"});
 	console.log(eodRes);
})();

// OR...

eodAPI.setup({apiToken: "OeAFFmMliFG5orCUuwAKQ8l4WWFQ67YX", exchangeCode: "US"});
(async () => {
	const eodRes = await eodAPI.eod("AAPL", {fmt: 'json', from: "2020-01-01"});
	console.log(eodRes);
})();
```
As you can see, you must set up the module with your api token ([Get yours here](https://eodhistoricaldata.com/cp/settingshttp:// "Get yours here")) and (**optionally**) an exchange code ([List of Codes](http://https://eodhistoricaldata.com/knowledgebase/list-supported-exchanges/ "List of codes")). Once you completed the setup, you can use any function available bellow.

***

### 2. Documentation

#### 2.1 Setup

`eodAPI.setup(options)`
- `options`
    - `apiToken` **required**
    - `exchangeCode`

Sets up the module with the API token and an exchange code

#### 2.2 Financial Data
##### 2.2.1 Technical Indicator
##### 2.2.2 Intraday Historical Data
##### 2.2.3 Bonds Fundamentals and Historical
##### 2.2.4 Calendar: Upcoming Earnings, IPOs and Splits
##### 2.2.5 Options Data
##### 2.2.6 Live Stock Prices API
##### 2.2.7 Fundamental Data: Stocks, ETFs, Mutual Funds, Indices
##### 2.2.8 Historical Splits, Dividends and Short Interest
##### 2.2.9 Stock Price Data (End-Of-Day Historical Data)
`eodAPI.eod(symbols, options)`
- `symbols` **required**
- `options`
    - `from`
    - `to`
    - `period`
    - `filter`
    - `fmt`

Sets up the module with the API token and an exchange code

#### 2.3. Exchanges (Stock Market)
##### 2.3.1 Search API for Stocks, ETFs, Mutual Funds and Indices
##### 2.3.2 ~~Trading Hours and Market Holidays~~
##### 2.3.3 Bulk API for EOD, Splits and Dividends
##### 2.3.4 Get Exchange Symbols