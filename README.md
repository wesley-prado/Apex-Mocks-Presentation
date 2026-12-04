# Mocks e injeção de dependência em Apex

## O problema

Teste em Apex não faz chamada externa de verdade. Uma classe que chama uma API precisa de uma resposta simulada para ser testada, e uma classe que depende dela não deveria precisar conhecer HTTP para testar a própria lógica.

## A decisão

Separar os dois níveis:

- **Na classe que faz a chamada**, simular a resposta HTTP ou SOAP e verificar a leitura da resposta e o tratamento de erro.
- **Em quem usa essa classe**, depender de uma interface e substituir a implementação no teste, com `StubProvider`.

No exemplo, `VehicleManufacturerController` conhece apenas `RESTServiceCallable`, e o teste troca o serviço por um stub por meio de uma propriedade `@TestVisible`.

## Quando não bastam

Um mock confirma como o código reage à resposta que você escreveu, não que o serviço real responde assim. Se o contrato externo mudar, os testes continuam passando. A integração ainda precisa ser verificada contra o serviço, em sandbox.

## Onde olhar

| O que ver | Arquivo |
|---|---|
| `HttpCalloutMock`: sucesso em JSON e XML, erro 500, tipo não suportado e mais de um endpoint | [VehicleManufacturerClientTest](force-app/main/default/classes/VehicleManufacturerClientTest.cls) |
| Injeção de dependência com `StubProvider` | [VehicleManufacturerControllerTest](force-app/main/default/classes/VehicleManufacturerControllerTest.cls) |
| `StaticResourceCalloutMock` e `WebServiceMock` em SOAP | [NumbersInWordsControllerTest](force-app/main/default/classes/NumbersInWordsControllerTest.cls) |

Dois testes de `NumbersInWordsControllerTest`, marcados com o comentário "Falha", são contraexemplos: usam `WebServiceMock` numa chamada feita com `Http`, que esse mock não intercepta.

A classe [Stub](force-app/main/default/classes/Stub.cls) é de terceiros (Restless Labs, licença MIT).

Material da apresentação: [Mocks em Apex (PDF)](documents/Mocks%20em%20Apex.pdf).
