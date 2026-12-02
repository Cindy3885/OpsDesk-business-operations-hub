# OpsDesk — Business Operations & Workflow Management Hub

**Helping businesses find better ways to work.**

OpsDesk is a browser-based demonstration of a practical business operations hub. It shows how a small service business can bring customer and supplier contacts, incoming requests, task ownership, approvals, follow-ups and operational visibility into one organised workspace.

## Live demonstration

https://cindy3885.github.io/OpsDesk-business-operations-hub/
 
## The business problem

In many small businesses, work is scattered across WhatsApp messages, emails, spreadsheets, phone calls and verbal instructions. This makes it difficult to see:
- Which customer enquiries still need attention.
- Who is responsible for each action.
- Which tasks are overdue or blocked.
- Which decisions are waiting for approval.
- Whether promised customer follow-ups have happened.

OpsDesk demonstrates a simple central workspace for tracking those activities.

## What the demonstration includes

- **Dashboard:** open requests, active tasks, pending approvals, overdue follow-ups, recent activity and items needing attention.
- **Contacts:** customer and supplier contact records.
- **Enquiries & Requests:** capture requests, assign an owner, set priority, status and due date.
- **Tasks & Workflows:** assign tasks and track progress.
- **Approvals:** record pending, approved and rejected decisions.
- **Follow-ups & Activity:** schedule follow-ups and maintain a simple activity history.
- **Reports:** operational counts, completion overview and workload by owner.
- **Data handling:** browser storage, JSON export and import, and resettable sample data.

## Example workflow

1. A customer enquiry is recorded.
2. A team member is assigned responsibility.
3. A task is created to investigate or respond.
4. An approval is recorded if a quotation or purchase needs a decision.
5. A customer follow-up is scheduled.
6. The dashboard highlights overdue work and outstanding decisions.

## Technology

- HTML
- CSS
- Vanilla JavaScript
- Browser `localStorage` for persistence

The application is intentionally lightweight and can be hosted as a static GitHub Pages site.

## Important limitations

This is a portfolio demonstration, not a production multi-user business platform:
- Data is stored in the current browser on the current device.
- It does not synchronise between users or devices.
- There is no server, login, role-based security, email/SMS sending or cloud database.
- The sample records are fictional.
- Reports are operational summaries, not accounting or financial statements.

For a real deployment, the next stage would be a secure backend, authenticated users, permissions, shared database, audit controls and tested backup procedures.

## How to try it

1. Open the live demo.
2. Explore the dashboard and sample records.
3. Add a contact, request, task, approval or follow-up.
4. Change a task or request status and return to the dashboard to see the operational overview update.
5. Refresh the browser; records remain in that browser.
6. Use Reports to export a JSON backup before resetting the sample workspace.

## Project approach

This project was designed around a business problem rather than around technology for its own sake. The focus is on clear ownership, visibility, follow-through and a practical workflow that a small business team can understand.

**Concept, business workflow design and project direction:** Cindy Swigelaar  
**Development:** HTML, CSS and JavaScript, with AI-assisted development and testing.

© 2026 Cindy Swigelaar. All rights reserved.
