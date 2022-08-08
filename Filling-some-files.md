## Description

Folders and files as services, controllers and routes followed some instructions to let them more clearly to see than throw every file in a single folder.

### _`Services`_
Services can only have one single operation, a single service in API. This must have the name of a group followed by the name of the service. E.g.: "AuthenticateSessionService". Their folders must follow the same, a folder for the group (e.g.: "session") and inside a folder for the especified service (e.g.: "authenticate"). So the path to reach "AuthenticateSessionService.ts" is "services/session/authenticate/AuthenticateSessionService.ts".

Inside each folder we carrie two files besides the service: "AuthenticateSessionService.spec.ts" and "AuthenticateSessionError.ts", where this last one is used to fill _AppErrors_ and their codes.

### _`Controllers`_
Controls can contain more than one operation, but this have to be related in a group of services (if this can be possible to be separated in more than one group. If not, all Controllers MUST have to be especific from a service). E.g.: "SessionController". Inside of a grouped controller, you must specific the name of the service. E.g.: "Authenticate". If not grouped, the name is "handle".

### _`Routes`_
Routes follows the same as controllers when there's more than one group. If not, only one route will embraces the controllers for model.