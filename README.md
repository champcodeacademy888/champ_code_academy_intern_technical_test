# Champ Code Academy Intern Technical Test

## Airtable + n8n Automation Challenge

### Objective

Champ Code Academy is looking for an intern who can help build simple automations using **Airtable** and **n8n**.

This test is designed to check whether you can:

1. Understand a simple business process
2. Set up Airtable tables properly
3. Build an n8n workflow
4. Use conditions, searches, updates, and record creation
5. Prevent duplicate automation actions
6. Explain your logic clearly

---

## Scenario

Champ Code Academy runs online coding lessons for students.

When a new student trial lesson is completed, the admin team marks the student as **Trial Done** in Airtable.

After that happens, the system should automatically create a follow-up task for the sales team.

Your task is to build a simple automation:

> When a student is marked as **Trial Done**, n8n should automatically create a post-trial follow-up task in Airtable.

---

## Tools Required

You should use:

- Airtable
- n8n

You may use either:

- n8n Cloud
- Self-hosted n8n
- Local n8n setup

---

## Part 1: Airtable Setup

Create an Airtable base with the following tables.

---

### Table 1: Students

Create a table called **Students** with the following fields:

| Field Name        | Field Type                       | Example                                                 |
| ----------------- | -------------------------------- | ------------------------------------------------------- |
| Student Name      | Single line text                 | Ethan Tan                                               |
| Parent Name       | Single line text                 | Mrs Tan                                                 |
| Parent Phone      | Phone number or single line text | +65 9123 4567                                           |
| Program Interest  | Single select                    | Roblox / Minecraft / Python                             |
| Trial Status      | Single select                    | Trial Arranged / Trial Done / Trial Missed / Won / Lost |
| Trial Date        | Date                             | 2026-05-15                                              |
| Follow Up Created | Checkbox                         | Checked / Unchecked                                     |

---

### Table 2: Follow Up Tasks

Create a table called **Follow Up Tasks** with the following fields:

| Field Name   | Field Type                       | Example                      |
| ------------ | -------------------------------- | ---------------------------- |
| Student      | Linked record to Students        | Ethan Tan                    |
| Parent Name  | Single line text                 | Mrs Tan                      |
| Parent Phone | Phone number or single line text | +65 9123 4567                |
| Task Type    | Single select                    | Post-Trial Follow Up         |
| Status       | Single select                    | Pending / Completed          |
| Due Date     | Date                             | 2026-05-16                   |
| Notes        | Long text                        | Follow up after trial lesson |

---

## Part 2: n8n Automation Requirement

Build an n8n workflow with the following logic.

### Workflow Logic

1. Trigger the workflow manually or using a Schedule Trigger.
2. Search Airtable for students where:
   - `Trial Status` is `Trial Done`
   - `Follow Up Created` is not checked
3. For each matching student:
   - Create a new record in the `Follow Up Tasks` table.
   - Link the task back to the student.
   - Copy over the parent name.
   - Copy over the parent phone number.
   - Set `Task Type` as `Post-Trial Follow Up`.
   - Set `Status` as `Pending`.
   - Set `Due Date` as 1 day after the trial date.
   - Add a short note, for example: `Follow up after trial lesson.`
4. After the follow-up task is created:
   - Update the original student record.
   - Check the `Follow Up Created` checkbox.

---

## Important Requirements

Your automation must meet these requirements:

| Requirement                                   | Expected Result                                              |
| --------------------------------------------- | ------------------------------------------------------------ |
| No duplicate follow-up task is created        | Running the workflow multiple times should not create duplicate tasks |
| Only Trial Done students are processed        | Trial Arranged, Trial Missed, Won, and Lost students should be ignored |
| Student record is updated after task creation | `Follow Up Created` should become checked                    |
| Workflow handles multiple students            | If 5 students match the condition, 5 follow-up tasks should be created |
| Workflow is easy to understand                | n8n nodes should be named clearly                            |
| Logic can be explained                        | You should be able to explain what each node does            |

---

## Bonus Requirements

These are optional. Completing them will improve your score.

---

### Bonus 1: Notification

After creating a follow-up task, send a notification message.

The message can be sent using any of the following:

- Slack
- Email
- Telegram
- WhatsApp
- Or simulated using a Set node in n8n

Example message:

```text
New post-trial follow-up created for Ethan Tan.
Parent: Mrs Tan
Phone: +65 9123 4567
```

---

### Bonus 2: Error Logging

Create a third Airtable table called **Automation Logs**.

| Field Name    | Field Type                      |
| ------------- | ------------------------------- |
| Workflow Name | Single line text                |
| Student Name  | Single line text                |
| Status        | Single select: Success / Failed |
| Error Message | Long text                       |
| Timestamp     | Date and time                   |

If something fails, log the error into this table.

---

### Bonus 3: Follow-Up Priority

Add this field to the **Students** table:

| Field Name        | Field Type                           |
| ----------------- | ------------------------------------ |
| Trial Performance | Single select: Good / Average / Poor |

Then add a `Priority` field to the **Follow Up Tasks** table.

Set priority using this logic:

| Trial Performance | Priority |
| ----------------- | -------- |
| Good              | High     |
| Average           | Medium   |
| Poor              | Low      |

---

## Test Cases You Must Show

Please prepare sample records and show that your workflow handles these cases correctly.

| Test Case                             | Example                      | Expected Result                |
| ------------------------------------- | ---------------------------- | ------------------------------ |
| Trial Done, no follow-up created      | Ethan, Trial Done, unchecked | Follow-up task is created      |
| Trial Done, follow-up already created | Sarah, Trial Done, checked   | No duplicate task is created   |
| Trial Arranged                        | Lucas, Trial Arranged        | Ignored                        |
| Trial Missed                          | Chloe, Trial Missed          | Ignored                        |
| Multiple Trial Done students          | 3 matching students          | 3 follow-up tasks are created  |
| Workflow run twice                    | Same records processed again | No duplicate tasks are created |

---

## Submission Requirements

Please submit the following:

1. Airtable base link or screenshots
2. n8n workflow export JSON
3. Short written explanation of your workflow logic
4. Screenshot or screen recording showing the automation working
5. Test cases showing that duplicates are prevented

---

## Notes for Candidate

We are not looking for a perfect enterprise-level system.

We mainly want to see whether you can:

- Understand the business logic
- Build a clean Airtable structure
- Create a working n8n workflow
- Avoid duplicate records
- Explain your thinking clearly

Please keep your workflow simple, readable, and easy to test.
