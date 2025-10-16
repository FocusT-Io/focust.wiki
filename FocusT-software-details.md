| N     | Name                             | ports used                  | technologie                         | can be selfhosted
 |-------|----------------------------------|-----------------------------|-------------------------------------|--------------------
 |  1    | login                            | 1443                        | C++ & Qt httpserver                 | &#x2611;
 |  2    | backend                          | 443 (nginx)                 | PhP symfony                         | &#x2611;
 |  3    | organizations admins dashboard   | 443 (nginx)                 | Javascript                          | &#x2611;
 |  4    | employees dashboard              | 443 (nginx)                 | Javascript                          | &#x2611;
 |  5    | platform admins dashboard        | 443 (nginx)                 | Javascript (WASM in the past)       | &#x2611;
 |  6    | LL backend                       | 2443, 2030                  | C++ & Qt httpserver                 | &#x2611;
 |  7    | Notifier                         | 4443, 4030                  | C++ & Qt httpserver                 | &#x2611;
 |  8    | icons server                     | 3443                        | C++ & Qt httpserver                 | &#x2611;
 |  9    | app signing server               | 5443                        | C++ & Qt httpserver                 | &#x2610;
 |  10   | video agent                      | 6443,6080,6030              | C++ & Qt httpserver                 | &#x2611;
 |  11   | software                         | NR                          | C++ & Qt Network                    | NR