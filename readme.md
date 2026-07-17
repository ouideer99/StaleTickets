# Stale Tickets
Stale Tickets - standalone desktop app.

Finds the Jira tickets assigned to you that have gone quiet (no new comment
for a while) and surfaces them so nothing slips. Lives in the system tray
with a badge count, pops a notification when something new goes quiet, and
lets you mute or copy individual tickets.

Everyone sets their own filter in Settings, so it fits any queue, not just
one person's. Staleness is judged on the last comment, not on field edits.

  Tray icon        : shows the stale count. Click to open the window.
  Settings         : choose which tickets to watch and when they count as stale.
  Logout           : clear saved credentials and sign in as someone else.
  Refresh          : re-query Jira now. Replied tickets drop off the list.
  Mute (on card)   : hide one ticket until the next working morning.
  Copy (on card)   : copy the ticket number to the clipboard.

---------------------------------------------------------------------------------------------------


Hey all, 
As sometimes I have a lot of tickets from different topics and projects assigned to me, I built a little Windows app called Stale Tickets and thought some of you might find it useful.
 
It does one thing: it finds the Jira tickets assigned to you that haven't had a reply in a while (1+ days by default) and keeps them in front of you, notifies you with a pop-up, so nothing quietly rots at the bottom of your queue. I found it easier this way to clear up all my tickets and keep my SLA up.
 
What it does:
Sits in your system tray with a badge showing how many tickets are stale
Nudges you when a new one goes quiet
Lets you open, copy, or mute individual tickets
Rewards you with a toast every time you clear one (the toasts also get tastier as the numbers raises)
Who can use it:
Anyone with a Jira account, not tied to any one team
On first launch you enter your Jira site, email, and an API token
You set your own filter for which tickets it watches
Before you run it:
Because I built this myself and it isn't code-signed, Windows Defender / SmartScreen will probably warn you the first time with a blue "Windows protected your PC" screen
That's expected for a self-made app, not a sign anything's wrong
Just click "More info" then "Run anyway" and you're good. It only asks once
Get it here: https://github.com/ouideer99/StaleTickets/releases/download/1.0.0/StaleTickets.exe
Happy to help anyone get set up, drop a comment or ping me. And if you've got ideas for it, I'm all ears.
