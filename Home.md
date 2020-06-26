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
        <a href="#2.2.3">2.2.3 Options Data</a>
        <a href="#2.2.4">2.2.4 Live Stock Prices API</a>
        <a href="#2.2.5">2.2.5 Historical Splits, Dividends and Short Interest</a>
            <a href="#2.2.5.1">2.2.5.1 Splits</a>
            <a href="#2.2.5.2">2.2.5.2 Dividends</a>
            <a href="#2.2.5.3">2.2.5.3 Shorts</a>
        <a href="#2.2.6">2.2.6 Stock Price Data (End-Of-Day Historical Data)</a>
    <a href="2.3#">2.3. Exchanges (Stock Market)</a>
        <a href="#2.3.1">2.3.1 Search API for Stocks, ETFs, Mutual Funds and Indices</a>
        <a href="#2.3.2">2.3.2 ~~Trading Hours and Market Holidays~~</a>
        <a href="#2.3.3">2.3.3 Bulk API for EOD, Splits and Dividends</a>
        <a href="#2.3.4">2.3.4 Get Exchange Symbols</a>
</pre>

***

## <a name="1">1. Getting started</a>
### <a name="1.1">1.1 Install</a>
```
$ npm install eodhistoricaldata
```
### <a name="1.2">1.2 Example</a>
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

## <a name="2">2. Documentation</a>

### <a name="2.1">2.1 Setup</a>

`eodAPI.setup(options)`
- `options`
    - `apiToken` **required**
    - `exchangeCode`

Sets up the module with the API token and an exchange code

### <a name="2.2">2.2 Financial Data</a>
#### <a name="2.2.1">2.2.1 Technical Indicator (NOT READY)</a>
`eodAPI.technical(symbols, options)`
- `symbols` **required**
- `options`
    - `from`
    - `to`
    - `function`
    - `period`
    - `order`
    - `fmt`
#### <a name="2.2.2">2.2.2 Intraday Historical Data (NOT READY)</a>
`eodAPI.intraday(symbols, options)`
- `symbols` **required**
- `options`
    - `from`
    - `to`
    - `interval`
    - `fmt`
#### <a name="2.2.3">2.2.3 Options Data (NOT READY)</a>
`eodAPI.options(symbols, options)`
- `symbols` **required**
- `options`
    - `from`
    - `to`
    - `trade_date_from`
    - `trade_date_to`
    - `contract_name`
#### <a name="2.2.4">2.2.4 Live Stock Prices API (NOT READY)</a>
`eodAPI.real-time(symbols, options)`
- `symbols` **required**
- `options`
    - `fmt`
#### <a name="2.2.5">2.2.5 Historical Splits, Dividends and Short Interest</a>
##### <a name="2.2.5.1">2.2.5.1 Splits (NOT READY)</a>
`eodAPI.splits(symbols, options)`
- `symbols` **required**
- `options`
    - `from`
    - `to`
##### <a name="2.2.5.2">2.2.5.2 Dividends (NOT READY)</a>
`eodAPI.div(symbols, options)`
- `symbols` **required**
- `options`
    - `from`
    - `to`
##### <a name="2.2.5.3">2.2.5.3 Shorts (NOT READY)</a>
`eodAPI.shorts(symbols, options)`
- `symbols` **required**
- `options`
    - `from`
    - `to`

#### <a name="2.2.6">2.2.6 Stock Price Data (End-Of-Day Historical Data)</a>
`eodAPI.eod(symbols, options)`
- `symbols` **required**
- `options`
    - `from`
    - `to`
    - `period`
    - `order`
    - `filter`
    - `fmt`

Sets up the module with the API token and an exchange code

### <a name="2.3">2.3. Exchanges (Stock Market) (NOT READY)</a>
#### <a name="2.3.1">2.3.1 Search API for Stocks, ETFs, Mutual Funds and Indices (NOT READY)</a>
#### <a name="2.3.2">2.3.2 ~~Trading Hours and Market Holidays~~</a>
#### <a name="2.3.3">2.3.3 Bulk API for EOD, Splits and Dividends (NOT READY)</a>
#### <a name="2.3.4">2.3.4 Get Exchange Symbols (NOT READY)</a>