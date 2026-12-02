```mermaid
sequenceDiagram
    autonumber
    actor Operatore
    participant Script as Script staging
    participant Env as Ambiente Certbot
    participant FS as File locali
    participant API as Mediant API

    Operatore->>Script: Avvia senza argomenti (MODE=plan)
    Script->>Env: Legge RENEWED_LINEAGE e RENEWED_DOMAINS

    alt Lineage vuota o non configurata
        Script-->>Operatore: [SKIP], exit 0
    else Lineage riconosciuta
        Script->>Script: Carica gruppo: domini, IP, contesti TLS
        Script->>Script: Controlla lunghezza e coerenza degli array
        Script->>Script: Verifica che RENEWED_DOMAINS includa tutti i domini attesi

        alt Dominio richiesto mancante
            Script-->>Operatore: [SKIP], exit 0
        else Domini presenti
            alt Gruppo template disabilitato
                Script-->>Operatore: Mostra mappa segnaposto; nessuna API
                opt Avvio con --apply
                    Script-->>Operatore: Rifiuta il gruppo template, exit 65
                end
            else Gruppo attuale Mediant
                alt Modalità plan (predefinita)
                    Script->>FS: Controlla cert.pem, privkey.pem, fullchain.pem e teams.cert
                    Script->>FS: Verifica scadenza, SAN e corrispondenza certificato/chiave
                    Script-->>Operatore: Stampa lineage e coppie IP/dominio; exit 0
                    Note over Script,API: Nessuna connessione o modifica ai dispositivi
                else --apply con conferma esplicita
                    Script->>Script: Richiede MEDIANT_STAGING_CONFIRM=I_CONFIRM_MEDIANT_DEPLOY
                    Script->>FS: Verifica i file Certbot e la chiave pubblica corrispondente
                    Script->>FS: Verifica credenziale root-only e CA del management API
                    Script->>FS: Crea config curl e fullchain temporanei, permessi 0600
                    loop Per ogni IP configurato
                        loop Per ogni contesto TLS
                            Script->>API: PUT privateKey
                            API-->>Script: Risposta HTTP
                            Script->>API: PUT certificate
                            API-->>Script: Risposta HTTP
                            Script->>API: PUT trustedRoot
                            API-->>Script: Risposta HTTP
                        end
                        Script->>API: POST saveConfiguration
                        API-->>Script: Risposta HTTP
                    end
                    Script->>FS: Rimuove file temporanei (trap EXIT)
                    Script-->>Operatore: Esito completato oppure errore curl
                end
            end
        end
    end
```
