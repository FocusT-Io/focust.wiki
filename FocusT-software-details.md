| N     | Name                             | ports used                  | technologie                         | can be selfhosted  | Needed on pure video agent
 |-------|----------------------------------|-----------------------------|-------------------------------------|--------------------|---------------------------
 |  1    | login                            | 1443                        | C++ & Qt httpserver                 | &#x2611;           | &#x2610;
 |  2    | backend                          | 443 (nginx)                 | PhP symfony                         | &#x2611;           | &#x2610;
 |  3    | organizations admins dashboard   | 443 (nginx)                 | Javascript                          | &#x2611;           | &#x2610;
 |  4    | employees dashboard              | 443 (nginx)                 | Javascript                          | &#x2611;           | &#x2610;
 |  5    | platform admins dashboard        | 443 (nginx)                 | Javascript (WASM in the past)       | &#x2611;           | &#x2610;
 |  6    | LL backend                       | 2443, 2030                  | C++ & Qt httpserver                 | &#x2611;           | &#x2610;
 |  7    | icons server                     | 3443                        | C++ & Qt httpserver                 | &#x2611;           | &#x2610;
 |  8    | app signing server               | 5443                        | C++ & Qt httpserver                 | &#x2610;           | &#x2610;
 |  9    | video agent                      | 6443,6030                   | C++ & Qt httpserver                 | &#x2611;           | &#x2611;
 |  10   | software                         | NR                          | C++ & Qt Network                    | NR                 | &#x2610;