# 💻 Projeto Excel 1 | Planilha de Controle de Investimentos 

## 😗 Visão Geral da Planilha
![Imagem da Planilha Inteira](visao_total_do_projeto.png)

## 📃 Descrição do Projeto

A planilha de controle de investimentos foi desenvolvida com o propósito único de fazer cálculos específicos sobre cada ativo de renda fixa, a fim de auxiliar investidores na organização de suas finanças e no planejamento de seus investimentos.

A planilha conta com 6 seções com funcionalidades diferentes, todas com o intuíto de encontrar o melhor plano de investimento e indicar os melhores ativos de acordo com o perfil do investidor. 

## 🎯As Seis Seções e Suas Funcionalidades + Gráfico

O projeto foi dividido em dois grupos de três seções. O primeiro grupo (cor roxa) representa as simulações de cenários e o segundo, da cor rosa, definição do perfil do investidor.

### Primeiro Grupo de seções (lado esquerdo)

#### 💜 Primeira Seção 
A primeira seção do lado esquerdo mostra um ranking de três ativos que são indicados para o usuário de acordo com o seu Valor a Ser Investido (Lado rosa).

![Tabela de Ranking de 3 melhores ativos](primeira_secao_grupo_roxo.png)

Esse valor é calculado na planilha de apoio:

![Tabela de Apoio da primeira Seção Grupo Roxo](primeira_seção_do_grupo_roxo_TBL_DE_APOIO.png)

#### 💜 Segunda Seção

A segunda seção calcula o valor futuro de acordo com a Sugestão de Investimento (Salário * 30%, localizado no lado direito) levando em consideração a taxa de investimento por ano e o período em meses.

O resultado é o dividendo e o patrimônio (de cor cinza escuro)

![Tabela de Investimentos Sugestões](investimento_mensal_sugestao.png)

#### 💜 Terceira Seção 

A terceira seção tem o objetivo de calcular, em anos, o patrimônio e o dividendo (patrimônio * taxa de rendimento) que o investidor irá receber *a cada ano*.

![Tabela de Simulação de Cenário em Anos](Cenário_simulacao_em_anos.png)

### Segundo Grupo de Seções (Lado Direito)

O segundo grupo de seções do lado direito (marcados com a cor rosa) tem como objetivo indicar quais são os melhores planejamentos de investimento, quais são os melhores ativos para investir de acordo com o perfil do investidor e quais são as porcentagens que podem ser aplicadas a cada ativo ( Ativo x % sugerida x Valor a ser investido)

#### 🩷 Primeira Seção

A primeira seção funciona como um formulário de personalização onde o investidor pode calcular seus dividendos (cujos valores aparecem do lado esquerdo) de acordo com o seu salário e sua taxa de rendimento de carteira.

![Primeira Tabela do Grupo Rosa](primeira_secao_do_lado_direito.png)

#### 🩷 Segunda Seção

A segunda seção funciona como uma extensão da primeira, porém com o foco em colher com base no perfil do investidor (entre Conservador, Moderado ou Agressivo). Em seguida, é mostrado informações sobre o melhor ativo para ser investido de acordo com o perfil indicado.

![Seção de Perfis de Investidor](segunda_secao_do_lado_rosa.png)

#### 🩷 Terceira Seção + Gráfico

A terceira seção é flexível e muda de acordo com o perfil de investidor selecionado na segunda seção. Essa tabela confere as porcentagens sugeridas do valor total disponível para investir de cada ativo de acordo com o perfil do investidor e, ao fim, entrega o valor para investir de acordo com essa %.

O gráfico abaixo da terceira seção representa os ativos em relação a suas porcentagens, o que facilita a visualização dos dados da seção anterior.

![Terceira seção do lado rosa](terceira_secao_do_lado_rosa_e_grafico.png)

## 📃 Tabela de Apoio 

![Imagem da Tabela de Apoio](tbl_de_apoio_visao_geral.png)

## 📃 Ferramentas Utilizadas

Foram utilizadas para esse projeto os seguintes recursos de Excel:
 
### Fórmulas
- PROCV( VLOOKUP);
- PROCX (XLOOKUP);
- VF (FV).

### Técnicas
- Uniformização da tabela;
- Escolha de cores que auxiliem a visualização da informação;
- Tabela de apoio;
- Validação de dados;
- Gráficos.

## 🏆 Melhorias Futuras

- Criação de um menu para acessar cada seção;
- Desenvolvimento de um formulário de entrada de dados para que o usuário possa modificar ou inserir dados sobre os ativos (que estão em constante mudança no mercado);
- Adição de um gráfico Ano x Dividendos para que o usuário possa avaliar seus dividendos mês a mês em um gráfico de colunas agrupadas.

