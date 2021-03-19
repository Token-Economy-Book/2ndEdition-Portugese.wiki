_**Um dos maiores desafios de um mecanismo de consenso distribuído como a Prova de Trabalho é que, apesar de tornar a rede segura, tal faz com que ela não seja escalável. Isto deve-se ao trade-off entre descentralização, segurança e escalabilidade.**_

~

Aviso: A pesquisa e desenvolvimento em torno de soluções de escalabilidade está sujeita a eventos atuais. Este capítulo dará uma visão geral, mas de longe não está completo no delineamento de todas as soluções possíveis e/ou seus trade-offs.  

O "trilema da escalabilidade" descreve o trade-off no consenso distribuído entre descentralização, segurança e escalabilidade. A descentralização é a premissa de uma rede distribuída, a segurança é o aspecto mais importante quando a rede envolve um conjunto de actores não confiáveis, e a escalabilidade refere-se ao número de transacções que um sistema pode processar por segundo. Para permitir um alto grau de inclusão de nós computacionalmente mais fracos, o tamanho do bloco numa rede com Proof-of-Work é limitado e os blocos são criados com um atraso. Caso contrário, como blocos maiores são mais difíceis de processar, a latência da rede impediria que nós mais fracos participassem do processo de criação do bloco. Tais limitações, no entanto, reduzem a quantidade de transacções que podem ser validadas num determinado período de tempo e, como resultado, os mecanismos de Proof-of-Work são seguros, mas não são escaláveis. Nos primórdios das redes de blockchain, a escalabilidade dificilmente era abordada pela comunidade de desenvolvedores, pois o tráfego nessas redes ainda era baixo. Hoje, a escalabilidade das redes blockchain públicas é um dos principais pontos de estrangulamento quanto à adopção em massa e também um dos mais trabalhados em questões de P&D. 

A escalabilidade da Blockchain é comparável aos primeiros tempos da Internet, onde costumávamos puxar cabos telefónicos pelos nossos apartamentos para conectar os computadores à Internet. Quanto à conexão, a largura de banda era baixa e a comunicação era lenta; era preciso esperar que as páginas se construíssem pixel a pixel. A introdução de modems de 56k foi considerada uma grande melhoria para o modem de 28k, mas o streaming de vídeo era considerado um sonho distante. Embora a transmissão de dados fosse um problema, estas questões acabaram por ser resolvidas, e isso certamente não impediu que a Internet evoluísse para o que é hoje. No contexto das redes blockchain, muitas soluções foram propostas para tornar as transacções mais rápidas e baratas, mantendo ao mesmo tempo a segurança e um certo nível de descentralização. Soluções de escalabilidade podem abordar estas questões no (i) nível de protocolo, ou no (ii) nível de segunda camada. 

Quando são abordados a nível de protocolo, muitas vezes levam à centralização. Mais volume de transacções por segundo muitas vezes requer a concessão de mais poderes a certos nós, aumentando assim o nível de centralização. Mecanismos alternativos de consenso tentam resolver a questão da escalabilidade, introduzindo algum tipo de camada de permissão para garantir a confiança. O capítulo "Bitcoin, Blockchain & Outras Ledgers Distribuídas" que é apresentado na primeira parte deste livro, tem um subcapítulo inteiro dedicado a uma lista de soluções alternativas de ledger distribuída e protocolos de consenso que tentam - entre outros - resolver as questões de ganhos de produtividade. As soluções mais populares para alcançar níveis mais elevados de produtividade são os protocolos de consenso alternativos, tais como a prova de aposta delegada (dPoS), a tolerância prática a falhas bizantinas (pBFT), ou as redes autorizadas. A partilha da ledger ou algoritmos criptográficos alternativos são outros meios para resolver o problema de escalabilidade no nível do protocolo e serão descritos neste capítulo. 

Como alternativa, foram feitos vários esforços para mover soluções de escalabilidade para uma segunda camada, tais como “_side chains_” (cadeias laterais) ou “_state channels_” (canais de estado). Em ambos os casos, as interações do utilizador são deslocadas da camada de blockchain para uma segunda camada, garantindo transacções P2P sem risco entre os participantes.


### State Channels

