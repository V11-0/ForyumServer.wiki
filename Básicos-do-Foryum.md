Ok, então o Foryum é um Software composto por duas aplicações. Uma delas é um Back-End em C# com .NET
e a outra é o Front-End, feito em Vue. O que isso significa?

### Back-End e Front-End

Um Software pode ser composto por várias camadas, e nisso temos a divisão por esses termos

O **Back-End** é a parte do software que fica "por trás", onde o usuário não vê. ele é a parte responsável
por processar os dados do nosso Software, e executar suas ações.

O **Front-End** pode ser definido como a parte do Software com que o usuário interaje, uma página web, um aplicativo. Com as ações do usuário no Front-End, ela conversa com o Back-End que faz a tarefa especificada.

Para mais detalhes sobre essa divisão, recomendo [esse artigo do DevMedia.](https://www.devmedia.com.br/o-que-e-front-end-e-back-end/43216)

No Foryum então, como ocorre essa conversa do Front-End com o Back-End?

### API REST

Que? Uma sopa de letrinhas? Calma, vamos entender o que é uma API, e mais especificamente, uma API REST.

Então nos temos um Back-End, esse cara é uma API, uma API REST.

Uma API possui um conjunto de definições para que duas ou mais aplicações possam se comunicar. No nosso caso o Back-End é uma API REST, isso significa que ele define um conjunto de **Endpoints**, que são URLs onde uma outra aplicação pode consultar para obter algum dado.
Essa comunicação usa o protocolo HTTP, veja mais sobre [nesse artigo.](https://www.hostgator.com.br/blog/o-que-e-protocolo-http/)

O que são esses endpoints? Veja a imagem abaixo

<img src="https://user-images.githubusercontent.com/25356515/191638880-75d5ddfe-1bad-44fd-8825-adffa3e5c30d.png" alt="Endpoints" width="400" />

Esse é um print de uma ferramenta de documentação de APIs, o Swagger.
Essa imagem mostra alguns dos endpoints disponíveis na nossa API, cada um desses endpoints representam uma ação que pode ser feita.

---

Essa conversa ocorre da seguinte maneira:

<img src="https://user-images.githubusercontent.com/25356515/191640900-e216734d-3600-41aa-9e63-e896835b3360.png" alt="API Flow" width="700" />

1. Algum cliente (uma aplicação, qualquer que seja), realiza uma requisição HTTP para o servidor em algum endpoint que a API tenha.
2. A API processa essa requisição e pode acessar um banco de dados, por exemplo, para obter informações
3. A API conclui a requisição enviando de volta para o cliente dados em formato JSON

---

Há ferramentas que nos permitem testar esse tipo de API, com elas podemos definir tudo sobre uma requisição HTTP e enviá-la a algum servidor. Particularmente eu gosto do [Insomnia](https://github.com/Kong/insomnia).

Abaixo um print do Insomnia com uma requisição feita para o Endpoint do Foryum que cria um usuário:

![Screenshot_20220921_230114](https://user-images.githubusercontent.com/25356515/191642162-2fecdb3c-f2b7-42a9-a71b-fd4cd4975962.png)

Observemos como que ocorreu essa comunicação

Uma Requisição HTTP foi feita para a URL `http://localhost:5139/api/User`

* `localhost` é o servidor, no caso, meu computador onde to rodando a API

* `5139` é a porta onde a API está exposta

* `/api/User` é o Endpoint, que é responsável por realizar alguma ação

Além da URL, o protocolo HTTP possui o que chamamos de métodos. Toda requisição HTTP possui um método e uma URL. Baseado nisso nossa aplicação pode distinguir qual ação executar. Nesse caso, enviamos uma requisição `POST` para a URL `http://localhost:5139/api/User`.

Além disso, uma requisição HTTP pode ter um corpo, ou _body_, isso nada mais é do que um dado ou conjunto de dados, geralemente em formato JSON.

No caso do nosso exemplo eu estou enviando um objeto que vai realizar o cadastro de um usuário no sistema, ele possui os campos
`username`, `email`, `password` e `country`.

Beleza, nossa requisição é composta por esses elementos. Enviamos ela ao servidor, e então vamos obter uma **resposta**

Uma reposta HTTP possui um _status code_ que é um valor numérico que diz basicamente como ocorreu o processamento da requisição. Esses códigos são predefinidos e cada um possui um significado, [veja aqui uma lista](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status)

Tivemos a resposta **201 Created**, como o nome diz, algo foi criado no servidor, nosso usuário.

Além desse código, nessa resposta tivemos um _corpo_ com as informações do usuário criado.

Vale ressaltar que a API especifica os endpoints e os dados disponíveis nela, e qualquer aplicação pode acessar essa API. Isso significa que nos podemos por exemplo, ter um Site Web, um App Mobile, um App Desktop, todos feitos com tecnologias diferentes, acessando a mesma API para obter os dados do Foryum.

No nosso caso, temos a [Aplicação em Vue](https://github.com/V11-0/ForyumWeb) que monta essas requisições e assim obtem os dados da API do Foryum.