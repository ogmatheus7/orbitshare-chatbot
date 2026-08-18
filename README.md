# OrbitShare — Assistente Virtual

Chatbot desenvolvido para a Global Solution 2026/1 — FIAP
Tema: Economia Espacial
Turma: 1TDSPF

---

## Integrante

- Matheus Yudi — RM: 571245

---

## Descrição do Projeto

O OrbitShare é uma plataforma de rideshare para lançamento de satélites. Em vez de contratar um foguete inteiro, universidades, startups e centros de pesquisa reservam apenas o espaço necessário para seu cubesat — pagando por kg.

Este repositório contém o assistente virtual da plataforma, desenvolvido com IBM Watson Assistant e integrado ao Telegram por meio do Node-RED.

---

## Funcionalidades do Bot

O assistente reconhece 5 intenções:

| Intenção | Exemplo de frase |
| --- | --- |
| Consultar Missões | "Quais missões estão disponíveis?" |
| Fazer Reserva | "Quero fazer uma reserva" |
| Consultar Reserva | "Quero consultar minha reserva" |
| Cancelar Reserva | "Quero cancelar minha reserva" |
| Informações da Plataforma | "Como funciona o OrbitShare?" |

---

## Tecnologias Utilizadas

- IBM Watson Assistant (watsonx)
- Node-RED — integração Telegram + Watson
- Telegram Bot API

---

## Arquivos deste repositório

| Arquivo | Descrição |
| --- | --- |
| `orbitshare-action-v1.json` | Action exportada do Watson Assistant |
| `node_red_flow.json` | Fluxo Node-RED com integração Telegram |
| `README.md` | Este arquivo |

---

### Pré-requisitos

- Conta IBM Cloud com Watson Assistant
- Node-RED instalado localmente
- Bot Telegram criado via @BotFather

### Passo a passo

**1. Watson Assistant**

- Acesse [cloud.ibm.com](https://cloud.ibm.com) e abra o Watson Assistant
- Importe o arquivo `orbitshare-action-v1.json`
- Publique o assistant no ambiente Live

**2. Node-RED**

- Inicie o Node-RED
- Acesse `http://localhost:1880`
- Importe o arquivo `node_red_flow.json`
- Configure as credenciais
- Clique em **Implementar**

---

## Integração Telegram

O bot está disponível no Telegram como **@OrbitShareFIAP_bot**

O fluxo Node-RED:
1. Recebe mensagem via Telegram
2. Cria sessão no Watson Assistant
3. Envia o texto do usuário para o Watson
4. Formata a resposta
5. Retorna a resposta ao usuário no Telegram

---

## ODS Relacionados

- **ODS 9** — Indústria, Inovação e Infraestrutura
- **ODS 4** — Educação de Qualidade
- **ODS 13** — Ação Contra a Mudança Global do Clima
