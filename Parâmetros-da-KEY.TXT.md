Essa página foi desenvolvida através da metodologia XGH (eXtreme Go Horse).
![http://sou.gohorseprocess.com.br](http://sou.gohorseprocess.com.br/wp-content/uploads/2017/05/horse21.png)

Melhorias são bem vindas. Doações também!

**BTC**
`13RzFBRxSKZ2FxBAwPyKPYEsuaxtBcsyp6`  
**NANO**
`xrb_3kpa9hfr31e1h1yi973g9pr38chf8uc3aporo8u9d975qgi4w9pzxz5jmtcw`  
**NBR**
`N946KZcHkZgRUADKu6cnnN2ArWCg37aCtMJgR38TK5aj1wPB435aNWraAfTKmLjfyZ8bNX17GJDh8Cw23rBCNCczGU12D4E`  
**XMR**
`47AV5DWxDt1CDYxnBYecAoYppq3Uf2r5QT6HC6kx2V98Up6C1Kd28F5cN3nSjBzotGLGhv9goDscMV3Niq5nTHUXRDBdBEY`  


### "domain":"",
**Domain** informará ao BOT onde ele irá operar. Entre com o  **endereço da exchange** ou da **plataforma de testes**.  
`"domain":"https://www.bitmex.com",` <-Endereço da Exchange.
`"domain":"https://testnet.bitmex.com",` <-Plataforma de testes.  

### "key":"",
### "secret":"",
**Key** e **Secret** são como **Usuário** e **Senha**. São eles que irão permitir que o BOT opere sua conta. Acesse [aqui](aqui) para saber como gerar a sua API. As APIs da **Exchange** e da **Plataforma de Testes** são diferentes, NÃO bastando apenas alterar o _Domain_.  
`"key":"gg9B8tt-Zcol6CSjp9Pk66yX",` <-Key, é como se fosse um nome de usuário.
`"secret":"3FXema8007f105F3A4f3azTlPJVZn_Yr7_COMl3s4O1B4h-ps",` <-Secret, é como se fosse uma senha.  


### "webserverKey":"",
### "webserverSecret":"",
**Key** e **Secret** são como **Usuário** e **Senha**. São eles que irão permitir que o BOT publique os resultados em um servidor Web. É NECESSÁRIO criar uma segunda API para utilizar esse recurso. Acesse [aqui](aqui) para saber como configurar um servidor Web e acompanhar o desempenho do seu BOT de qualquer lugar!  
`"webserverKey":"jp9Pk66yXgg9B8tt-Zcol6CS",`

`"webserverSecret":"azTlPJVZn_Yr7_COMl3s4O1B4h-ps3FXema8007f105F3A4f3",`  


### "usedb":"",
### "dbcon":"",
### "dbquery":"",
Em implantação  


### "pair":"",
**Pair** define a paridade de moedas que o BOT irá trabalhar. Por exemplo:

`"pair":"XBTUSD",` <- XBT/USD, ou seja, Bitcoin x Dólar.
 
`"pair":"ETHUSD",` <- ETH/USD, ou seja, Ethereum x Dólar.

Se você quer entender porque a abreviação do Bitcoin em alguns lugares é **BTC** e em outros é **XBT**, clique [aqui](aqui)



### "contract":N,
**Contract** define o número de contratos que o BOT irá operar. N representa um número inteiro de contratos. Exemplos:

`"contract":10,` <- O BOT irá operar apenas 10 contratos por vez.

`"contract":200,` <- O BOT irá operar apenas 200 contratos por vez.

`"contract":300000,` <- O BOT irá operar apenas 300.000 contratos por vez.



### "profit":N,

**Profit** só é utilizado se o parâmetro **Operation** estiver configurado como **Normal**. Em modo **Scalper**, o **Profit** é ignorado.
`"profit":0.9,`



"fee":0.075,

"limiteOrder":1,

### "stoploss":N,
**StopLoss** irá te proteger de uma súbita queda no preço. Uma vez atingido o nível de perdas, o trade fecha-se automaticamente, como no caso de tirar proveito, mas neste caso, a perda é minimizada. N representa um número decimal, que será a porcentagem em relação a abertura da ordem. Exemplo:

`"stoploss":2.5,` <- StopLoss de 2,5%,


"stepvalue":10,
"stopgain":5,

"operation":"scalper",
Scalper, Normal, Manual

"tendencyBook":"enable",

### "long":"",  
**Long** permite ativar ou desativar os contratos de Compra (Buy/Long).  
`"long":"enable",` <- O BOT irá operar contratos de Compra (Buy/Long).  
`"long":"disable",` <- O BOT não irá operar contratos de Compra (Buy/Long).  


### "short":"enable",  
**Short** permite ativar ou desativar os contratos de Venda (Sell/Short).  
`"short":"enable",` <- O BOT irá operar contratos de Venda (Sell/Short).  
`"short":"disable",` <- O BOT não irá operar contratos de Venda (Sell/Short).  


### "roe":"automatic",
ROE - Return on Equity ou traduzindo, Retorno sobre o capital.

"interval":14500,
Intervalo que o BOT aguarda para fazer a leitura dos parâmetros.

"intervalOrder":50000,
Intervalo que o BOT aguarda para colocar ordens.

"timeGraph":"1m",
Tempo de intervalo do Candlestick que o BOT irá utilizar para fazer a análise dos dados.


"intervalCancelOrder":200,
Tempo de intervalo que o BOT terá para cancelar uma ordem. 

"webserver":"enable",

"webserverConfig":"http://172.31.4.128:5321/bot/",

"webserverIntervalCapture":100000,


"carolatr": "enable",

"atrvalue": 6,
ATR - Average true range - Indicador de volatilidade. O BOT só irá operar quando o ATR estiver abaixo do valor configurado. Por exemplo, se ATR=12 as operações só serão feitas quando o ATR estiver abaixo de 12.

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