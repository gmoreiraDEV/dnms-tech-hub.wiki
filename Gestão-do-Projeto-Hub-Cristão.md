<p>Este documento descreve o processo adotado para organização, priorização, acompanhamento e entrega do projeto <strong>Hub Cristão</strong>, com base na estrutura do GitHub Projects.</p>
<hr>
<h3>1. Marcos do Projeto (Milestones)</h3>

Milestone | Descrição | Data limite
-- | -- | --
MVP 18/08 | Entrega da primeira versão funcional (mínimo produto viável) | 18/08/2025
Hackathon | Apresentação oficial durante o DNMS Hackathon | 29–31/08/2025
Pós-MVP | Melhorias, novas funcionalidades, ajustes de usabilidade e expansão | A definir

<html>
<body>
<!--StartFragment--><h3 data-start="1144" data-end="1201">2. Organização por Epics </h3>
<p data-start="1203" data-end="1295">Utilizamos o conceito de <strong data-start="1228" data-end="1239">módulos</strong> para agrupar as funcionalidades por domínio de atuação:</p>

Epics | Exemplos de Issues Relacionadas
-- | --
RF00 - Definição do Projeto | Personas, Requisitos, Jornada de Usuário, Escopo
RF01 – Gestão de Usuários | Registro, Login, Ativação de Conta, Perfis, Restrições de Acesso
RF02 – Submissão de Ideias | Formulário, Estágio, Upload de Arquivos
RF03 – Avaliação Profética | Dashboard de avaliação, Curadoria espiritual
RF04 – Feed e Conteúdo | Feed de devocionais, artigos, notícias
RF05 – Vagas e Conexões | Página de oportunidades, botão "Quero Participar", squads
RF06 – Comunicação Interna | Chats e fóruns temáticos
RF07 – Infraestrutura e Deploy | CI/CD, Docker, Staging, Métricas, Performance, Testes
RF08 – Design & Experiência | Tipografia, paleta, wireframes, acessibilidade

</div></div><!--EndFragment-->
</body>
</html>

<hr>
<h3>3. Estrutura do Projeto (GitHub Projects)</h3>
<p>As tarefas são organizadas nas colunas do board do GitHub Projects:</p>
<ul>
<li>
<p><code inline="">No Status</code> – Criada mas não priorizada ainda</p>
</li>
<li>
<p><code inline="">Backlog</code> – Mapeada, mas ainda sem previsão de execução</p>
</li>
<li>
<p><code inline="">Ready</code> – Pronta para ser trabalhada</p>
</li>
<li>
<p><code inline="">In Progress</code> – Em desenvolvimento</p>
</li>
<li>
<p><code inline="">In Review</code> – Em fase de revisão/testes</p>
</li>
<li>
<p><code inline="">Done</code> – Concluída</p>
</li>
</ul>
<hr>
<h3>4. Labels Utilizadas</h3>
<p><strong>Por Prioridade (Matriz MoSCoW):</strong></p>
<ul>
<li>
<p><code inline="">priority: must</code> → Essencial para o MVP (sem isso o produto não funciona)</p>
</li>
<li>
<p><code inline="">priority: should</code> → Importante, mas pode ser entregue após o MVP</p>
</li>
<li>
<p><code inline="">priority: could</code> → Desejável, mas não prioritário</p>
</li>
<li>
<p><code inline="">priority: won't</code> → Fora de escopo por agora</p>
</li>
</ul>
<p><strong>Por Tipo de Tarefa:</strong></p>
<ul>
<li>
<html>
<body>
<!--StartFragment--><html><head></head><body>

Label | Descrição (PT-BR)
-- | --
type: bug | Algo não está funcionando como esperado (erro, falha ou comportamento inesperado).
type: codex | Atualizações relacionadas à estrutura geral do repositório, guias de contribuição ou código-base.
type: documentation | Melhorias ou adições à documentação (README, wiki, guias de uso, etc).
type: duplicate | Esta issue ou pull request já foi criada anteriormente (duplicada).
type: enhancement | Melhoria de uma funcionalidade já existente no sistema.
type: feature | Nova funcionalidade que será implementada no sistema.
type: good first issue | Tarefa indicada para novos contribuidores ou pessoas iniciando no projeto.
type: help wanted | Precisa de ajuda ou atenção especial de outros membros da equipe ou comunidade.
type: invalid | A issue não faz sentido, está incompleta ou fora do escopo do projeto.
type: question | Indica que mais informações são necessárias; trata-se de uma dúvida ou discussão.
type: wontfix | Esta issue não será corrigida ou implementada, geralmente por decisão estratégica.

