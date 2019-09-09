|          Voxtron Ivr Event          | VirtualQ Caller State |      VirtualQ Event     | Description |
|:-----------------------------------:|:---------------------:|:-----------------------:|:-----------:|
|             calloffered             |                       |      NewCallOffered     |             |
|             lineupcaller            |        Waiting        |       LineUpCaller      |             |
|       notifycallertransferred       |      Transferred?     | NotifyCallerTransferred |             |
|        notifycallerconnected        |       Connected       |  NotifyCallerConnected  |             |
|         notifycallerfinished        |        Finished       | UpdateCallerInformation |             |
|         notifycallernotified        |        Notified       | UpdateCallerInformation |             |
|       notifycallerdisconnected      |      Disconnected     | UpdateCallerInformation |             |
|         notifycallercanceled        |        Canceled       | UpdateCallerInformation |             |
|         agenttransferfailed         |           ?           | UpdateCallerInformation |             |
| notifycallerdeferred/transferfailed |        Deferred       | UpdateCallerInformation |             |
|                                     |                       |                         |             |