Projetos desenvolvidos por mim. Desenvolvedor Geovane Paredes
🚚 Frota Expresso QBom — Fullstack TypeScript (Fastify + React + Leaflet) https://github.com/GeovaneParedes/FrotaExpresso.git

Sistema de monitoramento e telemetria de frota em tempo real utilizando WebSockets para comunicação contínua entre veículos IoT simulados e o painel de controle interativo.
🚀 Arquitetura do Sistema

FrotaExpresso/
├── backend/            # Fastify + @fastify/websocket + TypeScript (Porta 8020)
├── simulator/          # Simulador de caminhões IoT em TypeScript (CLI)
└── frontend/           # React + Vite + Tailwind CSS + Leaflet.js (Porta 3000)

Componentes:

    Backend (backend/): Construído com Fastify (TypeScript). Atua como um Hub de WebSocket de alta performance com separação de assinantes (Painéis) e publicadores (Veículos IoT), além de manter em memória o último estado da frota (INIT_FROTA).
    Simulador IoT (simulator/): Script em TypeScript executado com tsx. Modela o veículo com POO, gerando velocidade, alertas de excesso de velocidade e geolocalização simulada em São Paulo com reconexão automática.
    Painel Web (frontend/): Interface moderna criada com React, Vite, Tailwind CSS e Leaflet.js. Conecta-se ao WebSocket via hook customizado (useWebSocketFrota) com reconexão automática e movimentação suave dos marcadores sem recriação do DOM.
    
    🛠️ Tecnologias Utilizadas

    TypeScript (Strict Mode em todos os módulos)
    Fastify & @fastify/websocket (Backend assíncrono de altíssima concorrência)
    React 18 & Vite (Frontend reativo de alta performance)
    Tailwind CSS & Lucide Icons (Design moderno e responsivo)
    Leaflet.js (Mapas interativos OpenSource)

---
💰 Finance API - Controle Financeiro Enterprise https://github.com/GeovaneParedes/carteira-digital.git

API REST desenvolvida em Python (FastAPI) e MySQL para gerenciamento avançado de finanças pessoais. Projetada para servir como backend central de aplicações Web, Dashboards e Apps Mobile (Android/iOS).
🚀 Funcionalidades

    Registro de Transações Completo:
        Ganhos e Gastos
        Categorização (Alimentação, Moradia, Transporte, etc.)
        Formas de Pagamento (Cartão de Crédito, Débito, PIX, Boleto, Dinheiro)
        Vínculo com Instituição Financeira / Banco
        Data de Vencimento de Fatura/Boleto e Status de Pagamento
    Relatórios & Balanço:
        Total de Ganhos, Total de Gastos e Saldo Atual em tempo real
    Arquitetura Pronta para Produção:
        Totalmente containerizada com Docker e Docker Compose
        Validação estrita de tipos com Pydantic v2
        ORM SQLAlchemy com suporte a pool de conexões
        Suíte de testes unitários e de integração com pytest

🛠️ Tecnologias Utilizadas

    Linguagem: Python 3.11+
    Framework Web: FastAPI
    Servidor ASGI: Uvicorn
    Banco de Dados: MySQL 8.0 / SQLAlchemy ORM
    Infraestrutura: Docker & Docker Compose
    Testes: Pytest, HTTPX
---

Enterprise Software Engineering Challenges https://github.com/GeovaneParedes/desafios_enterprise.git

Este repositório documenta a implementação de referência para 21 cenários complexos de engenharia de software focados em aplicações corporativas de alta escala.

O objetivo é demonstrar soluções robustas para problemas comuns em sistemas distribuídos, priorizando escalabilidade, consistência de dados, segurança e resiliência.
Visão Geral do Projeto

Ao contrário de provas de conceito simples, este projeto adota uma abordagem de engenharia rigorosa:

    Linguagem & Runtime: Python 3.11+ (Foco em Type Hinting e Modern Asyncio).
    Qualidade de Código: Adesão estrita aos princípios SOLID, Clean Code e Design Patterns.
    Infraestrutura: Containerização via Docker e orquestração de dependências (Redis, Postgres, RabbitMQ).
    Testabilidade: Cobertura de testes unitários e de integração para fluxos críticos.

Roteiro de Implementação

