# General description

EAC technology is a new paradigm to develop Email based application, the description of its principal is described in the patent: US 14/838,364. EAC means Email Active Content the main idea is to be able to encapsulate in an email a user interface that interact possibly with some business logic provided by the sender.

The technology used to run EAC technology are basically the VDOM Plateform Stack as it’s the most adapted one for this purpose now. But any technology that fulfil the requirement of EAC Technology could possibly use. The need is a serializable UI define by any metalanguage, the most obvious is nowadays XML, it also needs to describe the event model of the user interface with an association paradigm like event->actions and finally a transportation communication system that allow to encapsulate the message and provide the necessary information to contact, authenticate, GET and POST data to the business logic.

The VDOM Plateform provide all these technologies and we will present it now.
