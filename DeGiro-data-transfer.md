## DeGiro
This broker has several different exports available using the web client. One is used to tansfer data about transactions and dividends. The secons is used to update the current stock prices of the stocks/etfs you own.

## Transactions and dividends
To create this CSV execute the next steps:
- Go to account overview
- Enter the date range of export
- Click the download arrow and select 'CSV' as export format
- Import this file in SPV

## Stock prices
To update the stock prices execute the next steps:
- Go to your portfolio overview
- Click the download arrow and select 'CSV' as export format

## Known export issue
There is known issue while generating the csv files. Sometimes the exported guids are broken up over 2 lines. You can fix this manually by opening and edit the file with notepad. A broken line looks like this:

`19-04-2021,15:30,19-04-2021,ALPHABET INC. - CLASS A,US02079K3059,DEGIRO transactiekosten,,EUR,"-0,50",EUR,"16092,43",3948681c-5e06-4ea3-
,,,,,,,,,,,adc3-2703600015d1`

Simply remove the comma's and make sure it is one line again instead of 2.
I did report this multiple times in 2021 and the helpdesk responded: 'I will report this but dont have any expectations about a fix soon' He was right :)