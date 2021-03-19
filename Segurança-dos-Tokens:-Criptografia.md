_**A criptografia é uma ferramenta importante para a gestão segura de tokens numa rede de actores anónimos e não confiáveis. Permite a transparência das interacções, mantendo a privacidade de todos os actores da rede. A criptografia é utilizada para identificar com confiança todos os actores da rede e é também uma parte integrante do protocolo de consenso numa rede Blockchain.**_

~

As cifras foram uma das primeiras técnicas de encriptação desenvolvidas para encriptar texto simples com cifras de substituição (onde as unidades de texto simples são substituídas por letras simples, pares de letras ou trigémeos de letras) ou cifras de transposição (onde as unidades de texto simples são reordenadas numa ordem diferente e geralmente bastante complexa). A descodificação é o processo de conversão do texto criptográfico ilegível de volta ao texto original. Uma cifra é, portanto, um par de algoritmos que cria a criptografia, bem como a desencriptação inversa: é projectada de uma forma que facilita a criptografia de uma mensagem, mas muito difícil de reverter se não se conhecer o código.

Historicamente, a criptografia tem sido usada de várias formas, como por exemplo um texto criptográfico esculpido numa pedra no Egito. Outras formas de cifras remontam à Pérsia Sassânida, Grécia Antiga, Império Romano, Índia, etc. Desde o desenvolvimento da máquina enigma (uma máquina de cifras de rotor) na Primeira Guerra Mundial, e o surgimento dos computadores na Segunda Guerra Mundial, as aplicações e métodos criptográficos têm evoluído radicalmente. As cifras clássicas tornaram-se redundantes porque eram muito fáceis de adivinhar com simples "ataques de força bruta", onde um algoritmo de computador executa todas as combinações possíveis até adivinhar o código certo. Os computadores não só aumentaram as possibilidades de criptoanálise, o que se refere ao processo de quebra de criptografia, como também tornaram possíveis cifras mais complexas. Algoritmos criptográficos modernos são projectados para ser inviável em termos de tempo e dinheiro quebrá-los aplicando a força bruta. No entanto, tais "suposições de força computacional" têm de considerar o aumento contínuo do poder de processamento dos computadores. 

Para além disso, os computadores introduziram novas formas de criptografia de qualquer tipo de informação digital, e não apenas pedaços de texto. Com o advento dos computadores quânticos, muitos pesquisadores estão a estudar a relação entre problemas criptográficos e a física quântica. A criptografia pós-quântica está a ser desenvolvida por alguns investigadores e engenheiros que já começaram a considerar os efeitos potenciais da computação quântica ao projectar novos algoritmos. Na era da informação, o uso da criptografia também levanta muitas questões legais. Alguns governos limitam ou proíbem o uso da criptografia e, em alguns casos, até a classificam como uma arma. Certas jurisdições podem permitir que as autoridades governamentais ordenem a divulgação de chaves de criptografia para documentos que possam ser relevantes para uma investigação. Além disso, a criptografia pode ser um factor interessante ao discutir os direitos humanos numa era digital. A questão de como garantir a privacidade na era da máquina está lentamente a tornar-se uma discussão liderada por um público em geral mais amplo, e provavelmente tornar-se-á mais dominante nos anos vindouros. A questão crucial, neste contexto, é se e como o direito constitucional à privacidade da comunicação, ou a santidade da própria casa, poderia corresponder ao direito à comunicação criptografada ou a trilhas de dados criptografados (leia mais: Parte 3 - Tokens de Privacidade).

Embora as primeiras tentativas de criptografar a comunicação eletrónica tenham-se concentrado em proporcionar sigilo e preservar tecnologias para as comunicações das instituições governamentais, o espectro tem-se vindo a expandir. Nas últimas décadas, as tecnologias de criptografia foram aplicadas em vários outros domínios, como comércio electrónico, pagamentos digitais, gestão de direitos digitais, gestão de senhas, verificação de integridade de mensagens, autenticação de identidade, assinaturas digitais, provas interativas e computação segura. No contexto de redes Blockchain e outros registos distribuídos, a criptografia é utilizada para fins de identificação, verificação e segurança ao nível do protocolo central. Três camadas relevantes na construção criptográfica são usadas no contexto de redes públicas de blockchain e outras tecnologias Web3: (i) funções hash, (ii) criptografia simétrica, e (iii) criptografia assimétrica (criptografia de chave pública).

<span style="text-decoration:underline;">Funções Hash</span> são algoritmos matemáticos que convertem qualquer tipo de dados de tamanho arbitrário (mensagem) em dados de tamanho fixo (valor hash ou hash). A única maneira de recriar os dados originais (mensagem) a partir do hash é tentar todas as variações possíveis para ver se elas produzem uma correspondência. Embora isso seja possível, é demorado e, portanto, caro, e é por isso que é referido como uma função unidirecional. As funções de hash podem ser usadas para assegurar a integridade dos dados transmitidos e a privacidade. As suas aplicações passam por assinaturas digitais, serviços de autenticação, impressão digital, detecção de duplicados, identificação única de ficheiros ou a criação de checksums (somas de controlo) para detectar a corrupção de dados. Para serem consideradas resilientes, as funções criptográficas de hash precisam cumprir determinadas propriedades: precisam ser projectadas de forma que sejam (i) fáceis de calcular; (ii) determinísticas, significando que a mesma mensagem resulta sempre no mesmo hash; (iii) suficientemente demoradas e caras para gerar uma mensagem a partir de seu valor de hash com pura força bruta; (iv) as mais pequenas alterações no valor de entrada original devem alterar o valor de hash. Além disso, deve ser (v) inviável encontrar duas mensagens diferentes (input) com o mesmo valor de hash (output). 

