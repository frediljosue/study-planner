# Study Planner for Claude

A free planner that runs inside your own Claude account. It plans your homework around your classes, builds study sessions for finals, tracks applications, has a focus timer, and can pull in Canvas assignments through Google Calendar.

Made by Fredil Martinez, Miami Dade College. Works alongside [Transfer Planner](https://github.com/frediljosue/transfer-planner).

## What it does

- **Today:** what's next, today's plan, and a 7-day load bar showing planned study hours against the hours you actually have free.
- **Plan:** homework, study sessions and reminders. Each item gets a suggested start date and finish-by date, planned earliest deadline first inside your daily study budget.
- **Exams:** add a final and its study hours are spread over the 7 days before it.
- **Apps:** applications and scholarships with a deadline countdown, a status and a checklist.
- **Focus:** a 15, 25 or 50 minute timer. Finished sessions take time off that task's remaining hours.
- **Canvas sync, optional:** assignments show up on their own through Google Calendar.

## Set up your own copy, about 2 minutes

1. Download [`study-planner.html`](study-planner.html). On the file page, use the download button.
2. Start a new chat with Claude, attach the file, and paste this message:

```
Publish the attached study-planner.html as my own artifact titled "Study Planner". Read the whole file first. After publishing, declare these capabilities on it:
{"db":{"rules":[{"path":"tasks","read":"owner","write":"owner"},{"path":"prefs","read":"owner","write":"owner"},{"path":"blocks","read":"owner","write":"owner"},{"path":"apps","read":"owner","write":"owner"},{"path":"focus","read":"owner","write":"owner"}]},"user":{},"mcp":{"servers":[{"server":"Google Calendar","tools":["list_calendars","list_events"]}]}}
Then give me the link.
```

3. Open the link. In **Settings**, add your name, your last day of classes and how many hours you can study each day.
4. In the **Today** tab, add your classes under "Add a class or weekly block." Add gym, club meetings and work too, so the planner knows when you're busy.

Saving and Canvas sync need a Claude account that can publish artifacts with saved data. If yours can't, Claude will tell you during setup.

## Add it to your iPhone home screen

Open your planner link in Safari, sign in, tap **Share**, then **Add to Home Screen**.

## Canvas sync, optional

1. In Canvas, open **Calendar** and copy the **Calendar Feed** link at the bottom right.
2. On calendar.google.com, next to **Other calendars**, choose **+**, then **From URL**, and paste the link.
3. Connect Google Calendar in Claude under Settings, Connectors.
4. Open your planner and allow calendar access when it asks.

Keep your Canvas feed link private. Anyone who has it can see your assignments.

## Works with Transfer Planner

The two tools are separate, and each works on its own. Together they cover the whole transfer process:

- **[Transfer Planner](https://frediljosue.github.io/transfer-planner/)** is the detailed workspace for applications: universities, essays, documents, financial aid and scholarships. It runs in your browser with no account, which makes it a good fit for a laptop.
- **Study Planner** is the day-to-day view that lives on your phone: classes, homework, finals, and your most important application deadlines in the Apps tab.

A simple routine: keep the full details in Transfer Planner, and add each school's or scholarship's main deadline to Study Planner's Apps tab so it shows up in your daily plan.

## Update to a new version

Your planner keeps your data when it's updated. Download the newest `study-planner.html`, attach it in a chat with Claude, and say:

```
Republish the attached study-planner.html to my existing Study Planner artifact. Keep its capabilities and data. Read the whole file first.
```

## Privacy

Everything you add is saved to your own Claude account. Nobody else, including the person who shared this planner, can see your data.

## Good to know

- Suggested dates are estimates. Change your daily study hours in Settings until they match your real week.
- The planner doesn't submit anything or look up deadlines. Always confirm dates on each school's own site.
