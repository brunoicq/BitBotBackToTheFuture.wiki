Essa página foi desenvolvida através da metodologia XGH (eXtreme Go Horse).
![http://sou.gohorseprocess.com.br](http://sou.gohorseprocess.com.br/wp-content/uploads/2017/05/horse21.png)

Melhorias são bem vindas. Doações também!

BTC

NANO

NBR

XMR





### "domain":"",
Entre com o  **endereço da exchange** ou da **plataforma de testes**
`"domain":"https://www.bitmex.com",` <-Endereço da Exchange
`"domain":"https://testnet.bitmex.com",` <-Plataforma de testes



### "key":"",
### "secret":"",
Entre com a API da sua conta, para que o BOT consiga operar na sua conta. Acesse [aqui](aqui) para saber como gerar a sua API.
As APIs da **Exchange** e da **Plataforma de Testes** são diferentes, NÃO bastando apenas alterar o _Domain_.

`"key":"gg9B8tt-Zcol6CSjp9Pk66yX",` <-Key, é como se fosse um nome de usuário

`"secret":"3FXema8007f105F3A4f3azTlPJVZn_Yr7_COMl3s4O1B4h-ps",` <-Secret, é como se fosse uma senha



### "webserverKey":"",
### "webserverSecret":"",
Entre com a API da sua conta, para que o BOT consiga disponibilizar os resultados de sua conta em um servidor web. É NECESSÁRIO criar uma segunda API para utilizar esse recurso. Acesse [aqui](aqui) para saber como configurar um servidor Web e acompanhar o desempenho do seu BOT de qualquer lugar!

`"webserverKey":"jp9Pk66yXgg9B8tt-Zcol6CS",`

`"webserverSecret":"azTlPJVZn_Yr7_COMl3s4O1B4h-ps3FXema8007f105F3A4f3",`



### "usedb":"",
Enable/Disable
### "dbcon":"",
### "dbquery":"",
Em implantação


### "pair":"",
Esse parâmetro define a paridade de moedas que o BOT irá trabalhar. Por exemplo:

`"pair":"XBTUSD",` <- XBT/USD, ou seja, Bitcoin x Dólar.
 
`"pair":"ETHUSD",` <- ETH/USD, ou seja, Ethereum x Dólar.

Se você quer entender porque a abreviação do Bitcoin em alguns lugares é **BTC** e em outros é **XBT**, clique [aqui](aqui)



### "contract":20,
Número de contratos que o BOT irá operar.

"profit":0.9,
Esse parâmetro só é utilizado se o parâmetro `"operation"` estiver configurado como `"normal"`

"fee":0.075,

"limiteOrder":1,

"stoploss":4,
**StopLoss** irá te proteger de uma súbita queda no preço. Uma vez atingido o nível de perdas, o trade fecha-se automaticamente, como no caso de tirar proveito, mas neste caso, a perda é minimizada.

"stepvalue":10,
"stopgain":5,

"operation":"scalper",


"tendencyBook":"enable",

"long":"enable",

"short":"enable",

"roe":"automatic",

"interval":14500,

"intervalOrder":50000,

"timeGraph":"1m",

"intervalCancelOrder":200,


"webserver":"enable",

"webserverConfig":"http://172.31.4.128:5321/bot/",

"webserverIntervalCapture":100000,


"carolatr": "enable",

"atrvalue": 6,
ATR - Average true range - Indicador de volatilidade

"indicatorsEntry":[

	{
		
"name":"CCI",

		"period":8
	},
	{
		
"name":"RSI",

		"period":8
	},
	{
		
"name":"BBANDS",

		"period":7
	},
],


"indicatorsEntryCross":[

	{
		
"name":"MA",

		"period":5
	}
],

"indicatorsEntryDecision":[

	{
		
"name":"RSI",

		"period":8,
		"decision":"enable",
		"decisionPoint":40,
		"tendency":"enable"
	}
]


}