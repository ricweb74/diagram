```mermaid
sequenceDiagram
    autonumber
    actor U as Browser
    participant RP as Apache OIDC self.unipr.it
    participant BE as Backend 160.78.48.65
    participant OP as Shibboleth shibidp.unipr.it

    Note over U,BE: Login OIDC
    U->>RP: GET /login/...
    RP-->>U: 302 OP authorize
    U->>OP: GET /idp/profile/oidc/authorize
    Note over OP: Auth utente e consenso
    OP-->>U: 302 /login/redirect_uri con code e state
    U->>RP: GET /login/redirect_uri
    RP->>OP: POST /idp/profile/oidc/token
    OP-->>RP: Token JSON
    Note over RP: Crea sessione e cookie
    RP-->>U: 302 URL originale /login/...
    U->>RP: GET /login/... con cookie
    RP->>BE: ProxyPass con header X-Remote
    BE-->>U: 200 OK

    Note over U,OP: Logout OIDC
    U->>RP: Richiesta logout
    Note over RP: Cancella sessione e cookie
    RP-->>U: 302 /idp/profile/oidc/end-session
    U->>OP: GET /idp/profile/oidc/end-session
    Note over OP: Invalida sessione IdP
    OP-->>U: 302 /loggedout
    U->>RP: GET /loggedout
    RP-->>U: Pagina logout
```
