_**As exchanges de tokens oferecem serviços para aqueles que querem comprar e vender tokens. Actuam como intermediários de confiança e criadores de mercado. Embora sejam um interveniente importante nesta nova token economia, continuam a ser predominantemente centralizadas, o que as torna vulneráveis a hacks, má gestão, volatilidade de volume, ou censura. Os swaps atómicos e as trocas descentralizadas tentam mitigar estes riscos.**_

~

Pese embora as redes blockchains e outras ledgers distribuídas permitam a transferência de tokens sem intermediários, elas só permitem o envio de tokens de uma carteira da rede para outra carteira da rede. Um token só pode ser gerido por um tipo de rede e não se pode movimentar nativamente entre redes distintas por razões de interoperabilidade. Como resultado, a compra e venda de tokens ainda requer os serviços de exchanges de tokens. Várias exchanges online oferecem esses serviços e agem como intermediários confiáveis. Elas assemelham-se a bancos online que tomam os tokens dos seus clientes à sua custódia e gerem a negociação de tokens entre utilizadores dentro das suas plataformas.

Para os utilizadores, trocar um token por outro pode ser difícil e demorado, dependendo da popularidade e do status legal de um determinado token. Os tokens menos populares ou altamente controversos só podem ser listados em exchanges de menor dimensão e consequentemente com com pares de tokens limitados, o que significa que os utilizadores precisariam (i) registarem-se para todas essas exchanges e (ii) trocar tokens diversas vezes, antes de poderem comprar o token do seu interesse. Mesmo que uma exchange disponibilize uma panóplia alargada de tokens, os pares token/fiat são frequentemente limitados. Como resultado disso, a troca de tokens pode muitas vezes consumir tempo e ser financeiramente dispendiosa. Por vezes, até mesmo tokens de reputação são listados numa só exchange, forçando os utilizadores a negociar numa exchange na qual eles não utilizariam de outra forma. Os potenciais compradores de um token podem, portanto, decidir não comprar um determinado token se for muito complicado ou demasiadamente arriscado fazê-lo. As exchanges que listam uma variedade alargada de tokens tornaram-se mais populares, pois oferecem aos portadores de tokens um balcão único para comprar e vender diversos tipos de tokens, sem a necessidade de se registarem noutra exchange para comprar ou trocar qualquer outro token.

