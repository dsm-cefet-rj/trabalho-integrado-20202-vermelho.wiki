## Nome/ Propósito:
Aplicativo que simplifique tarefas diárias da hotelaria, com o objetivo de atrair mais clientes e diminuir o trabalho/custo dos funcionários.

## Business Case: 
O aprimoramento do serviço em uma hotelaria, seja na comodidade ou na dinâmica do hotel, são fundamentais para atrair clientes e mantê-los, principalmente quando a hotelaria começa a expandir-se. 

Com maior número de quartos, eventos e cardápio, o acesso a tantas opções por parte dos clientes pode ser confuso, para isso, um aplicativo que centralize o acesso dos consumidores pode servir como excelente canal de negócios e comunicação, ao invés de precisar se comunicar com os funcionários diretamente tanto para realizar pedidos quanto para tirar dúvidas com relação às datas dos eventos que ocorrem internamente.

## Processo de Negócio Principal: 
Primeiro o funcionário cria o cardápio com as refeições a serem vendidas para o consumidor, que terá sua conta criada a partir do momento em que é registrado pela recepção do hotel. 

O consumidor seleciona as opções, entre as previamente oferecidas, e clica em fazer o pedido. O aplicativo então gera um código do pedido que será exibido para o cliente e para os responsáveis pela refeição, que poderão ver em qual quarto o pedido será entregue. O funcionário encaminha o pedido e clica no botão ‘Pedido Finalizado’.

## Entidades: 
Evento, Refeição, Pedido, Cardápio.

## Casos de uso: 
* Manutenção de Refeições (4 casos de uso - CRUD);
* Manutenção de Cárdapio (4 casos de uso – CRUD);
* Manutenção de Pedidos (3 casos de uso – Read, Delete, Create);
* Finaliza Pedido (Funcionário sinaliza que está pronto).

## Telas a projetar em HTML: 
5 telas onde ocorre o processo de negócio principal gerando o valor para o cliente.

* Criar Cardápio;
* Criar Refeição;
* Ver cardápio;
* Realizar pedido;
* Ver Pedidos.

# Despesas:
Como investimento inicial, levamos em consideração o desenvolvimento do site com custo de R$8.000, o registro do domínio do site que custa R$40 e a hospedagem do site que custa R$20, totalizando R$8.060.

As despesas mensais seriam o salário dos funcionários R$8000, a hospedagem do site R$20, a manutenção do site R$200, produção de conteúdo e marketing R$500. A despesa anual seria apenas o domínio do site R$40.

## Tabela Financeira:

| Período (Meses) | Despesas    | Resultado Mensal | Resultado Acumulado | Clientes |
|-----------------|-------------|------------------|---------------------|----------|
| 0               | R$ 8.060,00 | R$ 0,00          | -R$ 8.060,00        | 0        |
| 1               | R$ 8.720,00 | R$ 1.320,00      | -R$ 15.460,00       | 22       |
| 2               | R$ 8.820,00 | R$ 1.500,00      | -R$ 22.780,00       | 25       |
| 3               | R$ 8.970,00 | R$ 1.620,00      | -R$ 30.130,00       | 27       |
| 4               | R$ 8.870,00 | R$ 1.560,00      | -R$ 37.440,00       | 26       |
| 5               | R$ 9.020,00 | R$ 1.500,00      | -R$ 44.960,00       | 25       |
| 6               | R$ 8.920,00 | R$ 1.740,00      | -R$ 52.140,00       | 29       |
| 7               | R$ 8.770,00 | R$ 1.740,00      | -R$ 59.170,00       | 29       |
| 8               | R$ 8.820,00 | R$ 1.500,00      | -R$ 66.490,00       | 25       |
| 9               | R$ 8.720,00 | R$ 1.560,00      | -R$ 73.650,00       | 26       |
| 10              | R$ 8.920,00 | R$ 1.560,00      | -R$ 81.010,00       | 26       |
| 11              | R$ 9.020,00 | R$ 1.740,00      | -R$ 88.290,00       | 29       |
| 12              | R$ 8.910,00 | R$ 1.800,00      | -R$ 95.400,00       | 30       |
| 13              | R$ 8.720,00 | R$ 1.980,00      | -R$ 102.140,00      | 33       |
| 14              | R$ 8.820,00 | R$ 2.160,00      | -R$ 108.800,00      | 36       |
| 15              | R$ 9.020,00 | R$ 2.040,00      | -R$ 115.780,00      | 34       |
| 16              | R$ 8.920,00 | R$ 2.040,00      | -R$ 122.660,00      | 34       |
| 17              | R$ 8.970,00 | R$ 2.100,00      | -R$ 129.530,00      | 35       |
| 18              | R$ 8.920,00 | R$ 2.160,00      | -R$ 136.290,00      | 36       |
| 19              | R$ 9.020,00 | R$ 2.280,00      | -R$ 143.030,00      | 38       |
| 20              | R$ 8.920,00 | R$ 2.340,00      | -R$ 149.610,00      | 39       |
| 21              | R$ 8.970,00 | R$ 2.340,00      | -R$ 156.240,00      | 39       |
| 22              | R$ 9.020,00 | R$ 2.220,00      | -R$ 163.040,00      | 37       |
| 23              | R$ 9.070,00 | R$ 2.280,00      | -R$ 169.830,00      | 38       |
| 24              | R$ 9.120,00 | R$ 2.460,00      | -R$ 176.490,00      | 41       |

| Investimento Inicial | R$ 8.060,00      |
|----------------------|------------------|
| TMA                  | 2%               |
| VPL                  | -R$ 1.701.435,62 |
| IBC                  | 4,698506807      |
| Período de Retorno   | N/A              |
| CAC                  | R$ 281,91        |

| Churn Rate    |       |
|---------------|-------|
| jan/21-feb/21 | 13,6% |
| feb/21-mar/21 | 8%    |
| mar/21-abr/21 | 3,7%  |
| abr/21-mai/21 | 3,8%  |
| mai/21-jun/21 | 16%   |
| jun/21-jul/21 | 0%    |
| jul/21-ago/21 | 13,8% |
| ago/21-set/21 | 4%    |
| set/21-out/21 | 0%    |
| out/21-nov/21 | 11,5% |
| nov/21-dec/21 | 3,4%  |
| dec/21-jan/21 | 10%   |
| jan/22-feb/22 | 9,1%  |
| feb/22-mar/22 | 5,5%  |
| mar/22-abr/22 | 0%    |
| abr/22-mai/22 | 2,9%  |
| mai/22-jun/22 | 2,8%  |
| jun/22-jul/22 | 5,5%  |
| jul/22-ago/22 | 2,6%  |
| ago/22-set/22 | 0%    |
| set/22-out/22 | 5,2%  |
| out/22-nov/22 | 2,7%  |
| nov/22-dec/22 | 7,9%  |

## Benefícios:
* Centralização e facilitação do acesso dos consumidores para pedir uma refeição;
* Simplificação na comunicação entre os clientes e os responsáveis pela refeição;
* Agilização nos processos de anotar pedidos, e de preparo e entrega da refeição;
* Diminuição no trabalho/custo dos funcionários;
* Manutenção do distanciamento social durante a pandemia;
* Diminuição no impacto ambiental por utilizar menos papel para apresentar o cardápio e para registrar pedidos.

## Riscos:
* Funcionários não-aptos ao uso do software;
* Baixa procura por hotéis durante a pandemia;
* Outras empresas já possuem softwares semelhantes ou melhores:
	* Webrezpro
	* Hotelogix
	* Sirvoy
	* Ezee Absolute