Os state channels (canais de estado) oferecem uma segunda camada no topo de uma rede blockchain, permitindo que as transacções que possam ocorrer na cadeia sejam liquidadas fora da cadeia, mantendo a segurança de todos os participantes da rede. Nesse processo, as transacções são terceirizadas para um state channel privado, o que poderia ser descrito como um caminho de duas vias entre dois utilizadores. Esses canais são formalizados e processados por um contracto inteligente. Os state channels permitem a transferência de qualquer estado para qualquer tipo de aplicação descentralizada. Os “_payment channels_” (canais de pagamento) permitem apenas a transferência de pagamentos. Eles são úteis se duas partes, Alice e Bob, tiverem uma relação comercial contínua com pagamentos contínuos.

Os tokens são temporariamente trancados como mecanismo de segurança em caso de disputas: (i) Os Tokens podem ser enviados de Alice para Bob e vice-versa usando canais estatais onde são trancados através de um esquema multi-assinatura ou um contracto inteligente por um período de tempo pré-definido. (ii) Tanto Alice quanto Bob assinam cada transacção com as suas chaves privadas, mas as transacções são mantidas privadas e não são transmitidas para a rede blockchain. (iii) Após o período ter passado, o saldo de todas as transacções bilaterais é transmitido para a rede blockchain, que fecha o state channel.  

Vamos supor que Alice tem 200 ETH e Bob tem 100 ETH. Dentro de um certo período de tempo, Alice envia dez pagamentos de 10 ETH e Bob envia a Alice dois pagamentos de 25 ETH. Se todas as transacções fossem liquidadas diretamente na rede Ethereum, doze transacções individuais seriam registradas por todos os nós da rede. Isso não só iria aumentar o número de transacções e atrasar a rede, como também seria mais caro para Alice e Bob, uma vez que cada transacção incorreria numa taxa de transacção. Usando um state channel para liquidar tais transacções bilaterais, apenas o saldo de todas as transacções precisa ser liquidado diretamente na blockchain, uma vez passado o tempo pré-definido. Isto significa que apenas duas transacções serão registradas pela rede: as transacções de abertura e encerramento do canal.



<p id="gdcalert1" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image1.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert2">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image1.png "image_tooltip")


Manter as transacções fora da cadeia e exclusivamente entre ambas as partes não só é mais barato e rápido, como também preserva mais a privacidade. Tudo acontece dentro de um canal, em vez de ser transmitido publicamente por toda a rede. As únicas transacções que são registadas na cadeia e visíveis ao público são as transacções de abertura e fecho. O lado negativo deste processo: os state channels precisam da disponibilidade total de todos os participantes envolvidos. Caso contrário, se o encerramento final do canal, e portanto a submissão final do estado, fosse submetido por um mau actor, os tokens poderiam estar em risco. Para fazer face a ataques maliciosos, os tokens bloqueados podem ser retidos pelo contracto inteligente para penalizar o actor malicioso. Isto requer monitoramento e poderia ser terceirizado para prestadores de serviços, os chamados contractos de juiz, em troca de uma taxa. Os state channels, portanto, só são úteis nos casos em que os participantes trocam muitas actualizações de estado durante um longo período de tempo, para mitigar o custo inicial de criar um canal e implantar um contracto de juiz.

O contracto inteligente utilizado para bloquear o estado deve conhecer previamente os participantes de um determinado canal. Os state channels funcionam bem com um conjunto definido de participantes, mas adicionar e remover participantes requer uma mudança no contracto inteligente, ou a criação de um novo canal. Projectos como o _Lightning Network_ (Bitcoin) ou o _Raiden Network_ (Ethereum) têm apresentado soluções baseadas numa malha de participantes, criando uma rede a partir de todos os canais de forma que não se tenha que criar um novo canal para cada novo participante. As transacções podem agora ser encaminhadas através dos canais de outras pessoas, mas apenas enquanto houver alguma ligação directa de canais através da rede. Aqui está uma lista selecionada de soluções de state channels para várias redes blockchain com diferentes graus de maturidade e sucesso: "[Celer](http://www.celer.network/)", "[Counterfactual](http://www.counterfactual.com/)", "[Fun Fair](https://funfair.io/)", "[Liquidity](https://liquidity.network/)", "[Lightning](https://lightning.network/)", "[Machinomy](https://machinomy.com/)", "[Perun](http://www.perun.network/)", "[Raiden](https://raiden.network/)", "[Spankchain](https://spankchain.com/)", ou "[Trinity](https://trinity.tech/)". A maioria das soluções é especializada numa rede blockchain - como Bitcoin, Ethereum ou Neo - outras são agnósticos de rede. 


