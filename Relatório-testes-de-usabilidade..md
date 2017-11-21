 # Relatório do teste de usabilidade do sistema ConFisio
#  Acadêmicos: Laiser Mello, Evandro Fensterseifer

# Objetivo:
Os testes de usabilidade são importantes para que possamos avaliar a interface do sistema como um todo a partir do momento que submetemos o mesmo para análise por pessoas que não participaram do desenvolvimento da interface do software.
# Tarefas:
O sistema foi desenvolvido sob encomenda para uma fisioterapeuta, que trabalha realizando atendimentos de pessoas que sofrem de distúrbios do sono. Hoje ela não tem nenhum tipo de sistema para cadastrar seus pacientes bem como controlar a as consultas realizadas e possíveis retornos.
O sistema ainda se encontra em fase de desenvolvimento por isso basicamente orientamos os usuários a utilizar as seguintes funcionalidades:
•	Cadastro de pacientes:
•	Doenças:
•	Aparelhos:
•	Atendimentos:
 A parte de agendamento de retorno e consulta serão realizados no sistema com a integração da API do Google Calendar, mas essa funcionalidade ainda está em desenvolvimento.

# Usuários:
Anthony Tailer, Michele Giane, Debora Moreira da Silva, Marcelo Menezes

# Feedback
### Usuário: Anthony Tailer
# Cadastro de Pacientes:
•	“É bem intuitivo, porém o botão de cadastrar está sendo cortado pelo rodapé“ 
### Solução: Percebemos que em dispositivos com telas pequenas o botão gravar fica atrás do rodapé da página, iremos corrigir esse problema.
•	“E ao clicar em guardar sem preencher nenhum campo está dando erro no servidor e, deveria receber erros no formulário. ”
### Solução: Será implementado uma validação dos campos preenchidos para corrigir o problema.

# Consultar Pacientes: 
•	“A interface é intuitiva, porém quando pesquisado por algo que não existe nenhum feedback é informado ao usuário. ”
### Solução: Estamos desenvolvendo mensagens de alerta e confirmação para corrigir esse problema. 
•	“Ao pesquisar por um usuário existente ele poderia exibir somente o usuário pesquisado no campo. ”
### Solução: Estamos implementando o uso dinâmico de tabelas para mostrar resultados. 
# Novo Atendimento: 

•	“Da mesma forma ao clicar em Salvar sem preencher os dados a aplicação deu um erro no servidor. ”
### Solução: Será implementado uma validação dos campos preenchidos para corrigir o problema.

# Feedback
### Usuário: Michele Giane

•	“O sistema funciona de acordo com sua descrição, a interface se mostrou leve e bem acessível de utilizar. ”

Feedback
### Usuário: Debora Moreira da Silva

•	“Foi testado a parte de cadastro de paciente e doenças e também de consultas, o sistema está bem acessível para a utilização. ”



# Feedback
### Usuário: Marcelo Menezes
# Cadastro de Pacientes:
•	“As máscaras de data, CPF, telefone não estão aparecendo, fazendo com que de erro ao cadastrar, possivelmente deveria retornar que os dados estão incorretos, mas apenas aparece um erro. ” 
### Solução: Percebemos que no navegador Mozilla Firefox as máscaras implementadas não funcionam, nos demais navegadores funcionam normalmente, iremos corrigir o problema.

# Editar Cadastro de Pacientes:
•	“Novamente as máscaras, (data, peso e altura), erro ao salvar um cadastro, na parte de data pode ser utilizado um "datepicker". “
###  Solução: Percebemos que no navegador Mozilla Firefox as máscaras implementadas não funcionam, nos demais navegadores funcionam normalmente, iremos corrigir o problema.

# Navbar:
•	“Poderia ter um menu cadastros e dentro ter Doenças, pacientes, aparelhos. ”
###  Solução: Iremos avaliar qual a melhor opção com a pessoa que solicitou o sistema.

# Cadastro de doenças e aparelhos:
•	“Tela cadastro de doenças, tela cadastro aparelho - não retornou que o cadastro foi efetuado com sucesso. ”
### Solução: Estamos desenvolvendo mensagens de alerta e confirmação para corrigir esse problema. 

# Correções:
Como o sistema ainda encontra-se em fase de desenvolvimento não tivemos tempo hábil para corrigir todas as falhas encontradas nos testes, mas estamos trabalhando para que todas sejam sanadas.
