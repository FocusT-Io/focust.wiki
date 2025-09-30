## REST calls returns  
  
### existing returns table  
 | N     | Call Name                        | Possible returns            | comments on returns
 |-------|----------------------------------|-----------------------------|-------------------------------------
 |  1    | login                            | Unauthorized (401)          | Password is wrong                 
 |       |                                  | Forbidden (403)			  | username/email is wrong
  |       |                                 | Forbidden (403)			  | Main token (being in Autorization header) is wrong
 |       |                                  | InternalServerError (500)   | Some internal error (for example DB)
 |       |                                  |                             |
 |  2    | directSocketCall (instant)       | Unauthorized                | token is invalid                         
 |       |                                  | Forbidden                   | employee socket access code is wrong                          
 |       |                                  | ServiceUnavailable          | employee does not have socket
 |       |                                  | NotImplemented              | Bad function call

  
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