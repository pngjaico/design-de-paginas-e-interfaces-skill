---
name: Design de páginas e interfaces
description: Cria e refatora landing pages e interfaces usando as referências
  Impeccable, TasteSkill e Emil Kowalski, com direção de arte editorial,
  interatividade real, microinterações táteis e validação em staging. Use ao
  projetar, reconstruir ou aprimorar páginas públicas, painéis ou demonstrações
  interativas.
---

## Procedimento

### 1. Definir direção de arte e narrativa do produto (TasteSkill)
- Consulte as referências **Impeccable**, **TasteSkill** e **Emil Kowalski** em vez das skills locais padrão.
- Mapeie todas as funções reais do produto antes de desenhar o layout para integrá-las em uma jornada contínua.
- Escolha um único produto realista de loja como fio condutor em toda a página (calculadora, prévia, concorrentes, importação em lote, extensão e pós-venda).
- Gere e otimize imagens próprias (em WebP) quando necessário para mostrar o produto em contexto real.
- **Regra:** Não use grades repetitivas de cards nem objetos genéricos sem relação com o negócio, pois reduzem a credibilidade e transformam a página em catálogo genérico.
- **Regra:** Escolha uma paleta deliberada e evite recorrer por reflexo a fundos bege/creme genéricos, pois o detector do Impeccable sinaliza essa escolha como padrão artificial.
- **Regra (menos caixas):** Evite empilhar caixas fechadas em simuladores, abas e tabelas. Prefira inputs abertos com linha inferior (`border-bottom`), seletores em abas sublinhadas sem caixa de fundo e listas com divisórias finas de `1px`, miniaturas reais e barras visuais de preço/custo.

### 2. Estruturar e implementar a interface interativa
- Construa a interface com stack moderna (como React + TypeScript + Vite) e HTML pré-renderizado (SSR) para landing pages, preservando rotas existentes, autenticação, APIs e segregação por cliente.
- Implemente demonstrações interativas reais com dados locais de exemplo (simuladores, filtros, abas, prévia editável, extensão e perguntas frequentes agrupadas por assunto).
- Escreva textos diretos, curtos e explicativos, sem jargões vazios ou linguagem genérica de marketing (slop).
- Use logos reais dos canais (nunca ícones genéricos desenhados à mão) e simule extensões ou prévias dentro do contexto real do canal (ex.: cabeçalho amarelo do Mercado Livre ou laranja da Shopee com alternador entre canais e visão de busca vs. anúncio), mantendo lucro e informações principais visíveis sem esconder em acordeões.
- Nunca exponha termos técnicos de sistema ou importação crua ao usuário final (como nomes de APIs, `P25/P75`, `Scraping`, `1688` ou `Made-in-China`); traduza para linguagem simples de decisão e inclua opções locais (ex.: pronta entrega no Brasil) quando aplicável.
- **Regra:** Mantenha todas as demonstrações da landing com dados locais, pois a página pública não deve acionar APIs pagas, gerar cobranças nem publicar anúncios reais.
- **Regra:** Garanta espaçamento interno adequado (12–16px) em contêineres com borda ou fundo colorido e evite listras decorativas com `repeating-gradient`, pois falham na auditoria visual de hierarquia e legibilidade.

### 3. Aplicar microinterações e movimento (Emil Kowalski)
- Adicione animações funcionais e feedback tátil curto em botões, abas, revelação de seções e atualização de valores (por exemplo, `scale` sutil no clique e transições rápidas de estado).
- Respeite automaticamente `prefers-reduced-motion`, desativando ou reduzindo animações quando a preferência do sistema estiver ativa.
- **Regra:** Evite entregar interfaces estáticas sem resposta visual às interações, pois transmitem sensação de protótipo inacabado e prejudicam a percepção de qualidade.

### 4. Auditar com Impeccable e corrigir antipadrões
- Compile o projeto (ex.: `npm --prefix packages/landing run build`) e execute a auditoria automatizada sobre o HTML gerado:
  ```bash
  npx -y impeccable context --target public/index.html
  npx -y impeccable detect public/index.html
  ```
- Use `npx -y impeccable detect --json public/index.html` quando precisar inspecionar os apontamentos em detalhe.
- Corrija todos os antipadrões encontrados (contraste, espaçamento, hierarquia, redundância de texto e responsividade) até obter zero apontamentos.
- Execute a suíte de testes do projeto (ex.: `npm test --prefix functions`).
- **Regra:** Não ignore alertas do detector nem avance para publicação com antipadrões abertos, pois eles indicam falhas concretas de legibilidade ou acabamento visual.

### 5. Publicar e validar em staging antes de produção
- Publique cada iteração primeiro em ambiente de staging usando o alias de `.firebaserc` e flag não interativa (ex.: `npx -y firebase-tools deploy --only hosting --project staging`, ou `hosting:channel:deploy` quando usar canal temporário).
- Valide a prévia publicada antes de qualquer alteração em produção.
- **Regra:** Nunca publique diretamente em produção sem validação prévia em staging e aprovação explícita, para evitar regressões visuais ou quebra de fluxos ativos.

## Como o usuário quer o resultado
- Visual editorial, limpo e profissional, com identidade própria e sem cara de template genérico de IA.
- Explicações fáceis de entender, objetivas e sem texto genérico (slop), incluindo FAQ organizado por temas com respostas curtas.
- Interatividade real que permita testar as principais funções do produto (incluindo extensão e integrações previstas) sem sair da página.
- Microinterações táteis e fluidas que respeitem `prefers-reduced-motion`.
- Cada entrega publicada em staging com resumo claro do que mudou, do que foi testado e do que ficou pendente.

## Como verificar
- **Build e testes:** compilação sem erros e todos os testes automatizados passando.
- **Auditoria Impeccable:** `npx -y impeccable detect <arquivo-html>` retornando zero apontamentos.
- **Navegador (desktop e mobile):** testar fluxos interativos completos em `1440×900` e `390×844`, confirmando zero imagens quebradas, zero rolagem horizontal e boa leitura em painéis estreitos.
- **Rotas e integridade:** verificar se as rotas auxiliares (painel, área do cliente, termos, privacidade e demonstrações) continuam respondendo `200` e se produção permanece intacta durante a validação em staging.
