# Introdução
Este projeto tem como objetivo realizar uma análise de evasão de clientes na empresa fictícia Telecom X, buscando compreender os fatores que levam à perda de clientes.

A evasão ocorre quando clientes decidem cancelar seus contratos ou deixar de consumir os serviços oferecidos, impactando diretamente a receita e a sustentabilidade do negócio.

# Limpeza e Tratamento de Dados:
Os dados foram extraídos do arquivo TelecomX_Data.json, lido com Pandas com as colunas aninhadas normalizadas.

Durante o reconhecimento do dataframe foi realizada a leitura do dicionário de colunas, da informação dos tipos das colunas e dos valores únicos para melhor compreensão.

Para a verificação e tratamento de inconsistência nos dados foram verificados os dados faltantes. Foi identificado que quando a coluna de tenure (referente aos meses contratados) era 0 a coluna de gastos totais estava como string vazia (''), esses valores foram substituídos por 0. Também na coluna Churn (referente à evasão) foram identificados valores de string vazios (''). Esses valores foram alterados para _No_ (Não em inglês, seguindo o padrão da coluna), considerando que os clientes não evadiram.

As colunas de valores monetários foram padronizadas para duas casas decimais após a vírgula e criado uma nova coluna de gastos diários.

Para cada coluna os valores Yes e No foram alterados para binários 1 e 0 facilitando o processamento matemático e aplicação de modelos analíticos.

# Análise Exploratória de Dados:
Para a análise dos dados foram feitos os seguintes gráficos:
* Gráfico de pizza: Para a evasão de clientes total exibindo a porcentagem dos ativos e inativos.
* Gráfico em barra: Para colunas com poucos valores distintos, contém a quantidade de clientes ativos e inativos de acordo com cada valor.
* Mapa de calor: Para correlação entre as colunas.

# Conclusão
### Principais resultados
* Evasão total: 25,7% dos clientes evadiram.

* Clientes acima de 65 anos: Apresentam maior taxa de evasão, mas representam uma parcela menor da base.

* Tempo de contrato: Clientes com menor tempo de contrato apresentam maior probabilidade de evasão, evidenciada por uma correlação negativa moderada (-0,34).

* Serviço de internet: Clientes com fibra óptica cancelam mais frequentemente; aqueles sem serviços apresentam alta evasão, enquanto os que possuem tendem a manter suas assinaturas.

* Conta e forma de pagamento: Clientes com planos mensais cancelam mais, enquanto planos de fidelidade de 1 e 2 anos apresentam maior retenção. Pagamentos por cheque eletrônico estão associados a maior evasão.

### Recomendações
* Fidelização inicial: Criar estratégias de retenção nos primeiros meses de contrato, quando o risco de evasão é maior.

* Ofertas personalizadas: Incentivar adesão a serviços adicionais, que estão associados a menor evasão.

* Planos de longo prazo: Promover planos anuais e bienais, que apresentam maior retenção.

* Melhoria na experiência de internet: Investigar causas da evasão entre clientes de fibra óptica e ajustar qualidade ou suporte.

* Formas de pagamento: Oferecer alternativas mais seguras e práticas para clientes que usam cheque eletrônico, reduzindo risco de cancelamento.

Os resultados mostram que a evasão não é aleatória, mas está ligada a fatores específicos de perfil e comportamento dos clientes. Com base nesses achados, a empresa pode direcionar ações estratégicas para aumentar a retenção, reduzir perdas financeiras e fortalecer a sustentabilidade do negócio.
