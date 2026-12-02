```mermaid
sequenceDiagram
    autonumber
    actor U as Browser Utente
    participant RP as Apache mod auth openidc<br/>self.unipr.it
    participant BE as Backend Applicativo<br/>160.78.48.65
    participant OP as Shibboleth IdP OIDC<br/>shibidp.unipr.it

    Note over U,BE: FASE 1 - ACCESSO E LOGIN OIDC
    U->>RP: 1. GET https self.unipr.it login ...
    Note over RP: Location login richiede auth<br/>Nessuna sessione locale valida
    RP-->>U: 2. HTTP 302 verso OP authorize<br/>con client id selfoidcrevproxy<br/>response type code scope state nonce

    U->>OP: 3. GET shibidp.unipr.it idp profile oidc authorize
    Note over OP: Autenticazione utente e eventuale<br/>delega Entra ID MFA e consenso
    OP-->>U: 4. HTTP 302 verso redirect uri<br/>https self.unipr.it login redirect uri<br/>con code e state

    U->>RP: 5. GET https self.unipr.it login redirect uri<br/>con code e state
    Note over RP: ProxyPass login redirect uri escluso<br/>mod auth openidc intercetta la callback
    RP->>OP: 6. POST shibidp.unipr.it idp profile oidc token<br/>grant type authorization code code<br/>client id selfoidcrevproxy client secret
    OP-->>RP: 7. JSON con id token access token<br/>eventuale refresh token
    Note over RP: Valida token crea sessione<br/>in server cache e imposta<br/>cookie di sessione su self.unipr.it
    RP-->>U: 8. HTTP 302 verso URL originale<br/>sotto https self.unipr.it login ...

    U->>RP: 9. GET https self.unipr.it login ...<br/>con cookie sessione mod auth openidc
    Note over RP: Sessione valida imposta header<br/>X Remote Email Name Givenname Familyname
    RP->>BE: 10. ProxyPass verso 160.78.48.65<br/>con header X Remote ...
    BE-->>U: 11. Risposta applicativa 200 OK

    Note over U,OP: FASE 2 - LOGOUT RP INITIATED
    U->>RP: 12. Richiesta di logout verso RP
    Note over RP: Cancella voce server cache<br/>e invalida cookie mod auth openidc
    RP-->>U: 13. HTTP 302 verso OP end session<br/>https shibidp.unipr.it idp profile oidc end session<br/>con id token hint post logout redirect uri<br/>https self.unipr.it loggedout e state

    U->>OP: 14. GET shibidp.unipr.it idp profile oidc end session<br/>con cookie sessione OP e parametri
    Note over OP: Valida id token hint e verifica<br/>post logout redirect uri<br/>invalida sessione SSO e OIDC OP
    OP-->>U: 15. HTTP 302 verso<br/>https self.unipr.it loggedout e state

    U->>RP: 16. GET https self.unipr.it loggedout
    Note over RP: Attenzione se loggedout e sotto login<br/>verra richiesto un nuovo login
    RP-->>U: 17. Risposta su loggedout
```
