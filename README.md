# National Youth Conference — Production Dashboard

A lightweight, responsive production command center for the head of production. It tracks operations teams, project managers, sub-teams, tasks, status, priority, due dates, milestones, blockers, and overall completion.

## Use it

Open `index.html` in a modern browser. No build step, account, server, or external dependency is required. The dashboard starts with editable sample data so you can explore it immediately.

- **Add a task:** Use “Add task”; assign an operations team, sub-team, owner/project manager, priority, status, and due date.
- **Update work:** Click any task row to edit it.
- **Find work:** Search tasks and filter by team or status.
- **Track checkpoints:** Add milestones from the Key milestones panel.
- **See risks:** Blocked and overdue tasks appear in Needs attention.
- **Keep your data:** Changes are saved in this browser using local storage. Export/backup is not yet included; browser data is local to the device and browser profile.

## Customize

The sample operations teams, leads, tasks, and milestones live in the `defaults` object in `index.html`. Replace those sample records with your conference's actual roster and schedule before operational use. This starter is a single-user local dashboard; it does not sync data between team members or provide sign-in/permissions.