</body></html><!--EndFragment-->
</body>
</html>
<p><strong>Por Epic:</strong></p>
<ul>
<li>
<html>
<body>
<!--StartFragment--><html><head></head><body>

Epic | Descrição
-- | --
Epic00: Definition | Alinhamento inicial do projeto: definição de escopo, personas, jornadas e funcionalidades.
Epic01: Users | Gestão de contas de usuário: registro, login, perfis e permissões.
Epic02: Submission | Fluxo de submissão de ideias: formulários, upload de arquivos (pitch decks) e definição de estágio.
Epic03: Evaluation | Dashboard de avaliação profética, sistema de curadoria e feedbacks espirituais.
Epic04: Content | Feed com devocionais, artigos e notícias, incluindo ordenação, exibição e filtros.
Epic05: Opportunities | Página de vagas e oportunidades, com filtros por área e funcionalidades para formação de times (squads).
Epic06: Communication | Comunicação interna por meio de chats temáticos e fóruns por área de atuação.
Epic07: Infrastructure | Infraestrutura técnica: CI/CD, Docker, deploy, métricas de performance e staging.
Epic08: Design | Identidade visual do sistema: paleta de cores, tipografia, wireframes e testes de usabilidade.

</body></html><!--EndFragment-->
</body>
</html>
<hr>
<h3>5. Estrutura das Issues</h3>
<p>Cada issue deve conter:</p>
<ul>
<li>
<p><strong>Descrição clara da tarefa</strong></p>
</li>
<li>
<p><strong>Critérios de aceitação objetivos</strong></p>
</li>
<li>
<p><strong>Labels de prioridade, tipo, estágio e epic</strong></p>
</li>
<li>
<p><strong>Status no board do projeto</strong></p>
</li>
<li>
<p><strong>Milestone atribuída</strong> (<code inline="">MVP</code>, <code inline="">Hackathon</code>, ou <code inline="">Pós-MVP</code>)</p>
</li>
<li>
<p><strong>Responsável atribuído</strong> (se possível)</p>
</li>
<li>
<p><strong>Relacionamento com outras issues</strong> (epics, dependências, user stories)</p>
</li>
<li>
<p><strong>Sub-issues técnicas</strong>, se necessário, para desdobrar a tarefa em etapas menores</p>
</li>
</ul>
<hr>
<h3>6. Exemplo de Issue Completa</h3>
<pre><code class="language-md">## US002 – Ativação de Conta

**Como** usuário recém-cadastrado  
**Quero** clicar em um link de ativação enviado por e-mail  
**Para** confirmar meu endereço e habilitar meu acesso

### Critérios de Aceitação
- E-mail com link de ativação seguro, válido por 24h
- Token inválido ou expirado exibe mensagem de erro e opção de reenvio
- Link válido direciona para mensagem de sucesso

### Labels:
- `priority: must`
- `type: feature`
- `módulo: usuários`

### Milestone:
- `MVP 18/08`

### Relacionada a:
- `Epic: RF01 – Gestão de Usuários`
- Depende de: `US001 – Registro`
</code></pre>
<hr>
<h3>7. Progresso e Validação</h3>
<ul>
<li>
<p>As funcionalidades do MVP devem estar concluídas até <strong>18/08</strong></p>
</li>
<li>
<p>Usabilidade e testes internos ocorrem na sprint seguinte</p>
</li>
<li>
<p>A entrega oficial será feita no <strong>Hackathon DNMS (29–31/08)</strong></p>
</li>
<li>
<p>Funcionalidades <code inline="">could/won’t</code> são planejadas para o ciclo <code inline="">Pós-MVP</code></p>

</body>
</html>