Abaixo estão listados os 21 desafios arquiteturais abordados neste projeto. Cada módulo contém sua própria documentação técnica detalhada, diagramas de sequência e análise de complexidade (Big-O).
ID 	Padrão / Desafio 	Descrição do Problema & Solução 	Status
01 	Distributed Rate Limiting 	Controle de tráfego distribuído (Sliding Window) utilizando Redis para prevenção de DDoS e abuso de recursos. 	✅ Concluído
02 	Idempotency Middleware 	Garante que requisições de pagamento repetidas (devido a falhas de rede) não gerem cobrança dupla, usando Redis e Chaves de Idempotência. 	✅ Concluído
03 	Distributed Locking 	Mutex distribuído para prevenir Race Conditions em acesso concorrente a recursos críticos (ex: reserva de assentos). 	✅ Concluído
04 	Circuit Breaker 	Proteção contra falhas em cascata e degradação graciosa quando serviços dependentes ficam indisponíveis. 	✅ Concluído
05 	CQRS 	Segregação de responsabilidade de Comando e Consulta para otimização de performance de leitura e escrita. 	✅ Concluído
06 	Async Processing & DLQ 	Processamento assíncrono robusto com estratégia de Dead Letter Queues para tratamento de falhas e Retry Pattern. 	✅ Concluído
07 	Cache Strategy 	Implementação de Cache Aside com proteção contra Cache Stampede (Thundering Herd Problem) via Mutex. 	✅ Concluído
08 	Soft Delete & Auditing 	Implementação de exclusão lógica com Global Query Filters e auditoria automática de alterações (CDC) via Event Listeners. 	✅ Concluído
09 	Database Sharding 	Simulação de roteamento de dados e particionamento horizontal (Application-Level) baseado em Tenant ID. 	✅ Concluído
10 	Secure Webhooks 	Sistema de envio de notificações para terceiros com garantia de integridade via assinatura HMAC (SHA-256). 	✅ Concluído
11 	Saga Pattern 	Orquestração de transações distribuídas entre microserviços (Pedido -> Estoque -> Pagamento) com compensação de falhas. 	✅ Concluído
12 	Transactional Outbox 	Garantia de consistência eventual entre persistência em banco de dados e publicação de eventos (Kafka/RabbitMQ). 	✅ Concluído
13 	Feature Flags 	Sistema de toggles para ativação gradual de recursos (Canary Release) e testes A/B baseados em usuários. 	✅ Concluído
14 	API Rate Limiting 	Controle de tráfego distribuído utilizando Redis (Fixed Window Algorithm) para prevenir abuso de API. 	✅ Concluído
15 	Circuit Breaker 	Padrão de resiliência (State Machine) para prevenir falhas em cascata e permitir auto-recuperação (Self-Healing). 	✅ Concluído
16 	CQRS 	Segregação de responsabilidades entre Comandos (Escrita/Regras) e Consultas (Leitura/Performance). 	✅ Concluído
17 	Domain Events 	Desacoplamento de serviços utilizando Event Bus e Observer Pattern (Core Logic vs Side Effects). 	✅ Concluído
18 	Idempotency API 	Garantia de execução única em transações financeiras utilizando Distributed Locking (Redis SETNX) para evitar Race Conditions. 	✅ Concluído
19 	Distributed Tracing 	Observabilidade e monitoramento de performance (APM) utilizando OpenTelemetry e Jaeger para identificar gargalos. 	✅ Concluído
20 	Graceful Shutdown 	Gerenciamento de sinais do sistema (SIGTERM) para finalização segura de requisições em andamento antes do encerramento do processo. 	✅ Concluído
21 	Health Checks 	Implementação de Liveness e Readiness Probes para orquestração resiliente (Zero Downtime e Self-Healing). 	✅ Concluído

---

BancoJavaPro ☕ 🏦 https://github.com/GeovaneParedes/BancoJavaPro.git

Sistema bancário desenvolvido em Java 21 puro (sem frameworks), utilizando arquitetura MVC e padrão DAO com persistência em MySQL.

Este projeto demonstra a aplicação de boas práticas de Engenharia de Software e DevOps, incluindo encapsulamento, tratamento de exceções, JavaDoc e CI/CD.
🚀 Tecnologias

    Linguagem: Java 21 (OpenJDK)
    Banco de Dados: MySQL 8
    Driver: JDBC (MySQL Connector 8.3.0)
    Automação: GitHub Actions (CI Gatekeeper)

⚙️ Arquitetura

O projeto foi refatorado de um script monolítico para uma arquitetura em camadas:

    Model: Entidade Conta (POJO).
    View: Interação via terminal na classe App.
    Controller/DAO: Regras de negócio e acesso ao banco em ContaDAO.
    Infra: Configuração de conexão Singleton em ConexaoFactory.
---

🧶 Artes da Dell - E-commerce Orientado a Eventos (EDA) https://github.com/GeovaneParedes/ArtesDaDell.git

Sistema de vendas distribuído utilizando arquitetura de microsserviços. O projeto demonstra o desacoplamento entre a venda (API) e o processamento de estoque (Worker) através de mensageria assíncrona.
🚀 Arquitetura da Solução

    api-vendas (Producer): API REST Spring Boot que recebe o pedido, salva o estado inicial ("AGUARDANDO") e publica um evento no RabbitMQ.
    RabbitMQ (Broker): Garante a entrega da mensagem e o desacoplamento temporal (a API não trava esperando o estoque).
    worker-estoque (Consumer): Microsserviço (Spring Boot) que processa a fila, simula a baixa de estoque e atualiza o status do pedido no banco ("APROVADO").
    MySQL: Banco de dados compartilhado (para fins didáticos) rodando em Docker.

