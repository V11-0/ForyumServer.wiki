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

Uma API possui um conjunto de definições para que duas ou mais aplicações possam se comunicar. No nosso caso o Back-End é uma API REST, isso significa que é definido um conjunto de **Endpoints**, que são URLs onde uma outra aplicação pode consultar para obter algum dado.