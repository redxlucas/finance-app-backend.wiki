# 📈 Requisitos Funcionais
### RF001 - O sistema deve permitir que o usuário possa cadastrar, visualizar, apagar e editar seus gastos.
O usuário poderá inserir informações sobre seus gastos, como valor, data, categoria e descrição. Também poderá visualizar uma lista detalhada de todos os gastos registrados, editá-los quando necessário e removê-los caso não sejam mais relevantes.

### RF002 - O sistema deve permitir que o usuário registre despesas fixas.
O usuário poderá cadastrar despesas fixas, como aluguel, assinaturas de serviços, contas de água e luz. O sistema possibilitará a visualização de previsões de pagamento, ajudando no planejamento financeiro.

### RF003 - O sistema deve permitir que o usuário possa filtrar seus gastos por um período de tempo e visualizar gráficos dinâmicos.
O usuário poderá aplicar filtros para visualizar seus gastos em um intervalo de tempo específico (diário, semanal, mensal, anual ou personalizado). O sistema gerará gráficos dinâmicos para ajudar na análise visual dos gastos.

### RF004 - O sistema deve permitir que o usuário possa criar metas personalizadas.
O usuário poderá estabelecer metas financeiras com base em categorias de gastos, definir valores limites e prazos para alcançar suas metas. O sistema fornecerá um acompanhamento do progresso em relação às metas estabelecidas.

### RF005 - O sistema deve permitir que o usuário categorize seus gastos para facilitar a análise financeira.
O usuário poderá associar cada gasto a uma categoria predefinida (exemplo: alimentação, transporte, lazer, moradia) ou criar categorias personalizadas. O sistema permitirá a visualização de relatórios financeiros baseados nessas categorias.

### RF006 - O sistema deve permitir que o usuário configure alertas de limite de gastos.
O usuário poderá definir um limite de gastos para um determinado período (diário, semanal ou mensal). O sistema enviará notificações caso os gastos se aproximem ou ultrapassem esse limite, auxiliando no controle financeiro.

### RF007 - O sistema deve permitir que o usuário cadastre receitas e visualize o saldo disponível.
O usuário poderá registrar suas fontes de receita (salário, rendimentos extras, investimentos, etc.), o que possibilitará o cálculo do saldo disponível com base na diferença entre receitas e despesas.

### RF008 - O sistema deve oferecer um dashboard interativo para resumo financeiro.
O sistema contará com uma interface centralizada onde o usuário poderá visualizar rapidamente suas informações financeiras mais relevantes, como saldo atual, receitas, despesas, metas, gráficos e alertas.

### RF009 - O sistema deve oferecer suporte à internacionalização com tradução para inglês.
O usuário poderá alternar o idioma do sistema entre português e inglês. Todos os textos da interface, incluindo menus, botões, mensagens e relatórios, serão traduzidos de acordo com a escolha do usuário. O sistema deve lembrar a preferência de idioma entre as sessões.

### RF010 - O sistema deve permitir que o usuário selecione a moeda de sua região.
O usuário poderá escolher a moeda utilizada no sistema (exemplo: BRL - Real, USD - Dólar, EUR - Euro). Todos os valores exibidos no sistema, incluindo gastos, receitas e gráficos, serão formatados de acordo com a moeda escolhida. O sistema deve lembrar a preferência do usuário entre as sessões.

### RF011 - O sistema deve oferecer um modo noturno para melhor conforto visual.
O usuário poderá ativar o modo noturno, que ajustará as cores da interface para tons mais escuros, reduzindo o cansaço visual em ambientes com pouca iluminação. O sistema deve lembrar a preferência do usuário entre as sessões.

# 🚀 Requisitos Não-Funcionais

### RNF001 - Usabilidade
A interface do sistema deve ser intuitiva e de fácil utilização, proporcionando uma experiência agradável mesmo para usuários com pouca experiência em tecnologia. 

### RNF002 - Desempenho
O sistema deve responder a qualquer ação do usuário em, no máximo, 2 segundos em condições normais de rede, garantindo uma experiência fluida e eficiente.

### RNF003 - Segurança
O sistema deve proteger os dados dos usuários utilizando criptografia tanto para os dados em trânsito quanto para os dados armazenados. Deve também adotar práticas de autenticação robustas e estar em conformidade com legislações vigentes, como a LGPD.

### RNF004 - Escalabilidade
O backend deve ser projetado para lidar com picos de acessos, garantindo que o sistema se mantenha responsivo mesmo em situações de alta demanda.

### RNF005 - Disponibilidade e Confiabilidade
O sistema deve apresentar alta disponibilidade (mínimo de 99,9% de uptime) e possuir mecanismos de redundância e recuperação rápida em caso de falhas, garantindo continuidade do serviço.

### RNF006 - Compatibilidade e Portabilidade
O sistema deve ser compatível com os principais navegadores (Chrome, Firefox, Safari, Edge) e funcionar corretamente em dispositivos móveis e desktops, adaptando-se a diferentes resoluções de tela.

### RNF007 - Internacionalização e Localização
O sistema deve ser projetado para suportar mais de um idioma e moeda, permitindo a adaptação fácil a diferentes mercados internacionais. Isso inclui a tradução de toda a interface e formatação de números, datas e moedas conforme a localidade do usuário através de práticas de internacionalização (i18n).