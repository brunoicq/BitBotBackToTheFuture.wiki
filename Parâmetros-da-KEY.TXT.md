### "domain":"",
Entre com o  **endereço da exchange** ou da **plataforma de testes**
`"domain":"https://www.bitmex.com",` <-Endereço da Exchange
`"domain":"https://testnet.bitmex.com",` <-Plataforma de testes

### "key":"",
### "secret":"",
Entre com a API da sua conta, para que o BOT opere na sua conta. Acesse [aqui](aqui) para saber como gerar a sua API.
As APIs da **Exchange** e da **Plataforma de Testes** são diferentes, NÃO bastando apenas alterar o _Domain_.


"key":"cc4A9kk-Ubra3BZen5Jl69bO",
"secret":"SnXUIpSvrkNV7Xj4Xema8zTlPJVZn_Yr7_CMlzsUO7B4h-xw",


"webserverKey":"xbXzRQkiLikM2WlMsS5KqUus",

"webserverSecret":"BaqNMXIH-51Tjc6JbC_tz-nSkP6oH3LD6hlS1dd3Uuz0T9Gv",


"usedb":"disable",

"dbcon":"",

"dbquery":"",


"pair":"XBTUSD",

"contract":20,

"profit":0.9,

"fee":0.075,

"limiteOrder":1,

"stoploss":4,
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