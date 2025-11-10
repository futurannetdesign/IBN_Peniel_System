# 🕊️ IBN Peniel System  
### Vertical SaaS para Igrejas e Organizações Religiosas  
**Tecnologias:** Angular + Supabase (SQL Editor + Auth) + Firebase Hosting + Asaas API

---

## 🧭 Visão Geral

O **IBN Peniel System** é um sistema completo de gestão para igrejas da **Batista Nacional Peniel (IBN)**, permitindo administração integrada entre **Admin, Pastor e Secretaria**, com módulos de **Dízimos, Mensagens Pastorais, Eventos, Membros, Batismo e Finanças**.

> 💡 O sistema será moderno, intuitivo, com design claro e espiritual, integrado a um **dashboard unificado** e preparado para receber o **logo oficial da igreja** (`!Batista Nacional Peniel IBN`).

---

## ⚙️ Tecnologias Principais

| Função | Tecnologia | Observações |
|--------|-------------|-------------|
| Frontend | **Angular** + TailwindCSS | Layout responsivo e moderno |
| Backend | **Supabase** | Banco de dados + autenticação via SQL Editor |
| Deploy | **Firebase Hosting** | Deploy confiável e rápido |
| Integrações | **Asaas API** | Gestão de dízimos, doações e pagamentos |
| Armazenamento | Supabase Storage | Para imagens, logos e arquivos da igreja |

---

## 👥 Níveis de Acesso

| Nível | Função | Permissões principais |
|-------|---------|-----------------------|
| **Admin** | Controle total do sistema | Gerencia usuários, finanças, configurações e conteúdo |
| **Pastor** | Área pastoral | Palavra do dia, sermões, mensagens, eventos espirituais |
| **Secretaria** | Área administrativa | Membros, aniversariantes, Dízimos, Batismo, relatórios e eventos |

---

## 🧩 Módulos do Sistema

1. **Autenticação e login (Supabase Auth via SQL Editor)**
2. **Dashboard unificada**
3. **Admin Panel**
4. **Área Pastoral**
5. **Área da Secretaria**
6. **Módulo de Dízimos e Ofertas (integração com Asaas)**
7. **Página pública da igreja (site principal)**
8. **Configuração de logo, dados da igreja e identidade visual**
9. **Relatórios e estatísticas**

---

## 🧱 Estrutura de Pastas
IBN-Peniel-System/
│
├── frontend/ # Código Angular
│ ├── src/app/
│ │ ├── components/
│ │ ├── pages/
│ │ ├── services/
│ │ └── guards/
│ ├── assets/
│ └── environments/
│
├── supabase/ # Scripts SQL Editor
│ ├── auth/
│ ├── tables/
│ └── policies/
│
├── integrations/
│ └── asaas/
│
├── firebase/ # Deploy config
│ └── firebase.json
│
└── docs/ # Documentação técnica
└── IBN-Peniel-System.md

--

---

## 🚦 Plano de Implementação no Cursor IA

> ⚠️ **Importante:** O Cursor IA **só deve avançar** para a próxima etapa **após confirmar (OK)** que a etapa anterior **foi implementada, testada e sem erros**.  
> Cada etapa deve manter **consistência de contexto** dentro do projeto **IBN Peniel System**.

---

### 🧩 Etapa 1 – Criação do Projeto Angular e Estrutura Base

