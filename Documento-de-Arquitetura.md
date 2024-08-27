#  1.Introdução
## 1.1 Finalidade
Este documento possui como finalidade a elucidação das questões relacionadas à implementação arquitetural do projeto Posse das Chaves, desenvolvido nas disciplinas de análise e projeto de sistemas, que possui como cliente principal a diretoria do Instituto Federal Campus angical.
## 1.2 Escopo
Este artefato documenta assuntos relacionados a visões de casos de uso e de lógica do projeto.
# 2. Visão dos Casos de Uso
![Diagrama sem nome drawio (1)](https://github.com/Micaely0/controle-chaves-2024-1/assets/163913594/10a7df18-d355-4f6d-a1f8-42d1ee3f98b5)

## 2.1 Atores de Casos de Uso
|Ator| Descrição|
|----|----------|
|Usuário| É o perfil comum de acesso ao sistema: alunos, terceirizados.|
|Servidor|Docentes e técnicos administrativos|
|Vigilante|perfil responsável por gerenciar posse das chaves.|
# 2.2 Descrições de Casos de Uso
|Caso de uso|Descrição|
|-----------|---------|
|Solicitar a posse da chave|Fazer a solicitação acessando o sistema ou presencial. |
|Cadastrar posse das chave| Cadastrar a entrega da chave para o usuário.|
|Consultar posse da chave|Verificar com quem está a chave e saber se ela está disponível.|
|Manter chave|Permite cadastrar, deletar, atualizar. |
|Retirar posse das chave|Cadastrar a devolução da chave informando data e hora.|
|Transferir posse das chave|Transferir a posse da chave para outra pessoa. |
|Autorizar posse da chave|Liberar o acesso da posse da chave |
#3. Visão lógica
## 3.1 Classes
![Cópia do Diagrama sem nome drawio (1)](https://github.com/user-attachments/assets/459dd361-aef0-492b-bb8b-18d3fada869f)
## 3.2 Colaboração entre Classes
O objetivo deste tópico é apresentar as principais colaborações entre as classes para executar suas funções dentro do sistema.
### 3.2.1 Cartão CRC
![Captura de tela de 2024-08-26 16-38-58](https://github.com/user-attachments/assets/3aeff3b8-ef37-4663-8627-928f41b407eb)
### 3.2.2 Lógica das Responsabilidades
**Classe**:Posse 
**Responsabilidades**: cadastrar() - Cadastrar a posse de uma chave para um usuário.
- Verificar se o usuário(matrícula) existe.
- Criar objeto usuário.
- Verificar se a chave(código) existe.
- Criar objeto chave.
- Verificar se a chave está disponível.
- Verificar se o usuário tem autorização.
- Validar usuário com senha.
- Add data de entrega da chave.
- Mudar a chave para indisponível.

**Responsabilidades**: devolver() - Retirar a posse da chave de um usuário.
- Verificar se a chave(código) existe.
- Add data de devolução da chave.
- Mudar a chave para disponível.

**Responsabilidade**: Pesquisar() - Pesquisar aposse da chave.
- Se uma chave for informada,Verificar se a chave existe
- Exibir os dados do Usuário que está com a chave.
- Caso contrário, se um usuário for informado, verificar se esse usuário existe
- Exibir os dados da chave que está de posse de usuário.

**Responsabilidade**: emAberto() - Listar todas as chaves não devolvidas.
- Filtrar as posses que não tem data de devolução registradas.
- Retornaras as posses que estão em aberto. 

**Responsabilidade**: Notificação() - Gerar uma notificação para todos os usuários que não devolveram a chave.
- Verificar as datas de devolução que já acabaram o prazo, e enviar uma notificação como lembrete.

**Responsabilidade**: Transferir a posse de uma chave para outro usuário.
- Verificar com quem está a posse.
- Verificar quem vai está precisando da chave.
- fazer a transferência de posse.