### Sidechains

As sidechains (correntes laterais) são redes blockchain separadas, compatíveis com a corrente principal. As sidechains têm o seu próprio mecanismo de consenso, o seu próprio nível de segurança e os seus próprios tokens. A sidechain não precisa necessariamente de ser pública e também pode ser um livro-razão administrado privadamente. Se a segurança de uma rede sidechain for comprometida, os danos não afectarão a cadeia principal ou outras sidechains. Ambas as redes estão ligadas uma à outra através de uma "pega-dupla" e podem transferir qualquer estado. Desta forma, os tokens podem ser trocados a uma taxa pré-determinada entre a mainchain (corrente principal) e a sidechain. A mainchain garante segurança geral e resolução de disputas, e as transacções que são terceirizadas para a cadeia lateral podem sacrificar a descentralização em troca da escalabilidade.

Ao contrário das state channels, as transacções que ocorrem numa sidechain não são privadas entre os participantes de uma transacção. Elas são publicadas na rede sidechain e, portanto, visíveis para qualquer pessoa que tenha acesso à ledger. Alice e Bob não precisam estar disponíveis o tempo todo, e não há custos administrativos extras para adicionar ou remover participantes. A criação de uma sidechain, no entanto, representa um grande esforço, pois significa construir toda uma infraestrutura a partir do zero.



<p id="gdcalert2" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image2.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert3">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image2.png "image_tooltip")


