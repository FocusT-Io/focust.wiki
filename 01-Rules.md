## REST calls returns  
  
### existing returns table  
| N     | Name                             | ports used                  | technologie                         | can be selfhosted
 |-------|----------------------------------|-----------------------------|-------------------------------------|--------------------
 |  1    | login                            | 1443                        | C++ & Qt httpserver                 | &#x2611;
 |  2    | backend                          | 443 (nginx)                 | PhP symfony                         | &#x2611;
 |  3    | organizations admins dashboard   | 443 (nginx)                 | Javascript                          | &#x2611;
 |  4    | employees dashboard              | 443 (nginx)                 | Javascript                          | &#x2611;
 |  5    | platform admins dashboard        | 6443 (later 443 with nginx) | C++ WASM (will be replaced with JS) | &#x2611;
 |  6    | LL backend                       | 2443, 2030                  | C++ & Qt httpserver                 | &#x2611;
 |  7    | Notifier                         | 4443, 4030                  | C++ & Qt httpserver                 | &#x2611;
 |  8    | icons server                     | 3443                        | C++ & Qt httpserver                 | &#x2611;
 |  9    | app signing server               | 5443                        | C++ & Qt httpserver                 | &#x2610;
  
### Complete list of all REST statuses  
```cpp  
enum class StatusCode {
        // 1xx: Informational
        Continue = 100,
        SwitchingProtocols,
        Processing,

        // 2xx: Success
        Ok = 200,
        Created,
        Accepted,
        NonAuthoritativeInformation,
        NoContent,
        ResetContent,
        PartialContent,
        MultiStatus,
        AlreadyReported,
        IMUsed = 226,

        // 3xx: Redirection
        MultipleChoices = 300,
        MovedPermanently,
        Found,
        SeeOther,
        NotModified,
        UseProxy,
        // 306: not used, was proposed as "Switch Proxy" but never standardized
        TemporaryRedirect = 307,
        PermanentRedirect,

        // 4xx: Client Error
        BadRequest = 400,
        Unauthorized,
        PaymentRequired,
        Forbidden,
        NotFound,
        MethodNotAllowed,
        NotAcceptable,
        ProxyAuthenticationRequired,
        RequestTimeout,
        Conflict,
        Gone,
        LengthRequired,
        PreconditionFailed,
        PayloadTooLarge,
        UriTooLong,
        UnsupportedMediaType,
        RequestRangeNotSatisfiable,
        ExpectationFailed,
        ImATeapot,
        MisdirectedRequest = 421,
        UnprocessableEntity,
        Locked,
        FailedDependency,
        UpgradeRequired = 426,
        PreconditionRequired = 428,
        TooManyRequests,
        RequestHeaderFieldsTooLarge = 431,
        UnavailableForLegalReasons = 451,

        // 5xx: Server Error
        InternalServerError = 500,
        NotImplemented,
        BadGateway,
        ServiceUnavailable,
        GatewayTimeout,
        HttpVersionNotSupported,
        VariantAlsoNegotiates,
        InsufficientStorage,
        LoopDetected,
        NotExtended = 510,
        NetworkAuthenticationRequired,
        NetworkConnectTimeoutError = 599,
    };
```  