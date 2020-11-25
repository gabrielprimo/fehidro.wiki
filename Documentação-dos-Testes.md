## Teste 1: Funcional - Web - Geração de relatório por SubPDC

Objetivo: Verificar se a consulta do relatório por SubPDC está funcionando corretamente, como também se o texto está de acordo com o esperado.

Pré-Condição: Usuário deve estar logado e devem existir algumas avaliações cadastradas.

Procedimento: 
1. Informar login e senha e clicar no botão “Login”.
2. Clicar no botão “Relatório”.
3. Clicar no botão “Relatório por SubPDC”.
4. Clicar e selecionar o SubPDC que deseja verificar.
5. Clicar no botão “Relatório”.

Resultado Esperado:
1. O sistema deverá abrir a tela de Deliberações.
2. O sistema deverá mostrar na tela os botões “Relatório por SubPDC” e “Relatório Final”.
3. O sistema deverá mostrar o campo de SubPDC.
4. O sistema deverá mostrar as opções de SUBPDC que está disponível para selecionar.
5. O sistema deverá gerar o relatório por SubPDC e checar os textos dos nomes das propostas de acordo com o esperado.


## Teste 2: Funcional - Web - Geração de relatório final

Objetivo: Verificar se a consulta do relatório final está funcionando corretamente, como também se o texto está de acordo com o esperado.

Pré-Condição: Usuário deve estar logado e devem existir algumas avaliações cadastradas.

Procedimento: 
1. Informar login e senha e clicar no botão “Login”.
2. Clicar no botão “Relatório”.
3. Clicar no botão “Relatório Final”.

Resultado Esperado:
6. O sistema deverá abrir a tela de Deliberações.
7. O sistema deverá mostrar na tela os botões “Relatório por SubPDC” e “Relatório Final”.
8. O sistema deverá gerar o relatório final e checar os textos dos nomes das propostas de acordo com o esperado.

 
## Teste 3: Unitário - Web - Soma das pontuações

Objetivo: Verificar se o método “getSoma()” da classe ItemRelatorio (package fehidro.control) está funcionando corretamente. Esse método realiza a soma das pontuações das avaliações.

Pré-Condição: Usuário deve estar logado.

Procedimento: 
1. Foi criada uma proposta chamada de “Teste”.
2. Foram criadas 2 avaliações chamadas respectivamente de “a” e “a2”.
3. Informamos as pontuações para as respectivas avaliações.
4. Informamos manualmente no método “assertEquals()” a pontuação que deveria ser gerada comparando com a pontuação que deverá ser gerada pelo método “getSoma()”.

Resultado Esperado:
1. Proposta gerada com o nome “Teste”.
2. Avaliações “a” e “a2” criadas.
3. Avaliação “a” com pontuação 5 e avaliação “a2” com pontuação 20.
4. Soma das notas no método “getSoma()” efetuada com sucesso, gerando o resultado de 25 como o esperado.

*Imagem em anexo na pasta "Documentação dos Testes (Imagens)"

## Teste 4: Unitário - Web - Situação das propostas (classificadas ou desclassificadas)

Objetivo: Verificar se o método “getStringDesclassificado()” da classe ItemRelatorio (package fehidro.control) está funcionando corretamente. Esse método verifica se a proposta está classificada ou não, a partir de sua pontuação. Se a pontuação for menor do que 120, a proposta é considerada desclassificada.

Pré-Condição: Usuário deve estar logado.

Procedimento: 
1. Foi criada uma proposta chamada de “Teste”.
2. Foram criadas 1 avaliação chamada de “a”.
3. Informamos a pontuação para a avaliação “a”.
4. Informamos manualmente no método “assertEquals” a palavra que deveria ser gerada comparando com a palavra que deverá ser gerada pela método “getStringDesclassificado()”.

Resultado Esperado:
1. Proposta gerada com o nome “Teste”.
2. Avaliações “a” criada.
3. Avaliação “a” com pontuação 121.
4. Método “getStringDesclassificado()” efetuado com sucesso, gerando o resultado “Classificado” como o esperado. 

