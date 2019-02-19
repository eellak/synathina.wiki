### Components

#### Actions component (com\_actions - front and back end)

Actions Component (com\_actions) is used to the frontend (visitors) and to backend (administrator), and it is used by the users to manage their team Actions (list/ add/ edit/ delete) by using the specified form. Also, visitors can search for actions with different the following criteria:

1. city sector(s)
2. date from-to
3. best practice (suggested actions by Administrator)
4. type of action (ex. health, tourism, culture, solidarity)

By editing the template of this component, located at:

components/com\_actions/views/action/tmpl/default.php

you can change the months(line 51) and other texts of the form to the desired language. Also you can set the link for the kiosk (line 173). Note that this file is also used when administrator wants to edit an action (see line 80).

File:

components/com\_actions/views/actions/tmpl/default.php

has the search form for actions. You can change the the months(line 19) and the texts language here.

#### Calendar stegi-place component (com\_stegihours - back end)



- .Calendar stegi-place component (com\_stegihours - back end)
- .Teams component (com\_teams - back end)
- .Articles module (mod\_articles - front end)
- .Open calls module (mod\_opencall - front end)
- .Actions module (mod\_actions - front end)
- .Teams module (mod\_teams - front end)
- .Slider module (mod\_slider - front end)
- .Tookits module (mod\_toolkits - front end)
- .Stegi-place module (mod\_stegi - front end)
