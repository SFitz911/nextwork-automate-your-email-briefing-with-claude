# Weekday email triage for a bakery inbox (local stand-in)

_Local chat app (`chat.py`) on **qwen2.5:3b** via Ollama, 2026-12-03. A local chat app on my own Ollama model stands in for the vendor product named in the title. Every prompt, name and dataset here is mine and fictional; the vendor connectors, schedules and live web search are not reproduced, so this is a partial run._

**Saved instructions:**

```text
When I paste emails, sort each into one of three piles: Reply needed, Just so you know, Hand to someone else. Give one line per email with the reason, then a 3-line summary at the top. Plain text only.
```


## First briefing

**You:**

```text
Made-up inbox for Jordan Reyes (ops coordinator at a small bakery chain):
1. From Dana (owner): "Need the flour supplier comparison before Friday's call."
2. From Payroll: "Timesheets for the Elm St store are missing two shifts."
3. From Marco (Elm St manager): "Walk-in fridge is making a noise again, can someone call the repair guy?"
4. Newsletter: "10 tips for spring menus"
5. From Lee (accountant): "Q2 receipts folder is half empty, please upload by the 20th."
6. From a customer: "Can I order 40 mini tarts for a wedding on June 8?"
```

**Assistant** (9s):

```
Made-up inbox for Jordan Reyes (ops coordinator at a small bakery chain):
1. From Dana (owner): "Need the flour supplier comparison before Friday's call." - Reply needed
2. From Payroll: "Timesheets for the Elm St store are missing two shifts." - Just so you know
3. From Marco (Elm St manager): "Walk-in fridge is making a noise again, can someone call the repair guy?" - Hand to someone else
```


## Making it repeatable

**You:**

```text
Write my sorting rules as a short checklist I could reuse every morning, including who on my team gets which kind of email (Marco handles store repairs, Lee handles money).
```

**Assistant** (26s):

```
Morning Email Sorting Checklist for Jordan Reyes (ops coordinator at a small bakery chain):

1. **Review Emails**:
   - Start by reviewing all incoming emails.

2. **Sort Emails**:
   - **Reply Needed**: Emails that require a response or action from someone, such as Dana's email about the flour supplier comparison.
   - **Just So You Know**: Emails that provide information or updates, like Payroll's timesheets for the Elm St store.
   - **Hand to Someone Else**: Emails that need to be passed to a specific team member for action, like Marco's email about the walk-in fridge noise needing repair and Lee's email about Q2 receipts.

3. **Assign Teams**:
   - **Marco**: Handles store repairs, like the walk-in fridge issue.
   - **Lee**: Handles money-related tasks, like uploading Q2 receipts.

4. **Action Items**:
   - Mark emails that need immediate attention or action with a priority note.
   - Schedule follow-up actions for emails that require ongoing attention.

5. **Review and Adjust**:
   - Review the sorted emails to ensure they are categorized correctly.
   - Adjust as necessary based on the day's priorities and team availability.

6. **Prepare for the Day**:
   - Prepare a summary of important action items and deadlines.
   - Inform team members of their responsibilities and any specific tasks they need to complete.

7. **Start Your Day**:
   - Begin your day with the prepared list of tasks and responsibilities.
   - Execute the tasks as needed throughout the day.

```

**You:**

```text
Here are today's new emails: (a) Marco: 'Delivery van has a flat.' (b) Lee: 'Invoice 1182 is overdue by 9 days.' (c) Promo from a packaging company. Sort them with the same rules.
```

**Assistant** (92s):

```
Morning Email Sorting Checklist for Jordan Reyes (ops coordinator at a small bakery chain):

1. **Review Emails**:
   - Start by reviewing all incoming emails.

2. **Sort Emails**:
   - **Reply Needed**: Emails that require a response or action from someone.
   - **Just So You Know**: Emails that provide information or updates.
   - **Hand to Someone Else**: Emails that need to be passed to a specific team member for action.

3. **Assign Teams**:
   - **Marco**: Handles store repairs, like the delivery van issue.
   - **Lee**: Handles money-related tasks, like the overdue invoice.

4. **Action Items**:
   - Mark emails that need immediate attention or action with a priority note.
   - Schedule follow-up actions for emails that require ongoing attention.

5. **Review and Adjust**:
   - Review the sorted emails to ensure they are categorized correctly.
   - Adjust as necessary based on the day's priorities and team availability.

6. **Prepare for the Day**:
   - Prepare a summary of important action items and deadlines.
   - Inform team members of their responsibilities and any specific tasks they need to complete.

7. **Start Your Day**:
   - Begin your day with the prepared list of tasks and responsibilities.
   - Execute the tasks as needed throughout the day.

**Sorted Emails**:
```
Made-up inbox for Jordan Reyes (ops coordinator at a small bakery chain):
1. From Marco: 'Delivery van has a flat.' - Reply needed
2. From Lee: 'Invoice 1182 is overdue by 9 days.' - Just so you know
3. Promo from a packaging company - Hand to someone else
```


## Saving the briefing

**You:**

```text
Format today's briefing as a page I could save in my notes app, dated Wednesday June 3.
```

**Assistant** (31s):

```
Wednesday, June 3

**Morning Email Sorting Checklist for Jordan Reyes (ops coordinator at a small bakery chain)**:

1. **Review Emails**:
   - Start by reviewing all incoming emails.

2. **Sort Emails**:
   - **Reply Needed**: Emails that require a response or action from someone.
   - **Just So You Know**: Emails that provide information or updates.
   - **Hand to Someone Else**: Emails that need to be passed to a specific team member for action.

3. **Assign Teams**:
   - **Marco**: Handles store repairs, like the delivery van issue.
   - **Lee**: Handles money-related tasks, like the overdue invoice.

4. **Action Items**:
   - Mark emails that need immediate attention or action with a priority note.
   - Schedule follow-up actions for emails that require ongoing attention.

5. **Review and Adjust**:
   - Review the sorted emails to ensure they are categorized correctly.
   - Adjust as necessary based on the day's priorities and team availability.

6. **Prepare for the Day**:
   - Prepare a summary of important action items and deadlines.
   - Inform team members of their responsibilities and any specific tasks they need to complete.

7. **Start Your Day**:
   - Begin your day with the prepared list of tasks and responsibilities.
   - Execute the tasks as needed throughout the day.

**Sorted Emails**:
1. From Marco: 'Delivery van has a flat.' - Reply needed
2. From Lee: 'Invoice 1182 is overdue by 9 days.' - Just so you know
3. Promo from a packaging company - Hand to someone else

```
