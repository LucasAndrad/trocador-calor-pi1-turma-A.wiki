## Histórico de Revisão

| Data | Versão | Descrição | Autor(es) |
|:--:|:--:|:--:|:--:|
| 22/09/2018 | 0.1 | Criação do documento | Gabriela Moraes |
| 22/09/2018 | 0.2 | Adição da Introdução (Tópico 1) | Gabriela Moraes |
| 23/09/2018 | 0.3 | Adição do tópico Produto (Tópico 2) | Guilherme Siqueira |
| 23/09/2018 | 0.4 | Adição dos requisitos funcionais 1,2,3,4 e 5 (Tópico 7) | Gabriela Moraes |
| 26/09/2018 | 0.5 | Adição das Restrições (Tópico 5) | Andre Pinto |
| 26/09/2018 | 0.6 | Adição das Descrições da parte interessada e do usuário (Tópico 3) | Andre Pinto e Marcos Tavares |
| 26/09/2018 | 0.7 | Adição da Visão Geral do Produto (Tópico 4) | Guilherme Siqueira |
| 27/09/2018 | 0.8 | Adição do tópico Sobre a equipe (Tópico 8) | Henrique Martins |
| 27/09/2018 | 0.9 | Adição do tópico organização, Ágil e Scrum (8.2, 8.2.1 e 8.2.2) | Lucas Andrade |
| 27/09/2018 | 0.9.1 | Correção do tópico Sobre a equipe (Tópico 8) | Henrique Martins |
| 04/11/2018 | 1.0 | Refatoração do tópico 3.5, criação do 4.3, correção do tópico 7 e do 8.2 | Lucas Andrade |
| 18/11/2018 | 1.2 | Refatoração do tópico 3, criação do 4.1.1 até 4.1.3 | Lucas Andrade |

## Sumário

