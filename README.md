## Introduction

Thisprojectpresents a lightweight,health-aware loadbalancing systemdesignedto
provide reliable andfault-tolerantroutingbetweenclients andadynamicpoolof
backendservers.Unlike traditional loadbalancers thatrelyoncomplex algorithmsor
passive failuredetection,this systemactivelymonitors server status throughperiodic
healthchecks tomaintainanup-to-date viewof server availability andworkload.By
selecting the first active andnon-busy serverfor eachincoming client,the system
ensurespredictablebehavior, avoidsoverload, andautomatically removes
unresponsive servers fromthepool. The resultis a simple yetrobustload-balancing
mechanismthat supports scalable client-serverinteractionswhile remaining easy to
operate,debug, andextend.

## IDEA 

The core ideaofthe systemis tobuilda lightweight,healthaware
loadbalancerthatmediatesbetweenclients andapoolof servers.
The loadbalancermaintains awarenessof server availability and
workloadthroughactivebusy checks.Whena client connects,the
loadbalanceridentifies the first available server andassigns the
clienttoit. If a serverbecomesunresponsiveorfails torespondto
healthprobes, itis removedfromthe serverpool automatically. This
ensures:
*Reliable routingof clientrequests tooperational servers.
*Preventionofoverloadasbusy servers arenot selectedfornew
tasks
*Faulttolerance since servers aredynamically removed
*Simpledeterministicbehaviorwhichis easy tomaintainandverify

## DESIGN

CLIENT
- Entities that seek connectiontoserver
  
LOADBALANCER
- Receiving clientrequests,performinghealthchecksonall available servers,
  removingunresponsive servers, selecting the firstfree active server and
  assigning clients tothat server

BACKENDSERVER
- Listens forhealthcheckmessages,respondswithits availability state andis
  removedwhenitsdown.

## IMPLEMENTATION

* The loadbalancer gets launchedfirstwithitsporttoaccept servers atport9000
* The servers keepcoming andgetregisteredwiththe loadbalancer andgets
connected. The inforegarding the server'sport, ipaddress andtheir state is storedina
struct andinsertedintothe serverpool list(server_list)
*Nextthe loadbalancerwill listenfor client connections fromport8000.
*Once a clientrequests for a connection,the loadbalancerwoulddoahealthcheck
for allthe servers andremove those servers that aredown. Theones that arebusy
they are left as itis andthe firstfree active serveris chosenfromthatlist.
*Once the serveris chosenthentheportnumber andipaddress is senttothe client
forittobe able toconnecttothatfree server.
*Once the clientis connectedtothe serverthenit canchatwiththat server.
*If a client connectionis interceptedby the loadbalancerbutthere arenofree servers
thenthe clientis shownthemessage thatthere arenomore available servers

## SUMMARY
Thisprojectimplements a lightweight,health-aware loadbalancing systemthat efficiently
routes clients toapoolofbackendservers. The loadbalancermaintains anup-to-date view
of serverhealthandworkloadbyperforming activehealthchecks andmonitoring each
server’sbusy state.Servers registerthemselveswiththe loadbalanceruponstartup, and
their statuswhichis IPaddress,port, andavailability, is storedinamaintainedserverlist.
Whena client connects,the loadbalancer evaluates all servers,removes anyunresponsive
nodes, andselects the first active,non-busy servertohandle the request. The clientis then
providedwiththe server’s connectiondetails andcommunicatesdirectlywiththatbackend
server. Ifnoavailable servers exist atthemomentofthe request,the clientis informed
accordingly.
Overall,the systemensures reliable requestrouting,prevents serveroverload, andprovides
faulttolerance throughdynamic serverremoval—allwhilemaintainingdeterministic and
easilymaintainablebehavior.
