| MACRO NAME                     | VALUE    | ORIGIN | CLASS  | DESCRIPITON                                                                                               | 
|--------------------------------|----------|--------|--------|-----------------------------------------------------------------------------------------------------------| 
| AUDIT\_GET                      | 1000     | USER   | CTL    | Get status                                                                                                | 
| AUDIT\_SET                      | 1001     | USER   | CTL    | Set status (enable/disable/auditd)                                                                        | 
| AUDIT\_LIST                     | 1002     | USER   | DEP    | List syscall rules -- deprecated                                                                          | 
| AUDIT\_ADD                      | 1003     | USER   | DEP    | Add syscall rule -- deprecated                                                                            | 
| AUDIT\_DEL                      | 1004     | USER   | DEP    | Delete syscall rule -- deprecated                                                                         | 
| AUDIT\_USER                     | 1005     | USER   | DEP    | Message from userspace -- deprecated                                                                      | 
| AUDIT\_LOGIN                    | 1006     | KERN   | IND    | Define the login ID and information                                                                       | 
| AUDIT\_WATCH\_INS                | 1007     | USER   | DEP    | Insert file/dir watch entry                                                                               | 
| AUDIT\_WATCH\_REM                | 1008     | USER   | DEP    | Remove file/dir watch entry                                                                               | 
| AUDIT\_WATCH\_LIST               | 1009     | USER   | DEP    | List all file/dir watches                                                                                 | 
| AUDIT\_SIGNAL\_INFO              | 1010     | USER   | CTL    | Get info about sender of signal to auditd                                                                 | 
| AUDIT\_ADD\_RULE                 | 1011     | USER   | CTL    | Add syscall filtering rule                                                                                | 
| AUDIT\_DEL\_RULE                 | 1012     | USER   | CTL    | Delete syscall filtering rule                                                                             | 
| AUDIT\_LIST\_RULES               | 1013     | USER   | CTL    | List syscall filtering rules                                                                              | 
| AUDIT\_TRIM                     | 1014     | USER   | CTL    | Trim junk from watched tree                                                                               | 
| AUDIT\_MAKE\_EQUIV               | 1015     | USER   | CTL    | Append to watched tree                                                                                    | 
| AUDIT\_TTY\_GET                  | 1016     | USER   | CTL    | Get TTY auditing status                                                                                   | 
| AUDIT\_TTY\_SET                  | 1017     | USER   | CTL    | Set TTY auditing status                                                                                   | 
| AUDIT\_SET\_FEATURE              | 1018     | USER   | CTL    | Turn an audit feature on or off                                                                           | 
| AUDIT\_GET\_FEATURE              | 1019     | USER   | CTL    | Get which features are enabled                                                                            | 
| AUDIT\_USER\_AUTH                | 1100     | USER   | IND    | User system access authentication                                                                         | 
| AUDIT\_USER\_ACCT                | 1101     | USER   | IND    | User system access authorization                                                                          | 
| AUDIT\_USER\_MGMT                | 1102     | USER   | IND    | User account attribute change                                                                             | 
| AUDIT\_CRED\_ACQ                 | 1103     | USER   | IND    | User credential acquired                                                                                  | 
| AUDIT\_CRED\_DISP                | 1104     | USER   | IND    | User credential disposed                                                                                  | 
| AUDIT\_USER\_START               | 1105     | USER   | IND    | User session start                                                                                        | 
| AUDIT\_USER\_END                 | 1106     | USER   | IND    | User session end                                                                                          | 
| AUDIT\_USER\_AVC                 | 1107     | USER   | IND    | User space AVC (Access Vector Cache) message                                                              | 
| AUDIT\_USER\_CHAUTHTOK           | 1108     | USER   | IND    | User account password or PIN changed                                                                      | 
| AUDIT\_USER\_ERR                 | 1109     | USER   | IND    | User account state error                                                                                  | 
| AUDIT\_CRED\_REFR                | 1110     | USER   | IND    | User credential refreshed                                                                                 | 
| AUDIT\_USYS\_CONFIG              | 1111     | USER   | IND    | User space system config change                                                                           | 
| AUDIT\_USER\_LOGIN               | 1112     | USER   | IND    | User has logged in                                                                                        | 
| AUDIT\_USER\_LOGOUT              | 1113     | USER   | IND    | User has logged out                                                                                       | 
| AUDIT\_ADD\_USER                 | 1114     | USER   | IND    | User account added                                                                                        | 
| AUDIT\_DEL\_USER                 | 1115     | USER   | IND    | User account deleted                                                                                      | 
| AUDIT\_ADD\_GROUP                | 1116     | USER   | IND    | Group account added                                                                                       | 
| AUDIT\_DEL\_GROUP                | 1117     | USER   | IND    | Group account deleted                                                                                     | 
| AUDIT\_DAC\_CHECK                | 1118     | USER   | IND    | User space DAC check results                                                                              | 
| AUDIT\_CHGRP\_ID                 | 1119     | USER   | IND    | User space group ID changed                                                                               | 
| AUDIT\_TEST                     | 1120     | USER   | IND    | Used for test success messages                                                                            | 
| AUDIT\_TRUSTED\_APP              | 1121     | USER   | IND    | Trusted app msg - freestyle text                                                                          | 
| AUDIT\_USER\_SELINUX\_ERR         | 1122     | USER   | IND    | SELinux user space error                                                                                  | 
| AUDIT\_USER\_CMD                 | 1123     | USER   | IND    | User shell command and args                                                                               | 
| AUDIT\_USER\_TTY                 | 1124     | USER   | IND    | Non-ICANON TTY input meaning                                                                              | 
| AUDIT\_CHUSER\_ID                | 1125     | USER   | IND    | Changed user ID supplemental data                                                                         | 
| AUDIT\_GRP\_AUTH                 | 1126     | USER   | IND    | Authentication for group password                                                                         | 
| AUDIT\_SYSTEM\_BOOT              | 1127     | USER   | IND    | System boot                                                                                               | 
| AUDIT\_SYSTEM\_SHUTDOWN          | 1128     | USER   | IND    | System shutdown                                                                                           | 
| AUDIT\_SYSTEM\_RUNLEVEL          | 1129     | USER   | IND    | System runlevel change                                                                                    | 
| AUDIT\_SERVICE\_START            | 1130     | USER   | IND    | Service (daemon) start                                                                                    | 
| AUDIT\_SERVICE\_STOP             | 1131     | USER   | IND    | Service (daemon) stop                                                                                     | 
| AUDIT\_GRP\_MGMT                 | 1132     | USER   | IND    | Group account attribute was modified                                                                      | 
| AUDIT\_GRP\_CHAUTHTOK            | 1133     | USER   | IND    | Group account password or PIN changed                                                                     | 
| AUDIT\_MAC\_CHECK                | 1134     | USER   | IND    | User space MAC (Mandatory Access Control) decision results                                                | 
| AUDIT\_ACCT\_LOCK                | 1135     | USER   | IND    | User's account locked by admin                                                                            | 
| AUDIT\_ACCT\_UNLOCK              | 1136     | USER   | IND    | User's account unlocked by admin                                                                          | 
| AUDIT\_USER\_DEVICE              | 1137     | USER   | IND    | User space hotplug device changes                                                                         | 
| AUDIT\_DAEMON\_START             | 1200     | USER   | IND    | Daemon startup record                                                                                     | 
| AUDIT\_DAEMON\_END               | 1201     | USER   | IND    | Daemon normal stop record                                                                                 | 
| AUDIT\_DAEMON\_ABORT             | 1202     | USER   | IND    | Daemon error stop record                                                                                  | 
| AUDIT\_DAEMON\_CONFIG            | 1203     | USER   | IND    | Daemon config change                                                                                      | 
| AUDIT\_DAEMON\_RECONFIG          | 1204     | USER   | IND    | Auditd should reconfigure                                                                                 | 
| AUDIT\_DAEMON\_ROTATE            | 1205     | USER   | IND    | Auditd should rotate logs                                                                                 | 
| AUDIT\_DAEMON\_RESUME            | 1206     | USER   | IND    | Auditd should resume logging                                                                              | 
| AUDIT\_DAEMON\_ACCEPT            | 1207     | USER   | IND    | Auditd accepted remote connection                                                                         | 
| AUDIT\_DAEMON\_CLOSE             | 1208     | USER   | IND    | Auditd closed remote connection                                                                           | 
| AUDIT\_DAEMON\_ERR               | 1209     | USER   | IND    | Auditd internal error                                                                                     | 
| AUDIT\_SYSCALL                  | 1300     | KERN   | SC     | System call event information                                                                             | 
| AUDIT\_FS\_WATCH                 | 1301     | KERN   | DEP    | Deprecated                                                                                                | 
| AUDIT\_PATH                     | 1302     | KERN   | SC     | Filename path information                                                                                 | 
| AUDIT\_IPC                      | 1303     | KERN   | SC     | System call IPC (Inter-Process Communication) object                                                      | 
| AUDIT\_SOCKETCALL               | 1304     | KERN   | SC     | System call socketcall arguments                                                                          | 
| AUDIT\_CONFIG\_CHANGE            | 1305     | KERN   | IND    | Audit system configuration change                                                                         | 
| AUDIT\_SOCKADDR                 | 1306     | KERN   | SC     | System call socket address argument information                                                           | 
| AUDIT\_CWD                      | 1307     | KERN   | SC     | Current working directory                                                                                 | 
| AUDIT\_EXECVE                   | 1309     | KERN   | SC     | Arguments supplied to the execve system call                                                              | 
| AUDIT\_IPC\_SET\_PERM             | 1311     | KERN   | SC     | IPC new permissions record type                                                                           | 
| AUDIT\_MQ\_OPEN                  | 1312     | KERN   | SC     | POSIX MQ open record type                                                                                 | 
| AUDIT\_MQ\_SENDRECV              | 1313     | KERN   | SC     | POSIX MQ send/receive record type                                                                         | 
| AUDIT\_MQ\_NOTIFY                | 1314     | KERN   | SC     | POSIX MQ notify record type                                                                               | 
| AUDIT\_MQ\_GETSETATTR            | 1315     | KERN   | SC     | POSIX MQ get/set attribute record type                                                                    | 
| AUDIT\_KERNEL\_OTHER             | 1316     | KERN   | IND    | For use by 3rd party modules                                                                              | 
| AUDIT\_FD\_PAIR                  | 1317     | KERN   | SC     | Information for pipe and socketpair system calls                                                          | 
| AUDIT\_OBJ\_PID                  | 1318     | KERN   | SC     | ptrace target                                                                                             | 
| AUDIT\_TTY                      | 1319     | KERN   | IND    | Input on an administrative TTY                                                                            | 
| AUDIT\_EOE                      | 1320     | KERN   | CTL    | End of multi-record event                                                                                 | 
| AUDIT\_BPRM\_FCAPS               | 1321     | KERN   | SC     | Information about file system capabilities increasing permissions                                         | 
| AUDIT\_CAPSET                   | 1322     | KERN   | SC     | Record showing argument to sys\_capset setting process-based capabilities                                  | 
| AUDIT\_MMAP                     | 1323     | KERN   | SC     | Mmap system call file descriptor and flags                                                                | 
| AUDIT\_NETFILTER\_PKT            | 1324     | KERN   | IND    | Packets traversing netfilter chains                                                                       | 
| AUDIT\_NETFILTER\_CFG            | 1325     | KERN   | IND/SC | Netfilter chain modifications                                                                             | 
| AUDIT\_SECCOMP                  | 1326     | KERN   | IND    | Secure Computing event                                                                                    | 
| AUDIT\_PROCTITLE                | 1327     | KERN   | SC     | Process Title info                                                                                        | 
| AUDIT\_FEATURE\_CHANGE           | 1328     | KERN   | IND    | Audit feature changed value                                                                               | 
| AUDIT\_REPLACE                  | 1329     | KERN   | CTL    | Replace auditd if this probe unanswerd                                                                    | 
| AUDIT\_KERN\_MODULE              | 1330     | KERN   | SC     | Kernel Module events                                                                                      | 
| AUDIT\_AVC                      | 1400     | KERN   | SC     | SELinux AVC (Access Vector Cache) denial or grant                                                         | 
| AUDIT\_SELINUX\_ERR              | 1401     | KERN   | SC     | Internal SELinux errors                                                                                   | 
| AUDIT\_AVC\_PATH                 | 1402     | KERN   | SC     | "dentry, vfsmount pair from AVC"                                                                          | 
| AUDIT\_MAC\_POLICY\_LOAD          | 1403     | KERN   | SC     | SELinux Policy file load                                                                                  | 
| AUDIT\_MAC\_STATUS               | 1404     | KERN   | SC     | "SELinux mode (enforcing, permissive, off) changed"                                                       | 
| AUDIT\_MAC\_CONFIG\_CHANGE        | 1405     | KERN   | SC     | SELinux Boolean value modification                                                                        | 
| AUDIT\_MAC\_UNLBL\_ALLOW          | 1406     | KERN   | SC     | NetLabel: allow unlabeled traffic                                                                         | 
| AUDIT\_MAC\_CIPSOV4\_ADD          | 1407     | KERN   | SC     | NetLabel: add CIPSOv4 (Commercial Internet Protocol Security Option) DOI (Domain of Interpretation) entry | 
| AUDIT\_MAC\_CIPSOV4\_DEL          | 1408     | KERN   | SC     | NetLabel: del CIPSOv4 (Commercial Internet Protocol Security Option) DOI (Domain of Interpretation) entry | 
| AUDIT\_MAC\_MAP\_ADD              | 1409     | KERN   | SC     | NetLabel: add LSM (Linux Security Module) domain mapping                                                  | 
| AUDIT\_MAC\_MAP\_DEL              | 1410     | KERN   | SC     | NetLabel: del LSM (Linux Security Module) domain mapping                                                  | 
| AUDIT\_MAC\_IPSEC\_ADDSA          | 1411     | KERN   | DEP    | Not used                                                                                                  | 
| AUDIT\_MAC\_IPSEC\_DELSA          | 1412     | KERN   | DEP    | Not used                                                                                                  | 
| AUDIT\_MAC\_IPSEC\_ADDSPD         | 1413     | KERN   | DEP    | Not used                                                                                                  | 
| AUDIT\_MAC\_IPSEC\_DELSPD         | 1414     | KERN   | DEP    | Not used                                                                                                  | 
| AUDIT\_MAC\_IPSEC\_EVENT          | 1415     | KERN   | SC     | Audit an IPsec event                                                                                      | 
| AUDIT\_MAC\_UNLBL\_STCADD         | 1416     | KERN   | SC     | NetLabel: add a static label                                                                              | 
| AUDIT\_MAC\_UNLBL\_STCDEL         | 1417     | KERN   | SC     | NetLabel: del a static label                                                                              | 
| AUDIT\_MAC\_CALIPSO\_ADD          | 1418     | KERN   | SC     | NetLabel: add CALIPSO DOI (Domain of Interpretation) entry                                                | 
| AUDIT\_MAC\_CALIPSO\_DEL          | 1419     | KERN   | SC     | NetLabel: delete CALIPSO DOI (Domain of Interpretation) entry                                             | 
| AUDIT\_AA                       | 1500     | KERN   | ?      |                                                                                                           | 
| AUDIT\_APPARMOR\_AUDIT           | 1501     | KERN   | SC     |                                                                                                           | 
| AUDIT\_APPARMOR\_ALLOWED         | 1502     | KERN   | SC     |                                                                                                           | 
| AUDIT\_APPARMOR\_DENIED          | 1503     | KERN   | SC     |                                                                                                           | 
| AUDIT\_APPARMOR\_HINT            | 1504     | KERN   | SC     |                                                                                                           | 
| AUDIT\_APPARMOR\_STATUS          | 1505     | KERN   | SC     |                                                                                                           | 
| AUDIT\_APPARMOR\_ERROR           | 1506     | KERN   | SC     |                                                                                                           | 
| AUDIT\_APPARMOR\_KILL            | enum1507 | KERN   | SC     |                                                                                                           | 
| AUDIT\_ANOM\_PROMISCUOUS         | 1700     | KERN   | SC/IND | Device changed promiscuous mode                                                                           | 
| AUDIT\_ANOM\_ABEND               | 1701     | KERN   | IND    | Process ended abnormally                                                                                  | 
| AUDIT\_ANOM\_LINK                | 1702     | KERN   | SC?    | Suspicious use of file links                                                                              | 
| AUDIT\_INTEGRITY\_DATA           | 1800     | KERN   | SC     | Data integrity verification                                                                               | 
| AUDIT\_INTEGRITY\_METADATA       | 1801     | KERN   | SC     | Metadata integrity verification                                                                           | 
| AUDIT\_INTEGRITY\_STATUS         | 1802     | KERN   | SC     | Integrity enable status                                                                                   | 
| AUDIT\_INTEGRITY\_HASH           | 1803     | KERN   | SC     | Integrity HASH type                                                                                       | 
| AUDIT\_INTEGRITY\_PCR            | 1804     | KERN   | SC     | PCR (Platform Configuration Register) invalidation messages                                               | 
| AUDIT\_INTEGRITY\_RULE           | 1805     | KERN   | SC/IND | Policy rule                                                                                               | 
| AUDIT\_KERNEL                   | 2000     | KERN   | IND    | Kernel audit status                                                                                       | 
| AUDIT\_ANOM\_LOGIN\_FAILURES      | 2100     | USER   | IND    | Failed login limit reached                                                                                | 
| AUDIT\_ANOM\_LOGIN\_TIME          | 2101     | USER   | IND    | Login attempted at bad time                                                                               | 
| AUDIT\_ANOM\_LOGIN\_SESSIONS      | 2102     | USER   | IND    | Maximum concurrent sessions reached                                                                       | 
| AUDIT\_ANOM\_LOGIN\_ACCT          | 2103     | USER   | IND    | Login attempted to watched account                                                                        | 
| AUDIT\_ANOM\_LOGIN\_LOCATION      | 2104     | USER   | IND    | Login from forbidden location                                                                             | 
| AUDIT\_ANOM\_MAX\_DAC             | 2105     | USER   | IND    | Max DAC (Discretionary Access Control) failures reached                                                   | 
| AUDIT\_ANOM\_MAX\_MAC             | 2106     | USER   | IND    | Max MAC (Mandatory Access Control) failures reached                                                       | 
| AUDIT\_ANOM\_AMTU\_FAIL           | 2107     | USER   | IND    | AMTU (Abstract Machine Test Utility) failure                                                              | 
| AUDIT\_ANOM\_RBAC\_FAIL           | 2108     | USER   | IND    | RBAC (Role-Based Access Control) self test failure                                                        | 
| AUDIT\_ANOM\_RBAC\_INTEGRITY\_FAIL | 2109     | USER   | IND    | RBAC (Role-Based Access Control) file integrity test failure                                              | 
| AUDIT\_ANOM\_CRYPTO\_FAIL         | 2110     | USER   | IND    | Crypto system test failure                                                                                | 
| AUDIT\_ANOM\_ACCESS\_FS           | 2111     | USER   | IND    | Access of file or directory ended abnormally                                                              | 
| AUDIT\_ANOM\_EXEC                | 2112     | USER   | IND    | Execution of file ended abnormally                                                                        | 
| AUDIT\_ANOM\_MK\_EXEC             | 2113     | USER   | IND    | Make an executable                                                                                        | 
| AUDIT\_ANOM\_ADD\_ACCT            | 2114     | USER   | IND    | Adding a user account ended abnormally                                                                    | 
| AUDIT\_ANOM\_DEL\_ACCT            | 2115     | USER   | IND    | Deleting a user account ended abnormally                                                                  | 
| AUDIT\_ANOM\_MOD\_ACCT            | 2116     | USER   | IND    | Changing an account ended abnormally                                                                      | 
| AUDIT\_ANOM\_ROOT\_TRANS          | 2117     | USER   | IND    | User became root                                                                                          | 
| AUDIT\_RESP\_ANOMALY             | 2200     | USER   | IND    | Anomaly not reacted to                                                                                    | 
| AUDIT\_RESP\_ALERT               | 2201     | USER   | IND    | Alert email was sent                                                                                      | 
| AUDIT\_RESP\_KILL\_PROC           | 2202     | USER   | IND    | Kill program                                                                                              | 
| AUDIT\_RESP\_TERM\_ACCESS         | 2203     | USER   | IND    | Terminate session                                                                                         | 
| AUDIT\_RESP\_ACCT\_REMOTE         | 2204     | USER   | IND    | User account locked from remote access                                                                    | 
| AUDIT\_RESP\_ACCT\_LOCK\_TIMED     | 2205     | USER   | IND    | User account locked for time                                                                              | 
| AUDIT\_RESP\_ACCT\_UNLOCK\_TIMED   | 2206     | USER   | IND    | User account unlocked from time                                                                           | 
| AUDIT\_RESP\_ACCT\_LOCK           | 2207     | USER   | IND    | User account was locked                                                                                   | 
| AUDIT\_RESP\_TERM\_LOCK           | 2208     | USER   | IND    | Terminal was locked                                                                                       | 
| AUDIT\_RESP\_SEBOOL              | 2209     | USER   | IND    | Set an SELinux boolean                                                                                    | 
| AUDIT\_RESP\_EXEC                | 2210     | USER   | IND    | Execute a script                                                                                          | 
| AUDIT\_RESP\_SINGLE              | 2211     | USER   | IND    | Go to single user mode                                                                                    | 
| AUDIT\_RESP\_HALT                | 2212     | USER   | IND    | Take the system down                                                                                      | 
| AUDIT\_USER\_ROLE\_CHANGE         | 2300     | USER   | IND    | User changed to a new SELinux role                                                                        | 
| AUDIT\_ROLE\_ASSIGN              | 2301     | USER   | IND    | Administrator assigned user to SELinux role                                                               | 
| AUDIT\_ROLE\_REMOVE              | 2302     | USER   | IND    | Administrator removed user from SELinux role                                                              | 
| AUDIT\_LABEL\_OVERRIDE           | 2303     | USER   | IND    | Administrator is overriding a SELinux label                                                               | 
| AUDIT\_LABEL\_LEVEL\_CHANGE       | 2304     | USER   | IND    | Object level SELinux label modified                                                                       | 
| AUDIT\_USER\_LABELED\_EXPORT      | 2305     | USER   | IND    | Object exported with SELinux label                                                                        | 
| AUDIT\_USER\_UNLABELED\_EXPORT    | 2306     | USER   | IND    | Object exported without SELinux label                                                                     | 
| AUDIT\_DEV\_ALLOC                | 2307     | USER   | IND    | Device was allocated                                                                                      | 
| AUDIT\_DEV\_DEALLOC              | 2308     | USER   | IND    | Device was deallocated                                                                                    | 
| AUDIT\_FS\_RELABEL               | 2309     | USER   | IND    | Filesystem relabeled                                                                                      | 
| AUDIT\_USER\_MAC\_POLICY\_LOAD     | 2310     | USER   | IND    | Usersapce daemon loaded SELinux policy                                                                    | 
| AUDIT\_ROLE\_MODIFY              | 2311     | USER   | IND    | Administrator modified an SELinux role                                                                    | 
| AUDIT\_USER\_MAC\_CONFIG\_CHANGE   | 2312     | USER   | IND    | Change made to MAC (Mandatory Access Control) policy                                                      | 
| AUDIT\_CRYPTO\_TEST\_USER         | 2400     | USER   | IND    | Cryptographic test results                                                                                | 
| AUDIT\_CRYPTO\_PARAM\_CHANGE\_USER | 2401     | USER   | IND    | Cryptographic attribute change                                                                            | 
| AUDIT\_CRYPTO\_LOGIN             | 2402     | USER   | IND    | Cryptographic officer login                                                                               | 
| AUDIT\_CRYPTO\_LOGOUT            | 2403     | USER   | IND    | Cryptographic officer logout                                                                              | 
| AUDIT\_CRYPTO\_KEY\_USER          | 2404     | USER   | IND    | "Create, delete, negotiate cryptographic key identifier"                                                  | 
| AUDIT\_CRYPTO\_FAILURE\_USER      | 2405     | USER   | IND    | "Fail decrypt, encrypt or randomize operation"                                                            | 
| AUDIT\_CRYPTO\_REPLAY\_USER       | 2406     | USER   | IND    | Cryptographic replay attack detected                                                                      | 
| AUDIT\_CRYPTO\_SESSION           | 2407     | USER   | IND    | Parameters set during TLS session establishment                                                           | 
| AUDIT\_CRYPTO\_IKE\_SA            | 2408     | USER   | IND    | Parameters related to IKE SA                                                                              | 
| AUDIT\_CRYPTO\_IPSEC\_SA          | 2409     | USER   | IND    | Parameters related to IPSEC SA                                                                            | 
| AUDIT\_VIRT\_CONTROL             | 2500     | USER   | IND    | "Start, Pause, Stop VM"                                                                                   | 
| AUDIT\_VIRT\_RESOURCE            | 2501     | USER   | IND    | Resource assignment                                                                                       | 
| AUDIT\_VIRT\_MACHINE\_ID          | 2502     | USER   | IND    | Binding of label to VM                                                                                    | 
| AUDIT\_VIRT\_INTEGRITY\_CHECK     | 2503     | USER   | IND    | Guest integrity results                                                                                   | 
| AUDIT\_VIRT\_CREATE              | 2504     | USER   | IND    | Creation of guest image                                                                                   | 
| AUDIT\_VIRT\_DESTROY             | 2505     | USER   | IND    | Destruction of guest image                                                                                | 
| AUDIT\_VIRT\_MIGRATE\_IN          | 2506     | USER   | IND    | Inbound guest migration info                                                                              | 
| AUDIT\_VIRT\_MIGRATE\_OUT         | 2507     | USER   | IND    | Outbound guest migration info                                                                             | 
