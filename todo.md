# Agenda Escolar Digital — TODO

## Configuração e Infraestrutura
- [x] Configurar tema de cores (azul educacional)
- [x] Atualizar app.config.ts com nome e branding
- [x] Gerar logo do app
- [x] Definir schema do banco de dados (turmas, alunos, registros, vínculos pais-alunos)
- [x] Rodar migração do banco de dados
- [x] Criar helpers de banco de dados (db.ts)
- [x] Criar rotas tRPC (routers.ts)
- [x] Mapear ícones necessários em icon-symbol.tsx

## Autenticação e Perfis
- [x] Tela de onboarding com seleção de perfil (professora / pai)
- [x] Fluxo de login OAuth
- [x] Armazenar papel do usuário (professora/pai) após login
- [x] Redirecionar para home correta conforme perfil (via (tabs)/index.tsx)

## Fluxo da Professora
- [x] Home da professora com lista de turmas
- [x] Tela de detalhe da turma com lista de alunos
- [x] Tela de perfil do aluno
- [x] Formulário de novo registro diário (humor, alimentação, sono, atividades, observações, recado)
- [x] Seletor visual de humor (MoodSelector inline)
- [x] Seletor de alimentação (MealSelector inline)
- [x] Chips de atividades (ActivityChips inline)
- [x] Histórico de registros por aluno
- [x] Tela de detalhe de registro (professora)
- [x] Aba "Hoje" com resumo dos registros do dia
- [x] Tab bar da professora (Turmas, Hoje, Perfil)
- [x] Tela de configurações/perfil da professora

## Fluxo dos Pais
- [x] Home dos pais com resumo do último registro
- [x] Feed cronológico de registros do filho
- [x] Tela de detalhe completo de um registro
- [x] Vincular filho via ID do aluno
- [x] Desvincular filho
- [x] Tab bar dos pais (Início, Registros, Perfil)
- [x] Tela de configurações/perfil dos pais

## Qualidade e Entrega
- [x] Verificar todos os fluxos end-to-end
- [x] Corrigir erros de TypeScript nos paths de navegação
- [x] Checkpoint final e entrega


## Notificações Push
- [x] Atualizar schema com tabelas de notificações e preferências
- [x] Criar rotas tRPC para gerenciar preferências de notificação
- [x] Adicionar toggle "Enviar notificação" na tela de novo registro (professora)
- [x] Implementar tela de preferências de notificações (pais)
- [x] Integrar envio de notificações push via backend (placeholder)
- [ ] Implementar envio real de notificações push com expo-notifications


## Versão Web
- [x] Criar estrutura web com React e adaptar componentes
- [x] Implementar telas web para professoras (turmas, alunos, registros)
- [x] Implementar telas web para pais (visualização de registros, preferências)
- [x] Integrar autenticação e temas responsivos
- [x] Testes e deployment permanente
