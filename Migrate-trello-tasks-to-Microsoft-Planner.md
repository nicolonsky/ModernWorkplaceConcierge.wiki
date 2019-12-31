The [Modern Workplace Concierge](https://mwconcierge.azurewebsites.net/) assists you with the migration from trello to [Office 365 Planner](https://tasks.office.com). 

## Migration instructions

1. Create a new planner
2. Export trello board as JSON
3. Run the import with the [Modern Workplace Concierge](https://mwconcierge.azurewebsites.net/)

![Import](https://github.com/nicolonsky/ModernWorkplaceConcierge/blob/dev/Doc/Planner/Planner.gif)

## Migrated data and conversion
The trello data is represented in Microsoft Planner with the following attributes:
* Lists in trello --> Planner buckets
* Task title
* Task description
* Task status [completed / open]
* Task DueDateTime
* Task Assigned user (Display name for the user in Office 365 needs to match!)
* Task attachments
* Task checklists
    * multiple checklists are merged in Planner because planner supports only one checklist per task 
    * (please note that the checklist order and status [checked / unchecked] is discarded because of Microsoft Graph ASP.NET SDK limitations)