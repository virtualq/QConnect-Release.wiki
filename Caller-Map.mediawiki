{| class="wikitable"
! style="text-align: center;" | Voxtron Ivr Event
! style="text-align: center;" | VirtualQ Caller State
! style="text-align: center;" | VirtualQ Event
! style="text-align: center;" | Description
|-
| style="text-align: center;" | calloffered
| style="text-align: center;" | 
| style="text-align: center;" | NewCallOffered
| style="text-align: center;" | To notify virtualQ when a new call enters the voxtron system
|-
| style="text-align: center;" | lineupcaller
| style="text-align: center;" | Waiting
| style="text-align: center;" | LineUpCaller
| style="text-align: center;" | To Lineup caller with virtualQ
|-
| style="text-align: center;" | notifycallertransferred
| style="text-align: center;" | Transferred?
| style="text-align: center;" | NotifyCallerTransferred
| style="text-align: center;" | To notify that caller is being transferred to an agent
|-
| style="text-align: center;" | notifycallerconnected
| style="text-align: center;" | Connected
| style="text-align: center;" | NotifyCallerConnected
| style="text-align: center;" | To notify that the caller is connected for callback
|-
| style="text-align: center;" | notifycallerfinished
| style="text-align: center;" | Finished
| style="text-align: center;" | UpdateCallerInformation
| style="text-align: center;" | To notify that agent has disconnect the call
|-
| style="text-align: center;" | notifycallernotified
| style="text-align: center;" | Notified
| style="text-align: center;" | UpdateCallerInformation
| style="text-align: center;" | To notify that caller is notified about it's turn (for callback)
|-
| style="text-align: center;" | notifycallerdisconnected
| style="text-align: center;" | Disconnected
| style="text-align: center;" | UpdateCallerInformation
| style="text-align: center;" | To notify that caller is disconnect
|-
| style="text-align: center;" | notifycallercanceled
| style="text-align: center;" | Canceled
| style="text-align: center;" | UpdateCallerInformation
| style="text-align: center;" | To notify that lined up caller is being canceled i.e voxtron won't make callback for this caller
|-
| style="text-align: center;" | agenttransferfailed
| style="text-align: center;" | ?
| style="text-align: center;" | UpdateCallerInformation
| style="text-align: center;" | To notify that transfer to agent is failed
|-
| style="text-align: center;" | notifycallerdeferred/transferfailed
| style="text-align: center;" | Deferred
| style="text-align: center;" | UpdateCallerInformation
| style="text-align: center;" | To notify that caller is not reachable
|}