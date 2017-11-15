## Inscrever-se em um projeto - COP01
* **Operação**: RealizarInscrição(int:Matricula, String nome, String semestre);
* **Referencia**: Inscrever-se em Projeto COP01;
* **Pré-condições**: período de inscrição disponível, aluno apto a realizar inscrição e quantidade de vagas suficientes.
* **Pós-condições**: 
1. criou-se instancia de aluno com projeto;
2. Associou-se bolsa disponível;
3. Reduziu-se a quantidade de vagas disponíveis para inscrição do corrente projeto.

## Seleção por Avaliação - COP02
* **Operação**: RegistrarSelecionadosEtapa2(int:Matricula, String nome, Double nota);
* **Referencia**: seleção de Alunos COP02;
* **Pré-condições**: aluno aprovado na etapa de avaliação e apto para a próxima etapa.
* **Pós-condições**: 
1. Alunos avaliados por meio de método escolhido pelo professor;
2. Selecionou-se os alunos aprovados no método de seleção;
3. Associou-se os alunos aprovados com a etapa seguinte
4. Reduziu-se a quantidade concorrentes ao projeto.