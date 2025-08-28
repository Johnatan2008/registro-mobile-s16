EcoPlanner – Página de Tarefas Sustentáveis 🌱

Esse é o protótipo da página de tarefas do EcoPlanner, um app focado em hábitos sustentáveis. O objetivo aqui foi criar uma interface simples, acessível e que se adapte bem a qualquer dispositivo, seja celular, tablet ou computador.

Protótipo e código-fonte

O projeto foi feito com HTML, CSS e um pouquinho de JavaScript. O usuário consegue visualizar uma lista de tarefas sustentáveis e marcá-las como concluídas.

A estrutura está dividida assim:
- O arquivo index.html contém a estrutura da página.
- O style.css cuida da aparência e responsividade.
- O JavaScript está dentro do próprio HTML, só pra marcar as tarefas como feitas.

Também adicionei boas práticas de acessibilidade, como navegação por teclado e descrições para leitores de tela.

Design adaptativo

Usei media queries no CSS pra garantir que a interface se adapte a diferentes tamanhos de tela:
- No celular, tudo fica empilhado, o texto menor e os botões ocupam toda a largura.
- Em tablets, os elementos continuam empilhados, mas com mais espaço entre eles.
- No desktop, os botões ficam ao lado das tarefas, e o layout tem mais "respiro", deixando tudo mais organizado e confortável de usar.

A experiência é fluida e funciona bem em qualquer tela.

Acessibilidade

Pensei na inclusão desde o começo. Aqui estão as soluções que implementei:
- Cada item da lista tem role="checkbox" e aria-checked, que ajudam leitores de tela a entenderem se a tarefa está concluída ou não.
- Os botões têm aria-label, dizendo exatamente o que fazem, tipo “marcar como concluída”.
- Dá pra navegar pela página toda só com o teclado.
- As cores têm contraste suficiente e os botões mostram o foco claramente.
- Também coloquei o atributo lang="pt-BR" na tag HTML.

Auditoria com Lighthouse

Usei a ferramenta Lighthouse (do Chrome) pra avaliar a acessibilidade da página.

O resultado foi:
- Acessibilidade: 100%
- Nenhum erro importante foi encontrado
- O único aviso que apareceu foi a falta do atributo de idioma, que eu já corrigi colocando lang="pt-BR"

Teste de usabilidade

Pedi pra um colega fazer um teste rápido. A tarefa era simples: marcar uma tarefa como concluída.

Ele conseguiu fazer sem dificuldades. Clicou no botão com o símbolo “✓”, a tarefa ficou riscada e o fundo mudou de cor. Ele entendeu que estava concluída.

O único feedback foi a sugestão de colocar um ícone diferente ou algum som como confirmação, o que seria uma melhoria legal pra uma próxima versão.

Esse teste mostrou como até uma tarefa simples pode revelar detalhes importantes que a gente nem percebe enquanto desenvolve. Testar com outras pessoas é essencial pra entender a experiência real.

Projeto finalizado e pronto pra ser entregue!
