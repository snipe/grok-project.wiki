## Basic Requirements

### User Story

Jennifer is a project manager at GoodWidgets, Inc. She wants a system that will help her team stay organized, and works with multiple third-party integrations so she has one, singular place to figure out what she and her team need to be working on. She would also love it if she could keep her personal to-dos there as well, as Jennifer is pretty overwhelmed, but she doesn't want the rest of her company to see those, maybe just her spouse, Tamesha. 

Jennifer is also concerned about data portability, so she should be able to export her data at any time.

### Signup
- Multi-tenant
- User+Org signs up and is sent to subdomain page
- Users can belong to multiple orgs
- User can link github repos
- User can one-click create a project from a repo
- User can create projects
    - User can link one or more repos to a project, and projects can cross over to multiple repos

### Features
- Features contain tasks and are a sub-classification within a project

### Teams
- Invite users to teams
- Users can belong to multiple teams
- Teams get assigned to features

### Task/Ticket List
- Tasks can be private or public
- Slack command to add/delete/complete to-do list
- Slack command to add/delete/assign/defer/complete to-do list item
    - If the task item is was assigned by someone else, an email/slack PM/notification should be dispatched to assigner
- Can assign a to-do to a teammate
- To-Do backlog (all unassigned created by GH, helpdesk, etc)

### Roadmap
- Can be public or private
- Roadmaps apply to projects, not to features
- An organization can have display more than one roadmap at a time for an overview of everything the company is working on
