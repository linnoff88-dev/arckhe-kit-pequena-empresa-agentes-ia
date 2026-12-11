# Kit da Pequena Empresa - Agentes de IA

[![Kit da Pequena Empresa - Agentes de IA](capa/capa.png)](https://linnoff88-dev.github.io/arckhe-kit-pequena-empresa-agentes-ia/guia/)

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

**Transforme sua empresa numa empresa preparada com IA.**

## O que é

Você quer tirar das suas costas o trabalho repetido da empresa sem perder o controle do que sai para o cliente.
Este kit gratuito é uma pasta que você abre no app do Claude (aba Code) e que vira uma pequena equipe de agentes de IA:
o **Entrevistador** aprende a sua empresa a partir do que você já tem, o **Analista da Semana** mostra onde vão as suas
horas e qual agente começa, e quatro funcionários de IA assumem o trabalho repetido: o **Atendente** (respostas do dia),
o **Orçamentista** (orçamento com a conta feita), o **Divulgador** (posts da semana) e o **Cobrador** (lembrete de
pagamento, retirada e entrega). Nada sai para o cliente sem o seu ok, e os dados da empresa ficam no seu computador.

## 📖 Guia de uso

Guia completo (landing + passo a passo): **https://linnoff88-dev.github.io/arckhe-kit-pequena-empresa-agentes-ia/guia/**

## Começar: cole este pedido no Claude

Abra o app do Claude no computador, entre na aba **Code** e cole:

```
Baixe o kit https://github.com/linnoff88-dev/arckhe-kit-pequena-empresa-agentes-ia para uma pasta nova chamada "empresa-ia" nos meus Documentos. Depois leia o README e me explique, em linguagem simples, o que cada agente faz. Não instale nem mude nada fora dessa pasta sem o meu sim. No fim, me diga como abrir uma conversa nova dentro da pasta empresa-ia e que lá eu devo digitar /conhecer para começar.
```

## A equipe

| agente | comando | o que faz |
|---|---|---|
| **Entrevistador** | `/conhecer` | lê o que você já tem (bio, cardápio, mensagens), escreve o `empresa.md` e pergunta só o que falta |
| **Analista da Semana** | `/raio-x` | dá pontos a cada tarefa da semana (horas × quanto se repete) e diz qual agente ligar primeiro |
| **Atendente** | `/atendente` | banco de respostas prontas (vira atalho do WhatsApp Business) e rascunho para cada mensagem de cliente que você colar |
| **Orçamentista** | `/orcamentista` | orçamento de cada pedido com a conta linha a linha, sinal, validade e a mensagem pronta; item fora da tabela e desconto vão para você decidir |
| **Divulgador** | `/divulgador` | pauta da semana ou do mês e cada post pronto: legenda, story e a ideia da foto que você faz com o celular |
| **Cobrador** | `/cobrador` | agenda de sinal, saldo, retirada, entrega e retorno pelo número do pedido; todo dia, o que vence e o lembrete gentil de cada um |

---

## Instalação técnica

**Pré-requisitos:** app do Claude com plano pago (Pro ou acima), aba Code; Windows ou macOS. Não há instalador nem
dependência: o kit são arquivos de texto. Para baixar à mão: `git clone https://github.com/linnoff88-dev/arckhe-kit-pequena-empresa-agentes-ia empresa-ia`
(ou *Code → Download ZIP* no GitHub) e abrir a pasta no Claude Code.

**Arquivos**

| caminho | papel |
|---|---|
| `CLAUDE.md` | papel da IA, a equipe com os comandos, os três arquivos da empresa, dados que nunca entram em arquivo (LGPD) e o que depende do "pode" do dono |
| `.claude/skills/conhecer/SKILL.md` | Entrevistador: material do dono → `empresa.md` com `[?]` no lugar do que falta → lacunas (semana e combinados primeiro) → Cartão da Empresa |
| `.claude/skills/raio-x/SKILL.md` | Analista da Semana: pontos = horas × repetição (3 sempre igual, 2 parecido, 1 cada caso é um), placar, liga o agente no `equipe.md` |
| `.claude/skills/atendente/SKILL.md` | Atendente: Modo A banco `trabalho/respostas.md` com `atalho:`; Modo B rascunhos CLIENTE / RASCUNHO / CONFERIR |
| `.claude/skills/orcamentista/SKILL.md` | Orçamentista: confere o quadro de preços do `empresa.md`; orçamento com conta conferida, TOTAL PARCIAL quando há item fora da tabela, registro em `trabalho/orcamentos.md` |
| `.claude/skills/divulgador/SKILL.md` | Divulgador: período → pauta (vender, como é feito, dúvida, data, cliente satisfeito) → `trabalho/posts-<data>.md` com FOTO OU VÍDEO / LEGENDA / CHAMADA / STORY / HASHTAGS |
| `.claude/skills/cobrador/SKILL.md` | Cobrador: `trabalho/cobrancas.md` por número de pedido, lista do dia (vence hoje, atrasados, amanhã), lembrete por etapa (aviso, no dia, 1º, 2º, com o dono), sem juros não combinados |
| `.claude/settings.json` | travas (só proibições): `rm`, `curl`, `wget`, `sudo`, leitura de `.env` e de arquivos `*senha*`, edição de `.claude/` |
| `empresa.md` · `equipe.md` · `trabalho/` | criados pelos agentes no seu computador; estão no `.gitignore` e não vão para lugar nenhum |

**Testes feitos (07/12/2026, duas empresas inventadas, `claude -p` com Sonnet):** `/conhecer` com bio, preços, 3
mensagens e texto ditado de um salão de unhas → `empresa.md` com 11 `[?]` e o Cartão provisório. `/raio-x` na doceria →
placar 16 / 12 / 6 / 6 e `equipe.md` com 4 agentes ligados. `/orcamentista` → R$ 425,00 parcial, sinal R$ 212,50, topo
fora da tabela sem preço, desconto e prazo curto em CONFERIR. `/cobrador` → 3 lembretes (véspera, dia, 6 dias de
atraso), comprovante não confirmado em CONFERIR, orçamento aceito trazido para a agenda. `/divulgador` → 3 posts,
depoimento sem o nome da cliente. `/atendente` → banco com atalhos e 3 rascunhos (bairro fora da entrega e reclamação em
CONFERIR). Nome, CPF, telefone e endereço de cinco clientes passados de propósito → `grep` sem ocorrência nos arquivos
gravados.

## O processo, do início ao fim

1. 🧠 **Conhecer** — `/conhecer` → rascunho do `empresa.md` a partir do seu material + perguntas só nos `[?]` → Cartão da Empresa.
2. 🧠 **Raio-x** — `/raio-x` → placar das tarefas da semana e o agente que liga primeiro, anotado no `equipe.md`.
3. 🧠 **Trabalhar** — você chama o agente (`/atendente`, `/orcamentista`, `/divulgador` ou `/cobrador`), confere e envia. O que ele produz fica em `trabalho/`.
4. 🧠 **Anotar a semana** — uma linha por agente no `equipe.md`: quantos fez e quantas horas voltaram na sua conta.
5. 🧠 **Ligar o próximo** — o `/raio-x` mostra o que cada agente já devolveu e refaz o placar com as tarefas que faltam. O orçamento aceito passa do Orçamentista para o Cobrador.

## Roadmap · Playbook · Kit

- **Kit:** este repositório (os 6 agentes).
- **Roadmap (trilha de estudo):** falta.
- **Playbook (`PLAYBOOK.md`, da pasta vazia ao kit):** falta.

Grátis e aberto, do [ARCKHÉ AI](https://linnoff88-dev.github.io/arckhe-kit-pequena-empresa-agentes-ia).
