# ✅ Funcionalidades Candidatas Agrupadas por Categoria

**Autenticação e Perfis**

* Cadastro/Login (e-mail/senha)
* Perfis diferenciados (Admin, Membro, Visitante)

**Submissão de Ideias**

* Formulário de submissão com estágios (Seed → Incubation)
* Upload de pitch decks e evidências (PDF/PPT)

**Avaliação Profética**

* Dashboard de avaliação com painel de curadoria espiritual

**Comunicação Interna**

* Chat temático por área (UX/UI, Dev, Missões, Produto)

**Vagas e Oportunidades**

* Página com listagem de vagas e filtros (área, projeto, localização)

**Exploração de Conteúdo**

* Feed de artigos, devocionais e notícias

**Exploração Avançada**

* Busca avançada com termos e tags
* Mapa interativo com geolocalização de projetos
* Squads colaborativos com áreas privadas por projeto

**Gamificação (postergada)**

* Sistema de pontos, badges e rankings
* Gamification com recompensas ou missões

---

## 🧭 Matriz MoSCoW Atualizada

| Prioridade | Funcionalidades                                                                                                |
| ---------- | -------------------------------------------------------------------------------------------------------------- |
| **Must**   | - Cadastro/Login + Perfis<br>- Submissão de ideias<br>- Dashboard de avaliação profética<br>- Feed de conteúdo |
| **Should** | - Upload de pitch decks<br>- Chat temático<br>- Página de vagas com filtros                                    |
| **Could**  | - Busca avançada<br>- Mapa interativo<br>- Área de squads colaborativos                                        |
| **Won’t**  | - Gamificação avançada<br>- Sistema de pontuação ou badges                                                     |

---

## 🎯 Definição das Prioridades para o MVP

**Incluídas no MVP**:

* ✅ Cadastro/Login com verificação por e-mail
* ✅ Perfis de usuário
* ✅ Submissão de ideias com estágios e upload de arquivos
* ✅ Dashboard para equipe avaliadora
* ✅ Feed inicial (artigos, notícias, devocionais)
* ✅ Página de vagas com filtro simples
* ✅ Chat básico por canal (tema)

**Ficam para o Pós-MVP**:

* ❌ Busca avançada
* ❌ Mapa interativo
* ❌ Squads com ferramentas de colaboração
* ❌ Qualquer elemento de gamificação

---

## 📌 User Stories MVP (com base nos Must/Should)

### US01 – Cadastro/Login

**Requisito Funcional**
Formulário de cadastro com campos obrigatórios. Verificação por e-mail antes do primeiro login.

**Critérios de Aceitação**

* Cadastro exige nome, e-mail e senha ≥ 8 caracteres
* E-mail de ativação enviado em até 1 minuto
* Login bloqueado até a verificação

**Métricas de Sucesso**

* ≥ 80% completam o cadastro
* Tempo médio de ativação < 5 minutos

---

### US02 – Perfis de Usuário

**Requisito Funcional**
Sistema de perfis com permissões distintas (Admin, Membro, Visitante)

**Critérios de Aceitação**

* Visitantes têm acesso apenas à visualização
* Membros podem submeter ideias
* Admins veem todas as ideias e acessam painel de avaliação

**Métricas de Sucesso**

* Nenhum erro de permissão reportado na 1ª semana
* 100% das submissões feitas por membros válidos

---

### US03 – Feed de Conteúdo

**Requisito Funcional**
Tela inicial com cards de conteúdo: devocionais, artigos, notícias

**Critérios de Aceitação**

* Conteúdos ordenados por data
* Cada item com título, resumo e imagem opcional
* Clique abre visualização completa

**Métricas de Sucesso**

* ≥ 60% dos usuários visualizam ao menos 1 item no feed por visita

---

### US04 – Submissão de Ideias
**Requisito Funcional**

* Formulário com campos: título (≤ 100 caracteres), descrição (≤ 1000 caracteres), estágio (dropdown: Seed, Incubation).
* Upload de arquivos (PDF, PPT) até 10 MB.
* Notificação no dashboard de avaliação após envio.

**Critérios de Aceitação**

* Validação client-side de tamanho e tipo de arquivo.
* Envio retorna sucesso (200) e aparece na lista de ideias no painel Admin.
* Erro de upload apresenta mensagem clara ao usuário.

**Métricas de Sucesso**

* ≥ 20 ideias submetidas na primeira semana.
* Taxa de erro de upload < 2%.

---

### US05 – Upload de Arquivos

*(Parte da US04, mas também aplica para pitch decks)*

**Requisito Funcional**
Upload de até 2 arquivos (PDF ou PPT) com limite de 10MB no formulário de submissão

**Critérios de Aceitação**

* Upload permitido somente com extensão e tamanho válidos
* Preview simples de nome de arquivo e opção de remover

**Métricas de Sucesso**

* ≥ 90% dos uploads válidos na primeira tentativa
* ≤ 2% de falhas por incompatibilidade de formato

---

### US06 – Chat Temático

**Requisito Funcional**
Área de mensagens por canal temático (Ex: Dev, UI/UX, Produto, Missões)

**Critérios de Aceitação**

* Permitir enviar e receber mensagens em tempo real
* Cada usuário pode visualizar e escrever nos canais públicos

**Métricas de Sucesso**

* ≥ 30 mensagens trocadas nos primeiros 3 dias
* ≥ 50% dos membros interagem com ao menos 1 canal

---

### US07 – Vagas/Oportunidades

**Requisito Funcional**
Página com listagem de oportunidades por projeto ou área

**Critérios de Aceitação**

* Vagas exibem título, descrição e tags (área, projeto)
* Campo de filtro por tag (mínimo)

**Métricas de Sucesso**

* ≥ 10 vagas cadastradas em 2 semanas
* ≥ 25% de cliques em “Quero Participar”

---

Se quiser, posso gerar isso como um documento Markdown ou colocar no seu board do GitHub Projects. Deseja que eu faça isso agora?
