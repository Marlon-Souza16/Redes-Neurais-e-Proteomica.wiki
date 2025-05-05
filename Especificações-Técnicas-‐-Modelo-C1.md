```mermaid

%%{init: {"theme":"base","flowchart":{"nodeSpacing":40,"rankSpacing":50}} }%%
flowchart LR
    %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
    %%         LIMITE DO SISTEMA (Plataforma)   %%
    %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
    subgraph plataforma [Plataforma IA Oncológica]
        direction TB
        ai_core["Núcleo de IA<br/>(Inferência + Explicabilidade)"]
        graphdb["Banco de Grafos<br/>(Neo4j)"]
        vectordb["Banco Vetorial<br/>(Weaviate)"]
        frontend["Aplicação Web<br/>(React + FastAPI)"]
    end

    %%%%%%%%%%%%%%%%  Atores  %%%%%%%%%%%%%%%%%%%%
    medico(("Médico"))
    bioinfo(("Eng. IA/Pesquisador"))

    %%%%%%%%%%%% Sistemas externos %%%%%%%%%%%%%%%
    clinvar["ClinVar<br/>(variantes BRCA)"]
    alphafold["AlphaFold DB<br/>(estruturas proteicas)"]
    auth["Serviço de Autenticação<br/>(OAuth2/JWT)"]
    notify["Serviço de Notificações<br/>(e‑mail/SMS)"]

    %%%%%%%%%%%%% Relações %%%%%%%%%%%%%%%%%%%%%%%
    medico   -- "Usa via HTTPS" --> frontend
    frontend -- "Solicita predições / relatórios" --> ai_core
    frontend -- "CRUD vínculos clínicos" --> graphdb

    ai_core  -- "Lê vetores de exames" --> vectordb
    ai_core  -- "Lê vínculos clínicos" --> graphdb
    ai_core  -- "Importa variantes<br/>BRCA (ETL periódica)" --> clinvar
    ai_core  -- "Importa estruturas<br/>proteicas (ETL)" --> alphafold

    bioinfo  -- "Treina / atualiza modelos" --> ai_core
    auth     -- "JWT" --> frontend
    ai_core  -- "Gera alerta de alto risco" --> notify
    notify   -- "e‑mail/SMS" --> medico


```