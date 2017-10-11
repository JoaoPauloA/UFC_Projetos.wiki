## Inscrever-se em um projeto -COP01
* **Operação**: RealizarInscrição(int:Matria, String nome, String semestre);
* **Referencia**: Inscrever-se em Projeto;
* **Pré-condições**: período de inscrição disponível, aluno apto a realizar inscrição e quantidade de vagas suficientes.
* **Pós-condições**: 
1. Associou-se bolsa disponível;
2. Associou-se o aluno com a vaga disponível no corrente projeto;
3. Reduziu-se a quantidade de vagas disponíveis para inscrição do corrente projeto.

## Seleção por Avaliação -COP02
* **Operação**: RegistrarSelecionadosEtapa2(int:Matria, String nome, Double nota);
* **Referencia**: seleção de Alunos;
* **Pré-condições**: aluno aprovado na etapa de avaliação e apto para a próxima etapa.
* **Pós-condições**: 
1. Alunos avaliados por meio de método escolhido pelo professor;
2. Selecionou-se os alunos aprovados no método de seleção;
3. Associou-se os alunos aprovados com a etapa seguinte
4. Reduziu-se a quantidade concorrentes ao projeto.