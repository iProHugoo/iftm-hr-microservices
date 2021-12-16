# HR Microservices

> Cálculo de pagamento de trabalhadores, dividido em microsserviços.

| | |
|---|---|
| **Origem** | Faculdade (IFTM), disciplina de Projeto Back-End Microsserviços e NoSQL |
| **Situação** | Concluído (2021) |
| **Tecnologias** | Java 11 · Spring Boot 2.3 · Spring Cloud (Eureka, Zuul, Feign, Ribbon e Hystrix) · H2 |

## Sobre o projeto

O sistema calcula quanto um trabalhador recebe pelos dias trabalhados. A conta é simples de propósito (`dias × valor da diária`), porque o assunto é outro: como dividir um sistema em partes independentes e o que fazer quando uma delas demora ou cai.

## O que ele mostra na prática

- **Registro de serviços:** todos se cadastram no Eureka e se encontram pelo nome.
- **Portão de entrada:** quem usa só conhece um endereço, o do Zuul, que repassa cada pedido ao serviço certo.
- **Várias cópias ao mesmo tempo:** `hr-worker` e `hr-payroll` usam portas sorteadas, então dá para ligar mais de uma cópia e a carga se divide entre elas.
- **Tolerância a falhas:** se o serviço de trabalhadores não responder, o Hystrix devolve uma resposta alternativa em vez de um erro.

## Os serviços

| Serviço | Porta | O que faz |
|---|---|---|
| `hr-eureka-server` | 8761 | Registro dos serviços (Eureka) |
| `hr-api-gataway-zuul` | 8765 | Portão de entrada (Zuul) |
| `hr-worker` | sorteada | Trabalhadores, em banco H2 na memória |
| `hr-payroll` | sorteada | Cálculo do pagamento |

```mermaid
flowchart LR
    A[Pedido] --> B[Zuul<br>porta 8765]
    B -->|/hr-worker| C[hr-worker]
    B -->|/hr-payroll| D[hr-payroll]
    D -->|Feign: busca a diária| C
    C --> E[(H2)]
    B & C & D -. se registram .-> F[Eureka<br>porta 8761]
```

## Tecnologias

| Tecnologia | Para que serve aqui |
|---|---|
| Spring Boot | Sobe cada serviço |
| Eureka | Lista dos serviços no ar |
| Zuul | Portão de entrada |
| Feign | Chamada de um serviço a outro, escrita como um método Java |
| Ribbon | Divide os pedidos entre as cópias |
| Hystrix | Resposta alternativa quando algo falha |
| H2 | Banco na memória, já com três trabalhadores de exemplo |

## Rotas

Pelo portão de entrada, em `http://localhost:8765`:

| Rota | O que devolve |
|---|---|
| `GET /hr-worker/workers` | Todos os trabalhadores |
| `GET /hr-worker/workers/1` | Um trabalhador |
| `GET /hr-payroll/payments/1/days/10` | O pagamento do trabalhador 1 por 10 dias |

Trabalhadores de exemplo, com a diária: Bob (200), Maria (300) e Alex (250). Dez dias do Bob dão 2.000.

## Como rodar

**Precisa de:** Java 11.

Ligue os serviços, cada um num terminal e na pasta dele, nesta ordem: `hr-eureka-server`, `hr-worker`, `hr-payroll` e `hr-api-gataway-zuul`.

```bash
./mvnw spring-boot:run
```

O `hr-api-gataway-zuul` tem duas classes principais, então precisa saber qual usar:

```bash
./mvnw spring-boot:run -Dstart-class=com.iftm.ms.hrapigatewayzuul.HrApiGatawayZuulApplication
```

Em `http://localhost:8761` dá para ver quem já se registrou. Espere os três aparecerem antes de testar as rotas.

## Limitações

- A busca de um trabalhador tem uma espera proposital de 4,5 segundos, para testar os tempos limite. Por isso essa rota e a do pagamento demoram a responder.
- A resposta alternativa traz dados fixos de exemplo, não os do trabalhador pedido. Para vê-la, desligue o `hr-worker` e peça um pagamento.
- O banco fica na memória: ao desligar, volta aos três trabalhadores do começo.
- O Zuul, o Ribbon e o Hystrix eram o padrão da época e já foram substituídos nas versões atuais do Spring Cloud.

## Autor

Hugo Coelho · [GitHub](https://github.com/iProHugoo)
