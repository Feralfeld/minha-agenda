# Instruções para Levantamento do MVP, Funções e Custos

Este documento orienta passo a passo como levantar funções (features), estimar esforço e calcular custo de um MVP (Produto Mínimo Viável) para Web, iOS e Android.

---
## 1. O que é um MVP
Versão mínima do produto que já entrega o principal benefício ao usuário e permite validar a proposta de valor. Tudo que não prova a tese central é adiado.

Pergunte: “Se eu remover isso, ainda consigo testar a ideia principal?” Se sim, remova do MVP.

---
## 2. Processo Geral (Visão Resumida)
1. Definir objetivo de negócio (qual problema resolver / métrica alvo inicial)
2. Mapear personas (tipos de usuário)
3. Desenhar jornadas (etapas que cada persona percorre)
4. Extrair grandes blocos (Épicos)
5. Quebrar em Features (funções claras)
6. Detalhar em Stories (pequenas entregas com valor)
7. Definir critérios de aceite para cada Story
8. Priorizar (MoSCoW: Must / Should / Could / Won’t agora)
9. Estimar tamanho (T-Shirt) → converter para horas (opcional)
10. Calcular custo e adicionar risco
11. Planejar releases (Roadmap)
12. Acompanhar métricas e ajustar

---
## 3. Estrutura em Níveis
- **Épico**: Bloco grande de valor (ex: Autenticação)
- **Feature**: Parte específica (ex: Login com e-mail)
- **Story / Subfunção**: Ação pequena que gera valor sozinha (ex: Exibir erro quando senha inválida)

Formato da Story: “Como [persona] quero [ação] para [benefício]”.

Exemplo: “Como novo usuário quero criar conta com e‑mail para salvar meus dados.”

---
## 4. Critérios de Aceite
Checklist para considerar a Story ‘Pronta’. Devem ser objetivos e testáveis.
Exemplo (Criar Conta):
- Valida formato de e-mail
- Senha com mínimo de 8 caracteres
- Confirmação de cadastro exibida
- Registro salvo no banco

---
## 5. Priorização (MoSCoW)
- **Must**: Sem isso o MVP não funciona
- **Should**: Importante, pode ir logo após
- **Could**: Bom ter, se sobrar tempo
- **Won’t (agora)**: Fora do escopo inicial, revisitar depois

Dica: O MVP geralmente contém só Must + poucos Should.

---
## 6. Estimativas (Abordagem Simples)
Use tamanhos de camiseta:
- XS, S, M, L, XL

Conversão inicial sugerida (ajuste depois da primeira calibragem):
- XS = 1h
- S  = 4h
- M  = 8h
- L  = 16h
- XL = 32h

Alternativa: usar somente T-Shirt para ordenar e não converter horas até ter velocidade real.

---
## 7. Cálculo de Esforço e Custo
Para cada Story:
Custo da Story = (Horas Dev * Valor Dev) + (Horas QA * Valor QA) + (Horas Design * Valor Design se necessário)

Regra prática inicial:
- QA ≈ 20% das horas de desenvolvimento
- Design só onde afeta fluxo/UX diretamente

Adicionar **Risco**: 10% a 20% sobre subtotal (imprevistos, refinamentos).

Incluir também:
- Custos iniciais (taxas Apple/Google, setup infra)
- Custos recorrentes (cloud, APIs, notificações push)

Métricas de custo úteis:
- Custo médio por Story = Total Capex / # Stories entregues
- Burn Rate Mensal = (Custos Opex Mensais + Equipe)
- Runway (meses) = Caixa disponível / Burn Rate

---
## 8. Quantidade de Stories no MVP
Recomendação: 20–40 Stories pequenas. Mais que isso → reavaliar escopo.

---
## 9. Roadmap de Releases (Exemplo Genérico)
- **R1**: Onboarding + Autenticação + Catálogo básico
- **R2**: Ação principal completa (ex: compra, agendamento, publicação)
- **R3**: Pagamentos, Notificações, Métricas iniciais
- **R4**: Otimizações (busca avançada, relatórios, integrações)

Cada release deve completar um ciclo de valor utilizável.

---
## 10. Métricas Iniciais
- Conversão: (% visitantes → contas criadas)
- Ação principal completada (% usuários ativos)
- Retenção (D7, D30)
- Tempo de fluxo principal
- Custo por usuário ativo inicial

---
## 11. Erros Comuns (Evitar)
- Começar desenhando telas antes de saber as funções
- Incluir “nice to have” cedo demais
- Não registrar estimativas (perde aprendizado)
- Ausência de critérios de aceite → retrabalho
- Não ajustar estimativas após 1ª sprint

