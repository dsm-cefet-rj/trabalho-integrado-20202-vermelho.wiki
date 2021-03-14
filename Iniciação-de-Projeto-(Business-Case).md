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
| 1               | R$ 8.720,00 | R$ 480,00        | -R$ 16.300,00       | 8        |
| 2               | R$ 8.820,00 | R$ 1.140,00      | -R$ 23.980,00       | 19       |
| 3               | R$ 8.970,00 | R$ 1.500,00      | -R$ 31.450,00       | 25       |
| 4               | R$ 8.870,00 | R$ 1.800,00      | -R$ 38.520,00       | 30       |
| 5               | R$ 9.020,00 | R$ 2.280,00      | -R$ 45.260,00       | 38       |
| 6               | R$ 8.920,00 | R$ 2.400,00      | -R$ 51.780,00       | 40       |
| 7               | R$ 8.770,00 | R$ 2.760,00      | -R$ 57.790,00       | 46       |
| 8               | R$ 8.820,00 | R$ 3.000,00      | -R$ 63.610,00       | 50       |
| 9               | R$ 8.720,00 | R$ 3.300,00      | -R$ 69.030,00       | 55       |
| 10              | R$ 8.920,00 | R$ 3.480,00      | -R$ 74.470,00       | 58       |
| 11              | R$ 9.020,00 | R$ 3.600,00      | -R$ 79.890,00       | 60       |
| 12              | R$ 8.910,00 | R$ 4.500,00      | -R$ 84.300,00       | 75       |
| 13              | R$ 8.720,00 | R$ 4.800,00      | -R$ 88.220,00       | 80       |
| 14              | R$ 8.820,00 | R$ 5.100,00      | -R$ 91.940,00       | 85       |
| 15              | R$ 9.020,00 | R$ 5.760,00      | -R$ 95.200,00       | 96       |
| 16              | R$ 8.920,00 | R$ 6.000,00      | -R$ 98.120,00       | 100      |
| 17              | R$ 8.970,00 | R$ 6.180,00      | -R$ 100.910,00      | 103      |
| 18              | R$ 8.920,00 | R$ 6.600,00      | -R$ 103.230,00      | 110      |
| 19              | R$ 9.020,00 | R$ 7.200,00      | -R$ 105.050,00      | 120      |
| 20              | R$ 8.920,00 | R$ 7.500,00      | -R$ 106.470,00      | 125      |
| 21              | R$ 8.970,00 | R$ 7.920,00      | -R$ 107.520,00      | 132      |
| 22              | R$ 9.020,00 | R$ 8.100,00      | -R$ 108.440,00      | 135      |
| 23              | R$ 9.070,00 | R$ 8.520,00      | -R$ 108.990,00      | 142      |
| 24              | R$ 9.120,00 | R$ 9.000,00      | -R$ 109.110,00      | 150      |

| Investimento Inicial | R$ 8.060,00      |
|----------------------|------------------|
| TMA                  | 2%               |
| VPL                  | -R$ 1.380.300,29 |
| IBC                  | -6,2167          |
| Período de Retorno   | N/A              |
| CAC                  | R$ 113,69        |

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