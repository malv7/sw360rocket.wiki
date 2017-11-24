# Design decisions

There are two different views for the content:
- List view
- Detail view

Each list or detail view will be displayed on the left side. On the right side will be an information bar which holds information and possible actions for the active view.

## Lists
Lists hold partial overview information of each element. In the last column will be a checkbox for each list element which toggles it active for actions which will then be shown in the info bar.

On a list view there is always a ADD NEW button in the info bar.

If 1 element is selected the EDIT and DELETE action get active
If 2+ elements are selected only the DELETE Button is active

## Detail view
Detail views hold all the contend related data. Each detail view has its own (tab) sub navigation on top (below breadcrumb). In the info bar on the right will be a strict overview as well as EDIT and DELETE buttons.