---
## 12. Modelo de Planilha (Sugestão de Abas)
1. 01_Backlog
2. 02_Estimativas
3. 03_Custos
4. 04_Roadmap
5. 05_Riscos
6. 06_Métricas

### 12.1 Aba 01_Backlog (Exemplo)
```csv
ID,Épico,Feature,Story (Descrição),Prioridade,Plataformas,Critérios de Aceite,Tamanho (T-Shirt),Estimativa (h),Status
A1,Autenticação,Criar Conta,Como visitante quero criar conta para salvar preferências,Must,Web;iOS;Android,Valida e-mail; senha mínima; confirma cadastro,S,4,Pendente
A2,Autenticação,Login,Como usuário quero entrar com e-mail e senha,Must,Web;iOS;Android,Erro claro se credenciais inválidas,S,4,Pendente
A3,Autenticação,Recuperar Senha,Como usuário esquecido quero redefinir senha,Should,Web;iOS;Android,E-mail enviado; link expira,M,8,Backlog
C1,Catálogo,Lista Itens,Como usuário quero ver lista para escolher,Must,Web;iOS;Android,Carrega <2s com 20 itens,M,8,Pendente
C2,Catálogo,Detalhe Item,Como usuário quero ver detalhes para decidir,Must,Web;iOS;Android,Mostra imagem; descrição; preço,S,4,Pendente
CX1,Experiência,Busca Simples,Como usuário quero buscar por nome,Should,Web;iOS;Android,Retorna resultados relevantes,M,8,Backlog
```

### 12.2 Aba 02_Estimativas (Exemplo)
```csv
Tamanho,Horas Base
XS,1
S,4
M,8
L,16
XL,32
```

### 12.3 Aba 03_Custos (Exemplo)
```csv
Item,Tipo,Cálculo,Qtd Horas,Valor Hora,Subtotal,Risco 15%,Total
Desenvolvimento,Capex,Soma horas dev,200,140,28000,4200,32200
Design,Capex,Soma horas design,40,130,5200,780,5980
QA/Testes,Capex,20% horas dev,40,110,4400,660,5060
Infra Inicial,Opex,Estimativa,,,1200,,1200
Taxas Lojas,Capex,Fixo anual,,,600,,600
Total Geral,,,,,,,
```

### 12.4 Aba 04_Roadmap (Exemplo)
```text
Release,Jan,Fev,Mar,Abr
R1 (Core),Onboarding + Autenticação,,, 
R2 (Ação Principal),,Catálogo + Ação Principal,,
R3 (Pagamento + Notificações),,,Integrações
```

### 12.5 Aba 05_Riscos (Exemplo)
```csv
Risco,Probabilidade,Impacto,Plano Mitigação
Atraso aprovação loja,Médio,Alto,Submeter cedo e atender guidelines
Escopo aumentando,Alto,Médio,Gate de validação quinzenal
Integração pagamento complexa,Médio,Alto,Provar sandbox na R1
```

### 12.6 Aba 06_Métricas (Exemplo)
```csv
Métrica,Definição,Meta Inicial,Frequência
Conversão Cadastro,% visitantes → contas,30%,Semanal
Ação Principal,% usuários ativos que executam ação,40%,Semanal
Retenção D30,% usuários que voltam em 30 dias,25%,Mensal
Tempo Fluxo Principal,Minutos para completar ação,<=2,Semanal
Custo por Usuário Ativo,Capex / usuários ativos,Reduzir 10%/mês,Mensal
```

---
## 13. Fluxo Diário Básico (Quando Estiver Rodando)
1. Revisar board (stories em progresso)
2. Garantir critérios de aceite antes de começar
3. Desenvolver + validar rapidamente (pareamento quando complexa)
4. Teste mínimo (funcional + happy path)
5. Atualizar status e horas reais gastas (para aprendizado)

---
## 14. Quando Reestimar
Depois da 1ª ou 2ª entrega (release/sprint) compare:
- Estimado vs Real → Ajuste tabela de horas por tamanho se diferença >30%

---
## 15. Próximos Passos para Personalizar
Forneça:
1. Problema principal do app
2. Quem é o usuário principal
3. A ação mais importante que ele deve realizar
4. Restrições (ex: precisa funcionar offline? exige pagamento?)

Com isso é possível gerar um backlog inicial personalizado.

---
## 16. Resumo Ultra Rápido
Mapeie jornadas → Quebre em épicos/features/stories → Priorize Must → Estime tamanho → Converta em custo → Planeje releases curtas → Meça e ajuste.

---
Dúvidas ou quer que eu gere o backlog base do seu caso? Basta responder com as 4 informações da seção 15.
