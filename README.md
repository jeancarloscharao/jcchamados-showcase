# 🎫 JC Chamados — Sistema de Gestão de Tickets com SLA e Aprovação

O **JC Chamados** é uma plataforma completa de gestão de chamados (tickets), desenvolvida para organizar solicitações internas, aprovações, execução e acompanhamento com controle de SLA e auditoria.

[![🎥 Assista à demonstração](https://img.youtube.com/vi/aN0EaSuRPVI/maxresdefault.jpg)](https://www.youtube.com/watch?v=aN0EaSuRPVI)

A solução atende cenários corporativos onde é necessário rastrear demandas, controlar fluxos e garantir qualidade no atendimento.

---

## 🎯 Objetivo

Oferecer uma solução para:

* gerenciamento de chamados internos
* controle de fluxo de aprovação
* acompanhamento de execução
* monitoramento de SLA
* rastreabilidade completa de ações

---

## ⚙️ Principais funcionalidades

### 🎫 Gestão de chamados

* criação de tickets com prioridade
* definição de solicitante e destinatário
* anexos e descrição detalhada
* múltiplos status de fluxo

---

### 🔄 Fluxo completo de atendimento

* rascunho → aprovação → execução → conclusão → fechamento
* reabertura de chamados
* cancelamento com justificativa
* solicitação de informações adicionais

---

### 👥 Sistema de aprovação

* múltiplos aprovadores por chamado
* aprovação ou rejeição com histórico
* reenvio para aprovação
* controle de status baseado em aprovação

---

### ⏱️ Controle de SLA

* SLA por prioridade:

  * resposta
  * resolução
* cálculo automático de violação
* monitoramento em dashboard

---

### 📊 Dashboard e indicadores

* chamados por status
* SLA dentro/fora do prazo
* chamados por solicitante e destinatário
* gráficos operacionais

---

### 📜 Auditoria e histórico

* log completo de ações
* histórico de alterações
* registro de interações
* rastreabilidade total do chamado

---

### 🔔 Notificações

* envio automático em eventos:

  * criação
  * aprovação/rejeição
  * início
  * conclusão
  * fechamento
* integração com sistema de notificações Laravel

---

## 🧠 Diferenciais técnicos

* 🔐 **Controle de acesso com Spatie Permissions**
* 📊 **Monitoramento de SLA em tempo real**
* 📜 **Auditoria completa com logs**
* 🔄 **Fluxo de aprovação multiusuário**
* 🧩 **Arquitetura orientada a eventos de negócio**
* 📄 **Geração de PDF de chamados**

---

## 🏗️ Arquitetura

* **Backend:** Laravel 11
* **Admin:** FilamentPHP 3 (Livewire)
* **Permissões:** Spatie Laravel Permission
* **Banco:** MySQL
* **PDF:** DomPDF
* **Observabilidade:** Laravel Telescope

📄 Detalhes técnicos: [Arquitetura do sistema](./docs/arquitetura.md)

---

## 🔄 Fluxo do sistema

1. Usuário cria chamado
2. Sistema define status inicial (rascunho)
3. Chamado pode ser enviado para aprovação
4. Aprovadores analisam e aprovam/rejeitam
5. Chamado segue para execução
6. SLA é monitorado automaticamente
7. Chamado é concluído e fechado
8. Logs registram todo o processo

---

## 📸 Demonstração

<h3 align="center">Dashboard</h3>
<p align="center">
  <img src="./assets/dashboard.png" width="900"/>
</p>

<h3 align="center">Lista de Chamados</h3>
<p align="center">
  <img src="./assets/tickets.png" width="900"/>
</p>

<h3 align="center">Detalhe do Chamado</h3>
<p align="center">
  <img src="./assets/ticket-detail.png" width="900"/>
</p>

---

## 🔗 Acesso

👉 https://chamados.jeancarlos.com.br

---

## 🚧 Status

Projeto funcional com foco em gestão corporativa e controle operacional.

---

## 👨‍💻 Autor

Jean Carlos Charão Sabino
🔗 https://jeancarlos.com.br
🔗 https://www.linkedin.com/in/jeancarloscharaosabino/
