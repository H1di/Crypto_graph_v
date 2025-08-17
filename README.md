Idea is create a crypto currency graph in real time. 

It will be a web-site that looks like a ByBit/Binance/any stock exchange. That shows a graphs for few different crypto currencies: Bitcoin, Etherium, Solana. We could realise it as a pages to choose. In features only to see a information about currency, but we could also realise a trade features, API allow this. 

Main purpose of project it`s to get new experience: work in team, GitHub using experience, new programming languages.

Project has two sides: front and back.
On back we use Go lang because it`s fast and simple language, that has all needed libraries. For back we use this libraries: 
- bybit-exchange/bybit.go.api
- WebSocket for api

On front better to use JavaScript because it can show graph in real time. Php can`t show graph in real time, only if we will update website every second. For front we use this libraries: 
- go-echarts (to show a graph) 