*Imagem em anexo na pasta "Documentação dos Testes (Imagens)"

## Teste 5: Widget – Mobile – Renderização de textos na tela

Objetivo: Verificar se a tela "Avaliação detalhe" foi renderizada corretamente, buscando os textos específicos para esta função.

Pré-Condição: Usuário deve estar logado.

Procedimento: 
1. Foi criada uma classe chamada de “widget_test.dart”.
2. Foram usados os comandos “expect”, “find.text”, findOneWidget”, que tornam possível buscar textos e verificar se o resultado é o esperado.
3. Os textos verificados foram: “Nome do projeto”, “Nome da Instituição”, Nome do Avaliador”, “Email”, “Pontuação nota”, “Desclassificável”, “Nota título” e “Subcritério título”.

Resultado Esperado:
1. O teste iniciará a busca dos textos desejados na tela para conferir se foram renderizados corretamente.
2. Os textos desejados são: “Nome do projeto”, “Nome da Instituição”, Nome do Avaliador”, “Email”, “Pontuação nota”, “Desclassificável”, “Nota título” e “Subcritério título”.
3. Após verificação, se todos os textos esperados forem localizados e renderizados com sucesso, o Flutter irá mostrar um ícone verde e informar que o teste foi concluído com sucesso. 

*Imagem em anexo na pasta "Documentação dos Testes (Imagens)"

## Teste 6: Widget – Mobile – Renderização de ícone na tela

Objetivo: Verificar se a tela "Avaliação detalhe" foi renderizada corretamente, buscando o ícone “voltar” (seta para a esquerda).

Pré-Condição: Usuário deve estar logado.

Procedimento: 
1. Foi criada uma classe chamada de “widget_test.dart”.
2. Foi usado o comando “find.byIcon”, que torna possível buscar ícones na tela e verificar se eles estão sendo renderizados corretamente.
3. O ícone verificado foi o: “arrow_back” (seta para a esquerda).

Resultado Esperado:
1. O teste iniciará a busca do ícone desejado na tela para conferir se foi renderizado corretamente.
2. O ícone desejado é o: “arrow_back”.
3. Após verificação, se o ícone for localizado e renderizado com sucesso, o Flutter irá mostrar um ícone verde e informar que o teste foi concluído com sucesso. 


## Teste 7: Widget – Mobile – Função dos gestos na tela

Objetivo: Verificar se as funções de gestos desejadas na aplicação estão funcionando corretamente.

Pré-Condição: Usuário deve estar logado.

Procedimento: 
1. Foi criada uma classe chamada de “widget_test.dart”.
2. Foi selecionado o ícone PDF para ser usado como teste.
3. Foram** usados os comandos “tap”, que tornam possível testar gestos como: aperto de um ícone, um click comum, apertar e segurar e 2 apertos rápidos.

Resultado Esperado:
1. O teste iniciará localizando o ícone PDF.
2. O comando “tap” começará a testar as funções de gesto no botão PDF. 
3. Os gestos a serem testados são: aperto de um ícone, um click comum, apertar e segurar e 2 apertos rápidos.
4. Após verificação, se todos os gestos forem executados corretamente, o Flutter irá mostrar um ícone verde e informar que o teste foi concluído com sucesso. 


## Teste 8: Widget – Mobile – Busca de uma Key

Objetivo: Teste para encontrar uma key (ID) específica no código.

Pré-Condição: Usuário deve estar logado.

Procedimento: 
1. Foi criada uma classe chamada de “widget_test.dart”.
2. Foi utilizado o comando "float action button" que possibilita criar uma variável que neste caso possui o nome "float" que foi vinculada a uma Key e a um botão.
3. Foi utilizado o comando: "find.byKey", que possibilita buscar uma Key especifica no código e verificar se o resultado é o esperado.

Resultado Esperado:
1. O teste iniciará a busca da key desejada no código.
2. A Key desejada é o botão de nome “float”.
3. Após verificação, se a key vinculada ao botão for localizada com sucesso, o Flutter irá mostrar um ícone verde e informar que o teste foi concluído com sucesso. 
