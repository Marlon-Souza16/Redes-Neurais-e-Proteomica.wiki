``` mermaid 

%%{init: {
  "theme": "neutral",
  "themeVariables": {
    "background": "#ffffff"
  },
  "flowchart": {
    "nodeSpacing": 35,
    "rankSpacing": 40
  }
}}%%
flowchart TB
    %% ─────────── Legend classes ───────────
    classDef personStyle fill:#0d3d77,color:#fff;
    classDef newContainer fill:#cce5ff,stroke:#2978b5,stroke-width:2px,color:#000;
    classDef databaseStyle fill:#99caff,stroke:#2978b5,stroke-width:2px,color:#000;
    classDef externalStyle fill:#e0e0e0,stroke:#665,stroke-width:1px,color:#000;

    %% ─────────── Camada de UI ───────────
    subgraph ui[" "]
        style ui stroke:none

        direction LR
        doctor["Médico"]:::personStyle
        webUI["Web Browser<br/>(React)"]:::databaseStyle
    end

    %% ─────────── Contêiner AI API ───────────
    subgraph AIPlatform["Onco AI API"]
        style AIPlatform stroke:#2978b5,stroke-width:2px,stroke-dasharray:3 3,fill:none
        direction TB
    
        %% fileira 1 — controladores
        subgraph ctrl[" "]
        style ctrl stroke:none
            direction LR
            routes["<b>Módulo FastAPI</b><br/>Rotas acessíveis via API"]:::newContainer
            auth["<b>Módulo de Autenticação</b><br/>Verificar login dos usuários"]:::newContainer
        end
          
        %% fileira 2 — serviços/componentes
        subgraph svc[" "]
            style svc stroke:none

            direction LR
            
            main["<b>Módulo Central</b><br/>Receber a requisição<br/>Direcionar/processar - Devolver resultado"]:::newContainer

            logging["<b>Provider de log</b><br/>Cria e armazena logs do sistema. V2 pode armazenar os logs diretamente no ELK ou outro software"]:::newContainer
    
            unit_test["<b>Confiabilidade do Sistema</b><br>Aplicação de testes unitários para garantir correto funcionando dos módulos"]:::newContainer

            graphdb_module["<b>Módulo de base de grafos</b><br/>Queries no banco de grafos"]:::newContainer

            vectordb_module["<b>Módulo Vector DB</b><br/>Armazena Vetores - Faz retrieval semântico - Controla collections<br>(Weaviate)"]:::newContainer

            system_perf["<b>Performance do sistema</b>"]:::newContainer

            ml_module["<b>Módulo ML</b><br/>Predição da probabilidade de elegibilidade de um item"]:::newContainer

            cache["<b>Controle de Cache</b><br>Progrmação dinâmica para armazenamento de cache em memória -> Rotina limpa cache de tempo em tempo"]:::newContainer

            ai_metrics["<b>Governança de IA</b><br>Coletar e armazenar feedbacks das respostas dos modelos e processos de IA para aprimoramento dos modelos"]:::newContainer
            
        end
    end

    subgraph infra[" "]
        style infra stroke:none

        direction LR
        graphdb[(Graph DB –<br/>Dados de médicos)]:::databaseStyle
        vectordb[(Vector DB – Weaviate –<br/>Data Embeddings)]:::databaseStyle
        keycloack["<b>Keycloack</b><br/>Serviço de autenticação"]:::externalStyle
        ncbi["NCBI<br>Bases genomicas"]:::externalStyle
        async_controller["<b>Controle de Filas assincronas</b><br>Celery, Huey"]:::externalStyle
        alphafold["AlphaFold<br>Estruturas proteicas"]:::externalStyle

    end

    %% ─────────── Relacionamentos ───────────
    
    doctor -- "HTTPS" --> webUI
    webUI -- "HTTPS" --> routes
    
    routes --> main
    routes --> auth
    
    auth --> keycloack
    
    main --> logging
    main --> graphdb_module -- "Read data from" --> graphdb
    main --> ml_module
    main --> system_perf
    main --> vectordb_module -- "Reads data from and writes to" --> vectordb
    main --> unit_test

    system_perf --> async_controller
    system_perf --> cache
    
    ai_metrics -- "Save feedbacks in" --> graphdb
    ml_module --> ai_metrics
    ml_module --> ncbi
    ml_module --> alphafold
    
```

![c4_components](https://github.com/user-attachments/assets/2aa62475-1cfd-4b05-936e-807bf8e7bef8)