As exchanges de tokens podem decidir elas próprias se incluem ou não um token. Elas tornaram-se as criadoras de mercado e novas guardiãs nesta economia tokenizada emergente. Em agosto de 2016, por exemplo, quando a rede Ethereum realizou o controverso _hard fork_ como resultado do ataque exploratório da TheDAO,[^1] a cadeia mais curta da Ethereum ("_Ethereum Classic_") não tinha qualquer valor de mercado. Entretanto, quando a Exchange[ "Poloniex"](https://poloniex.com/) decidiu listar o token "_Ethereum Classic_", a dinâmica do mercado mudou e outras exchanges começaram também a listar o token. Embora não fosse a primeira vez que havia um fork numa rede blockchain, foi a primeira vez que o token de uma cadeia minoritária foi listado numa exchange, dando à rede um valor económico.


### O Desafio das Exchanges Descentralizadas

A maioria das exchanges hoje em dia são exchanges centralizadas (CEX) que realizam serviços intermediários entre compradores e vendedores de tokens. Elas permitem a simples compra e venda de tokens, também contra moeda fiat, e proporcionam uma fácil criação de carteiras e gestão de tokens, incluindo a salvaguarda de chaves privadas. Ao contrário de muitos entusiastas precoces da criptografia, que ainda gerem os seus tokens através das suas próprias carteiras (carteira de hardware, carteira de software ou carteira em papel), os recém-chegados muitas vezes preferem terceirizar a gestão de carteiras para exchanges online, que actuam como guardiões dos seus tokens. As exchanges centralizadas operam em tecnologia cliente-servidor clássica e não estão sujeitas aos mesmos mecanismos de segurança das redes blockchain. Embora ofereçam serviços relevantes, elas são vulneráveis a hacks, má gestão, volatilidade de volume ou censura. Os hacks e a má gestão foram os maiores problemas no passado, especialmente nos primeiros anos, quando o mercado estava menos maduro e desregulamentado. O[ "Mt. Gox](https://en.wikipedia.org/wiki/Mt._Gox)", que era a maior exchange de Bitcoin à época, suspendeu as operações e entrou com pedido de falência em 2014. Devido à má gestão, aproximadamente 850.000 BTC desapareceram, muito provavelmente roubados. Seguiram-se muitos outros casos, tais como os ataques à[ "Bitfinex](https://www.coindesk.com/bitfinex-bitcoin-hack-know-dont-know)" ou[ "Coincheck](https://fortune.com/2018/01/31/coincheck-hack-how/)". Estes incidentes levaram à ideia errada do público em geral de que as redes blockchain não são seguras.

As exchanges centralizadas muitas vezes não dão aos seus clientes controlo total sobre as suas chaves privadas, uma vez que eles negoceiam nos seus próprios livros-razão, ou seja, fora da cadeia. Muitas vezes não têm carteiras de utilizador dedicadas aos seus clientes, tornando inútil uma chave privada. Os clientes entregam o controlo total sobre os seus tokens. Exchanges de menor dimensão, que têm menos liquidez, podem experimentar volatilidades de preços, tais como quedas rápidas e picos de preços se houver uma mudança repentina na oferta e procura de tokens. Isso torna as exchanges mais pequenas sujeitas à manipulação do mercado e menos atraentes aos olhos dos utilizadores. As exchanges centralizadas estão também sujeitas a regulamentação governamental e devem, portanto, atender aos requisitos KYC (conheça seu cliente) dos países, o que significa que os clientes têm que fornecer uma identidade completa ao registrarem-se numa exchange; isso pode levantar questões de privacidade e censura.

A interoperabilidade geral da blockchain é uma solução para o problema da centralização, que está actualmente a ser abordada por projectos como[ "Cosmos"](https://cosmos.network/),[ "Polkadot"](https://polkadot.network/), "[Wanchain](http://www.wanchain.org/)", "[Chainlink](http://www.chain.link/)", "[Arc](http://www.arcblock.io/)", "[Aion](http://www.aionconnect.com/)", e "[AVA](http://www.avalabs.org/)". Os swaps atómicos são outra solução, com viabilidade mais imediata.


### Swaps Atómicos

Os swaps atómicos permitem a negociação P2P em cross-chain e podem ser executados directamente entre redes blockchain separadas, carteira a carteira, sem recurso a um intermediário de confiança, como uma exchange. Usam um tipo de contracto inteligente chamado de _Hash Time-Locked Contract_ (HTLC) para assegurar a transacção token, certificando-se de que ambas as partes da transacção token preenchem os requisitos. Os HTLCs são similares aos _state channels_ que lidam com liquidação de pagamentos _off-chain_ através de contracto inteligente (leia mais: Anexo - Soluções de Escalabilidade). Os utilizadores permanecem em total controlo das suas chaves privadas, e logo, dos seus tokens, ao realizar tal transacção.

Vamos supor que Alice e Bob querem trocar tokens de diferentes redes blockchain P2P sem um intermediário, como uma exchange. Bob quer vender bitcoin (BTC) em troca de litecoin (LTC), e Alice quer vender litecoin (LTC) em troca de bitcoin (BTC). Como as duas redes não podem comunicar entre si directamente, Alice e Bob usam um HTLC para bloquear os seus tokens por um período de tempo pré-definido. Ambos os destinatários, Bob e Alice, precisam criar uma prova criptográfica de pagamento antes que o tempo expire. Os tokens são bloqueados através de várias assinaturas num contracto inteligente. Este bloqueio de estado é registado em ambas as redes. Os tokens só são trocados se as suas chaves secretas coincidirem. Para depositar seus tokens, Alice tem primeiro que criar um HTLC. Ela cria uma chave secreta e gera um hash, a partir do qual o endereço do contracto inteligente é derivado e para o qual ela pode agora enviar seus tokens. Ela também envia esse hash para Bob, que o usa para replicar o endereço do contracto inteligente e depositar seus tokens nesse mesmo contracto inteligente. Alice pode desbloquear os tokens que Bob depositou usando a sua chave secreta, o que acciona um evento onde Bob recebe a chave secreta para desbloquear os tokens de Alice. Numa transacção de fecho, o último compromisso é enviado para ser adicionado à blockchain.

Os swaps atómicos requerem que (i) ambas as partes do swap precisem descarregar as ledgers de ambas as redes; (ii) ambas as redes que gerem os tokens trocados devem suportar HTLCs e usar a mesma função de hash criptográfico. Além disso, a fim de conduzir transacções de carteira para carteira, (iii) a carteira utilizada deve também ter a capacidade de suportar swaps atómicos.

Apesar dos swaps atómicos permitirem a troca de tokens P2P, eles não resolvem o problema da coincidência de vontades. Eles só serão úteis para pessoas que conhecem outras pessoas dispostas a comprar a quantidade exata de tokens que se quer vender exactamente ao mesmo tempo em que se quer vendê-las. A probabilidade de isto acontecer para investidores de retalho é bastante baixa. As exchanges descentralizadas que usam swaps atómicos poderiam resolver ambos os problemas.





<p id="gdcalert1" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image1.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert2">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image1.png "image_tooltip")


**Exchanges Descentralizadas** 

As Exchanges Descentralizadas (DEX) são aplicações descentralizadas executadas numa ledger distribuída para permitir que os utilizadores negociem tokens sem a necessidade de uma instituição para compensar as liquidações. A negociação é liquidada directamente pelas ledgers (_on-chain_) e pode potencialmente mitigar muitos desafios das exchanges centralizadas. Uma exchange totalmente descentralizada faria uso de swaps atómicos, ou métodos similares, com uma camada de transparência adicional que permite a negociação entre dois proprietários aleatórios de tokens que não se conhecem, possam viver em países diferentes e que não saibam como se encontrar fisicamente um ao outro. As exchanges descentralizadas existentes oferecem vários níveis de descentralização, muitas vezes funcionando numa infraestrutura parcialmente centralizada, e não oferecendo swaps de carteira para carteira. Exemplos actuais são[ "Komodo"](https://komodoplatform.com/),[ "WavesDex"](https://wavesplatform.com/products-exchange), "[OasisDex"](https://developer.makerdao.com/oasis/),[ "Radar Relay](https://radarrelay.com/)", "BarterDex["](https://bisq.network/), "[Bisq](https://bisq.network/)", "StellarDex", e[ "EtherDelta](https://etherdelta.com/)".

A maioria das exchanges autoproclamadas descentralizadas não são totalmente descentralizadas (ainda) e estão sujeitas a diversos desafios. Devido aos livros de ordens _on-chain_, eles são também lentos e caros, pelo menos enquanto as questões de escalabilidade das redes blockchain públicas não forem resolvidas. Cada vez que uma ordem é lançada ou modificada, isso gera altos custos indirectos nos custos de transacção da rede, condicionando a ledger. Actualmente, as exchanges descentralizadas beneficiam principalmente os traders que já estão posicionados em mercados de tokens. As DEX não são necessariamente adequadas para recém-chegados ao mercado, pois não resolvem a questão da negociação de moedas "_fiat_" nacionais por tokens. Os recém-chegados ao mercado de tokens criptográficos provavelmente ainda usarão bolsas centralizadas, o que lhes permite comprar facilmente tokens através de fiat. As questões actuais de usabilidade das exchanges descentralizadas contribuem ainda mais para a baixa liquidez dos tokens e baixos volumes de negociação, o que as torna propensas à manipulação do mercado. No entanto, uma vez resolvidos esses desafios, as DEX poderiam permitir um mercado mais líquido e menos manipulável, onde a procura e a oferta poderiam existir sem intermediários arbitrários.

Para que as exchanges descentralizadas alcancem a adopção generalizada, ainda nos faltam os efeitos de rede necessários. Esses efeitos de rede dependem de quando e como a interoperabilidade geral da ledger será resolvida, incluindo swaps atómicos cross-chain resilientes, padrões de interoperabilidade ou soluções _piggyback_ como o token[ "Pantos".](https://pantos.io/) Além disso, os activos correntes, incluindo moedas "fiat", precisam ser tokenizados para catalisar os efeitos de rede necessários. As exchanges descentralizadas provavelmente tornar-se-ão uma realidade se e quando as transacções diárias forem predominantemente liquidadas usando tokens criptográficas e ledgers distribuídas. Provavelmente precisaremos de uma malha de exchanges interconectadas para ter profundidade de mercado suficiente para o uso global e generalizado de exchanges de tokens P2P.  



### Resumo do capítulo 
Um token só pode ser gerido por um tipo de rede e não pode deslocar-se nativamente entre redes por motivos de interoperabilidade. A compra e venda de tokens requer, portanto, os serviços de exchanges de tokens. Estes assemelham-se a bancos online que tomam os tokens dos seus clientes sob a sua custódia e gerem o comércio de tokens entre os utilizadores das suas plataformas. \
~  \
Actualmente, a maioria das exchanges são centralizadas (CEX) prestando serviços intermediários entre compradores e vendedores de tokens. Permitem a compra e venda simples de tokens, também contra moedas fiat, e proporcionam a fácil criação de carteiras e gestão de tokens, incluindo a salvaguarda das chaves privadas. \
~  \
As exchanges de tokens podem decidir se incluem ou não o token. Actuam como intermediários de confiança e criadores de mercado tendo-se tornado os novos guardiões desta token economia  emergente.  Embora sejam um actor importante nesta nova token economia, são ainda predominantemente centralizadas, o que as torna vulneráveis a hacks, má gestão, volatilidade de volume, ou censura. Os swaps atómicos e as exchanges descentralizadas tentam mitigar estes riscos. \
~  \
Os swaps atómicos permitem o trading cross-chain P2P e podem ser executados directamente entre blockchains separadas, carteira a carteira, sem um intermediário de confiança como as exchanges. Utilizam um tipo de contracto inteligente chamado hash time-locked contract (HTLC) para assegurar a transacção, certificando-se de que ambas as partes da transacção preenchem os requisitos necessários. \
~  \
Os swaps atómicos não resolvem o problema da "coincidência de vontades". Apenas beneficiam as pessoas que conhecem outra pessoa que está disposta a comprar a quantidade exacta de fichas exactamente ao mesmo tempo. \
~  \
As exchanges descentralizadas (DEX) são aplicações descentralizadas que funcionam numa ledger distribuída para permitir que os utilizadores negoceiem tokens sem a necessidade de uma instituição que compense as liquidações. A transacção é liquidada directamente pelas ledgers (on-chain). Combinam trocas atómicas com algoritmos de correspondência para mitigar o problema da coincidência de vontades. \
~  \
Uma exchange totalmente descentralizada faria uso de swaps atómicos, ou métodos semelhantes, com uma camada de transparência adicional que permitisse o comércio entre dois proprietários aleatórios de tokens que não se conhecessem, pudessem viver em países diferentes, e não soubessem de outra forma de como se encontrar um ao outro. \
~

### Referências do Capítulo e Leitura Adicional 
* Borkowski, Michael; McDonald, Daniel; Ritzer, Christoph; Schulte, Stefan: “Towards Atomic Cross-Chain Token Transfers: State of the Art and Open Questions within TAST”, Pantos GmbH Vienna, May 2018, revised version 1.2, August 2018, retrieved from: https://www.dsg.tuwien.ac.at/projects/tast/pub/tast-white-paper-1.pdf
* Gazi Güçlütürk, Osman: “TheDAO Hack explained: Unfortunate take off of smart contracts”, Aug 1, 2018: https://medium.com/@ogucluturk/the-dao-hack-explained-unfortunate-take-off-of-smart-contracts-2bd8c8db3562
* Herlihy, Maurice: “Atomic Cross-Chain Swaps”, May 18, 2018: https://arxiv.org/pdf/1801.09515.pdf
* Higgins, Stan: "The Bitfinex Bitcoin Hack: What We Know (And Don’t Know),” Aug 3, 2016, updated Jun 20, 2018, retrieved from: https://www.coindesk.com/bitfinex-bitcoin-hack-know-dont-know
* Madeira, Antonio: “What Are Atomic Swaps?”, 28 Sep 2017: https://www.cryptocompare.com/coins/guides/what-are-atomic-swaps/
* N.N.: “How to Steal $500 Million in Cryptocurrency,” Fortune Magazine, January 31, 2018, retrieved from: EST https://fortune.com/2018/01/31/coincheck-hack-how/
* N.N.: “What Are Atomic Swaps?”, https://blockgeeks.com/guides/atomic-swaps/
* N.N“.: Komodo White Paper”, https://komodoplatform.com/wp-content/uploads/2018/04/2018-04-04-Komodo-White-Paper-Full.pdf
* N.N.: "5 Predictions for Our Security Token Futur" Coin Crunch, Jun 16, 2018: https://medium.com/hackernoon/5-predictions-for-our-security-token-futur-57ce9cf01256
* Noashh: ”With Atomic Swaps, Komodo Supports 95% Of All Coins In Existence!”, March 16, 2018: https://komodoplatform.com/komodo-now-covers-atomic-swaps-between-95-of-all-coins-in-existence/
* Binance: https://www.binance.com/en
* Bisq: https://bisq.network/
* EtherDelta: https://etherdelta.com/
* Komodo: https://komodoplatform.com/
* Mt. Gox Hack: https://en.wikipedia.org/wiki/Mt._Gox
* OasisDex: https://developer.makerdao.com/oasis/
* Pantos: https://pantos.io/
* Poloniex: https://poloniex.com/
* Radar Relay: https://radarrelay.com/
* WavesDex: https://wavesplatform.com/products-exchange


### Notas de rodapé
[^1]: Uma vulnerabilidade numa das funções do contrato inteligente, concebida para representar direitos minoritários, foi explorada e utilizada para drenar 3,6 milhões de Ether do saldo da TheDAO (cerca de 150 milhões de USD na altura).