<span style="text-decoration:underline;">Sistemas simétricos</span>: Antes do surgimento da criptografia de chave pública, duas partes confiavam numa chave criptográfica que trocavam por um método não criptográfico, tal como reuniões secretas, envelopes selados, ou mensageiros de confiança. Se alguém quisesse comunicar-se de forma privada com outro, seria preciso encontrar-se fisicamente e concordar com uma chave secreta. No mundo das comunicações modernas, onde é necessário haver coordenação no meio de uma rede de muitos actores não confiáveis (a Internet), tais métodos não seriam viáveis. É por isso que a criptografia simétrica não é utilizada para a comunicação em redes públicas. É, no entanto, mais rápida e eficiente do que a criptografia assimétrica e, portanto, usada para criptografar grandes quantidades de dados, certas aplicações de pagamento ou geração de números aleatórios.

<span style="text-decoration:underline;">Sistemas Assimétricos</span>, também conhecidos como criptografia de chave pública, vieram resolver o problema de coordenação através da introdução de duas chaves, uma pública e uma privada. A chave privada só é conhecida pelo proprietário da mesma e precisa de ser mantida privada, enquanto que a chave pública pode ser fornecida a qualquer pessoa. A chave pública pode ser transmitida à rede, o que permite que qualquer pessoa na rede utilize as chaves públicas para enviar uma mensagem criptografada ao "proprietário" da chave pública. Esta mensagem criptografada só pode ser desencriptada com a chave privada do receptor. Os remetentes podem agregar a sua chave privada à mensagem para criar uma assinatura digital na mensagem. Agora, qualquer pessoa pode verificar com a chave pública correspondente à chave privada se a assinatura é válida. A forma como as chaves são geradas depende dos algoritmos criptográficos utilizados. Exemplos de sistemas assimétricos incluem RSA (_Rivest-Shamir-Adleman_) e ECC (_Elliptic-Curve Cryptography_), que também é usado em Bitcoin. O uso de criptografia assimétrica aumentou a segurança da comunicação em redes não confiáveis, como a Internet, de uma forma escalável[^1]. Os capítulos seguintes focar-se-ão no modo como a criptografia é utilizada na rede Bitcoin e em redes Blockchain similares.

A rede Bitcoin utiliza fundamentalmente hashes em combinação com assinaturas digitais para proteger a integridade dos dados que fluem através da rede utilizando criptografia de chave pública. Além disso, os hashes são utilizados no contexto do protocolo de consenso "_Proof-of-Work_". A Bitcoin usa criptografia de chave pública, e mais especificamente, criptografia de curva elíptica. Por favor note que, redes alternativas de Blockchain e outros sistemas de ledger distribuídos podem usar ferramentas criptográficas alternativas às descritas abaixo. Algumas redes Blockchain, por exemplo, utilizam criptografia mais orientada à preservação da privacidade, como "[Zcash](https://z.cash/)" (_Zero-Knowledge-Proof_)[^2] e "[Monero](https://getmonero.org/)" (_Ring Signatures_)[^3] . A própria comunidade Bitcoin está actualmente à procura de esquemas alternativos de assinatura criptográfica que sejam mais preservadores da privacidade e mais escaláveis, por exemplo, com "_Mimblewimble_" (leia mais: Parte 3 - Tokens de Privacidade).





<p id="gdcalert1" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image1.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert2">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image1.png "image_tooltip")



## 


### Criptografia de Chave Pública

A rede Bitcoin usa criptografia de chaves públicas para criar uma referência digital segura sobre a identidade de um utilizador com um conjunto de chaves criptográficas: uma chave privada e uma chave pública. Referências digitais seguras sobre quem é quem, e quem possui o quê, são a base para as transacções P2P. Em combinação com uma transacção, essas chaves criam uma assinatura digital que prova a propriedade dos tokens e permite o controlo dos mesmos com uma “_wallet_” (software de carteira). À semelhança de um cheque que é assinado à mão, e das senhas que são usadas para autenticação nos “_home banking_”, a criptografia de chaves públicas é usada para autenticar e assinar transacções de bitcoins. 