**Objetivo:** Criar o projeto Angular com TailwindCSS configurado e estrutura de pastas.  
**Ações:**
1. Criar projeto Angular:  
```bash
ng new ibn-peniel-system --routing --style=css

Instalar TailwindCSS e configurar (tailwind.config.js e styles.css).

Criar layout base (dashboard, navbar, sidebar, footer).

Adicionar local para o logo da igreja (se ainda não existir, usar imagem padrão).

Testar aplicação localmente e confirmar que o layout abre sem erros.

✅ Validação: O Cursor deve testar o servidor Angular (ng serve) e confirmar se tudo está funcional antes de prosseguir.

--
🧩 Etapa 2 – Configuração do Supabase (Banco + Auth via SQL Editor)

Objetivo: Conectar o projeto Angular ao Supabase com autenticação completa via SQL Editor.

Ações:

Criar projeto no https://supabase.com

No SQL Editor, criar:

Tabela users (id, nome, email, senha, função, data_criacao)

Política RLS para segurança por nível de acesso

Configuração de Auth (signup e login)

No Angular, instalar SDK:

--
npm install @supabase/supabase-js
Criar serviço supabase.service.ts para login e registro de usuário.

Testar login com usuário de cada tipo (admin, pastor, secretaria).

✅ Validação: Confirmar que login, logout e autenticação estão 100% funcionais via Supabase.

--
🧩 Etapa 3 – Dashboard Integrada

Objetivo: Criar o painel principal conectado com Supabase, exibindo dados resumidos (membros, eventos, dízimos).

Ações:

Criar componente dashboard.component.ts

Adicionar widgets:

Total de membros

Total de eventos

Total de dízimos registrados

Criar navegação lateral com acesso aos módulos.

Testar a atualização de dados dinâmicos via Supabase.

✅ Validação: Cursor confirma renderização correta dos dados e navegação entre módulos.

--
🧩 Etapa 4 – Módulo de Administração

Objetivo: Painel de controle para o Admin gerenciar usuários, permissões e dados da igreja.

Ações:

CRUD completo de usuários.

Campos: nome, email, função, status.

Página “Configurações da Igreja”: nome, endereço, contatos, logo.

Testar criação e atualização de dados com Supabase.

✅ Validação: Cursor verifica CRUD funcional e atualização instantânea.

--
🧩 Etapa 5 – Módulo Pastoral

Objetivo: Área exclusiva do Pastor.

Ações:

CRUD de Mensagens Pastorais e Sermões.

Campo “Versículo do Dia”.

Agenda de cultos.

Conexão com Dashboard para exibir últimas mensagens.

✅ Validação: Verificar que apenas usuários com função pastor acessam este módulo.

--
🧩 Etapa 6 – Módulo Secretaria

Objetivo: Controle administrativo.

Ações:

CRUD de membros (nome, nascimento, telefone, email, status).

Cadastro de aniversariantes e eventos.

Relatórios por período (ex: aniversariantes do mês).

Exportar CSV.

✅ Validação: Testar filtros e exportação sem erro.

--
🧩 Etapa 7 – Dízimos e Ofertas (Integração Asaas)

Objetivo: Registrar e automatizar doações e dízimos via Asaas.

Ações:

Criar tabela dizimos (id, membro_id, valor, data, status, ref_asaas).

Integrar API Asaas (envio e retorno de pagamentos).

Tela de relatórios e gráficos de contribuições.

✅ Validação: Cursor testa integração com API Asaas (sandbox).

--
🧩 Etapa 8 – Página Pública (Site da Igreja)

Objetivo: Criar a página inicial pública da IBN Peniel.

Conteúdo:

Banner com eventos e fotos

Versículo do dia

Aniversariantes da semana

Palavra do Pastor

Contato (WhatsApp, Email, Endereço)

✅ Validação: Confirmar carregamento dinâmico das informações via Supabase.

--
🧩 Etapa 9 – Deploy no Firebase Hosting

Objetivo: Fazer o deploy do sistema no Firebase Hosting.

Ações:

Instalar Firebase CLI:
npm install -g firebase-tools
Criar projeto no Firebase Console
Fazer deploy:
firebase init
ng build
firebase deploy
Testar funcionamento público e links.

✅ Validação: Cursor confirma acesso público funcional.

--
🧩 Etapa 10 – Finalização e Testes

Objetivo: Validar todo o fluxo e corrigir bugs.

Ações:

Testar login de cada usuário (admin/pastor/secretaria)

Verificar integração Asaas e Supabase.

Revisar layout, responsividade e logos.

Gerar documentação final no /docs.

✅ Validação final: Cursor gera relatório “OK” com status de todos os módulos.

--
📘 Próximos Passos

Adicionar sistema de notificações (avisos de eventos e aniversariantes)

Adicionar envio automático de mensagens via WhatsApp (futuro)

Criar versão mobile (PWA)

--
Autor: Franks Sena
Sistema: IBN Peniel System
Versão inicial: 1.0.0
Data: 2025-11-08
