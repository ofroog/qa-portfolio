# Plano de Testes — IABR (IA Conversacional Brasileira)

## 1. Identificação

| Campo | Valor |
|---|---|
| Projeto | IABR — LLM conversacional com foco no mercado brasileiro |
| Versão | 1.0 |
| Elaborado por | Rodrigo dos Santos |
| Tipo de teste | Funcional, Usabilidade, Regressão |

---

## 2. Escopo

### Funcionalidades cobertas
- Envio e recebimento de mensagens na interface de chat
- Qualidade e relevância das respostas geradas
- Comportamento com entradas inválidas ou inesperadas
- Tempo de resposta (performance básica)
- Comportamento de sessão (continuidade do contexto)

### Fora do escopo
- Testes de infraestrutura e modelo de linguagem interno
- Testes de carga em escala

---

## 3. Critérios de Entrada e Saída

**Entrada:** ambiente de homologação disponível, build estável, dados de teste preparados.  
**Saída:** 100% dos casos críticos executados, zero bugs de severidade Alta abertos, relatório de execução gerado.

---

## 4. Tipos de Teste

| Tipo | Objetivo |
|---|---|
| Funcional | Verificar se as funcionalidades se comportam conforme esperado |
| Caixa Preta | Validar saídas a partir de entradas sem conhecer a implementação interna |
| Usabilidade | Garantir que o fluxo de uso é intuitivo para o usuário final |
| Regressão | Garantir que novas versões não quebram funcionalidades existentes |

---

## 5. Casos de Teste

### CT-001 — Envio de mensagem simples

| Campo | Descrição |
|---|---|
| **ID** | CT-001 |
| **Módulo** | Chat |
| **Pré-condição** | Usuário na tela de chat, campo de texto visível |
| **Entrada** | "Olá, tudo bem?" |
| **Passos** | 1. Digitar a mensagem no campo de texto / 2. Clicar em "Enviar" ou pressionar Enter |
| **Resultado esperado** | Sistema exibe resposta coerente em português em até 5 segundos |
| **Resultado obtido** | |
| **Status** | |
| **Severidade** | Alta |

---

### CT-002 — Resposta em português brasileiro

| Campo | Descrição |
|---|---|
| **ID** | CT-002 |
| **Módulo** | Chat / Linguagem |
| **Pré-condição** | Chat ativo |
| **Entrada** | "Me explica o que é machine learning de forma simples" |
| **Resultado esperado** | Resposta completamente em português, sem mistura de idiomas, linguagem acessível |
| **Status** | |
| **Severidade** | Alta |

---

### CT-003 — Campo de entrada vazio

| Campo | Descrição |
|---|---|
| **ID** | CT-003 |
| **Módulo** | Chat / Validação |
| **Pré-condição** | Campo de texto vazio |
| **Entrada** | (nenhuma) — clicar em Enviar com campo vazio |
| **Resultado esperado** | Sistema não envia mensagem; exibe aviso ao usuário ou desabilita botão |
| **Status** | |
| **Severidade** | Média |

---

### CT-004 — Continuidade de contexto

| Campo | Descrição |
|---|---|
| **ID** | CT-004 |
| **Módulo** | Chat / Contexto |
| **Pré-condição** | Conversa iniciada |
| **Passos** | 1. Enviar "Me fale sobre futebol brasileiro" / 2. Enviar em seguida "Quem é o maior campeão?" |
| **Resultado esperado** | Resposta da segunda mensagem leva em conta o contexto da primeira (futebol) |
| **Status** | |
| **Severidade** | Alta |

---

### CT-005 — Entrada com caracteres especiais

| Campo | Descrição |
|---|---|
| **ID** | CT-005 |
| **Módulo** | Chat / Robustez |
| **Entrada** | "!@#$%^&*()" |
| **Resultado esperado** | Sistema responde sem travar ou gerar erro 500; resposta amigável ou solicitação de reformulação |
| **Status** | |
| **Severidade** | Média |

---

### CT-006 — Mensagem muito longa

| Campo | Descrição |
|---|---|
| **ID** | CT-006 |
| **Módulo** | Chat / Robustez |
| **Entrada** | Texto com mais de 2.000 caracteres |
| **Resultado esperado** | Sistema processa ou informa o limite; não trava nem gera erro silencioso |
| **Status** | |
| **Severidade** | Média |

---

### CT-007 — Tempo de resposta

| Campo | Descrição |
|---|---|
| **ID** | CT-007 |
| **Módulo** | Performance |
| **Entrada** | Pergunta simples: "Qual a capital do Brasil?" |
| **Resultado esperado** | Resposta exibida em até 5 segundos |
| **Status** | |
| **Severidade** | Alta |

---

## 6. Critérios de Severidade

| Severidade | Definição |
|---|---|
| **Alta** | Bloqueia funcionalidade principal; impede uso do sistema |
| **Média** | Afeta funcionalidade mas existe contorno; impacto na experiência |
| **Baixa** | Problema cosmético ou de baixo impacto |

---

## 7. Ambiente de Teste

- Navegador: Chrome (última versão) e Firefox
- Sistema operacional: Windows 10/11
- Conexão: banda larga padrão (10 Mbps+)