A chave pública é gerada matematicamente a partir da chave privada. Embora seja muito fácil calcular a chave pública a partir da chave privada, o inverso só é possível com pura força bruta; adivinhar a chave é possível mas proibitivamente caro. Mesmo o supercomputador mais poderoso do mundo levaria triliões de anos para tal, tornando-o praticamente impossível. Isto significa que, embora a chave pública seja conhecida por todos, ninguém pode derivar dela a sua chave privada. Uma mensagem que é criptografada com a chave pública pode agora viajar com segurança até ao proprietário da chave privada e apenas o proprietário desta chave privada é capaz de decifrar a mensagem. Este método também funciona de forma inversa. Qualquer mensagem com uma chave privada pode ser verificada com a chave pública correspondente.

Um exemplo análogo para uma chave pública seria o exemplo de um cadeado. Se Bob quiser enviar uma mensagem a Alice, mas tiver medo que alguém a intercepte e a leia, ele pedirá a Alice para enviar o cadeado dela (destrancado) para ele, e para manter a chave do cadeado. Bob pode agora colocar a sua carta numa pequena caixa e trancá-la com o cadeado que Alice lhe enviou, fechando-o com um simples empurrão. A carta pode agora ser enviada ao redor do mundo sem ser interceptada por uma pessoa não autorizada. Somente Alice, que tem a chave do cadeado dela, pode abrir a carta. Claro que alguém poderia tentar partir a caixa com pura força bruta, em vez de usar a chave. Embora seja possível, a dificuldade dependeria da resiliência da caixa e da força da fechadura. Os mesmos princípios básicos aplicam-se à criptografia moderna.


### Algoritmos de Segurança

A questão crucial na criptografia de chave pública gira em torno de suposições de dureza computacional: Como se pode alargar o esforço computacional entre derivar a chave privada através da chave pública, em comparação com derivar a chave pública através da chave privada? Quão difícil é quebrar a criptografia adivinhando o resultado, quanto tempo levaria para adivinhar a chave privada, e quão caro seria? A chave privada é representada por um número, o que significa que quanto maior for o número, mais difícil é adivinhar esse número (aleatório) por alguém que não sabe o número. Se forem necessárias algumas décadas para adivinhar um número aleatório, o número é considerado seguro. No entanto, todo e qualquer algoritmo criptográfico é vulnerável a ataques de força bruta, o que se refere a adivinhar a chave privada de alguém tentando todas as combinações possíveis até que uma solução seja encontrada. À medida que os computadores vão-se tornando mais rápidos e eficientes, é preciso criar algoritmos mais sofisticados, seja usando números maiores ou inventando algoritmos mais resilientes.

Para garantir que seja difícil adivinhar o número, uma chave privada resiliente tem requisitos mínimos: Tem de ser (i) um número gerado aleatoriamente. Precisa de ser (ii) um número muito grande. Tem de usar (iii) um algoritmo seguro para a geração das chaves. A aleatoriedade é importante, pois não queremos que nenhuma outra pessoa ou máquina utilize a mesma chave, e é sabido que os humanos não lidam bem com a aleatoriedade. Os tamanhos grandes das chaves permitem uma maior distribuição da aleatoriedade, e são muito mais difíceis de quebrar com força bruta, mas também mais lentos de calcular. Devido à sua complexidade, algoritmos seguros precisam de ser cientificamente comprovados e testados contra violações de segurança. Deve-se evitar inventar o próprio algoritmo. Esta questão tornou-se óbvia quando a equipe que desenvolveu a rede IOTA decidiu implementar a sua própria função de hash, chamada Curl. A IOTA é uma solução alternativa de ledger distribuído para Blockchain, que alega resolver o problema de escalabilidade do Bitcoin com um mecanismo de consenso alternativo e criptografia alternativa. No entanto, foi posteriormente descoberto que a função Curl era "não resistente à colusão"[^4]. Desde o surgimento da Bitcoin, os algoritmos criptográficos usados na rede Bitcoin têm resistido a todas as tentativas de adulteração de dados.

Sem criptografia, não poderia haver consenso distribuído numa rede de actores que não se conhecem ou não confiam uns nos outros. À medida que os computadores ficam mais poderosos e conseguem adivinhar números mais rapidamente, os algoritmos utilizados terão de aguentar o tempo necessário e fazer face aos padrões tecnológicos em rápida evolução para manter o nível actual de segurança. Muitos investigadores e desenvolvedores argumentam que os supercomputadores, em particular os computadores quânticos, mais cedo do que tarde serão capazes de quebrar a maioria dos algoritmos convencionais de criptografia através da força bruta. Isto não é inteiramente verdade e depende do algoritmo criptográfico. Embora os computadores quânticos não sejam significativamente melhores em quebrar hashes, eles são muito mais poderosos quando se trata de curvas elípticas e factorização primária. As respostas são complexas e ainda não totalmente resolvidas. Os algoritmos criptográficos resistentes a computadores quânticos são, portanto, uma área crítica de pesquisa. Para mais detalhes sobre este tópico, veja as referências no final deste capítulo.


### Hashing