1. [Introdução](#1-introdução)  
1.1. [Propósito](#11-propósito)  
1.2. [Escopo](#12-escopo)  
1.3. [Definições, acrônimos e abreviações](#13-definições-acrônimos-e-abreviações)  
1.4. [Referências](#14-referências)  
1.5. [Visão Geral](#15-visão-geral)  
2. [Produto](#2-produto)  
2.1. [Contexto](#21-contexto)  
2.2. [Instrução do problema](#22-instrução-do-problema)  
2.3. [Instrução de Posição do Produto](#23-instrução-de-posição-do-produto)  
3. [Descrições da parte interessada e do usuário](#3-descrições-da-parte-interessada-e-do-usuário)      
3.1. [Resumo da Parte Interessada](#31-resumo-da-parte-interessada)  
3.2. [Resumo do Usuário](#32-resumo-do-usuário)  
3.3. [Ambiente de usuário](#33-ambiente-de-usuário)  
3.4. [Perfis das Partes Interessadas e Usuários](#34-perfis-das-partes-interessadas-e-usuários)  
3.4.1. [Equipe de Desenvolvimento](#341-equipe-de-desenvolvimento)  
3.4.2. [Perfil do Cliente](#342-perfil-do-cliente)  
3.5. [Alternativas](#35-alternativas)
4. [Visão geral do produto](#4-visão-geral-do-produto)  
4.1. [Perspectiva do Produto](#41-perspectiva-do-produto)  
4.1.1 [Parte visual do produto](#411-parte-visual-do-produto)  
4.1.2 [Tela 1 Trocador de calor](412-tela-1-trocador-de-calor)  
4.1.3 [Tela 2 Simulação](413-tela-2-simulalção)  
4.2. [Dependências](#42-dependências)  
4.3. [Licenciamento e Instalação](#43-licenciamento-e-instalação)  
5. [Restrições](#5-restrições)  
5.1. [Restrições de Design](#51-restrições-de-design)  
5.2. [Restrições de Implementação](#52-restrições-de-implementação)  
5.3. [Restrições de Uso](#53-restrições-de-uso)  
6. [Faixas de qualidade](#6-faixas-de-qualidade)
7. [Requisitos funcionais](#7-requisitos-funcionais)  
7.1. [Requisitos de desempenho](#71-requisitos-de-desempenho) 
8. [Sobre a equipe](#8-sobre-a-equipe)  
8.1. [Membros](#81-membros)  
8.2. [Organização](#82-organização)   
8.2.1. [Metodologia Ágil](#821-metodologia-ágil)  
8.2.2. [Scrum](#822-scrum)  
9. [Referências](#9-referências)

# 1. Introdução


## 1.1. Propósito
<p align="justify">Este documento de visão tem como propósito detalhar diversos aspectos envolvidos no desenvolvimento da parte de software do projeto e construção de um trocador de calor para a disciplina de Projeto Integrador(PI). </p>

## 1.2. Escopo
<p align="justify">Este projeto tem como finalidade facilitar a visualização do usuário em relação à aspectos relacionados ao trocador de calor como a temperatura do líquido na entrada e na saída, simulações, históricos de temperatura, entre outros, por meio de uma aplicação desktop. </p>

## 1.3. Definições, acrônimos e abreviações
Algumas definições, acrônimos e abreviações são utilizadas neste projeto, como:
- FGA:  Faculdade do Gama - Campus da Universidade de Brasília localizado no Gama.
- PI:  Projeto Integrador
- UnB:  Universidade de Brasília

## 1.4. Referências
- [Documento de Visão do IBM Knowledge Center](https://www.ibm.com/support/knowledgecenter/pt-br/SSWMEQ_4.0.6/com.ibm.rational.rrm.help.doc/topics/r_vision_doc.html)
- [Projeto SIGS - Documento de Visão](https://github.com/fga-eps-mds/2017.1-SIGS/wiki/Documento-de-Vis%C3%A3o)
- [Projeto Merenda Mais - Documento de Visão](https://github.com/fga-eps-mds/2017.2-MerendaMais/wiki/Documento-de-Vis%C3%A3o)

## 1.5. Visão Geral
<p align="justify">Este documento visa descrever os detalhes sobre as características do software a ser implementado e suas técnicas para a execução do mesmo. O documento é divido em tópicos.</p>

# 2. Produto 
<p align="justify"></p>

## 2.1. Contexto
<p align="justify">Este projeto visa a construção de um trocador de calor para a disciplina de Projeto Integrador 1 (PI 1) da Universidade de Brasília - Campus Gama. A disciplina de Projeto Integrador 1 é obrigatória para todos os cursos do Campus Gama da Universidade de Brasília, sendo eles Engenharia Aeroespacial, Engenharia Automotiva, Engenharia de Energia, Engenharia de Software e Engenharia Eletrônica. A disciplina busca a integração entre os estudantes dessas engenharias em torno de um projeto que integre o conhecimento de todos esses futuros profissionais.     </p>
<p align="justify">Os estudantes da turma A da disciplina de PI 1 estão responsáveis pela construção de um Trocador de Calor com sistema de monitoramento de temperatura dele via software com dados capturados por sensores.
</p>

## 2.2. Instrução do problema<table>
  <tr><th> O problema de         </th><td>monitorar a transferência eficiente de calor de um meio pro outro do trocador</td></tr>
  <tr><th> afeta                 </th><td>professores e alunos da Universidade de Brasília</td></tr>
  <tr><th> cujo impacto é        </th><td>pouca informação sobre o processo de troca de calor entre os meios, sendo difícil saber a variação de temperatura alcançada</td></tr>
  <tr><th> uma boa solução seria </th><td>um sistema capaz de monitorar a variação de temperatura alcançada pelo trocador de calor, informando ao usuário se o trocador é eficiente ou não.</td></tr>
</table>


## 2.3. Instrução de Posição do Produto
<p align="justify"></p>

# 3. Descrições da parte interessada e do usuário

## 3.1. Resumo da Parte Interessada
<table>
  <tr>
    <th>Grupo</th>
    <th>Descrição</th>
    <th>Responsabilidade</th>
  </tr>
  <tr>
    <td>Equipe de Desenvolvimento</td>
    <td>Estudantes da disciplina de PI1, UnB-FGA</td>
    <td>Documentar, desenvolver, testar e implementar a aplicação</td>
  </tr>
  <tr>
    <td>Professor</td>
    <td>Professor da UnB-FGA, responsável pela turma de PI1</td>
    <td>Orientar e avaliar os trabalhos realizados pela equipe de PI1</td>
  </tr>
  <tr>
    <td>Cliente</td>
    <td>Utilizadores do produto</td>
    <td>Levantar os requisitos do software</td>
  </tr>
</table>

## 3.2. Resumo do Usuário  
<table>
  <tr>
    <th>Nome</th>
    <th>Descrição</th>
    <th>Parte Interessada</th>
  </tr>
  <tr>
    <td>Usufruidor</td>
    <td>Pessoas interessadas em utilizar o trocador de calor</td>
    <td>Cliente</td>
  </tr>
</table>

## 3.3. Ambiente de usuário  
<p align="justify">
O sistema será uma aplicação desktop que deve rodar nas principais plataformas, Windows, Linux e MacOs. Assim o ambiente do usuário é o mesmo de qualquer aplicação desktop.
</p>

## 3.4. Perfis das Partes Interessadas e Usuários
### 3.4.1. Equipe de Desenvolvimento
<table>
  <tr>
    <th>Representantes</th>
    <th>André Pinto, Marcos Tavares, Lucas Lopes, Henrique Martins, Lucas Andrade, Guilherme Siqueira, Gabriela</th>
  </tr>
  <tr>
    <td>Descrição</td>
    <td>Desenvolvedores</td>
  </tr>
  <tr>
    <td>Tipo</td>
    <td>Estudantes da FGA da disciplina de PI1</td>
  </tr>
  <tr>
    <td>Responsabilidade</td>
    <td>Desenvolvimento, documentação, implementação e Testes do software</td>
  </tr>
  <tr>
    <td>Critérios de Sucesso</td>
    <td>Concluir devidamente o software</td>
  </tr>
  <tr>
    <td>Envolvimento</td>
    <td>Alto</td>
  </tr>
  <tr>
    <td>Problemas/Comentários</td>
    <td>Inexperiência em relação às linguagens, metodologias e paradigmas que serão aplicadas ao projeto</td>
  </tr>
</table>

### 3.4.2. Perfil do Cliente
<table>
  <tr>
    <th>Representante(s):</th>
    <th>Usuários do trocador de calor</th>
  </tr>
  <tr>
    <td>Descrição:</td>
    <td>Pessoas que estão ou irão utilizar o trocador de calor</td>
  </tr>
  <tr>
    <td>Tipo:</td>
    <td>Usuário</td>
  </tr>
  <tr>
    <td>Responsabilidades:</td>
    <td>Prover opinião aos desenvolvedores do software</td>
  </tr>
  <tr>
    <td>Críterios de sucesso:</td>
    <td>Conseguir utilizar o software com facilidade</td>
  </tr>
  <tr>
    <td>Envolvimentos:</td>
    <td>Alto</td>
  </tr>
  <tr>
    <td>Comentarios:</td>
    <td>-</td>
  </tr>
</table>

## 3.5. Alternativas
<p align="justify">O trocador de calor será feito do zero, e por isso exige uma solução de software bem específica, para que o sistema consiga contemplar todos os requisitos solicitados pelo professor orientador. Sendo assim apesar de existir algumas soluções no mercado elas não conseguem atender com certa precisão todos os requisitos do sistema, algumas possuem menos funcionalidades do que o esperado, [examplo da na-tecnologia](https://www.natecnologia.com/cc-therm), e outros possuem muitas funcionalidades a mais do que o necessário, deixando a usabilidade do software confusa e complicada, [Hexact](http://refrigerationandairconditioning.danfoss.com.br/knowledge-center/software/hexact/#/). 

Além disso software de terceiros são pagos, o que agregaria um custo maior ao produto do Trocador de Calor como um todo. E também não é 100% garantido que eles conseguiriam integrar com o resto do trocador.
</p>

# 4. Visão geral do produto 
<p align="justify"></p>

## 4.1. Perspectiva do Produto
<p align="justify">
Esse sistema tem como objetivo informar na tela do computador a variação de temperatura que o Trocador de Calor alcançou no seu funcionamento. O sistema em questão consome os dados enviados pelos sensores eletrônicos que estão alocados no Trocador de Calor, esses dados são enviados dos sensores para um arduíno que se comunicará com o software. 
</p>
<p align="justify">
Este software possuirá informações sobre a temperatura enviada pelos sensores, um gráfico contendo a variação de temperatura pelo tempo e o histórico das temperaturas registradas pelos sensores.
</p>
<p align="justify">
O software foi implementado para melhor visualização destes dados coletados pelos sensores, podendo ser utilizados para analisar o funcionamento do Trocador de Calor por um período de tempo, e assim analisar se o produto é eficiente ou não.
</p>

### 4.1.1 Parte visual do produto
<p align="justify">
O software possui duas telas, a tela do com informações em tempo real do trocador de calor e uma segunda tela com um formulário que permite a simulação de uma troca de calor, com base nos cálculos fornecidos pela equipe de energia.
</p>

### 4.1.2 Tela 1 Trocador de calor
<p align="justify">
Na imagem abaixo podemos perceber ao lado direito uma imagem do trocador, com seus respectivos sensores, cada sensor é atualizado em tempo real (de acordo com as limitações do arduino) fornecendo assim as temperaturas do trocador para o usuário final. Ao lado esquerdo a aplicação possui um gráfico com os valores das temperaturas que foram "medidos" por cada sensor, assim é possível fornecer ao usuário um histórico do valores das temperaturas de cada sensor. Por fim temos alguns valores no canto inferior esquerdo (abaixo do gráfico), esses valores são os resultados dos cálculos de _"Queda de pressão no casco"_ e _"Desempenho térmico"_. Esses valores são calculados em tempo real a medida que novos valores são capturados pelos sensores.
</p>

![trocador_aba1](https://i.imgur.com/VwDCKaF.png)

### 4.1.3 Tela 2 Simulação
<p align="justify">
A tela de simulação conta com um formulário com todos os valores necessários para os cálculos que simulam o comportamento do nosso trocador de calor físico. Assim o usuário pode ter uma noção de qual vai ser o comportamento esperado antes de usar o trocador de fato. Veja na imagem 2 abaixo.
</p>

![trocador_aba2](https://i.imgur.com/9SYrt5V.png)

## 4.2. Dependências
- Computador com Windows, Linux ou MacOS;
- Possuir arduíno com comunicação USB com o computador;
- Possuir sensores dentro do Trocador de Calor para envio dos dados de temperatura.

## 4.3. Licenciamento e Instalação
<p align="justify">A licneça escolhida para esse software é a MIT, que é uma licença bem permissiva, que permite a utilização do nosso software por terceiros, para praticamente qualquer fim e sem muitas restrições. A equipe de software escolheu essa licença por dois motivos, primeiro: diversas tecnologias usadas na construção do software serem MIT, e segundo: caso um terceiro use o software e tenha qualquer tipo de problema os autores não podem ser responsabilizados por qualquer perda ou dano que o software tenha causado.</p>

# 5. Restrições

## 5.1. Restrições de Design
<p align="justify">A aplicação precisa ser atrativa aos usuários e ao mesmo tempo de fácil uso.</p>

## 5.2. Restrições de Implementação
<p align="justify">A aplicação será desenvolvida utilizando o framework Electron, utilizando HTML, CSS e JavaScript. O sistema deverá ser desenvolvido para funcionar junto a um trocador de calor feito pela equipe de PI, recebendo os dados de sensores para uso dentro do software.</p>

## 5.3. Restrições de Uso
<p align="justify">Para o uso do sistema é necessário que o usuário esteja com o computador se comunicando com o trocador de calor via USB.</p>

# 6. Faixas de qualidade 
<p align="justify"></p>

# 7. Requisitos Funcionais 
### 1. Mostrar imagem do trocador de calor 
<p align="justify">A aplicação deve permitir que o usuário visualize a imagem de um trocador de calor.</p>

### 2. Mostrar temperaturas dos 5 sensores na imagem do trocador de calor
<p align="justify">Na imagem do trocador de calor deve ser mostrado a posição dos 5 sensores e suas respectivas temperaturas ou valor do fluxo de água (são dois tipos de sensores).</p>

### 3. Possuir um campo para visualização do histórico de temperaturas
<p align="justify">A aplicação deve possuir um gráfico que armazene o histórico de temperaturas do trocador de calor.</p>

### 4. Mostrar status da troca de temperatura
<p align="justify">A aplicação deve permitir que o usuário visualize o status da troca de calor. Nesse status será indicado ao usuário se a troca está ocorrendo normalmente, caso a troca esteja fora do normal o usuário será alertado.</p>

### 5. Realizar simulações
<p align="justify">A aplicação deverá realizar simulações de troca de temperatura com base nas fórmulas disponibilizadas pela equipe de energia.</p>

### 6. Realizar atualizações
<p align="justify">A Aplicação deverá realizar atualizações da temperatura em um curto intervalo de tempo.</p>

### 7. Iniciar e pausar o trocador
<p align="justify">A aplicação deve ter dois botões, um Start e um Stop, para iniciar o sistema do trocador e para parar o mesmo.</p>

### 8. Mostrar o resultado do desempenho térmico e queda de pressão
O software deve mostrar o resultado do desempenho térmico e a queda de pressão em tempo real para o usuário.

### 9. O software deve exibir mensagens de erro
O software deve exibir mensagens de erro quando não conseguir se conectar com o arduíno, fornecendo um feedback minimente informativo para o usuário.

# 8. Sobre a equipe
<p align="justify"></p>

## 8.1. Membros
<p align="justify"></p>
 
 - Scrum Master :
   - O Scrum Master procura assegurar que a equipe respeite e siga os valores e as práticas do Scrum. Além disso, ele protege a equipe assegurando que ela não se comprometa excessivamente com relação àquilo que é capaz de realizar durante um Sprint.
 - Scrum Member (Desenvolvedor) : 
   - O Scrum Team é a equipe de desenvolvimento, formada pelos Scrum Members ou Desenvolvedores. Nela, não existe necessariamente uma divisão funcional através de papéis tradicionais, tais como programador, designer, analista de testes ou arquiteto. Todos no projeto trabalham juntos para completar o conjunto de trabalho com o qual se comprometeram conjuntamente para um Sprint.

| Nome | Papel |
|:--:|:--:|
| André Pinto | Scrum Master e Scrum Member (Desenvolvedor) |
| Gabriela Moraes | Scrum Member (Desenvolvedor) |
| Guilherme Siqueira | Scrum Member (Desenvolvedor) |
| Henrique Martins | Scrum Member (Desenvolvedor) |
| Marcos Gabriel | Scrum Member (Desenvolvedor) |
| Lucas Andrade | Scrum Master e Scrum Member (Desenvolvedor) |
| Lucas Lopes | Scrum Member (Desenvolvedor) |

## 8.2. Organização
<p align="justify">A equipe optou por se organizar com base nos princípios da metodologia Ágil e também usando alguns elementos do Scrum para ajudar na elaboração das atividades e nas definições dos prazos de entrega.</p>

### 8.2.1 Metodologia Ágil
Entre os princípios do Agile que a equipe buscou usar estão:
 - O software funcionando mais do que uma documentação completa e abrangente
   - O foco da equipe está mais voltado para o desenvolvimento do sistema, por esse motivo teremos pouca documentação, apenas o essencial.
 - A colaboração com e dos clientes mais do que as negociações de contratos
   - A equipe busca sempre validar as ideias e o trabalho com as principais partes interessadas (gerentes e professor). Após a entrega de um produto ou de uma ideia, o trabalho é validado pelas partes interessadas.
 - Cooperação diária entre pessoas que entendem do "negócio" e desenvolvedores
   - Não existe a necessidade de uma cooperação diária (todo dia, sete dias por semana), a cooperação entre gerentes e desenvolvedores acontece na segunda e quarta, durante a aula, terça e quinta (reunião presencial ou online) e aos domingos, para validação do trabalho feito ao longa da semana anterior.
 - Aceitar mudanças de requisitos, mesmo no fim do desenvolvimento
   - Ao validar o trabalho feito com os gestores e com o professor a equipe está aberta a mudanças dentro do escopo e dos prazos de entrega.
 - A maneira mais eficaz e eficiente de transmitir informações é por conversas frente a frente
   - A equipe realiza pelo menos duas reuniões presenciais ao longo da semana e algumas online devido ao tempo de duração da reunião (as vezes de 10 a 20 minutos).
 - Em intervalos regulares, o time reflete sobre como se tornar mais efetivo e, então, se ajustam e otimizam seu comportamento de acordo
   - A reunião de entrega (sprint review) é realizada aos domingos, e após apresentar e validar todo o trabalho feito o time procura buscar melhores no processo e no desenvolvimento do produto, qualquer sugestão é valida. Assim todos tem a liberdade de opinar e sugerir melhorias a respeito da organização da equipe como um todo.

### 8.2.2 Scrum
<p align="justify">Entre os elementos do scrum a equipe buscou usar:</p>

**Sprints**<p align="justify">Com sprints de uma semana e equipe consegue dividir melhor as atividades e também ter um feedback mais rápido após a entrega de alguma documentação ou funcionalidade do software.</p>

**Daily**<p align="justify">A equipe não realiza reuniões diárias todos os 7 dias por semana, os encontros acontecem segunda e quarta de forma pressencial no horário da aula e terça e quinta online (via hangout's). Durante uma daily cada membro da equipe fala o que fez desde o último encontro, o que vai fazer até o próximo encontro e quais as dificuldades que teve durante suas atividades. Isso ajuda o Scrum Master a resolver problemas dentro da equipe, e/ou ajudar que enfrente alguma dificuldade técnica.</p>

**Sprint Planning** <p align="justify"> Todo domingo acontece o Sprint Planning da equipe, no qual as atividades são discutidades e dividades entre os desenvolvedores e o Scrum Master. Ao final do encontro cada membro da equipe sabe qual é a sua responsabilidade ao longo da próxima sprint.</p>

**Sprint Review**:<p align="justify">Também aos domingos acontece o Sprint Review, nesse encontro cada membro da equipe mostra o seu trabalho, que é revisado por todos os demais membros, que devem elogiar, criticar e ,caso seja necessário, sugerir melhorias no que foi entregue. Ao final desse encontro todos os membros da equipe receberam um feedback construtivo a respeido de suas atividades da Sprint.</p>

**Papéis**<p align="justify">Cada membro do time possui um papel (não necessáriamente único), cada papel possui suas responsabilidades e de acordo com a necessidade da sprint, papéis iguais podem ter responsabilidades diferentes. </p>

# 9. Referências

[Udacity - Metodologia Agile](https://br.udacity.com/blog/post/metodologia-scrum-agile)

[DesenvolvimentoAgil](https://www.desenvolvimentoagil.com.br/scrum/)

[Sobre a licença MIT - wikipédia](https://pt.wikipedia.org/wiki/Licen%C3%A7a_MIT)

[Sobre a licença MIT - Diego Brocanelli](http://www.diegobrocanelli.com.br/open-source/a-licenca-mit/)
