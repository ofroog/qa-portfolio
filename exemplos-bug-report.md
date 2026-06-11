# Exemplos de Bug Report

Documento com exemplos de bugs identificados durante testes nos projetos IABR e Projeto-Video.

---

## BUG-001 — Sistema não valida campo vazio antes do envio

| Campo | Descrição |
|---|---|
| **ID** | BUG-001 |
| **Projeto** | IABR |
| **Módulo** | Chat / Validação |
| **Severidade** | Média |
| **Prioridade** | Alta |
| **Status** | Aberto |
| **Reportado por** | Rodrigo dos Santos |

**Descrição:**  
Ao clicar no botão "Enviar" com o campo de texto vazio, o sistema realiza uma requisição ao servidor e exibe um indicador de carregamento indefinidamente, sem retornar resposta ou mensagem de erro ao usuário.

**Passos para reproduzir:**
1. Acessar a tela de chat
2. Deixar o campo de texto vazio
3. Clicar em "Enviar"

**Resultado obtido:**  
Spinner de carregamento aparece e não some. Nenhuma mensagem de erro exibida.

**Resultado esperado:**  
Botão "Enviar" deve estar desabilitado enquanto o campo estiver vazio, ou exibir mensagem: *"Digite uma mensagem antes de enviar."*

**Impacto:**  
Usuário fica preso na tela sem entender o que aconteceu. Causa requisição desnecessária ao servidor.

**Sugestão de correção:**  
Adicionar validação no frontend antes de disparar a requisição: `if (input.trim() === '') return;`

---

## BUG-002 — Mensagem de erro genérica ao inserir URL inválida

| Campo | Descrição |
|---|---|
| **ID** | BUG-002 |
| **Projeto** | Projeto-Video |
| **Módulo** | Validação de entrada |
| **Severidade** | Média |
| **Prioridade** | Média |
| **Status** | Aberto |
| **Reportado por** | Rodrigo dos Santos |

**Descrição:**  
Ao inserir uma URL que não pertence ao YouTube (ex: `https://www.google.com`), o sistema exibe apenas a mensagem genérica "Erro ao processar", sem orientar o usuário sobre o motivo ou o que fazer.

**Passos para reproduzir:**
1. Acessar o campo de URL
2. Inserir `https://www.google.com`
3. Clicar em processar

**Resultado obtido:**  
Mensagem: *"Erro ao processar."*

**Resultado esperado:**  
Mensagem clara e acionável: *"Link inválido. Insira uma URL do YouTube (ex: youtube.com/watch?v=...)"*

**Impacto:**  
Usuário não entende o problema e pode abandonar o sistema.

---

## BUG-003 — Contexto da conversa perdido após atualização da página

| Campo | Descrição |
|---|---|
| **ID** | BUG-003 |
| **Projeto** | IABR |
| **Módulo** | Chat / Sessão |
| **Severidade** | Alta |
| **Prioridade** | Alta |
| **Status** | Aberto |
| **Reportado por** | Rodrigo dos Santos |

**Descrição:**  
Ao recarregar a página durante uma conversa ativa, todo o histórico de mensagens é perdido e a sessão é reiniciada do zero, sem aviso prévio ao usuário.

**Passos para reproduzir:**
1. Iniciar uma conversa com 3 ou mais trocas de mensagens
2. Pressionar F5 (recarregar página)

**Resultado obtido:**  
Histórico zerado. Nova sessão iniciada sem mensagens anteriores.

**Resultado esperado:**  
Histórico persistido localmente (localStorage) ou aviso antes do reload: *"Atualizar a página encerrará sua conversa. Deseja continuar?"*

**Impacto:**  
Perda de contexto frustra o usuário, especialmente em conversas longas. Pode gerar abandono.

---

## Legenda de Severidade

| Nível | Critério |
|---|---|
| **Crítica** | Sistema inoperante; bloqueia todos os usuários |
| **Alta** | Funcionalidade principal comprometida; sem contorno possível |
| **Média** | Funcionalidade afetada com contorno disponível; impacto na experiência |
| **Baixa** | Problema cosmético; não afeta funcionamento |
