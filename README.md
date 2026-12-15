# Olá, sou o José Ferrão 👋

## Projetos

### ⛽ [combustiveis-pt](https://github.com/JoseFerrao20/combustiveis-pt)

[![CI](https://github.com/JoseFerrao20/combustiveis-pt/actions/workflows/ci.yml/badge.svg)](https://github.com/JoseFerrao20/combustiveis-pt/actions/workflows/ci.yml)

**Onde abastecer mais barato, e quanto do preço é imposto.** Um pipeline de dados que junta o preço de cada posto de combustível em Portugal (DGEG), o boletim semanal da Comissão Europeia desde 2005, as cotações internacionais e os preços máximos dos Açores e da Madeira, e publica tudo num [site](https://joseferrao20.github.io/combustiveis-pt/) que se atualiza sozinho.

[![O site no telemóvel: o resumo dos preços, um posto acompanhado face aos concorrentes a 5 km e os preços máximos dos Açores e da Madeira](https://raw.githubusercontent.com/JoseFerrao20/combustiveis-pt/main/docs/images/painel-telemovel-paginas.png)](https://joseferrao20.github.io/combustiveis-pt/)

- **Dados:** ingestão em Python, transformação com o dbt e o DuckDB (com testes de dados), e o histórico dos preços de cada posto guardado semana a semana no próprio repositório, porque a DGEG só mostra o preço em vigor.
- **Fontes sem contrato, lidas com desconfiança:** o ficheiro do boletim, a API da DGEG e os despachos em PDF dos jornais oficiais são validados à entrada, e uma mudança de formato falha com um erro claro e um email.
- **Uma previsão para segunda-feira,** a partir dos mercados, testada nas semanas que o ajuste não viu (erro médio de 1,1 cêntimos).
- **Um site leve:** páginas estáticas em Svelte com JSON pequenos, que funcionam sem rede e se instalam no telemóvel. Começou no Evidence e saiu dele página a página (12 MB → 200 KB).
- Cerca de 275 testes (pytest, dbt e Playwright, com acessibilidade verificada pelo axe), dados abertos em CSV e decisões registadas em ADR.

### 🚌 [carris-metropolitana-live](https://github.com/JoseFerrao20/carris-metropolitana-live)

[![CI](https://github.com/JoseFerrao20/carris-metropolitana-live/actions/workflows/ci.yml/badge.svg)](https://github.com/JoseFerrao20/carris-metropolitana-live/actions/workflows/ci.yml)

**Atraso real de cada autocarro, paragem a paragem.** Um pipeline de streaming que recolhe a posição dos mais de 1 000 autocarros da Carris Metropolitana a cada 5 segundos, compara cada passagem por uma paragem com o horário GTFS e mostra tudo num mapa ao vivo.

[![Mapa ao vivo com os autocarros da Área Metropolitana de Lisboa, coloridos pelo atraso](https://raw.githubusercontent.com/JoseFerrao20/carris-metropolitana-live/main/docs/img/map.png)](https://github.com/JoseFerrao20/carris-metropolitana-live)

- **Streaming:** coletor em Python (asyncio, backoff e circuit breaker) → Redpanda (API Kafka) → TimescaleDB, com agregados contínuos por linha e por hora.
- **Entrega sem perdas nem duplicados:** at-least-once com inserção idempotente, ordem garantida por veículo e um watermark para eventos fora de ordem (testado com o Hypothesis).
- **Medido contra a API real:** 45 a 70 posições novas por segundo, latência do coletor ao browser de 0,8 s (p50) e 1,8 s (p95), e 99,9 % das chegadas associadas ao horário.
- Mapa em React + TypeScript com MapLibre (WebGL) e Server-Sent Events, contas com sessões revogáveis e Argon2id, e deploy com Caddy e HTTPS.

### ⚡ [previsao-eletricidade-pt](https://github.com/JoseFerrao20/previsao-eletricidade-pt)

[![CI](https://github.com/JoseFerrao20/previsao-eletricidade-pt/actions/workflows/ci.yml/badge.svg)](https://github.com/JoseFerrao20/previsao-eletricidade-pt/actions/workflows/ci.yml)

**Previsão do consumo e da produção eólica e solar de Portugal para as próximas 48 horas,** com os dados da REN e as previsões meteorológicas do Open-Meteo. Corre sozinho todas as noites e publica um [painel ao vivo](https://joseferrao20.github.io/previsao-eletricidade-pt/).

- **Avaliação honesta:** backtest semana a semana ao longo de um ano, contra três modelos simples, e só com a meteorologia tal como era conhecida na altura da previsão.
- **Bate os modelos simples nos três alvos:** no último backtest, o LightGBM teve um erro de 2,9 % no consumo e reduziu o erro absoluto em 76 % na eólica e em 48 % no solar face ao naive sazonal.
- **MLOps completo no GitHub Actions:** registo de modelos com campeão e candidatos, regra de promoção, vigilância do erro realizado e do drift, alertas que abrem uma issue e retreino automático.
- Os números do README são escritos pelos próprios workflows a partir dos dados reais, e nenhum foi escrito à mão.

### 🛡️ [Warrantly](https://github.com/JoseFerrao20/warrantly)

[![Backend](https://github.com/JoseFerrao20/warrantly/actions/workflows/backend.yml/badge.svg)](https://github.com/JoseFerrao20/warrantly/actions/workflows/backend.yml)
[![E2E](https://github.com/JoseFerrao20/warrantly/actions/workflows/e2e.yml/badge.svg)](https://github.com/JoseFerrao20/warrantly/actions/workflows/e2e.yml)

**Arquivo de garantias:** guarda as faturas das compras, calcula até quando cada uma está na garantia (3 anos, Decreto-Lei n.º 84/2021), avisa antes de expirar e, quando algo avaria, escreve a reclamação para a loja.

[![Painel do Warrantly com as garantias, das que expiram primeiro às já expiradas](https://raw.githubusercontent.com/JoseFerrao20/warrantly/main/docs/images/painel.png)](https://github.com/JoseFerrao20/warrantly)

- Site em React + TypeScript, app móvel em Expo (React Native) e API em FastAPI + PostgreSQL.
- Infraestrutura na AWS descrita em Terraform (Lambda, S3, CloudFront, SES, EventBridge) e CI/CD no GitHub Actions, com um script que verifica o primeiro deploy antes de correr.
- Cerca de 540 testes automáticos: pytest, Vitest, jest-expo e Playwright, com acessibilidade verificada pelo axe.
- Lê as faturas pelo código QR com o faturapt, que nasceu deste projeto: na app, basta apontar a câmara ao QR.

### 📮 [hookrelay](https://github.com/JoseFerrao20/hookrelay)

[![CI](https://github.com/JoseFerrao20/hookrelay/actions/workflows/ci.yml/badge.svg)](https://github.com/JoseFerrao20/hookrelay/actions/workflows/ci.yml)

**Serviço de entrega de webhooks fiável:** recebe eventos e entrega-os aos endpoints subscritos com tentativas repetidas, backoff exponencial, assinatura e fila de mensagens mortas, para que quem recebe nunca perca um evento sem saber.

- Java 21 e Spring Boot 3, com o PostgreSQL como fonte de verdade e o RabbitMQ a distribuir o trabalho. As entregas são reclamadas com `FOR UPDATE SKIP LOCKED` e têm versão, por isso uma mensagem repetida ou atrasada é descartada em vez de gerar um segundo envio.
- **Segurança:** assinatura HMAC com rotação de segredos sem interrupção, proteção contra SSRF, chaves de idempotência e limites de pedidos por chave.
- **Operação:** métricas Prometheus, dashboard Grafana, tracing OpenTelemetry, alertas com runbook, e reenvio e replay de eventos pela API de administração.
- Testado com carga: 250 entregas por segundo numa instância, com latência p95 de 1,7 s. Cerca de 190 testes com Testcontainers, 8 ADRs e imagem publicada no GHCR (v0.1.0).

### 🧾 [faturapt](https://github.com/JoseFerrao20/faturapt)

[![PyPI](https://img.shields.io/pypi/v/faturapt)](https://pypi.org/project/faturapt/)
[![CI](https://github.com/JoseFerrao20/faturapt/actions/workflows/ci.yml/badge.svg)](https://github.com/JoseFerrao20/faturapt/actions/workflows/ci.yml)

Biblioteca Python que lê e valida o **código QR das faturas portuguesas** (o da Autoridade Tributária) e NIFs: a partir do texto, de uma fotografia ou do PDF que chega por email.

- **[Experimentar no browser](https://joseferrao20.github.io/faturapt/):** a página corre a própria biblioteca Python com o Pyodide e lê o QR pela câmara do telemóvel. Nada sai do aparelho.
- Publicada no PyPI (`pip install faturapt`), com trusted publishing a partir do GitHub Actions.
- Regras conferidas com a especificação técnica da AT. Os exemplos do próprio documento fazem parte dos testes, e há testes de ida e volta com o Hypothesis.

### ⚖️ [diario-republica-ai](https://github.com/JoseFerrao20/diario-republica-ai)

[![CI](https://github.com/JoseFerrao20/diario-republica-ai/actions/workflows/ci.yml/badge.svg)](https://github.com/JoseFerrao20/diario-republica-ai/actions/workflows/ci.yml)

**Perguntas sobre legislação portuguesa, respondidas com citações verificáveis.** Um sistema RAG sobre o texto consolidado do Diário da República, dividido por artigo: cada resposta cita o diploma, o artigo e a ligação oficial, e quando as fontes não respondem a aplicação diz que não sabe.

[![Interface: uma pergunta sobre aviso prévio e a resposta com citações do Código do Trabalho](https://raw.githubusercontent.com/JoseFerrao20/diario-republica-ai/main/docs/img/interface.png)](https://github.com/JoseFerrao20/diario-republica-ai)

- **Pesquisa híbrida** em SQLite: BM25 (FTS5) e vetores (sqlite-vec) fundidos com RRF, sobre ~5 000 artigos.
- **Avaliada no CI em cada push,** com 59 perguntas escritas à mão: o híbrido chega a Recall@8 de 0,82 (BM25 sozinho: 0,73).
- Respostas com o Claude e a Citations API, com registo do custo e da latência de cada pergunta. As métricas das respostas ainda não estão medidas, e o README diz isso mesmo.
- Adaptador direto ao DRE validado contra respostas reais: apanhou artigos revogados que seriam citados como em vigor.

### ✅ [gestor-de-tarefas](https://github.com/JoseFerrao20/gestor-de-tarefas)

[![CI](https://github.com/JoseFerrao20/gestor-de-tarefas/actions/workflows/ci.yml/badge.svg)](https://github.com/JoseFerrao20/gestor-de-tarefas/actions/workflows/ci.yml)

**Gestor de tarefas pessoais, pronto para produção.** Lista, quadro Kanban e calendário com arrastar e largar, tarefas que se repetem, lembretes por email e push no browser, adição rápida em linguagem natural (PT e EN) e feed iCal.

[![A página "Hoje" com as tarefas em atraso e para hoje](https://raw.githubusercontent.com/JoseFerrao20/gestor-de-tarefas/main/docs/img/hoje.png)](https://github.com/JoseFerrao20/gestor-de-tarefas)

- React + TypeScript (TanStack Query) e FastAPI + PostgreSQL, organizados por funcionalidade, com os tipos da API gerados a partir do OpenAPI.
- **Autenticação a sério:** JWT em cookies `httpOnly`, sessões revogáveis, rotação do refresh token com deteção de reutilização e limite de tentativas de login sem Redis.
- **Datas sem desvios:** a recorrência é calculada a partir de uma âncora no fuso horário da tarefa, e os lembretes nunca saem em duplicado, mesmo que o job corra duas vezes.
- Cerca de 300 testes (pytest contra PostgreSQL real e Vitest) e Playwright sobre a stack Docker completa no CI. Deploy automático por SSH com Caddy e HTTPS, e backups diários.

## Com o que trabalho

**Python** (FastAPI, SQLAlchemy, pytest, asyncio) · **Dados** (dbt, DuckDB, Parquet, Redpanda/Kafka, TimescaleDB) · **IA e ML** (RAG, pesquisa híbrida, Claude API, LightGBM) · **Java** (Spring Boot, RabbitMQ) · **Observabilidade** (Prometheus, Grafana, OpenTelemetry) · **TypeScript** (React, Svelte, React Native com Expo) · **PostgreSQL** · **AWS** e **Terraform** · **GitHub Actions** · **Playwright**

## Como trabalho

- Um PR por alteração, com testes e o CI verde antes do merge.
- As decisões ficam registadas (ADR) e cada projeto tem um diário (DEVLOG).
- Acessibilidade (WCAG 2.2 AA) e segurança desde o início, não no fim.
- Os projetos mantêm-se sozinhos: cada fonte de dados é vigiada e avisa por email quando para ou muda.
- Uso o Claude Code como par de programação: eu decido o que construir e revejo o que entra, e o agente acelera a escrita do código e dos testes.
