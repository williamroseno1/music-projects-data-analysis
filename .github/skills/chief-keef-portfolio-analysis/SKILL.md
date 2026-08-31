---
name: chief-keef-portfolio-analysis
description: "Use when: structuring a data analysis project for portfolio use, turning a raw dataset into a polished analytical narrative, validating assumptions, and preparing reproducible notebook-based insights with business context."
---

# Chief Keef Portfolio Analysis

## Objetivo
Transformar um dataset bruto em um projeto analítico bem documentado, visualmente consistente e pronto para portfólio, com foco em clareza, rigor e narrativa de negócios.

## Escopo
Este skill é ideal para projetos de análise exploratória com dados tabulares, especialmente quando a meta é apresentar um estudo de caso profissional em GitHub, LinkedIn, entrevistas ou revisões técnicas.

## Fluxo de trabalho

### 1. Definir a proposta do projeto
- Entender o contexto do dado e o público-alvo.
- Formular perguntas de negócio claras e mensuráveis.
- Decidir se o objetivo é análise técnica, storytelling de carreira, comparaçãode desempenho ou tomada de decisão.

### 2. Validar a qualidade do dataset
- Verificar colunas, tipos, linhas e nulos.
- Confirmar se o dado está completo e consistente.
- Checar unidades, escala e contexto temporal.
- Construir uma hipótese inicial a partir da estrutura dos dados.

### 3. Limpar e preparar os dados
- Padronizar nomes de colunas.
- Transformar categorias e datas quando necessário.
- Criar colunas derivadas apenas quando elas ajudarem a análise.
- Registrar suposições e regras de negócio usadas.

### 4. Explorar com rigor analítico
- Validar tendência central, distribuição e outliers.
- Comparar grupos relevantes (por tipo de projeto, ano, performance etc.).
- Aplicar métricas que respondam às perguntas iniciais.
- Preferir análises simples, interpretáveis e bem explicadas.

### 5. Construir a narrativa do projeto
- Relacionar os resultados com o contexto do artista ou do domínio.
- Destacar insights principais em linguagem clara.
- Organizar a análise em ordem lógica: contexto, método, resultado e conclusão.
- Priorizar conclusões que sustentem uma apresentação de portfólio.

### 6. Visualizar com qualidade profissional
- Usar gráficos simples, legíveis e com títulos claros.
- Evitar visualizações excessivamente complexas quando a mensagem for simples.
- Adicionar legendas, rótulos e contexto suficientes para leitura autonoma.
- Repetir padrão visual em todas as figuras.

### 7. Preparar a entrega para portfolio
- Incluir README com objetivo, metodologia, estrutura do projeto e principais achados.
- Manter notebook organizado, com comentários e sequência lógica.
- Documentar como reproduzir a análise.
- Garantir que a apresentação do trabalho seja compreensível mesmo para alguém que não conhece o dataset.

## Pontos de decisão

- Se os dados forem pequenos e bem estruturados: priorizar pandas + notebook + gráficos claros.
- Se houver inconsistência: limpar e validar antes de qualquer conclusão.
- Se o público for técnico: explicar a metodologia de forma detalhada.
- Se o público for geral: enfatizar tendências, impacto e narrativa de negócio.
- Se o objetivo for portfolio: priorizar organização, legibilidade e apresentação visual.

## Critérios de conclusão
O projeto deve estar pronto quando:
- houver README bem estruturado;
- os dados forem validados e documentados;
- a análise responder às perguntas iniciais;
- existir pelo menos uma visualização significativa por insight principal;
- o notebook estiver reproduzível;
- o resultado puder ser entendido em menos de 5 minutos por um leitor externo.

## Entregáveis recomendados
- README.md com contexto, objetivo, estrutura e conclusões;
- requirements.txt com dependências;
- notebook de exploração com análise e gráficos;
- dataset original em pasta dedicada;
- documentação de metodologia e próximos passos.

## Boas práticas de portfolio
- Escrever em português ou inglês com consistência;
- priorizar qualidade e clareza sobre quantidade de código;
- incluir insights executivos no topo do README;
- demonstrar pensamento analítico, não apenas gráficos;
- manter a apresentação profissional e narrativa coerente.
