# Login Events 
| Event                     | Description                                            | 
|---------------------------|--------------------------------------------------------| 
| AUDIT\_CRYPTO\_KEY\_USER     | Create delete negotiate crypto keys                    | 
| AUDIT\_CRYPTO\_SESSION      | Record parameters set during TLS session establishment | 
| AUDIT\_USER\_AUTH           | User system access authentication                      | 
| AUDIT\_LOGIN               | Define the login id and information                    | 
| AUDIT\_USER\_ACCT           | User system access authorization                       | 
| AUDIT\_USER\_CHAUTHTOK      | User acct password or pin changed                      | 
| AUDIT\_USER\_ERR            | User acct state error                                  | 
| AUDIT\_CRED\_ACQ            | User credential acquired                               | 
| AUDIT\_USER\_ROLE\_CHANGE    | User changed to a new role                             | 
| AUDIT\_USER\_START          | User session start                                     | 
| AUDIT\_USER\_LOGIN          | User has logged in                                     | 
| AUDIT\_CRED\_REFR           | User credential refreshed                              | 
| AUDIT\_GRP\_AUTH            | Authentication for group password                      | 
| AUDIT\_CHUSER\_ID           | Changed user ID supplemental data                      | 
| AUDIT\_CHGRP\_ID            | User space group ID changed                            | 
| AUDIT\_USER\_LOGOUT         | User has logged out                                    | 
| AUDIT\_USER\_END            | User session end                                       | 
| AUDIT\_CRED\_DISP           | User credential disposed                               | 
| AUDIT\_ANOM\_LOGIN\_FAILURES | Failed login limit reached                             | 
| AUDIT\_ANOM\_LOGIN\_TIME     | Login attempted at bad time                            | 
| AUDIT\_ANOM\_LOGIN\_SESSIONS | Max concurrent sessions reached                        | 
| AUDIT\_ANOM\_LOGIN\_ACCT     | Login attempted to watched acct                        | 
| AUDIT\_ANOM\_LOGIN\_LOCATION | Login from forbidden location                          | 
