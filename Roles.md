Role                         | Items | Collections | Consolidation | Contracts | Contractors | Clients | Store |
-----------------------------|:-----:|:-----------:|:-------------:|:---------:|:-----------:|:-------:|:-----:|
[INTERNAL](Role_Internal)    | ✔️ | ✔️ |
[STORAGE](Role_Storage)      | ✔️ | ✔️ |
[SUPERVISOR](Role_Supervisor)| ✔️ | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ 
[CLIENT](Role_Client)        | ✔️ | ✔️ |
[ACCOUNTING](Role_Accounting)|     |   | ✔️ | ✔️ | ✔️ |

# References in legacy sources

`CustomAuthenticationManager` in the legacy `security`-Package defines some of the Roles programmatically. As soon as someone is correctly authenticated the `USER`-Role is assigned. 