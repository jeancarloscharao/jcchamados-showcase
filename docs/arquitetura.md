# 🧠 Arquitetura — JC Chamados

## 📌 Visão geral

O JC Chamados é uma aplicação web baseada em Laravel para gestão de tickets, com foco em controle de fluxo, SLA e auditoria completa.

A arquitetura foi projetada para suportar cenários corporativos com múltiplos usuários, permissões e regras de negócio complexas. 

---

## 🎯 Objetivos arquiteturais

* garantir controle completo do ciclo de chamados
* implementar regras de aprovação flexíveis
* monitorar SLA automaticamente
* registrar histórico de todas as ações
* manter segurança e controle de acesso

---

## 🧩 Arquitetura do sistema

### 🌐 Interface

* painel administrativo com Filament
* dashboard com widgets
* formulários dinâmicos (Livewire)

---

### 🛠️ Backend

* Laravel como núcleo da aplicação
* uso de observers para eventos automáticos
* services para regras de negócio
* notifications para comunicação

---

## 🏗️ Arquitetura em camadas

### Camada de apresentação

* interface Filament
* dashboards e tabelas

---

### Camada de aplicação

* fluxo de tickets
* controle de status
* processamento de ações

---

### Camada de domínio

* Ticket
* TicketStatus
* TicketLog
* TicketInteraction
* TicketUserApprover

---

### Camada de dados

* persistência de tickets
* histórico de alterações
* logs e métricas

---

## 🔄 Fluxo de chamados

1. criação (rascunho)
2. envio para aprovação
3. aprovação/rejeição
4. execução
5. conclusão
6. fechamento

---

## ⏱️ SLA

* SLA definido por prioridade
* cálculo automático de:

  * tempo de resposta
  * tempo de resolução
* detecção de violação

---

## 📜 Auditoria

* uso de observers para logs automáticos
* registro de:

  * criação
  * atualização
  * mudança de status
  * anexos
* rastreabilidade completa

---

## 🔐 Controle de acesso

* Spatie Laravel Permission
* papéis:

  * admin
  * técnico
  * aprovador
* validação por ação

---

## 🔔 Notificações

* eventos disparam notificações:

  * criação
  * aprovação
  * execução
  * conclusão
* canais configuráveis (database/email)

---

## 📄 Geração de documentos

* uso de DomPDF
* exportação de chamados
* relatórios em PDF

---

## 📈 Escalabilidade

Possibilidades de evolução:

* multi-tenant
* integrações externas (API)
* automação de workflows
* SLA avançado com alertas

---

## 💡 Decisões arquiteturais

* uso de observers para automação
* separação de responsabilidades
* controle de acesso granular
* modelagem orientada a fluxo de negócio

---

## 🧾 Conclusão

O JC Chamados foi projetado como uma solução robusta para gestão de tickets corporativos, combinando controle de fluxo, SLA e auditoria em uma arquitetura escalável e organizada.
