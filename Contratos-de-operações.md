## COP001 - Cadastrar Usuario
* <strong>Operação:</strong> Cadastrar_Usuario(usuario:Usuario)
* <strong>Referencias cruzadas:</strong> CDU Cadastro de usuario
* <strong>Pre-condição</strong>: Existe um cadastro em andamento
* <strong>Pos-condições</strong>:
   - criou-se uma instancia i de usuario.
   - associou-se um usuario i ao sistema. 

## COP002 - Cadastrar Projeto
* <strong>Operação:</strong> Cadastrar_Projeto(professor:Usuario,projeto:Projeto,programa:Programa)
* <strong>Referencias cruzadas:</strong> CDU Cadastro de projeto
* <strong>Pre-condição</strong>: Usuario com perfil de professor autenticado no sistema e com limite de projetos disponivel.
* <strong>Pos-condições</strong>:
   - criou-se uma instancia i de projeto com professor e programa.
   - Associou-se professor com projeto.
   - Associou-se projeto com programa.
  
## COP003 - Inscrever-se em projeto
* <strong>Operação:</strong> Inscrever_se_projeto(aluno:Usuario,projeto:Projeto)
* <strong>Referencias cruzadas:</strong> CDU Inscreve em projeto
* <strong>Pre-condição</strong>: Usuario com perfil de aluno autenticado no sistema e com limite de bolsas disponivel.
* <strong>Pos-condições</strong>:
   - criou-se uma instancia i de aluno com projeto.
   - associou-se um aluno i a  um projeto.
   - removeu-se quantidade de projetos que o aluno pode ter. 