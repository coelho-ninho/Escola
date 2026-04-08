# Design — Agenda Escolar Digital

## Visão Geral

Aplicativo móvel de agenda escolar digital com dois perfis de usuário: **Professora** e **Pai/Mãe**. As professoras registram informações diárias sobre cada criança (humor, alimentação, atividades, observações) e os pais acompanham remotamente pelo app.

---

## Paleta de Cores

| Token | Cor | Uso |
|-------|-----|-----|
| `primary` | `#4A90D9` | Azul educacional — botões principais, destaques |
| `background` | `#F7F9FC` / `#12151A` | Fundo das telas |
| `surface` | `#FFFFFF` / `#1C2128` | Cards e superfícies elevadas |
| `foreground` | `#1A2332` / `#E8EDF3` | Texto principal |
| `muted` | `#6B7A8D` / `#8A95A3` | Texto secundário, legendas |
| `success` | `#34C759` / `#30D158` | Indicadores positivos |
| `warning` | `#FF9500` / `#FFB340` | Alertas, humor neutro |
| `error` | `#FF3B30` / `#FF453A` | Erros, humor ruim |
| `border` | `#E2E8F0` / `#2D3748` | Divisores e bordas |

Cor de destaque do app: **Azul (#4A90D9)** — transmite confiança, educação e cuidado.

---

## Lista de Telas

### Fluxo Comum
1. **Splash / Onboarding** — Logo + seleção de perfil (Sou Professora / Sou Pai ou Mãe)
2. **Login** — Autenticação OAuth via Manus

### Fluxo da Professora
3. **Home da Professora** — Visão geral das turmas, atalho para registros do dia
4. **Detalhe da Turma** — Lista de alunos da turma
5. **Perfil do Aluno** — Foto, nome, informações básicas, histórico de registros
6. **Novo Registro Diário** — Formulário completo para registrar o dia da criança
7. **Histórico de Registros** — Lista de registros passados por aluno

### Fluxo dos Pais
8. **Home dos Pais** — Resumo do dia do filho, último registro em destaque
9. **Feed de Registros** — Lista cronológica de todos os registros do filho
10. **Detalhe do Registro** — Visualização completa de um registro específico
11. **Perfil do Filho** — Informações básicas da criança

### Telas Compartilhadas
12. **Configurações** — Gerenciar perfil, notificações, tema

---

## Conteúdo e Funcionalidades por Tela

### 1. Onboarding / Seleção de Perfil
- Logo do app centralizado
- Dois grandes cards: "Sou Professora" e "Sou Pai ou Mãe"
- Cada card com ícone ilustrativo e descrição curta

### 2. Login
- Botão "Entrar com Manus"
- Texto explicativo sobre segurança dos dados

### 3. Home da Professora
- Saudação com nome da professora
- Data atual em destaque
- Cards das turmas (nome, quantidade de alunos, turno)
- Botão flutuante "+" para novo registro rápido
- Indicador de quantos registros foram feitos hoje

### 4. Detalhe da Turma
- Nome e descrição da turma no topo
- Grid/lista de cards dos alunos (foto, nome, status do registro de hoje)
- Badge colorido: verde = registro feito, cinza = pendente

### 5. Perfil do Aluno
- Foto circular, nome completo, data de nascimento, turma
- Linha do tempo com os últimos registros
- Botão "Novo Registro"

### 6. Novo Registro Diário (Formulário)
- Data (automática, editável)
- **Humor**: seletor visual com emojis (Ótimo 😄 / Bom 🙂 / Regular 😐 / Ruim 😢)
- **Alimentação**: seletor (Comeu tudo / Comeu bem / Comeu pouco / Não comeu)
- **Sono/Descanso**: toggle (Dormiu / Não dormiu) + campo de duração
- **Atividades realizadas**: chips selecionáveis (Arte, Música, Leitura, Brincadeira livre, Parque, Educação física)
- **Observações gerais**: campo de texto livre (textarea)
- **Recados para os pais**: campo de texto livre
- Botão "Salvar Registro"

### 7. Histórico de Registros (Professora)
- Lista de registros por data (mais recente primeiro)
- Card resumido: data, humor (emoji), ícone de alimentação
- Tap para ver detalhes completos

### 8. Home dos Pais
- Saudação com nome do filho em destaque
- Último registro do dia em card grande com resumo visual
- Indicadores visuais: humor, alimentação, sono
- Botão "Ver todos os registros"
- Recado da professora em destaque (se houver)

### 9. Feed de Registros (Pais)
- Lista cronológica de registros
- Filtro por mês
- Card com data, humor (emoji colorido), resumo das atividades

### 10. Detalhe do Registro (Pais)
- Visualização completa e amigável do registro
- Seções: Humor, Alimentação, Sono, Atividades, Observações, Recado
- Ícones e cores para facilitar leitura rápida

### 11. Perfil do Filho (Pais)
- Foto, nome, turma, professora responsável
- Estatísticas simples (registros este mês, humor predominante)

### 12. Configurações
- Nome e foto do usuário
- Notificações push (toggle)
- Tema claro/escuro
- Botão de logout

---

## Fluxos Principais

### Professora registra o dia de uma criança
1. Home → tap na turma → lista de alunos
2. Tap no aluno → perfil do aluno
3. Tap "Novo Registro" → formulário
4. Preenche humor, alimentação, sono, atividades, observações, recado
5. Tap "Salvar" → confirmação com haptic feedback
6. Retorna ao perfil do aluno com novo registro visível

### Pai visualiza o registro do filho
1. Home dos pais → card do último registro em destaque
2. Tap "Ver detalhes" → tela de detalhe completo
3. Ou: tap "Ver todos" → feed → tap em registro específico

---

## Navegação

- **Tab Bar** (professora): Turmas | Registros de Hoje | Configurações
- **Tab Bar** (pais): Início | Registros | Configurações
- Navegação stack para detalhes (turma → aluno → registro)
- Modal bottom sheet para formulário de novo registro

---

## Componentes Reutilizáveis

- `MoodSelector` — Seletor visual de humor com emojis
- `MealSelector` — Seletor de alimentação com ícones
- `ActivityChips` — Chips de atividades selecionáveis
- `DailyRecordCard` — Card resumido de registro diário
- `StudentCard` — Card do aluno com status do registro
- `SectionHeader` — Cabeçalho de seção com título e ação opcional
- `EmptyState` — Tela vazia com ilustração e CTA