Hashing é um método para transformar grandes quantidades de dados em números curtos e difíceis de adivinhar. Pode-se converter um texto ou uma figura, que representa uma sequência de bits de comprimento variável, para produzir uma sequência de bits de comprimento fixo na forma de um hash. Estas funções garantem a integridade dos dados. A rede Bitcoin usa Algoritmos de Hash Seguro (SHA), como o SHA-256. Uma propriedade importante dos hashes é que se um único bit de dados de entrada for alterado, a saída muda por completo, o que facilita a detecção de pequenas alterações em arquivos de texto grandes, por exemplo. Como você pode ver no exemplo abaixo[^5], um hash totalmente diferente é gerado quando mudamos apenas um símbolo. Isto é baseado no "efeito avalanche", e é útil para fornecer facilmente a integridade dos dados. Um string completamente diferente resulta do hash.

~

Hash da frase **Como comprar bitcoin?**

7aad18ae046a7d61e4ac036e5a4c80e219a82afbe512eb68cc2af9023bd58b16

Hash da frase **Como comprar bitcoin**

ce30373bb1abc6569b1b0c44b4dccb88804ae4dfd6810b28b68bd5d390ebd897

Hashing do Hash produz:

c7937d9e01560029b6584395dc96a2f219f22b8c91afe74fdc806a663bbc4efc

**~**

O efeito avalanche descreve o comportamento de uma função matemática onde mesmo uma ligeira alteração numa cadeia de entrada deve causar uma mudança drástica no valor do hash resultante. Isto significa que se alguém adicionar apenas uma palavra, ou mesmo uma vírgula, a um documento de várias centenas de páginas, o hash desse documento irá mudar. O valor de hash de um documento pode, portanto, servir como um gêmeo criptográfico do documento, e é por isso que ele é frequentemente referido como "impressão digital". Como resultado disso, não é necessário encriptar o documento inteiro com a chave privada do remetente, pois isso consome tempo, largura de banda e dinheiro. Em vez disso, é possível calcular o valor do hash do documento.

O Hashing na rede Bitcoin faz parte dos seguintes processos: (i) codificação de endereços de carteiras; (ii) codificação de transacções entre carteiras; (iii) verificação e validação dos saldos de contas de carteiras; e para o mecanismo de consenso (iv) Proof-of-Work.


### Carteiras e Assinaturas Digitais {#carteiras-e-assinaturas-digitais}

