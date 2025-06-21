## Requisitos Funcionais

### [RF-001] O sistema deve exibir 20 pokémon por página
O sistema deve exibir uma lista paginada de Pokémon, limitando a 20 registros por página, com controle de de navegação.

### [RF-002] Deve implementar paginação para navegar entre as páginas
O sistema deve permitor a navegação entre páginas de Pokémon por meio de controlos de paginação, garantido uma experiência fluída ao acessar os registros além dos 20 iniciais.

### [RF-003] Deve carregar apenas pokémon da primeira geração (1-151)
O sistema deve restringir a exibição e buscas exclusivamente aos 151 Pokémons da primeira geração (Kanto), garantindo a conformidade com o escopo do projeto.

### [RF-004] O sistema deve permitir busca por nome (completo ou parcial)
O sistema deve permitir que usuários busquem Pokémon digitando parte ou todo o nome, retornando resultados após pressionarem a tecla "Enter" ou no botão de Busca.
 
### [RF-005] O sistema deve permitir busca pelo número da pokédex
O sistema deve permitir a busca direta de Pokémon pelo seu número de identificação na Pokédex Nacional (1-151 para a primeira geração), tanto através de um campo dedicado quanto integrado à busca geral.

### [RF-006] Deve exibir página dedicada para cada Pokémon
O sistema deve fornecer uma página exclusiva para cada Pokémon da primeira geração (1-151), apresentando todas as informações relevantes de forma organizada e visualmente atraente.

As informações a serem mostradas são:
- Nome
- Tipo
- Status base:
  - Hp
  - Ataque
  - Defesa
  - Especial
  - Agilidade
- Fraquesas
- Resistências

### [RF-007] Os dados devem ser carregados via seed no banco de dados
O sistema deve carregar automaticamente os dados dos 151 Pokémon da primeira geração no banco de dados durante a inicialização do ambiente, garantindo consistência e disponibilidade imediata das informações.

### [RF-008] Cadastro de usuário
O sistema deve permitir que novos usuários criem contas fornecendo informações básicas, com validações robustas para garantir a segurança e qualidade dos dados.

Os campos necessários para o cadastro de uma conta devem ser:
- Email (formato válido e único)
- Nome de Usuário (3-20 caracteres, único)
- Senha (mínimo 8 caracteres, com complexidade)
- Confirmação de Senha (match com senha)

### [RF-009] Login/Logout seguro
O sistema deve autenticar usuários de forma segura, gerenciar sessões adequadamente e permitir logout com destruição de credenciais.

### [RF-010] Edição de conta
O sistema deve permitir que usuários autenticados atualizem suas informações de perfil de forma segura e intuitiva.

Os campos editáveis serão:
- Nome de usuário
- Email
- Senha (Com confirmação da senha anterior)

### [RF-011] Exclusão de conta
O sistema deve permitir que usuários autenticados deletem permanentemente suas contas, com confirmação rigorosa e limpeza completa de dados pessoais.

### [RF-012] Usuários autenticadaos podem marcar pokémons como capturados
Usuários autenticados podem gerenciar uma lista pessoal de Pokémon capturados, com armazenamento seguro e sincronização em tempo real.

### [RF-013] Deve manter histórico dos pokemons capturados por usuário 
O sistema deve armazenar e exibir um registro completo e imutável de todas as capturas realizadas pelo usuário, incluindo metadados relevantes para análise e gamificação.

### [RF-014] Deve exibir visual diferenciado para pokémons capturados
O sistema deve aplicar indicadores visuais claros em todos os componentes que exibem Pokémon, permitindo que usuários identifiquem imediatamente quais criaturas já foram capturadas.

## Requisitos Não-Funcionais

### [RNF-001] Senhas devem ser armazenadas com hash
O sistema deve garantir que todas as senhas sejam armazenadas de forma irreversível utilizando algoritmos de hash modernos, seguindo as melhores práticas de segurança.

### [RNF-002] Interface responsiva (mobile/desktop)
O sistema deve adaptar-se perfeitamente a diferentes tamanhos de tela (de 320px a 4K), garantindo usabilidade consistente em smartphones, tablets e desktops.

Os breakpoints utilizados serão:
- Mobile: <768px
- Tablet: 768-1024px
- Desktop: >1024px

### [RNF-003] Feedback visual para ações
O sistema deve fornecer respostas visuais imediatas e acessíveis para todas as interações do usuário, seguindo princípios de UX e acessibilidade.

### [RNF-004] Código deve seguir padrões ESLint
O projeto deve manter consistência no código-fonte através de regras ESLint configuradas, aplicando boas práticas para JavaScript e o framework Express.