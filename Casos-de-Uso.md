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

## [UC-005] Fazer Login

## [UC-006] Gerenciar Perfil

## [UC-007] Excluir Conta

## [UC-008] Marcar Pokémon como capturado

## [UC-009] Consultar Histórico de Capturas

## [UC-010] Carregar dados iniciais 

## [UC-011] Aplicar segurança

## [UC-012] Adaptar Interface

## [UC-013] Fornecer feedback visual