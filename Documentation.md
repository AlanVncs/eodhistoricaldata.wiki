1. Getting started<br>
    1.1 Install<br>
    1.2 Example<br>
2. Financial Data<br>
    2.1 Technical Indicator<br>
    2.2 Intraday Historical Data<br>
    2.3 Bonds Fundamentals and Historical<br>
    2.4 Calendar: Upcoming Earnings, IPOs and Splits<br>
    2.5 Options Data<br>
    2.6 Live Stock Prices API<br>
    2.7 Fundamental Data: Stocks, ETFs, Mutual Funds, Indices<br>
    2.8 Historical Splits, Dividends and Short Interest<br>
    2.9 Stock Price Data (End-Of-Day Historical Data)<br>
3. Exchanges (Stock Market)<br>
    3.1 Search API for Stocks, ETFs, Mutual Funds and Indices<br>
    3.2 ~~Trading Hours and Market Holidays~~<br>
    3.3 Bulk API for EOD, Splits and Dividends<br>
    3.4 Get Exchange Symbols<br>

------------
### 1. Getting started
#### 1.1 Install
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