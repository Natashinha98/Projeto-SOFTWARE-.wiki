# CASOS DE USO - SISTEMA DE CINEMA

## CU-01: Comprar ingresso

| Campo | Descrição |
|-------|-----------|
| **Identificação** | CU-01 |
| **Nome** | Comprar ingresso |
| **Descrição** | Permite que o cliente compre um ingresso escolhendo filme, sessão e assento |
| **Atores** | Cliente, Sistema de Pagamento (externo) |
| **Pré-condição** | Ter filme e sessão disponíveis |
| **Pós-condição** | Ingresso gerado e assento marcado como ocupado |
| **Fluxo principal** | 1. Cliente consulta filmes em cartaz<br>2. Cliente escolhe cinema, sala e horário<br>3. Cliente seleciona os assentos<br>4. Sistema verifica se assentos tão livres<br>5. Sistema bloqueia os assentos temporariamente<br>6. Cliente escolhe pagamento<br>7. Sistema manda pro pagamento<br>8. Pagamento confirma<br>9. Sistema gera ingresso<br>10. Sistema salva venda. Sistema da opção de imprir o ingresso ou não |
| **Fluxo alternativo** | 3a. Assento já ocupado: Sistema avisa e pede pra escolher outro |
| **Fluxo de exceção** | 8a. Pagamento deu errado: Sistema avisa e volta pro passo 6 |

## CU-02: Aplicar meia-entrada

| Campo | Descrição |
|-------|-----------|
| **Identificação** | CU-02 |
| **Nome** | Aplicar meia-entrada |
| **Descrição** | Cliente informa que tem direito a meia e sistema aplica desconto |
| **Atores** | Cliente |
| **Pré-condição** | Cliente selecionou ingresso e informou que é meia |
| **Pós-condição** | Desconto aplicado e categoria registrada pra relatório |
| **Fluxo principal** | 1. Cliente diz que é meia-entrada<br>2. Cliente escolhe categoria (estudante, idoso, professor)<br>3. Sistema pede comprovante<br>4. Sistema valida<br>5. Sistema aplica desconto |
| **Fluxo alternativo** | 4a. Comprovante inválido: Sistema não aplica desconto e avisa |
| **Fluxo de exceção** | 4b. Erro na validação: Sistema cancela e pede pra tentar de novo |

## CU-03: Usar benefícios do programa de fidelidade

| Campo | Descrição |
|-------|-----------|
| **Identificação** | CU-03 |
| **Nome** | Usar fidelidade |
| **Descrição** | Cliente cadastrado ganha vantagens (melhores assentos ou ingresso grátis) |
| **Atores** | Cliente cadastrado |
| **Pré-condição** | Cliente logado no programa |
| **Pós-condição** | Benefício aplicado |
| **Fluxo principal** | 1. Sistema vê que cliente é fidelidade<br>2. Verifica se compra é com 2+ dias de antecedência<br>3. Se for, libera assentos premium<br>4. Verifica se é mês do aniversário do cliente<br>5. Se for, libera 1 ingresso grátis |
| **Fluxo alternativo** | 2a. Compra em cima da hora: Não libera assentos premium<br>4a. Já usou ingresso grátis esse mês: Não libera outro |
| **Fluxo de exceção** | 5a. Sistema buga na validação: Cliente tenta de novo ou fala com admin |

## CU-04: Cadastrar no programa de fidelidade 

| Campo | Descrição |
|-------|-----------|
| **Identificação** | CU-04 |
| **Nome** | Se cadastrar no programa de fidelidade |
| **Descrição** | Cliente faz cadastro pra ganhar benefícios |
| **Atores** | Cliente |
| **Pré-condição** | Cliente não ser cadastrado ainda |
| **Pós-condição** | Cliente vira membro do programa |
| **Fluxo principal** | 1. Cliente acessa opção "Quero ser fidelidade"<br>2. Preenche nome, CPF, data de nascimento, email<br>3. Cria senha<br>4. Sistema verifica se CPF/email já não tão cadastrados<br>5. Sistema salva dados<br>6. Sistema avisa que cadastro deu certo e fica registrado agora no perfil dele fidelidade = sim |
| **Fluxo alternativo** | 4a. Já tem cadastro: Sistema fala pra fazer login |
| **Fluxo de exceção** | 5a. Erro ao salvar: Pede pra tentar de novo |