A sidechain interage com a camada de cálculo na mainchain e requer que os tokens sejam trancados para facilitar as disputas. Um grupo de servidores (federação) medeia entre uma mainchain e suas sidechains e determina quando os tokens que um utilizador utilizou são trancados e libertados. Isto adiciona outra camada de segurança entre a mainchain e a sidechain. A federação é selecionada pelos desenvolvedores da sidechain. No entanto, tal federação adiciona outra camada entre a corrente principal e a sidechain e pode introduzir mais vectores de ataque. Aqui está uma lista selecionada de soluções sidechain para várias redes blockchain com diferentes graus de maturidade e sucesso: "Bitcoin Codex", "Bitcoin Extended", "[Elements Projects](https://elementsproject.org/)", "[Hivemind](http://bitcoinhivemind.com/)", "[Loom](https://loomx.io/)", "[Liquid"](https://blockstream.com/liquid/), "[Mimblewimble"](https://github.com/mimblewimble/grin), "[Plasma](https://plasma.io/)", "[Poa Network](https://poa.network/)", ou "[Rootstock"](https://www.rsk.co/). 


### Interoperabilidade da Blockchain

O número de redes blockchain e outras ledgers distribuídas está a crescer. No entanto, todos estes sistemas de ledger distribuídos são, na sua maioria, sistemas isolados e funcionam como um silo. As redes não têm conhecimento do estado dos tokens administrados noutras redes. Elas também não têm ideia se outras redes têm capacidade ociosa para liquidar transacções. As sidechains podem ser vistas como um primeiro passo para a interoperabilidade e escalabilidade total da blockchain. Uma solução mais eficaz e global poderia ser fornecida por redes de interoperabilidade, como “<span style="text-decoration:underline;">Cosmos</span>”,[ “Polkadot”](https://polkadot.network/) ou[ "Wanchain”](https://wanchain.org/), que poderiam resolver o problema da escalabilidade de múltiplas redes simultaneamente.

Interoperabilidade, no contexto de ledgers distribuídas, refere-se à capacidade de compartilhar livremente tokens e dados relacionados através de diferentes redes. Num ambiente totalmente interoperável, um utilizador da rede A poderia enviar tokens para outro utilizador da rede B sem a necessidade de um intermediário, como uma troca centralizada. A interoperabilidade da blockchain é uma ideia contrária ao que alguns propõem: uma situação em que, devido a efeitos de rede, apenas uma rede blockchain sobreviverá a longo prazo. A ideia de "uma cadeia para governar todas as outras" é contrária à ideia central de descentralização. O futuro da Web3 pode, portanto, depender da capacidade das redes blockchain interagir umas com as outras.


### Sharding

Alguns desenvolvedores propõem que a fragmentação do estado da rede poderia ser uma solução para o problema de escalabilidade das redes blockchain. O sharding é um conceito adoptado a partir de bases de dados distribuídas, que ainda não foi testado em escala global no contexto de redes blockchain. O compartilhamento poderia abordar as restrições de escalabilidade dos protocolos de consenso actuais, onde cada nó tem que actualizar a sua ledger regularmente e manter o histórico completo, desde o bloco de génese até aos dias de hoje. Sugere-se que o histórico da ledger poderia ser dividido em pedaços separados, cada um dos quais teria sua própria "lasca" do estado da rede. Vários fragmentos mantidos por diferentes nós de rede paralelos uns aos outros, melhorando assim a escalabilidade geral da rede. As lascas seriam "sub-estados" como parte do estado da rede como um todo. A rede como um todo ainda deveria operar sob um único estado, mas cada fragmento teria que ser consistente em si mesmo. A comunicação entre as lascas seria tratada através de regras de protocolo. Em tal processo, os endereços blockchain, os saldos e o estado geral seriam contidos nos fragmentos. Os fragmentos fornecem provas para a cadeia principal e podem comunicar-se com outros fragmentos através do protocolo de fragmentação. Exemplos de projectos a trabalhar em soluções de fragmentação:[ "Prysmatic Labs"](https://prysmaticlabs.com/),[ "Drops of Diamond"](https://github.com/Drops-of-Diamond/diamond_drops),[ "Status](https://medium.com/@status.im)", e[ "PegaSys](https://medium.com/@pegasyseng)". 


### Algoritmos Criptográficos Alternativos

Um dos maiores desafios da rede Bitcoin e de redes semelhantes é a gestão de transacções não gastas. Estas transacções não gastas contribuem para o crescimento exponencial da ledger. Na Bitcoin, por exemplo, são referidas como UTXOs (Unspent Transactions Output), e contribuem para uma maior carga útil, transacções mais caras, e menos produção por segundo. Quando uma nova transacção em bruto é criada e posteriormente validada, antes de ser assinada, as entradas só podem provir de saídas não gastas de transacções anteriores. Por conseguinte, para a criação de transacções de validação e assinatura, as transacções não gastas são mais importantes do que as transacções gastas (outputs). Para a consistência da ledger, as transacções não gastas são importantes para coisas como carimbos de tempo, prova de existência, armazenamento de dados, e também criação de blocos e mineração. As redes blockchain orientadas para as transacções são todas sobre as transacções não gastas. É por isso que a sobrecarga da ledger está tão fortemente relacionado com elas. A gestão do tamanho da carga útil do UTXO, a quantidade de UTXOs na ledger, e o grau até ao qual se torna possível mantê-los fora da cadeia, resolve a sobrecarga da cadeia como tal. De facto, tudo o que mantém a carga útil mais pequena, combate a sobrecarga.

Algoritmos criptográficos alternativos utilizados em assinaturas colectivas, como assinaturas múltiplas[^1], assinaturas em anel, assinaturas limiares[^2] ou assinaturas Schnorr[^3], poderiam resolver certos problemas de escalabilidade, por exemplo, reduzindo a informação adicionada à ledger, ou eliminando essa informação com assinaturas múltiplas, e resgatar scripts. Com transacções com várias assinaturas, por exemplo, os endereços receptores são agregados num endereço receptor com vários dígitos e fazem com que o script de resgate que os acompanha seja armazenado offline. Isso também reduz o número de saídas e o tamanho do script dentro da transacção. O mesmo se aplica às assinaturas em anel, assinaturas de limite e assinaturas colectivas.

As “_multi-signatures_” (assinaturas múltiplas) são divididas numa transacção de financiamento, que se transforma num UTXO e numa transacção de gastos, e resulta numa transacção gasta. Para as transacções de financiamento relevantes ao UTXO, a agregação de vários receptores num único endereço de recebimento e a utilização de menos saídas, mais o "_off-chaining_" do "_redeem-script_", normalmente resulta num payload menor. Os esquemas alternativos de assinatura pertencem ao conjunto de ferramentas anti-bloat, mas em comparação com a média das transacções “_non multi-sig_”, a redução do payload nem sempre acontece e depende do caso específico de utilização. "[Mimblewimble](https://github.com/mimblewimble/grin)", por exemplo, é uma proposta para que a Bitcoin utilize uma abordagem diferente para a construção da transacção. Ele remove a maioria dos dados históricos da blockchain, incluindo as saídas de transacções gastas, ao passo que ainda permite que os utilizadores verifiquem completamente a cadeia. Ele também permite mais privacidade do que as implementações Bitcoin atuais. O "[Dfinity"](https://dfinity.org/) e o "[Hyperledger Fabric](https://www.hyperledger.org/projects/fabric)" usam “_threshold signatures_” para alcançar o mesmo objectivo.


### Referências do Capítulo & Leitura Adicional

* Madeira, Antonio: "What are State Channels", CryptoCompare.  7 Apr 2017: https://www.cryptocompare.com/coins/guides/what-are-state-channels/
* Ray, Shaan:  "What are Sidechains?", Hackernoon: https://hackernoon.com/what-are-sidechains-1c45ea2daf3
* Stathakopoulou, C.; Cachin, C.: “Threshold Signatures for Blockchain Systems “, IBM Research, Published in: RZ3910 in 2017: https://domino.research.ibm.com/library/cyberdig.nsf/papers/ CA80E201DE9C8A0A852580FA004D412F/$File/rz3910.pdf
* Saini, Vaibhav: “Difference Between SideChains and State Channels”, Hackernoon, June 26 2018: https://hackernoon.com/difference-between-sidechains-and-state-channels-2f5dfbd10707
* Saini, Vaibhav: “10 State Channel Projects Every Blockchain Developer Should Know About”, Hackernoon, Jun 25, 2018: https://hackernoon.com/10-state-channel-projects-every-blockchain-developer-should-know-about-293514a516fd
* Saini, Vaibhav. “11 sidechain projects every blockchain developer should know about,” April 26th 2018: https://hackernoon.com/13-sidechain-projects-every-blockchain-developer-should-know-about-804b65364107
* Tual, Stephan: “What are State Channels?”, Jan 4, 2017: https://blog.stephantual.com/what-are-state-channels-32a81f7accab
* Alpha Elements: https://elementsproject.org/
* Counterfactual: http://counterfactual.com/
* Celer Network: http://celer.network/
* Drops of Diamond: https://github.com/Drops-of-Diamond/diamond_drops
* FunFair: https://funfair.io/
* Hivemind: http://bitcoinhivemind.com/
* Loom: https://loomx.io/
* Liquid: https://blockstream.com/liquid/
* Liquidity Network: https://liquidity.network/
* Machinomy: https://machinomy.com/
* Lightning Network: https://lightning.network/
* PegaSys: https://medium.com/@pegasyseng
* Perun Network: https://perun.network/
* Plasma: https://plasma.io/
* POA Network: https://poa.network/
* Prysmatic Labs: https://prysmaticlabs.com/
* Raiden Network: https://raiden.network/
* Rootstock RSK: https://rsk.co/
* SpankChain: https://spankchain.com/
* Status: https://medium.com/@status.im
* Trinity Network: https://trinity.tech

### Notas de rodapé

[^1]: As várias assinaturas permitem a criação de um cofre com várias fechaduras e chaves e atribuem as chaves a várias partes. Elas também permitem a criação de um mecanismo de cofre que requer apenas uma parte dessas chaves para abrir o cofre. Mesmo que uma das chaves seja duplicada, os atacantes não são capazes de abrir o cofre.

[^2]: As assinaturas do limiar permitem que um grupo arbitrário de signatários construa uma assinatura, desde que haja um número suficiente delas. São mais eficientes, pois quase todo o cálculo pode ser feito pelos signatários antes de submetê-lo a uma rede de cadeias de bloqueio.

[^3]: As assinaturas Schnorr são baseadas no algoritmo de assinatura Schnorr, que é conhecido pela sua simplicidade, é eficiente e gera assinaturas curtas.