# General description

EAC technology is a new paradigm to develop Email based application, the description of its principal is described in the patent: US 14/838,364. EAC means Email Active Content the main idea is to be able to encapsulate in an email a user interface that interact possibly with some business logic provided by the sender.

Any developper is allowed to develop native eA

The technology used to run EAC technology is basically the VDOM Plateform Stack as it’s the most adapted one for this purpose now. But any technology that fulfil the requirement of EAC Specification could possibly use. The need is a serializable UI define by any metalanguage, the most obvious is nowadays XML, it also needs to describe the event model of the user interface with an association paradigm like event->actions and finally a transportation communication system that allow to encapsulate the message and provide the necessary information to contact, authenticate **LOGIN**, **GET** and **POST** data to the business logic.

The VDOM Plateform provide all these technologies and we will present it now.

## The User Interface description

The VDOM Technology (Visual Dynamic Object Model) is a component oriented technology designed to abstract the User Interface from its technological implementation. The internal mechanism to represent this User Interface doesn’t need any metalanguage but to make it serializable and more convenient to describe the XML metalanguage is used called VDOM XML.

    <CONTAINER name="simple_example" height="600" width="600" left="0">
        <BUTTON name="hide_btn" text="Hide" zindex="0"/>
        <CONTAINER name="form_container" height="337" width="479" left="65">
            <BUTTON name="set_data" text="Set data" zindex="0"/>
            <FORM name="form" top="65" height="106" width="334" meth="event">
                <FORMPASSWORD name="passwd" top="32" width="130" left="113"/>
                <FORMTEXT name="login" top="2" left="113"/>
                <FORMBUTTON name="formbutton1" left="198" top="70" label="Login"/>
                <TEXT name="txtlogin" top="7" value="Login:" width="91" align="right" left="22"/>
                <TEXT name="txtpassword" top="39" value="Password:" width="91" align="right" left="22"/>
           </FORM>
       </CONTAINER>
    </CONTAINER>
