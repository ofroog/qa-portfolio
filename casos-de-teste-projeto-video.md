# Casos de Teste — Projeto-Video (SaaS de Corte de Vídeo)

## Identificação

| Campo | Valor |
|---|---|
| Projeto | Projeto-Video — SaaS de corte automático de vídeos do YouTube |
| Elaborado por | Rodrigo dos Santos |
| Técnica | Caixa Preta |
| Tipos de teste | Funcional, Usabilidade, Robustez |

---

## Casos de Teste

### CT-001 — URL válida do YouTube

| Campo | Descrição |
|---|---|
| **ID** | CT-001 |
| **Módulo** | Entrada de URL |
| **Pré-condição** | Sistema disponível, campo de URL visível |
| **Entrada** | URL válida de vídeo público do YouTube |
| **Passos** | 1. Colar URL no campo / 2. Confirmar / 3. Aguardar processamento |
| **Resultado esperado** | Sistema aceita URL, inicia processamento e exibe progresso ou resultado |
| **Severidade** | Alta |
| **Status** | |

---

### CT-002 — URL inválida

| Campo | Descrição |
|---|---|
| **ID** | CT-002 |
| **Módulo** | Validação de entrada |
| **Entrada** | "https://www.google.com" (URL não é do YouTube) |
| **Resultado esperado** | Sistema exibe mensagem de erro clara: "URL inválida" ou "Insira um link do YouTube" |
| **Severidade** | Alta |
| **Status** | |

---

### CT-003 — Campo URL vazio

| Campo | Descrição |
|---|---|
| **ID** | CT-003 |
| **Módulo** | Validação de entrada |
| **Entrada** | Campo vazio — clicar em processar |
| **Resultado esperado** | Botão desabilitado ou mensagem "Campo obrigatório"; nenhum processamento iniciado |
| **Severidade** | Alta |
| **Status** | |

---

### CT-004 — Vídeo privado ou removido

| Campo | Descrição |
|---|---|
| **ID** | CT-004 |
| **Módulo** | Processamento |
| **Entrada** | URL de vídeo privado ou deletado do YouTube |
| **Resultado esperado** | Mensagem de erro amigável informando que o vídeo não está disponível |
| **Severidade** | Média |
| **Status** | |

---

### CT-005 — Download do vídeo cortado

| Campo | Descrição |
|---|---|
| **ID** | CT-005 |
| **Módulo** | Download |
| **Pré-condição** | Vídeo processado com sucesso |
| **Passos** | 1. Clicar em "Download" / 2. Aguardar arquivo |
| **Resultado esperado** | Arquivo de vídeo baixado com sucesso, reproduzível, no formato esperado (mp4) |
| **Severidade** | Alta |
| **Status** | |

---

### CT-006 — Vídeo muito longo

| Campo | Descrição |
|---|---|
| **ID** | CT-006 |
| **Módulo** | Robustez / Performance |
| **Entrada** | URL de vídeo com mais de 60 minutos |
| **Resultado esperado** | Sistema processa (mesmo que mais lento), informa o usuário sobre o progresso, ou informa limite de duração suportado |
| **Severidade** | Média |
| **Status** | |

---

### CT-007 — Interface responsiva (mobile)

| Campo | Descrição |
|---|---|
| **ID** | CT-007 |
| **Módulo** | Usabilidade |
| **Pré-condição** | Acessar pelo navegador do celular ou DevTools em resolução 375px |
| **Resultado esperado** | Layout se adapta corretamente; campos e botões visíveis e utilizáveis |
| **Severidade** | Baixa |
| **Status** | |

---

### CT-008 — Regressão: URL válida após tentativa inválida

| Campo | Descrição |
|---|---|
| **ID** | CT-008 |
| **Módulo** | Regressão |
| **Passos** | 1. Inserir URL inválida (deve exibir erro) / 2. Limpar campo / 3. Inserir URL válida |
| **Resultado esperado** | Erro da tentativa anterior não persiste; sistema processa normalmente a URL válida |
| **Severidade** | Alta |
| **Status** | |
