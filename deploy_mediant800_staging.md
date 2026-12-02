```mermaid
flowchart TD
    A([Certbot rinnova con successo una lineage]) --> B[Invoca il deploy-hook senza argomenti]
    B --> C[Passa RENEWED_LINEAGE e RENEWED_DOMAINS]
    C --> D{La lineage è configurata esattamente?}
    D -- No --> S1[SKIP e exit 0]
    D -- Sì --> E[Seleziona gruppo, domini, IP e contesti TLS]
    E --> F{Gli array IP e domini sono coerenti?}
    F -- No --> E1[Errore di configurazione e exit nonzero]
    F -- Sì --> G{RENEWED_DOMAINS contiene tutti i domini attesi?}
    G -- No --> S2[SKIP e exit 0]
    G -- Sì --> H{Il gruppo è attivo?}
    H -- No --> S3[Gruppo di esempio disabilitato, SKIP senza API]
    H -- Sì --> I[Verifica cert.pem, privkey.pem, fullchain.pem e teams.cert]
    I --> J[Controlla scadenza, SAN e corrispondenza certificato/chiave]
    J --> K{Anteprima manuale richiesta?}
    K -- Sì --> P[Stampa lineage e mappa IP-dominio, exit 0 senza API]
    K -- No --> L[MODE deploy automatico]
    L --> M{Credenziale root-only e CA management presenti e valide?}
    M -- No --> E2[Errore hook e exit nonzero]
    M -- Sì --> N[Crea config curl e fullchain temporanei]
    N --> O[Per ogni IP e contesto TLS invia PUT key, certificate e trustedRoot]
    O --> Q[Per ogni IP invia POST saveConfiguration]
    Q --> R{Tutte le richieste curl hanno esito positivo?}
    R -- No --> E3[set -e interrompe, trap pulisce i temporanei, exit nonzero]
    R -- Sì --> T[trap pulisce i temporanei, exit 0]

    classDef whiteNode fill:#ffffff,stroke:#334155,stroke-width:1.5px,color:#111111
    class A,B,C,D,S1,E,F,E1,G,S2,H,S3,I,J,K,P,L,M,E2,N,O,Q,R,E3,T whiteNode
    linkStyle default stroke:#334155,stroke-width:1.5px
```
