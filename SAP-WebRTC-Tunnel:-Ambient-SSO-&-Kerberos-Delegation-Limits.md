When operating the SAP WebRTC tunnel architecture, achieving a zero-credential, purely Headless Single Sign-On (SSO) experience relies deeply on the interaction between SAP's SPNego interceptor and modern enterprise browser security policies.

## The Architectural Roadmap

When the tunnel executes a background `fetch()` request against an SAP ADT endpoint that stringently enforces SPNego authentications:

1. **The SAP Challenge**: The SAP backend correctly recognizes the missing token and returns an `HTTP 401 Unauthorized` status bundled with the `WWW-Authenticate: Negotiate` header.
2. **The Client Sandbox Intercept**: Unlike top-level tab navigations which instantly leverage Windows OS Active Directory tickets to satisfy the requirement, modern browsers (Google Chrome, Microsoft Edge, and the embedded WebView2 environment) aggressively block Kerberos delegation for Javascript `fetch()` APIs.
3. **The Deadlock**: To violently suppress Cross-Site Request Forgery (CSRF) vulnerabilities, the browser inherently ignores the `401 Negotiate` challenge during background AJAX API streams, abandoning the ticket exchange and permanently crashing the WebRTC handshake pipeline unless explicit Basic Authorization overrides it. 

---

## Enterprise Administrative Resolution (GPO)

To permanently resolve this and allow the WebRTC proxy to inherently pass ambient login tickets through the Javascript layer securely, the Enterprise IT Administration team must establish explicit domain-target trust boundaries inside the browser registry.

Deploying the following Group Policy Objects (GPO) empowers the browser to seamlessly complete the Kerberos negotiation underneath the API sandbox when bridging back to standard corporate SAP landscapes:

### Required Policies

| Policy Name | Recommended Setting | Description |
| :--- | :--- | :--- |
| **`AuthServerAllowlist`** | `*.example.com` | Hard-codes the specified domain into the Intranet Zone, actively permitting the browser to negotiate Kerberos tickets proactively. |
| **`AuthNegotiateDelegateAllowlist`** | `*.example.com` | Specifically permits background API streams (Ajax/Fetch/XMLHttpRequest) running on the domain to securely trigger and participate in silent SPNego ticket exchanges. |

*(Please substitute `*.example.com` with the respective core corporate domain hosting the target SAP endpoints).*

Once these global registry keys are propagated to Edge and Chrome, the moment the WebRTC `fetch()` hook evaluates an `HTTP 401` challenge, the browser will seamlessly interface with the Local Security Authority, fetch the SPNego token, gracefully retry the `fetch()` silently, and obtain the `MYSAPSSO2` session cookie—effectively establishing a zero-interaction headless tunnel.

---

## Fallback Implementation

When Enterprise GPO policies are not capable of natively relaxing the browser's credential sandboxing for a host, the bridge agent must strictly leverage **Basic Authentication Injection**. 

Storing the credentials locally enables the generic bridge binary to forcefully structure an `Authorization: Basic` HTTP header and map it inherently into the WebRTC stream across the client-tunnel boundary. Because SAP evaluates the `Basic` header completely upstream, the SPNego mechanism evaluates it successfully entirely outside of Kerberos jurisdiction.