🛠️ Stack Tecnológica

    Java 21 (LTS)
    Spring Boot 3.2
    Spring AMQP (RabbitMQ)
    Docker & Docker Compose (Infraestrutura)
    Spotless (Linting/Formatação Automática)

---

🎫 TicketBlitz - Sistema de Ingressos com Concorrência Distribuída  https://github.com/GeovaneParedes/TicketBlitz.git

Sistema de venda de ingressos de alta performance focado em resolver problemas críticos de concorrência (Race Conditions) em ambientes distribuídos.
💥 O Problema Real (Cenário)

Em grandes eventos (ex: Shows, Black Friday), milhares de requisições chegam no mesmo milissegundo tentando comprar o último item disponível. Em uma arquitetura tradicional, duas requisições podem ler o banco de dados ao mesmo tempo, ver que o item está "Disponível" e efetivar a venda para ambos, gerando Overbooking (venda duplicada).
🛡️ A Solução de Engenharia

Para garantir a integridade dos dados sem sacrificar a performance com "Table Locks" no banco de dados (que deixariam o sistema lento), implementei um padrão de Distributed Locking (Bloqueio Distribuído) utilizando Redis.
Fluxo de Execução:

    Tentativa de Compra: O usuário solicita a compra de um ingresso.
    Mutex no Redis: A aplicação tenta gravar uma chave única (SETNX) no Redis com TTL (Time-to-Live) curto.
        Se a chave não existir: O bloqueio é adquirido (Sucesso).
        Se a chave já existir: O bloqueio é negado instantaneamente (Fail Fast).
    Persistência: Apenas quem conseguiu o bloqueio prossegue para debitar o estoque no MySQL.

🏗️ Arquitetura de Microsserviços
Serviço 	Responsabilidade 	Stack
api-eventos 	Catálogo de shows e gestão de estoque base. 	Java 21, Spring Boot, MySQL
api-vendas 	Processamento de transações e controle de concorrência. 	Java 21, Spring Data Redis, MySQL
Redis 	Cache de alta performance e gerenciamento de Locks (Mutex). 	Docker (Alpine)
MySQL 	Persistência relacional e ACID. 	Docker (v8.0)


---

📊 Análise de Gastos Pessoais https://github.com/GeovaneParedes/despesas_pessoais.git

    Pipeline em Python 3.11+ para análise e visualização de despesas pessoais, com foco em limpeza de dados, agregação mensal e identificação de maiores gastos.

🧭 Sumário

    Descrição
    Arquitetura
    Stack Tecnológica
    Instalação & Setup
    Execução
    Saída e Resultados
    Testes
    Estrutura de Pastas
    Boas Práticas e Qualidade
    Melhorias Futuras
    Licença

🧩 Descrição

O script realiza uma análise exploratória automatizada de um arquivo Excel (Contas_Pessoais.xlsx), gerando:

    Limpeza e padronização dos dados de despesas.
    Cálculo dos gastos totais por mês.
    Identificação dos itens mais caros (Top 20).
    Geração automática de gráficos em .png dentro da pasta image/.

⚙️ Ideal para:

    Controle de finanças pessoais.
    Dashboards financeiros simples.
    Pipelines automatizados de relatórios agendados (via cron, GitHub Actions, CI/CD etc).

🧱 Arquitetura

📁 despesas_pessoais/ │ ├── analise_gasto.py # Script principal (entrypoint) ├── despesas/ # Módulos especializados (futuro refactor) │ ├── limpeza.py │ ├── analise.py │ └── grafico.py │ ├── image/ # Saída de gráficos (auto-criada) ├── Contas_Pessoais.xlsx # Base de dados de entrada ├── requirements.txt └── README.md
🧰 Stack Tecnológica
Componente 	Versão mínima 	Finalidade
Python 	≥ 3.11 	Linguagem principal
Pandas 	≥ 2.1 	Manipulação de dados
NumPy 	≥ 1.26 	Suporte numérico
Matplotlib 	≥ 3.8 	Geração de gráficos
OpenPyXL 	≥ 3.1 	Leitura de arquivos Excel

---

BancoSpring Enterprise 🏦 🐳 https://github.com/GeovaneParedes/BancoSpring.git

Sistema bancário Fullstack desenvolvido com Java 21 (Spring Boot) e Docker, simulando um ambiente corporativo com controle de acesso e persistência de dados.
🚀 Tecnologias

    Backend: Java 21, Spring Boot 3.2, Spring Data JPA
    Frontend: Thymeleaf + Bootstrap 5 (Server-Side Rendering)
    Banco de Dados: MySQL 8.0
    DevOps: Docker, Docker Compose (Infraestrutura como Código)

⚙️ Funcionalidades

    CRUD de Contas: Criação e listagem.
    Segurança: Login com senha para acessar dados sensíveis.
    Role-Based View: Ocultação de saldo na listagem pública (mostra apenas o Cargo/Departamento).
    Transações: Depósito e Saque com atualização em tempo real.
    Docker: Ambiente containerizado com Healthchecks e Volumes.
---
