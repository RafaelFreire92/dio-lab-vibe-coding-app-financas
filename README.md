# 💸 App de Finanças Pessoais com Vibe Coding

> **Clara — Sua Organizadora Financeira Pessoal**  
> *Você conversa, ela cuida das contas.*

🔗 **Acesse o resultado final no Lovable:** [clara-pocket-planner.lovable.app](https://clara-pocket-planner.lovable.app)

---

## 📑 Índice
- [✨ Sobre a Clara (Funcionalidades)](#-sobre-a-clara-funcionalidades)
- [📸 Telas do Projeto](#-telas-do-projeto)
- [🛠️ Processo de Criação (Vibe Coding)](#️-processo-de-criação-vibe-coding)
  - [1. PRD refinado com Gemini](#1-prd-refinado-com-gemini)
  - [2. Interações com o Lovable](#2-interações-com-o-lovable)
- [🧠 Reflexão](#-reflexão)
- [💬 Conclusão](#-conclusão)

---

## ✨ Sobre a Clara (Funcionalidades)

### 💬 Registro Natural
Você registra seus gastos falando naturalmente. Basta escrever algo como:
- *"Gastei 85 no mercado no débito"*
- *"Comprei um tênis de 400 em 4x no Nubank"*

A Clara entende automaticamente o **valor**, a **data**, a **categoria** e o **cartão**. Antes de salvar, ela mostra os detalhes para você confirmar ou ajustar.

### 🧮 Contas sem Errar
Os números não vêm da conversa: são calculados de forma fixa e precisa.
- **Fechamento inteligente:** compras antes do dia de fechamento entram na fatura atual; no dia ou depois, vão para a seguinte.
- **Controle de parcelas:** compras parceladas ficam ligadas umas às outras e aparecem automaticamente mês a mês.

### 💳 Cartões e Faturas Sempre à Vista
- Visualize o **limite usado** e o **valor disponível** de cada cartão.
- Receba avisos automáticos ao atingir **80%** e **100%** do limite.
- **Sem duplicidade:** pagar uma fatura reduz seu saldo, mas não duplica a despesa.

### 📊 Resumo do Mês
Tenha clareza total sobre sua vida financeira:
- Quanto entrou e quanto saiu em dinheiro.
- O que ainda deve de fatura.
- Para onde seu dinheiro foi, **categoria por categoria**.
- **Radar de parcelas:** visualize seus compromissos dos próximos 6 meses.

### 🎯 Metas com Plano
Você diz o sonho, o valor e o prazo, e a Clara calcula exatamente **quanto guardar por mês**. Cada aporte registrado aproxima você da sua meta.

### 🔔 Alertas Antes de Virar Problema
Fique no controle com notificações personalizáveis (você pode ligar ou desligar cada uma):
- Lembretes de fechamento e vencimento.
- Alertas de limite do cartão.
- Resumo semanal.

### 🔒 É Só Seu
Cada pessoa tem seu próprio espaço, com nome, renda e preferências. Você tem total controle e pode **excluir sua conta e todos os dados quando quiser**.

---

## 📸 Telas do Projeto

<img width="1888" height="940" alt="Tela do aplicativo Clara 1" src="https://github.com/user-attachments/assets/8ecc6746-5069-413d-862b-9b5c827601f3" />

<img width="1887" height="934" alt="Tela do aplicativo Clara 2" src="https://github.com/user-attachments/assets/17ae106d-4670-473d-9568-819cbd1f4528" />

<img width="1909" height="941" alt="Tela do aplicativo Clara 3" src="https://github.com/user-attachments/assets/bcc5b734-8a21-4889-9717-4b856b8a02b4" />

---

## 🛠️ Processo de Criação (Vibe Coding)

### 1. PRD refinado com Gemini

<details>
<summary><strong>📄 Clique aqui para expandir o PRD completo usado no projeto</strong></summary>

```text
ATUE COMO UM ENGENHEIRO DE PRODUTO E DESIGNER SÊNIOR.

Quero criar um aplicativo Web responsivo (mobile-first) de Organização de Finanças Pessoais baseado em conversa por texto com um Agente Financeiro proativo.

Idioma da interface e das interações: Português do Brasil (PT-BR).
Tom de voz: Educativo, acolhedor, simples e sem julgamentos (focado em iniciantes).

====================================================================
1. VISÃO GERAL E OBJETIVO DO MVP
====================================================================
- Problema: Iniciantes desistem de apps financeiros por causa de formulários manuais complexos e dificuldade em controlar cartão de crédito e compras parceladas.
- Solução: Um app onde o usuário registra receitas, gastos à vista e compras parceladas digitando em linguagem natural no chat. Um Agente Financeiro organiza tudo automaticamente, projeta faturas futuras e envia alertas/dicas proativas.
- Entrada no MVP: Apenas texto (não incluir áudio, câmera ou Open Finance agora).
- Base sólida: Estruturar banco de dados limpo, autenticação de usuário e separação clara entre a interpretação da mensagem e os cálculos financeiros (cálculos devem ser 100% determinísticos em código).

====================================================================
2. ESTRUTURA DE TELAS E NAVEGAÇÃO
====================================================================
Use uma navegação limpa (bottom bar no mobile / sidebar no desktop) com as seguintes telas:

1. Onboarding Rápido (após login/cadastro):
- Boas-vindas curtas.
- Campo opcional para informar renda mensal estimada.
- Opção de cadastrar o primeiro cartão de crédito (nome, limite, dia de fechamento, dia de vencimento) ou pular para o chat.

2. Chat Principal (Tela Inicial / Home):
- Interface de conversa moderna onde o usuário digita frases como:
  - "Gastei 85 no mercado no débito"
  - "Recebi 3500 de salário"
  - "Comprei um tênis de 400 em 4x no Nubank"
- Para cada registro interpretado, exibir um Card Compacto de Confirmação dentro do chat mostrando: tipo (receita/despesa), valor, categoria, forma de pagamento, data/fatura e parcelas (se houver).
- O Card deve ter botões rápidos de "Editar" e "Excluir".
- Se faltar alguma informação essencial (ex: valor ou qual cartão usar), o agente pergunta de forma curta antes de salvar.
- Exibir também mensagens proativas do Agente (alertas de fatura, resumo semanal e dicas de economia).

3. Resumo e Relatórios:
- Cards no topo: Entradas do mês, Saídas à vista, Fatura atual, Saldo previsto.
- Gráfico simples de gastos por categoria (barras ou rosca).
- Radar de Parcelas: visão dos próximos 3 a 6 meses mostrando quanto já está comprometido em faturas futuras.
- Lista de transações recentes com filtro por mês/categoria e opção de editar ou excluir.

4. Cartões e Faturas:
- Lista de cartões cadastrados com barra visual de limite usado vs. disponível.
- Detalhamento da fatura atual (aberta) e próximas faturas (com parcelas futuras listadas).
- Botão "Marcar fatura como paga" (deve quitar a fatura sem duplicar o valor como novo gasto nos relatórios por categoria).
- Botão para adicionar/editar cartões.

5. Metas Financeiras:
- Cards com progresso visual (barra de progresso e percentual) para cada meta.
- Botão para criar nova meta (nome, valor-alvo, prazo) com cálculo automático de quanto guardar por mês.
- Botão rápido para registrar um aporte na meta.

6. Configurações:
- Gerenciar categorias padrão (Alimentação, Moradia, Transporte, Saúde, Lazer, Assinaturas, Educação, Outros).
- Preferências de alertas proativos (ativar/desativar resumo semanal, alerta de 80% do limite/categoria, lembrete de vencimento de fatura).
- Dados da conta e opção de excluir conta/dados.

====================================================================
3. REGRAS DE NEGÓCIO CRÍTICAS (DETERMINÍSTICAS)
====================================================================
- Regra de Competência da Fatura:
  - Compras no cartão feitas ANTES do dia de fechamento entram na fatura do mês atual.
  - Compras feitas NO DIA do fechamento ou APÓS entram na fatura do mês seguinte.
- Regra de Parcelamento:
  - Uma compra parcelada (ex: R$ 400 em 4x) deve gerar 4 parcelas de R$ 100 distribuídas automaticamente nas faturas consecutivas correspondentes, vinculadas a um mesmo grupo de parcelamento.
- Pagamento de Fatura:
  - Pagar a fatura reduz o saldo em conta/caixa, mas NÃO deve ser somado novamente nos gráficos de despesas por categoria (evitar dupla contagem).
- Agente Financeiro Proativo (Gatilhos):
  - Alerta quando uma categoria ou fatura atingir 80% e 100% do limite definido.
  - Resumo semanal automático com total gasto, maior categoria e saldo restante.
  - Lembrete próximo ao fechamento e ao vencimento da fatura.
- Guardrail: O agente dá dicas comportamentais de economia, mas nunca recomenda compra/venda de investimentos ou ativos financeiros.

====================================================================
4. MODELAGEM DE BANCO DE DADOS SUGERIDA
====================================================================
Estruturar tabelas relacionais limpas vinculadas ao user_id (com RLS ativo):
- profiles (id, full_name, monthly_income, proactive_alerts_enabled, created_at)
- categories (id, user_id, name, icon, color, monthly_limit, is_default)
- credit_cards (id, user_id, name, credit_limit, closing_day, due_day)
- invoices (id, user_id, credit_card_id, month, year, total_amount, status [open/closed/paid], paid_at)
- installment_groups (id, user_id, description, total_amount, total_installments, credit_card_id, created_at)
- transactions (id, user_id, type [income/expense], description, amount, date, payment_method [debit_pix_cash/credit_card], category_id, credit_card_id, invoice_id, installment_group_id, installment_number)
- goals (id, user_id, name, target_amount, current_amount, deadline)
- chat_messages (id, user_id, sender [user/agent], content, message_type [text/transaction_card/proactive_alert], related_transaction_id, created_at)

====================================================================
5. DIRETRIZES DE DESIGN (UI/UX)
====================================================================
- Visual limpo, moderno, leve e confiável (estilo fintech amigável).
- Paleta sugerida: fundo claro (off-white/cinza muito suave), verde esmeralda para ações positivas/receitas, coral/vermelho suave para alertas/despesas e azul/roxo discreto para o Agente Financeiro.
- Cards com bordas arredondadas, boa legibilidade numérica (valores em R$ formatados corretamente no padrão brasileiro: R$ 1.250,00).
- Responsividade total: excelente usabilidade tanto em tela de celular quanto em desktop.

====================================================================
6. ESCOPO NEGATIVO (NÃO IMPLEMENTAR AGORA)
====================================================================
- Não incluir integração bancária (Open Finance).
- Não incluir upload de áudio, foto de nota fiscal ou leitura de PDF/OFX.
- Não incluir gestão de investimentos, ações ou criptomoedas.
- Não incluir contas conjuntas ou múltiplos usuários na mesma conta.

Comece criando a estrutura completa de navegação, o banco de dados, o fluxo de autenticação, o chat funcional com parser inteligente de transações (incluindo cartões e parcelas) e os painéis sincronizados em tempo real.
```

</details>

### 2. Interações com o Lovable

Prompts enviados em sequência durante o desenvolvimento:

1. > `{PRD}`
2. > `Corrigir erro de build`
3. > `Você agora poderia trabalhar na parte visual ? atualmente ele se encontra dessa forma em anexo, o que não é viável para se utilizar`

---

## 🧠 Reflexão

### O que funcionou bem?
O refinamento do PRD previamente feito com o Gemini ajudou bastante, devido a baixa quantidade de créditos do lovable.

### O que não funcionou como o esperado?
As baixas interações com Lovable, consumo alto de tokens.

### O que aprendeu sobre conversar com IAs?
Que é sempre ser o mais claro e explicito possível o que você quer.

---

## 💬 Conclusão

Vibe Coding é sobre clareza, curiosidade e criatividade, não sobre perfeição técnica. O verdadeiro objetivo aqui é aprender a pensar junto com a IA, transformando ideias em conceitos reais e enxergando a tecnologia como uma extensão do seu raciocínio criativo. Cada interação é um experimento, quanto mais clara for sua intenção, mais surpreendente será o resultado.
