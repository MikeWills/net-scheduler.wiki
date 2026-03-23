SuperAdmins have full access to every feature in NCS Scheduler. This guide covers the admin-only pages and tasks.

## Admin Dashboard

The **Admin Dashboard** (Directors/Admin → Admin Dashboard) is your home base. It shows at-a-glance stats:

- **Active Net Controllers** — total controllers in the system
- **Active Nets** — total nets configured
- **Open Slots** — sessions in the next 8 weeks with no one assigned

Quick links take you to the relevant management pages.

### Schedule Management

- **Standing Assignments** — set default NCS for each net and day of week
- **Session Assignments** — assign NCS to specific sessions or confirm volunteers

### People & Access

- **Net Controllers** — add, edit, or deactivate controllers
- **Band Coordinators** — promote controllers and manage net assignments
- **Manage Users** — grant or revoke Admin/Coordinator roles
- **Send Invitation** — invite a net controller to create their account
- **Nets** — configure nets, schedules, and controller pools

### Maintenance

- **Regenerate Sessions** — generate missing sessions for all active nets (8 weeks ahead). Run this after adding a new net or modifying schedule rules.

---

## Managing Nets

**Directors/Admin → Manage Nets** lists all nets with their band, frequency, UTC time, schedule, coordinator, and active status.

### Creating a Net

1. Click **+ Add Net**.
2. Fill in the net name, band, frequency, and scheduled time (in UTC).
3. Set the schedule rules — which days of the week the net runs (in UTC).
4. Optionally set a season range if the net only runs part of the year.
5. Check **Active** to include it in session generation.
6. Save.

After creating a net, go to the Admin Dashboard and click **Regenerate Sessions** to create the initial sessions.

### Editing a Net

Click **Edit** next to any net to modify its properties. Changes to the schedule time or days will affect future session generation.

### Duplicating a Net

Click **Duplicate** to create a copy of an existing net. The new net will open in the editor with "Copy" appended to the name. Adjust the settings as needed and save.

---

## Standing Assignments

**Admin Dashboard → Standing Assignments** shows a grid of nets (columns) by days of the week (rows). Each cell shows who is assigned as the default NCS for that net on that day.

- Pick a controller from the dropdown and click **Save** to set the standing assignment.
- Choose **— Unassigned —** to clear a slot.
- Shaded cells indicate the net doesn't run on that day.

Standing assignments use **Eastern local** day of week. The system converts to UTC automatically when generating sessions.

> **Important:** Standing assignments determine who gets auto-assigned when sessions are generated. If you change a standing assignment, it applies to all future sessions that haven't been manually overridden.

---

## Band Coordinators

**Directors/Admin → Band Coordinators** manages who coordinates which nets.

### Promoting a Controller

1. Select a net controller from the **Promote to Band Coordinator** dropdown.
2. Click **Promote to Coordinator**.
3. The controller gains the BandCoordinator role and can now see the Band Coordinator menu.

### Assigning Nets

After promoting a coordinator, assign them nets:

1. Find the coordinator in the table.
2. Use the **Add Net** dropdown to assign a net.
3. Click **Add**.

The coordinator can only manage nets assigned to them (view assignments, manage sessions, see the iCal feed).

### Removing a Net

Click the **×** on any net badge to remove it from that coordinator's management.

---

## Manage Users

**Directors/Admin → Manage Users** shows all users with their roles.

### Roles

| Badge | Meaning |
|---|---|
| Admin | Full system access (SuperAdmin) |
| Coordinator | Band Coordinator — manages assignments for their nets |
| Net Controller | Standard NCS — can view schedule, volunteer, report unavailability |

### Granting/Revoking Admin

- Click **Grant Admin** to give a user full system access.
- Click **Revoke Admin** to remove admin access (you cannot revoke your own).

### Fixing Role Mismatches

If a warning banner appears saying a user has a Band Coordinator record but is missing the Identity role, click **Fix Role**. This typically happens when a controller is promoted before they create their account.

### Demoting a Coordinator

Click **Demote Coordinator** to remove the BandCoordinator role. Their net assignments will be ended.

---

## Sending Invitations

Invitations let you onboard new net controllers:

1. Create the net controller record first (via **Net Controllers → Add**).
2. Go to the controller's record and click **Send Invitation**.
3. The controller receives an email with a link to create their account.
4. When they accept, their account is automatically linked to their NetController record.

> The invitation link is single-use and expires. If it expires, send a new one.

---

## Net Controllers (Admin View)

As a SuperAdmin, the **Net Controllers** page gives you full edit access (Band Coordinators get read-only access).

### Adding a Controller

1. Click **+ Add Controller**.
2. Enter callsign, name, and email.
3. Save.
4. Optionally send an invitation so they can create their login.

### Importing Controllers

Use the **Import** feature to bulk-add controllers from a spreadsheet or CSV.

### Editing a Controller

Click **Edit** to update a controller's callsign, name, email, or active status. Deactivating a controller removes them from future assignment dropdowns but preserves their history.

---

## Session Generation

Sessions are automatically generated by a background service that runs on app startup and periodically thereafter. It creates sessions **8 weeks ahead** based on each net's schedule rules.

To manually trigger generation:

1. Go to the **Admin Dashboard**.
2. Click **Run Now** under Maintenance → Regenerate Sessions.

This is useful after:
- Adding a new net
- Changing a net's schedule rules
- If sessions appear to be missing

---

## Troubleshooting

### Sessions aren't appearing for a net
- Verify the net is **Active** (Manage Nets page).
- Verify the net has **schedule rules** configured (days of week).
- Run **Regenerate Sessions** from the Admin Dashboard.
- Check the server logs for errors.

### A controller can't log in
- Verify their account exists on the **Manage Users** page.
- If they haven't created an account yet, send them an invitation.
- If they forgot their password, they can use the **Forgot Password** link on the login page.

### Role mismatch warning
- Click **Fix Role** on the Manage Users page to sync the Identity role with the database record.

### iCal feed showing wrong URL
- Check that `App__BaseUrl` in the systemd service file includes the `https://` protocol prefix and the correct domain spelling.
- Run `sudo systemctl daemon-reload && sudo systemctl restart ncsscheduler.service` after changes.
