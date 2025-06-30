## [UC-001] Navegar lista de pokemon

### Atores
- Usuário

### Pré-condições
- Sistemas carredado com dados dos pokémons [RF-007]

### Fluxo principal
1. O usuário acessa a página inicial da Pokédex
2. O sistema carrega os primeiros 20 Pokémon [RF-001]
  * Ordenados por número da Pokedéx
  * Exibindo Imagem, nome e número
3. O sistema exibe controles de paginação [RF-002]
  * Botão "Anterior" (desabilitado na 1a página)
  * Botão "Próximo" (habiltado se houber mais itens)
  * Indicador visual "página X de Y"
4. O usuário clica em "Próximo"
5. O sistema carrega os próximos 20 pokémon
6. O caso se repete até a última página

### Fluxos Alternativos

## [UC-002] Buscar Pokémon

### Atores
- Usuário

### Pré-condições
- Dados dos Pokémons Carregados [RF-007]

### Fluxo Principal
1. O usuário acessa a barra de busca no cabeçalho
2. O sistema exibe placeholder "Buscar por nome ou nº (1-151)"
3. O usuário digita um termo (ex: "char" ou "25") e pressiona Enter
4. o sistema processa a busca [RF-004] [RF-005]
  * Se o termo for numérico (1-151):
    - Mostra o pokemón com o número correspondente
  * Se o termo for textual:
    - Filtra Pokémons cujo nomes contenham o termo (case-insensitive)
5. O sistema exibe os resultados em uma lista paginada:
  * Máximo de 20 itens por página
  * Exibindo imagem, nome e número
6. O usuário seleciona um Pokemon da lista
7. O sistema redireciona para a página de detalhes [RF-006]

### Fluxos Alternativos

#### [FA-001] Nenhum resultado encontrado
5. Se a busca não retornar correspondências:
  * Exibe mensagem: "Nenhum Pokemón encontrado para xyz"

## [UC-003] Ver detalhes de Pokémon

### Atores
- Usuário

### Pré-condições
- Dados dos Pokémons Carregados [RF-007]

### Fluxo Principal
1. O usuário acessa um pokémon por:
  - Listagem principal [UC-001]
  - Resultados de Busca [UC-002]
  - Link direto, ex `/pokemon/25`
2. O sistema carrega a página de detalhes [RF-006] com:
  - Cabeçalho:
    * Nome
    * Número formatado, ex: #025
    * Ícones de tipo
  - Corpo:
    * Imagem
    * Tabela de status base:
       - HP
       - Ataque
       - Defesa
       - Especial
       - Velocidade
    * Tabela de fraquesas/resistencias
3. Para usuários autenticados [RF-012]
   - Botão "Capturar/Liberar"
   - Ícone de capturado, se aplicável

### Fluxos Alternativos

#### [FA-001] Pokémon não encontrado

1. Se o ID for inválido (ex: 152):
  - Exibe página 404 personalizada

## [UC-004] Cadastrar Conta

### Atores
- Usuário não autenticado

### Pré-condições

### Fluxo Principal
1. O usuário acessa a opção "Criar conta" na página de login
2. O sistema exibe formulário com campos:
  * E-mail (validação em tempo
  * Nome de usuário (3-20 caracteres)
  * Senha (mínimo 8 caracteres)
  * Confirmação de senha
3. O usuário preenche os campos e submete o formulário
4. O sistema valida [RF-008]:
  * E-mail único e formatado corretamente
  * Nome de usuário disponível
5. O sistema:
  * Criptografa senha com bcrypt [RNF-001]
  * Armazena dados no banco
6. O sistema redireciona para página de login com mensagem: "Conta criada! Faça login para continuar"

### Fluxos Alternativos

#### [FA-001] Campos Inválidos
4. Se validação falhar:
  * Exibe erros específicos abaixo dos campos
  * Mantém dados preenchidos (exceto senhas)

#### [FA-002] E-mail/nome já cadastrado
4. Se e-mail ou nome existirem:
  * Exibe mensagem: "E-mail/nome já está em uso"

## [UC-005] Fazer Login

### Atores
- Usuário não autenticado (com conta cadastrada)

### Pré-condições
- Conta previamente cadastrada [UC-004]

### Fluxo Principal
1. O usuário acessa a página de login
2. O sistema exibe formulário com campos:
  * E-mail/Nome de usuário
  * Senha
  * Checkbox "Manter conectado" (opcional)
3. O usuário preenche os campos e submete o formulário
4. O sistema verifica [RF-009]:
  * Existência da conta
  * Correspondência da senha (via bcrypt)
5. O sistema:
  * Cria sessão
  * Armazena token na sessão
  * Registra horário do login
6. Redireciona para a página inicial com mensagem: "Bem-vindo(a) de volta, <username>!"

### Fluxos Alternativos

#### FA-01: Credenciais inválidas
5. Se falhar na validação:
  * Exibe imagem genérica: "E-mail/senha incorretos"

## [UC-006] Gerenciar Perfil

### Atores
- Usuário autenticado

### Pré-Condições
- Usuário logado [UC-005]

### Fluxo Principal
1. O usuário acessa "Meu Perfil" no menu
2. O sistema exibe:
  * Seção de Informações
    - Nome de Usuário
    - E-mail
    - Data de cadastro
  * Controles
    - Botão "Editar Perfil"
    - Botão "Alterar Senha"
    - Botão "Excluir Conta" 
3. O usuário seleciona "Editar Perfil"
4. O sistema exibe formulário editável com: 
  * Campo para novo nome de usuário
  * Campo para novo e-mail
5. O usuário faz as alterações e confirma
6. O sistema valida [RF-010]:
  * Nome de Usuário único
  * E-mail válido e único (se alterado)
7. O sistema:
  * Atualiza os dados
  * Retorna mensagem: "Perfil atualizado com sucesso!"

### Fluxos Alternativos

#### FA-01: Campos inválidos
7. Se a validação falhar:
  * Exibe erro sob o campo
  * Mantém dados válidos preenchidos

## [UC-007] Excluir Conta

### Atores
- Usuário autenticado

### Pré-condições
- Usuário logado [UC-005]
- Sem transações pendentes

### Fluxo Principal
1. O usuário acessa "Configurações" > "Excluir Conta"
2. O sistema exige confirmação de senha.
3. O sistema valida [RF-011]:
  * Senha correta
4. O sistema:
  * Remove dados pessoais
  * Redireciona para página inicial com mensagem: "Sua conta foi excluída permanentemente"

### Fluxos Alternativos

## [UC-008] Marcar Pokémon como capturado

### Atores
- Usuário autenticado

### Pré-condições
- Usuário logado [UC-005]
- Pokémon existente na base (1-151) [RF-003]

### Fluxo Principal
1. O usuário acessa a página de um pokemón [UC-003]
2. 

## [UC-009] Consultar Histórico de Capturas

## [UC-010] Carregar dados iniciais 

## [UC-012] Adaptar Interface