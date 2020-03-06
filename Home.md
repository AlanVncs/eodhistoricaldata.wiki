# Documentation

<pre>
<a href="#1">1. Getting started</a>
    <a href="#1.1">1.1 Install</a>
    <a href="#1.2">1.2 Example</a>
<a href="#2">2. Documentation</a>
    <a href="#2.1">2.1 Setup</a>
    <a href="#2.2">2.2 Financial Data</a>
        <a href="#2.2.1">2.2.1 Technical Indicator</a>
        <a href="#2.2.2">2.2.2 Intraday Historical Data</a>
        <a href="#2.2.3">2.2.3 Bonds Fundamentals and Historical</a>
        <a href="#2.2.4">2.2.4 Calendar: Upcoming Earnings, IPOs and Splits</a>
        <a href="#2.2.5">2.2.5 Options Data</a>
        <a href="#2.2.6">2.2.6 Live Stock Prices API</a>
        <a href="#2.2.7">2.2.7 Fundamental Data: Stocks, ETFs, Mutual Funds, Indices</a>
        <a href="#2.2.8">2.2.8 Historical Splits, Dividends and Short Interest</a>
        <a href="#2.2.9">2.2.9 Stock Price Data (End-Of-Day Historical Data)</a>
    <a href="2.3#">2.3. Exchanges (Stock Market)</a>
        <a href="#2.3.1">2.3.1 Search API for Stocks, ETFs, Mutual Funds and Indices</a>
        <a href="#2.3.2">2.3.2 ~~Trading Hours and Market Holidays~~</a>
        <a href="#2.3.3">2.3.3 Bulk API for EOD, Splits and Dividends</a>
        <a href="#2.3.4">2.3.4 Get Exchange Symbols</a>
</pre>

***

### <a name="1">1. Getting started</a>
#### <a name="1.1">1.1 Install</a>
```
$ npm install eodhistoricaldata
```
#### <a name="1.2">1.2 Example</a>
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

### <a name="2">2. Documentation</a>

#### <a name="2.1">2.1 Setup</a>

`eodAPI.setup(options)`
- `options`
    - `apiToken` **required**
    - `exchangeCode`

Sets up the module with the API token and an exchange code

#### <a name="2.2">2.2 Financial Data</a>
##### <a name="2.2.1">2.2.1 Technical Indicator</a>
##### <a name="2.2.2">2.2.2 Intraday Historical Data</a>
##### <a name="2.2.3">2.2.3 Bonds Fundamentals and Historical</a>
##### <a name="2.2.4">2.2.4 Calendar: Upcoming Earnings, IPOs and Splits</a>
##### <a name="2.2.5">2.2.5 Options Data</a>
##### <a name="2.2.6">2.2.6 Live Stock Prices API</a>
##### <a name="2.2.7">2.2.7 Fundamental Data: Stocks, ETFs, Mutual Funds, Indices</a>
##### <a name="2.2.8">2.2.8 Historical Splits, Dividends and Short Interest</a>
##### <a name="2.2.9">2.2.9 Stock Price Data (End-Of-Day Historical Data)</a>
`eodAPI.eod(symbols, options)`
- `symbols` **required**
- `options`
    - `from`
    - `to`
    - `period`
    - `filter`
    - `fmt`

Sets up the module with the API token and an exchange code

#### <a name="2.3">2.3. Exchanges (Stock Market)</a>
##### <a name="2.3.1">2.3.1 Search API for Stocks, ETFs, Mutual Funds and Indices</a>
##### <a name="2.3.2">2.3.2 ~~Trading Hours and Market Holidays~~</a>
##### <a name="2.3.3">2.3.3 Bulk API for EOD, Splits and Dividends</a>
##### <a name="2.3.4">2.3.4 Get Exchange Symbols</a>