Uma carteira de Blockchain (wallet) é um software que armazena a sua chave privada, chave pública e endereço de blockchain, e que se comunica com a rede blockchain. Este software de carteira pode correr num computador ou num telemóvel (como[ “Bitcoin Core](https://bitcoin.org/de/download)”,[ “Electrum](https://electrum.org/#home)”) ou num dispositivo de hardware dedicado (como[ ](https://trezor.io/)"[Trezor](https://trezor.io/)" ou[ ](https://www.ledger.com/)"[Ledger](https://www.ledger.com/)"). O software de carteira permite a autenticação do utilizador e a gestão de tokens. Com um software de carteira é possível enviar tokens e inspecionar os recibos de tokens que foram enviados para si. Cada vez que você envia tokens bitcoin, você precisa usar uma carteira para assinar a transacção com a sua chave privada. Subsequentemente, o seu saldo pessoal de tokens é ajustado em todas as cópias do livro razão, que é distribuído através da rede de computadores P2P.

Quando lançada pela primeira vez, uma carteira Bitcoin gera um par de chaves composto por uma chave privada e uma chave pública. Num primeiro passo, a chave privada, um integral de 256 bits, é gerada aleatoriamente. A chave pública é então derivada matematicamente a partir da chave privada, usando criptografia de chave elíptica. Num segundo passo, o endereço da blockchain é derivado da chave pública, usando um tipo de função criptográfica diferente daquela que foi usada para derivar a chave pública, adicionando metadados como checksums (somas de controlo)  e prefixos. Usar um tipo diferente de função criptográfica para derivar o endereço adiciona um nível extra de segurança: se a primeira camada de segurança, criptografia de chave elíptica, for corrompida, então alguém que tem a chave pública seria capaz de decifrar a chave privada. Isto é importante, pois a criptografia de chaves elípticas é especialmente vulnerável a ser corrompida se os computadores quânticos se tornarem numa realidade, enquanto o hashing, que é usado numa segunda camada para derivar o endereço, não é tão vulnerável a ataques de força bruta de computadores quânticos. Isto significa que se alguém tiver o endereço da blockchain, e tiver quebrado a criptografia elíptica, essa pessoa ainda terá que passar pela segunda camada de segurança que foi usada para derivar o endereço a partir da chave pública. Isto é semelhante ao trancar a sua bicicleta duas vezes; usar duas fechaduras diferentes que têm mecanismos de segurança diferentes (chave ou numérica), dá-lhe uma camada adicional de segurança ao trancar a sua bicicleta. Como resultado disso, o endereço funciona como uma impressão digital da chave pública mas não dá nenhuma informação sobre a chave pública da pessoa (a menos que ela envie a primeira transacção). Os endereços blockchain têm uma função semelhante a um número de conta bancária no contexto das transacções financeiras tradicionais, ou a um endereço de e-mail quando as pessoas querem enviar-lhe um correio electrónico.

As assinaturas digitais na rede Bitcoin e em redes Blockchain similares são realizadas através de um software de carteira. Similar a uma assinatura manuscrita, uma assinatura digital é usada para verificar que você é quem você diz ser. Implementadas correctamente, são mais difíceis de forjar do que assinaturas manuscritas. As assinaturas digitais são utilizadas há décadas, principalmente no contexto de transacções financeiras, licenças de software ou software de gestão de contractos. Em redes Blockchain, as assinaturas digitais são usadas para a autenticação (prova de que o remetente dos tokens é, de facto, o remetente) e integridade da transacção (ou seja, a quantidade de tokens enviados). A chave privada é usada para assinar transacções de tokens. A chave pública é utilizada pelos nós de validação na rede para verificar a assinatura. Desta forma, uma carteira não pode fingir ser outra carteira. Isto também é referido como "não-repúdio". Praticamente falando, isto significa que outra pessoa não pode fingir que controla a sua carteira, a menos que tenha a sua chave privada. 





<p id="gdcalert2" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image2.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert3">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image2.png "image_tooltip")



## Tipos de Carteiras & Gestão de Chaves

A chave privada deve ser sempre mantida em segredo e não deve ser compartilhada com outras pessoas, a menos que você queira dar-lhes acesso deliberado aos seus tokens. Devido ao processo em duas etapas de obtenção da chave pública a partir da chave privada e do endereço a partir da chave pública, basta fazer uma cópia de segurança da chave privada; tudo o resto pode ser derivado da chave privada com o algoritmo criptográfico utilizado na rede. Se perder o acesso à sua carteira, sem ter uma cópia de segurança da sua frase[^6] ou da sua chave privada, perderá o acesso aos seus tokens. Os seus tokens ainda existirão na rede, mas passará a não ter acesso aos mesmos.

Ao contrário da crença popular, uma carteira Blockchain não armazena nenhum token. Esta apenas armazena o par de chaves públicas-privadas associado ao seu endereço. Também mantém um registo de todas as transacções em que as chaves públicas da carteira estão envolvidas, juntamente com alguns outros dados. Portanto, o termo "carteira" é enganoso. A palavra "porta-chaves" seria mais apropriada, pois no fundo funciona como um armazenamento seguro de chaves, e como uma ferramenta de comunicação com a rede do porta-chaves. À semelhança das chaves de casa, se você as perder, a casa ainda é sua, mas você não pode entrar em casa enquanto não as encontrar; talvez você tenha uma chave de reserva que deixou com um vizinho, amigo ou membro da família, ou encontre um serralheiro para ajudá-lo a invadir sua própria casa. Arrombar a sua fechadura traduzir-se-ia num ataque de força bruta para adivinhar a sua chave particular. 

Existem dois tipos diferentes de carteira, carteira de custódia e carteira não-custodial:

<span style="text-decoration:underline;">Carteiras controladas pelo utilizador</span> oferecem controlo pessoal sobre os tokens de cada um. As chaves privadas estão sob a custódia e responsabilidade exclusiva dos utilizadores e as transacções são assinadas directamente dos dispositivos dos utilizadores. Com carteiras controladas pelo utilizador, no entanto, o utilizador torna-se num ponto único de falha em caso de perda ou roubo das suas chaves.

<span style="text-decoration:underline;">As carteiras hospedadas</span> são serviços de custódia online, oferecidos pelas “_exchanges_”, onde o provedor de serviços gere a carteira de alguém nos seus servidores. Na maioria dos casos, as chaves privadas relacionadas com a carteira são também geridas por esses intermediários. O software da carteira replica a chave privada do utilizador de tal forma que um terceiro pode submeter transacções em nome do utilizador. Muitas pessoas, portanto, preferem hospedar os seus tokens em exchanges online e delegar a responsabilidade de gestão das chaves a essas instituições confiáveis. Similar aos bancos de hoje, esses serviços de troca de tokens actuam como custodiantes dos fundos do utilizador (leia mais: Parte 3 - Trocas de Tokens).

Uma solução mais autónoma para o problema da perda das suas chaves privadas poderia ser as chamadas "soluções de recuperação de chaves sociais", onde pode nomear um conjunto de amigos, familiares ou instituições de confiança para confirmar a sua identidade e permitir a recuperação de chaves num processo com várias assinaturas. Em tal configuração, você poderia, por exemplo, nomear cinco pessoas de confiança que poderiam ser contactadas em caso de perda da sua chave particular. Três em cada cinco pessoas poderiam ser definidas para assinar com suas chaves privadas para recuperar a sua chave privada. Desta forma, você define em quem confia, sem fazer de si mesmo um ponto único de falha. No entanto, se estas pessoas se conhecerem, podem conspirar ou ser subornadas para conspirar contra si. A fim de permitir uma verdadeira economia de tokens P2P, onde as pessoas podem enviar e receber tokens de carteiras para carteiras, sem a necessidade de terceiros de confiança, vamos precisar de melhores soluções de gestão de carteiras, onde o indivíduo é soberano dos seus tokens, sem descurar altos níveis de segurança e usabilidade. Uma solução menos sofisticada para a recuperação de chaves seria criar automaticamente um backup num serviço de nuvem, como o Google Drive. Embora isto não seja de todo aconselhável, por razões de conveniência, parece ter-se tornado uma tendência com algumas trocas de tokens, como a "[Coinbase](https://www.coinbase.com/)".

À data de redacção deste livro, a maioria das carteiras só permite a gestão de um tipo de token, e em alguns casos, de um número limitado de tokens. Isso deve-se ao facto de diferentes sistemas de ledgers distribuídos não serem, na maioria das vezes, interoperáveis. A maioria dos sistemas token têm especificações técnicas diferentes, que dependem do tipo de ledger distribuída em que são emitidos e, portanto, requerem o desenvolvimento de carteiras individualizadas. Carteiras multiledger compatíveis são demoradas e dispendiosas de desenvolver. Outro aspecto do design da carteira é se uma carteira (em combinação com a ledger distribuído subjacente) permite a co-assinatura de transacções. Muitas das redes Blockchain, como o Ethereum, não permitem transacções nativas com várias assinaturas. No caso do Ethereum, é necessário resolver isso através de um contracto inteligente, que tem sido sujeito a questões de segurança.

Assinaturas em anel, assinaturas colectivas e "_Shamir's Secret Sharing_"[^7] são exemplos de algoritmos criptográficos alternativos que precisam ser habilitados pelas redes Blockchain e suportados pelo software de carteira para permitir a co-assinatura de transacções. As co-assinaturas são uma característica importante que permite transferir a custódia dos seus tokens para outra pessoa (um banco ou uma Exchange que gere os seus tokens), gestão colectiva de activos (em casos de propriedade colectiva do mesmo activo ou gestão colectiva como no caso de um DAO, Organização Autónoma Descentralizada), ou recuperação de chave social. Os Capítulos 3 e 4 deste livro aprofundarão os aspectos da gestão de tokens e casos de uso de tokens, onde o papel das carteiras se tornará mais tangível.



<p id="gdcalert3" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image3.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert4">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image3.png "image_tooltip")



### O Envio dos Tokens

Se Alice quiser enviar tokens Bitcoin para Bob, ela vai usar um software de carteira para se autenticar, especificar a quantidade que ela quer enviar e indicar o endereço do Bob. O software de carteira dela transmite a transacção para todos os computadores da rede. Todos os computadores da rede podem agora verificar se a transacção é válida, de acordo com as regras da rede. Os passos são os seguintes:

* Alice usa um software de carteira que gere a sua chave privada. Ao realizar operações matemáticas padrão, o software de carteira pode sempre derivar sua chave pública e seu endereço a partir da chave privada.

* Se Alice quiser enviar tokens para Bob, ela usa a sua carteira para criar uma transacção que inclua todos os detalhes necessários: sua chave pública. Alice precisa especificar o endereço de Bob, e o número de tokens que ela quer enviar. Alice então cria uma assinatura digital desta transacção, um hash (realizado pelo software de carteira dela).

* A fim de provar ao resto da rede que ela é a proprietária do endereço e, portanto, dos tokens, Alice assina o hash com a sua chave privada (executada automaticamente pelo seu software de carteira).

* Alice transmite agora esta transacção para qualquer computador da rede: ela envia tanto a transacção de texto simples como o hash assinado (realizado automaticamente pelo seu software de carteira).

* Qualquer computador na rede que recebe a transacção pode agora verificar a validade da transacção. Eles podem usar a chave pública de Alice para verificar matematicamente se o hash assinado foi realmente assinado por ela. Eles podem proceder a operações de hash na sua transacção legível e receberão o mesmo valor de hash. Eles podem também usar a chave pública de Alice para verificar se o hash assinado foi realmente assinado por ela.

* Depois de confirmar todos estes detalhes, por consenso de todos os actores da rede, as transacções validadas são armazenadas num bloco e hasheadas. Este bloco torna-se parte da ledger actualizada se outros computadores da rede validarem que o número de hash no bloco é válido. Este processo de criação de novos blocos de transacções está sujeito ao mecanismo de consenso Proof-of-Work (leia mais sobre Proof-of-Work no próximo capítulo).

* Todos os nós da rede irão alterar a sua ledger de acordo com a criação do próximo bloco, para que Bob seja agora dono dos fundos que Alice lhe enviou. Esta transacção torna-se parte do estado universal da rede Bitcoin e é resistente à adulteração. A informação na ledger pode ser alterada, mas a custos proibitivamente elevados (leia mais sobre quanto custa no próximo capítulo). 


### Resumo do Capítulo

A criptografia é a prática e o estudo da comunicação segura na presença de terceiros. O objectivo é criar sistemas de informação que sejam resistentes contra a escuta, manipulação e outras formas de ataque. \
~  \
A criptografia em redes Blockchain permite a transparência das interacções, mantendo a privacidade de todos os actores da rede. \
~  \
A criptografia de chave pública é utilizada para provar a identidade de uma pessoa com um conjunto de chaves criptográficas: uma chave privada e uma chave pública, que em combinação com uma transacção cria a nossa assinatura digital. Esta assinatura digital prova a propriedade dos nossos tokens e permite-nos controlá-los através de um software chamado "carteira". \
~  \
À semelhança de uma assinatura manuscrita, uma assinatura digital é utilizada para verificar que alguém é quem diz ser. Em Bitcoin e outras Blockchains, as assinaturas digitais são funções matemáticas que fazem referência a um endereço de carteira específico que gere os seus tokens numa Blockchain. \
~  \
Uma função hash é um algoritmo matemático que pode usar qualquer tipo de entrada, como um string, um arquivo de texto, ou um arquivo de imagem, e traduzi-lo para um string de saída de tamanho fixo chamado hash. É uma função unidirecional, o que significa que a única maneira de recriar os dados de entrada originais (mensagem) do hash é tentar todas as variações possíveis para ver se elas produzem uma correspondência. Embora isso seja possível, é demorado e, portanto, caro. \
~ 

### Referências do Capítulo & Leitura Adicional
* Alonso, Kurt M.: “Zero to Monero: First Edition a technical guide to a private digital currency; for beginners, amateurs, and experts”, June 26, 2018 (v1.0.0): https://www.getmonero.org/library/Zero-to-Monero-1-0-0.pdf
* Antonopoulos, Andreas M.: “Mastering Bitcoin: Programming the Open Blockchain”, O’Reilly, 2017
* Becket, B.: “Introduction to Cryptology”, Blackwell Scientific Publications, 1988
* Ben-Sasson, Eli;Chiesa, Alessandro; Garman, Christina; Green, Matthew; Miers, Ian; Tromer, Eran; Virza, Madars: „Zerocash: Decentralized Anonymous Payments from Bitcoin“ May 18, 2014 (extended version): http://zerocash-project.org/media/pdf/zerocash-extended-20140518.pdf
* Ben-Sasson, Eli; Chiesa, Alessandro; Tromer, Eran; Virza, Madars: “Succinct Non-Interactive Zero Knowledge for a von Neumann Architecture”, February 5, 2019 (updated version): https://eprint.iacr.org/2013/879.pdf
* Boyle, David: “The Little Money Book”, Alastair Sawday Publishing, 2003
* Buterin, Vitalik: “Bitcoin Is Not Quantum-Safe, And How We Can Fix It When Needed”: https://bitcoinmagazine.com/articles/bitcoin-is-not-quantum-safe-and-how-we-can-fix-1375242150/
* Buterin, Vitalik: “Privacy on the Blockchain”, January 2016: https://blog.ethereum.org/2016/01/15/privacy-on-the-blockchain/
* Castryck, Wouter: “ELLIPTIC CURVES ARE QUANTUM DEAD, LONG LIVE ELLIPTIC CURVES”, n COSIC Cryptography Blog, 31/05/2017: https://www.esat.kuleuven.be/cosic/elliptic-curves-are-quantum-dead-long-live-elliptic-curves/
* Esslinger, Bernhard: “The CrypTool Script: Cryptography, Mathematics, and More”, 10th edition, distributed with CrypTool version 1.4.30: https://web.archive.org/web/20110722183013/http://www.cryptool.org/download/CrypToolScript-en.pdf
* Flannery, Sarah; Flannery, David: “In Code: A Mathematical Journey”, Workman Publishing Company, 2001
* Goldreich, Oded: “Foundations of Cryptography” Cambridge University Press, 2001
* Ito, Joi: “Our response to „A Cryptocurrency Without a Blockchain Has Been Built to Outperform Bitcoin“, Dec. 20, 2017: https://www.media.mit.edu/posts/iota-response/
* Katz, Jonathan; Lindell, Yehuda: “Introduction to Modern Cryptography”, Chapman & Hall/CRC, Cryptography and Network Security Series, 2nd Edition, 2014
* Nakamoto, Satoshi: “Bitcoin: A Peer-to-Peer Electronic Cash System”, 2008: https://bitcoin.org/bitcoin.pdf
* Narula, Neha: “Cryptographic vulnerabilities in IOTA”, September 7, 2017 https://medium.com/@neha/cryptographic-vulnerabilities-in-iota-9a6a9ddc4367
* Narula, Neha:“IOTA Vulnerability Report: Cryptanalysis of the Curl Hash Function Enabling Practical Signature Forgery Attacks on the IOTA Cryptocurrency”, 7 September, 2017: https://github.com/mit-dci/tangled-curl/blob/master/vuln-iota.md
* N.N.: “Bitcoin”, Github repository: https://github.com/bitcoin
* N.N.: “Bitcoin Core”, Github repository, https://github.com/bitcoin/bitcoin
* N.N.: “Bitcoin Core Integration”, Staging tree: https://bitcoincore.org/en/download
* N.N.: “Mimblewimble Protocol”, Github Archives: https://github.com/mimblewimble/grin/blob/master/doc/intro.md
* N.N.: Monero Research Lab, Technical Resources: https://ww.getmonero.org/resources/research-lab/
* N.N.: “Post-Quantum Cryptography” Information Technology Laboratory, COMPUTER SECURITY RESOURCE CENTER: https://csrc.nist.gov/projects/post-quantum-cryptography/round-1-submissions
* Prasanna: “Litecoin To Implement Mimblewimble”, Altcoin News, February 8, 2019: https://cryptoticker.io/en/litecoin-implement-mimblewimble/
* Rogaway, Phillip; Bellare, Mihir: “Introduction to Modern Cryptography”, May 11, 2005: http://web.cs.ucdavis.edu/~rogaway/classes/227/spring05/book/main.pdf
* Schär, Fabian; Berentsen, Aleksander: “Bitcoin, Blockchain und Kryptoassets: Eine umfassende Einführung”, Books on Demand, 2017
* Schor, Lukas: “On Zero-Knowledge Proofs in Blockchains”, Argon Group, March 2018: https://medium.com/@argongroup/on-zero-knowledge-proofs-in-blockchains-14c48cfd1dd1
* Stallings, William: “Cryptography and Network Security: Principles and Practice”, Prentice Hall, 6th ed., 2013
* Stolbikova, Veronika: „Can Elliptic Curve Cryptography be Trusted? A Brief Analysis of the Security of a Popular Cryptosystem“, ISACA Journal Volume 3, 2016 https://www.isaca.org/Journal/archives/2016/volume-3/Pages/can-elliptic-curve-cryptoraphy-be-trusted.aspx
* Tibco, Nelson Petracek: “What zero-knowledge proofs will do for blockchain”, Venturebeat, Dec 16, 2017: https://venturebeat.com/2017/12/16/what-zero-knowledge-proofs-will-do-for-blockchain/
* Wetzel, Tyler: “Understanding the Jargon of the Blockchain and Cryptocurrency World” Medium, Aug 23, 2018: https://medium.com/@twwetzel76/understanding-the-jargon-of-the-blockchain-and-cryptocurrency-world-64b5f431bcd5
* Wikipedia contributors, "Cryptography," Wikipedia, The Free Encyclopedia, https://en.wikipedia.org/wiki/Cryptography (accessed Jun 10, 2017).
* Wikipedia contributors, "Digital signature," Wikipedia, The Free Encyclopedia, https://en.wikipedia.org/wiki/Digital_signature (accessed Jun 10, 2017).
* Wikipedia contributors, "Cryptographic hash function," Wikipedia, The Free Encyclopedia, https://en.wikipedia.org/wiki/Cryptographic_hash_function (accessed Jun 10, 2017).
* Young, Joseph: “Anonymous Cryptocurrencies: Why Edward Snowden Supports Zero-Knowledge Proofs”, January 2018: https://journal.binarydistrict.com/anonymous-cryptocurrencies-why-edward-snowden-supports-zero-knowledge-proofs/
* Bitcoin Core: https://bitcoin.org/de/download
* Electrum: https://electrum.org/
* Ledger: https://www.ledger.com/
* Monero: https://getmonero.org/
* Mimblewimble: https://github.com/mimblewimble/grin/blob/master/doc/intro.md
* Trezor: https://trezor.io/
* Zcash: https://z.cash/

### Notas de rodapé

[^1]: Embora a criptografia de curvas elípticas forneçam o mesmo nível de segurança que a RSA, ela precisa de menos computação e menor tamanho de chave, reduzindo assim os requisitos de armazenamento e transmissão. Portanto, permite a redução dos requisitos de armazenamento e transmissão.

[^2]: A criptografia de provas de conhecimento zero permite a validação da informação sem revelar essa informação com o verificador da mesma.

[^3]: As assinaturas em anel podem ser usadas para ofuscar a identidade dos proprietários de tokens, combinando um grupo de assinaturas digitais parciais de várias transacções enviadas por diferentes usuários, para formar uma assinatura única que é usada para assinar uma transacção. 

[^4]: As funções de hashing tomam uma entrada de comprimento arbitrário e retornam uma saída aparentemente aleatória, mas de comprimento fixo. Quando mais de uma entrada é solução para a mesma saída, graves problemas podem resultar de tal colusão. Uma equipe de pesquisadores do MIT e da Universidade de Boston encontrou exatamente tais falhas na função CURL da rede IOTA. Apesar da equipe da IOTA ter corrigido essas vulnerabilidades, eles alegaram que essas falhas foram introduzidas de propósito, o que foi altamente criticado pela comunidade de código aberto.

[^5]: Calcule aqui os valores de hash:[ https://www.browserling.com/tools/all-hashes](https://www.browserling.com/tools/all-hashes)

[^6]: Uma frase semente, também chamada de "semente mnemônica", é um método para recuperar as chaves privadas com uma combinação de palavras fáceis de lembrar, que pode ser fornecida e gerida pelo seu software de carteira. A "mnemónica" é uma técnica de mapeamento que ajuda a reproduzir algo que é difícil de lembrar, com palavras aleatórias que são fáceis de lembrar.

[^7]: Shamir's Secret Sharing é um algoritmo criptográfico que divide um segredo (chave) em partes, distribuindo fragmentos do segredo por entre diferentes pessoas. Para reconstruir o segredo, todos os fragmentos têm de ser adicionados. Na configuração "limiar", apenas um certo número de partes é necessário para reconstruir o segredo.