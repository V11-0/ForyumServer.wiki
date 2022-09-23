## Tecnologias

### .NET

O Back-End do Foryum foi desenvolvido com a plataforma .NET (também as vezes escrito _dotnet_). O .NET é uma tecnologia desenvolvida pela Microsoft e já é uma plataforma consolidada. Podemos usar o .NET com várias linguagens, o Foryum usa a linguagem C#. Veja um pouco mais sobre o .NET [no site deles](https://dotnet.microsoft.com/en-us/learn/dotnet/what-is-dotnet).

### ASP.NET

O .NET possui várias... digamos, outras tecnologias dentro dele, uma delas é o [ASP.NET](https://dotnet.microsoft.com/en-us/apps/aspnet) que permite o desenvolvimento de qualquer tipo de aplicação Web.

## Criação do template e organização de Arquivos

Com o [Kit de Desenvolvimento (SDK)](https://dotnet.microsoft.com/en-us/download) do .NET instalado, podemos criar uma aplicação com um único comando no PowerShell ou Terminal. Legal que nesse comando podemos escolher entre vários templates para criarmos nossa aplicação, seja um App de Console, uma API como é o Foryum, e [vários outros](https://learn.microsoft.com/en-us/dotnet/core/tools/dotnet-new#arguments)

Para criar uma WebAPI, precisamos do comando `dotnet new webapi --no-https -o ForyumAPI`. Esse comando cria uma Aplicação ASP.NET com o template de WebApi, com o nome ForyumAPI.

Após executar esse comando, o .NET cria uma pasta com o código na estrutura da imagem abaixo

![Screenshot_20220922_231525](https://user-images.githubusercontent.com/25356515/191880874-5c9a0078-5395-49cf-8730-12e5cc53beb5.png)

Vamos analisar como essa demo funciona, já que a API do Foryum segue os mesmos princípios.

Os arquivos que nos interessam são o `Program.cs` e o `WeatherForecastController.cs`.

O `Program.cs` é o ponto de entrada de uma Aplicação ASP.NET (tipo o método main de qualquer linguagem).
```cs
var builder = WebApplication.CreateBuilder(args);

// Add services to the container.

builder.Services.AddControllers();
// Learn more about configuring Swagger/OpenAPI at https://aka.ms/aspnetcore/swashbuckle
builder.Services.AddEndpointsApiExplorer();
builder.Services.AddSwaggerGen();

var app = builder.Build();

// Configure the HTTP request pipeline.
if (app.Environment.IsDevelopment())
{
    app.UseSwagger();
    app.UseSwaggerUI();
}

app.UseAuthorization();

app.MapControllers();

app.Run();

```