## CU-05: Gerenciar filmes/salas/sessões

| Campo | Descrição |
|-------|-----------|
| **Identificação** | CU-05 |
| **Nome** | Gerenciar filmes/salas/sessões |
| **Descrição** | Admin cadastra, edita ou exclui filme, sala ou sessão |
| **Atores** | Administrador |
| **Pré-condição** | Admin logado |
| **Pós-condição** | Dados salvos no sistema e histórico de programaçao da sala atualizado. |
| **Fluxo principal** | 1. Admin acessa painel<br>2. Escolhe cadastrar filme/sala/sessão<br>3. (Se for filme) Seleciona título da lista da ANCINE<br>4. Preenche as informações (sala, data, horário)<br>5. Sistema valida<br>6. Sistema salva |
| **Fluxo alternativo** | 3a. Admin quer editar/excluir: Seleciona item existente, altera ou remove |
| **Fluxo de exceção** | 5a. Dados inválidos: Sistema pede pra corrigir |

## CU-06: Gerar relatórios

| Campo | Descrição |
|-------|-----------|
| **Identificação** | CU-06 |
| **Nome** | Gerar relatório de vendas |
| **Descrição** | Sistema gera relatórios |
| **Atores** | Sistema (automático), Administrador (manual) |
| **Pré-condição** | Sessão finalizada (p/ automático) OU admin quer ver dados (p/ manual) |
| **Pós-condição** | Relatório gerado e disponível |
| **Fluxo principal (automático)** | 1. Sessão termina<br>2. Sistema pega todas vendas daquela sessão<br>3. Calcula total de ingressos<br>4. Calcula renda total<br>5. Separa meias por categoria (estudante, idoso, professor)<br>6. Salva relatório no histórico<br>7. (Se for enviar p/ ANCINE, dispara CU-07) |
| **Fluxo principal (manual)** | 1. Admin acessa relatórios<br>2. Escolhe filtro (sessão, filme, cinema, período)<br>3. Sistema busca dados<br>4. Mostra na tela |
| **Fluxo alternativo** | 2a. Não tem venda no período: Sistema avisa que não tem dados |
| **Fluxo de exceção** | 3a. Erro no cálculo: Sistema pede pra tentar de novo |

## CU-07: Enviar dados pra ANCINE

| Campo | Descrição |
|-------|-----------|
| **Identificação** | CU-07 |
| **Nome** | Mandar relatório pra ANCINE |
| **Descrição** | Sistema envia relatórios obrigatórios pro governo |
| **Atores** | Administrador, Sistema da ANCINE |
| **Pré-condição** | Relatórios gerados e OK |
| **Pós-condição** | ANCINE confirma recebimento |
| **Fluxo principal** | 1. Admin pede pra enviar (ou sistema envia automático)<br>2. Sistema junta os dados<br>3. Manda pro sistema da ANCINE<br>4. ANCINE confirma |
| **Fluxo alternativo** | 4a. Não confirmou: Sistema marca pra tentar de novo depois |
| **Fluxo de exceção** | 3a. Internet caiu: Sistema registra erro e tenta depois |

## CU-08: Receber lista de filmes da ANCINE

| Campo | Descrição |
|-------|-----------|
| **Identificação** | CU-08 |
| **Nome** | Atualizar catálogo de filmes |
| **Descrição** | ANCINE manda lista oficial e sistema atualiza |
| **Atores** | Sistema da ANCINE |
| **Pré-condição** | ANCINE ter lista nova |
| **Pós-condição** | Banco de dados atualizado |
| **Fluxo principal** | 1. ANCINE envia lista<br>2. Sistema recebe<br>3. Atualiza os filmes disponíveis |
| **Fluxo alternativo** | 2a. Lista já é a mesma: Sistema ignora e confirma |
| **Fluxo de exceção** | 2b. Arquivo corrompido: Sistema rejeita |

# Diagrama de Classes

![flowchart (2)](https://github.com/user-attachments/assets/81bf9a39-dc05-4c6c-a0c4-9f594ddcb151)
