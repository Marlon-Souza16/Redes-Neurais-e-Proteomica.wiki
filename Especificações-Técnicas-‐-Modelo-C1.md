```mermaid

%% C4 – Nível 1  |  Breast‑Cancer Proteomics AI Platform
flowchart LR
    %% ─────── Atores ───────
    med(("Médico"))

    %% ─────── Sistema em construção ───────
    subgraph AIPlatform["Onco AI<br/>"]
        style AIPlatform fill:#cce5ff,stroke:#2978b5,stroke-width:2px
        core["Plataforma de análise de exames, suporte a Diagnóstico,<br/>Prognóstico e caminhos Terapeuticos"]
    end

    %% ─────── Sistemas externos (legado) ───────
    notif["Serviço que manda E‑mail para médicos informando situações de alto risco<br/>"]
    style notif fill:#e0e0e0,stroke:#666,stroke-width:1px

    knowAPI["Knowledge API<br/>(ClinVar + AlphaFold)"]
    style knowAPI fill:#e0e0e0,stroke:#666,stroke-width:1px

    %% ─────── Relacionamentos ───────
    med  -- "Usa via HTTPS (insere dados, visualiza relatórios)" --> core
    core -- "Alerta de alto risco (e‑mail)"              --> notif
    core -- "Utiliza estruturas & variantes genomicas do BRCA1/2 para treinamento e aprimoramento de modelos"        --> knowAPI


```