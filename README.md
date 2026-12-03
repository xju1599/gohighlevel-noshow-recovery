# GoHighLevel no show recovery automation: why the trigger never fires, three builds you can copy, and when an AI layer earns its fee (CloseBot plans compared)

A working GoHighLevel no show recovery automation is three messages and one task for a human. Whether it runs at all depends on whether somebody sets the appointment status to No-show, because HighLevel's Appointment Status trigger fires when an appointment is scheduled or when its status changes. A start time passing does nothing.

Set the first message about ten minutes after the slot. Reception often marks a no-show a few minutes early, and a patient who walks in at 9:07 should not get a "we missed you" text at 9:05.

What follows is the trigger setup, three sequences written with HighLevel's exact action names, five ways the build fails without an error message, pacing by industry, sending windows, and the one job HighLevel's native actions handle badly: reading a reply like "can we do Thursday instead".

> Most businesses should build this with HighLevel's own actions and skip the extra subscription. The native build covers tagging, a one-time booking link, SMS, email, waits, a goal event and a task. Add a conversational AI layer only when a large share of your replies are free text that keyword rules cannot read. CloseBot is the option worth looking at for that job: it is a separate platform that connects to a HighLevel sub-account through OAuth and books into the connected calendar, with a free plan and no card required. 👉 [See CloseBot's Free, Business and Agency plans](https://app.closebot.com/a?fpr=li87)

## The trigger is a status change, not a clock

HighLevel will not work out on its own that somebody failed to turn up. Something has to set the status, and the method you choose decides how often the workflow misfires.

| Method | How it works | Main risk |
| --- | --- | --- |
| Manual | Staff open the appointment in the calendar, the Appointment List View or the contact record and set it to No-show | Staff forget, so nothing ever enrolls |
| Automated | A second workflow starts on Customer Booked Appointment, waits past the start time (say 30 minutes), checks the status is still Confirmed or New, then runs Update Appointment Status = No-show | Anyone staff forgot to mark Showed gets a "we missed you" text |
| Integrated | Practice management, EHR or field software knows who checked in and pushes the status through the API | Mapping errors, so test with one provider's column first |

HighLevel's own documentation states the rule plainly: an appointment time passing is not a No-show, the status change is.

Once you are inside the trigger, the filters do most of the work. You can scope by In Calendar or In Calendar Group, by Event Type (Any, Normal, Recurring), by Tag, and by Modified By, which accepts API, Customer, User or Workflow. Modified By is the one that catches people out. Set it to User and a status change pushed by an integration will enroll nobody, and the workflow history will look perfectly healthy while it sits there doing nothing.

Two more settings worth knowing before you build anything:

- **Cancelled and No-show are separate statuses.** Tick both and your recovery copy reaches people who cancelled on purpose, which is rarely the message you wrote. Build a separate cancellation follow-up if you want one.
- **A reschedule counts as a new appointment.** The contact re-enters the reminder workflow from the top, so the no-show flow needs a goal event or an If/Else exit, or the contact gets recovery messages and confirmation reminders at the same time.

Enrollment also has a guest dimension: the trigger runs once for the primary contact and once for each guest, and each run is independent. If guests are not getting texts, check whether enrollment is set to Contact only rather than Contact and Guests.

## Three builds you can copy, action names included

The action names below are HighLevel's own labels. If a label in your account differs, your account wins.

### Build 1: SMS with a one-time link, email the next day

1. Trigger: **Appointment Status**, filtered to No-show, scoped to one calendar.
2. **Add Contact Tag** `no-show`, which also gives you reporting and a way to exclude these contacts from reminder flows.
3. **Generate One Time Booking Link** for the same calendar.
4. **Send SMS** with the link inserted from the custom value picker.
5. **Wait** one day.
6. **Send Email** with the same link.
7. **Goal Event**: Appointment Status for the new booking, for example Confirmed, set to End this workflow.

Step 7 is where this build lives or dies. Point the goal at No-show and it matches the moment the workflow starts, so the whole thing ends before the SMS goes out.

A sample first message: "Hi {{contact.first_name}}, we missed you today. Here's a link to pick a new time that works: [one-time link]". Drop the first-name merge field if your contacts do not reliably have one, or you will send "Hi ,".

### Build 2: text, email, then a person

1. Same trigger and calendar scope.
2. **Wait** a short interval.
3. **Send SMS**.
4. **Wait** a longer interval, typically overnight.
5. **Send Email**.
6. A task assigned to a named team member to make the call.

HighLevel does not pick the delays for you. Use a short wait before the text and a longer one before the email, then hand the task to somebody who will actually dial. The task is its own action, so it lands in a person's list instead of going out as one more automated message.

### Build 3: two days, then branch

1. **Add Contact Tag** `no-show`.
2. **Send SMS**: "We missed you."
3. **Send Email**.
4. **Wait** two days.
5. **If/Else**: still not rebooked?
6. Create a task for a personal follow-up.
7. **Internal Notification** to the team that the slot is still empty.

| Build | Sequence | Wait timing | Fits |
| --- | --- | --- | --- |
| 1 | Tag, one-time link, SMS, email, goal | 1 day between SMS and email | High-volume, low-ticket bookings where a link does the work |
| 2 | SMS, email, human task | Short then long | Consultations and anything with a person on the other end |
| 3 | Tag, SMS, email, branch, task, alert | 2 days before the branch | Teams that want the automation to stop and ask for help |

Build the recovery as its own workflow, separate from the reminder ladder. Reminders run before the appointment and recovery starts after a status change, and keeping them apart means you can test and fix one without unpicking the other.

If you would rather not build it yourself, written quotes for a single-location build typically land between **$500 and $4,000**, with reminder-plus-recovery combinations usually sitting at the lower end of that range.

## If replies are the bottleneck: CloseBot's plans

Sending the messages is the easy half. The replies are where a simple build starts to strain. Keyword matching on YES or CONFIRM handles most responses perfectly well, and that is enough for a dental practice or a gym. A conversational layer starts to pay when a meaningful share of replies read like "can we do Thursday instead" or "I'm away until the 14th", which a keyword rule cannot interpret.

CloseBot is a separate platform with its own billing, not a HighLevel feature. It connects to a sub-account through OAuth, runs text conversations (not voice), and books into the connected calendar. The plans page shows three tiers.

| Plan | What you get | Price and message costs | Who it fits | Entry |
| --- | --- | --- | --- | --- |
| Free | Build a custom agent with no fee and no commitment | No platform fee. You still pay your own AI provider tokens | One-person businesses testing whether an agent books anyone | [Start on the Free plan](https://app.closebot.com/a?fpr=li87) |
| Business | 500 messages included on any paid business plan, a ceiling you can raise monthly for better bulk rates, and wallet-based overage protection | Message costs sit inside the plan price. Go over the ceiling and overage is billed at 2x the per-message rate from your wallet | A business running its own agent at low to medium volume | [Check the Business plan](https://app.closebot.com/a?fpr=li87) |
| Agency | White label client portal, re-billing of costs, and the plans page lists up to 100k AI replies | **$0.012 per message**, re-billable to clients. 7-day agency trial | Agencies reselling AI booking as a service | [Compare the Agency plan](https://app.closebot.com/a?fpr=li87) |

Two things the table does not capture. Business pricing scales with the message ceiling you choose, so there is no single monthly figure to quote, only the allowance and the overage rule. And CloseBot V2 requires your own Anthropic or OpenAI API keys, so token costs sit outside every plan on that page. Budget for both before you compare it with anything else.

Where this fits the no-show problem: an agent that can read a free-text reschedule request and put the person into a new slot closes the loop that a one-time booking link leaves open. It does not replace the trigger, the tag or the goal event. Those still have to be right.

## Five ways the workflow fails without an error

**1. The goal event is set to No-show.** It matches immediately and ends the workflow on the first step. Point it at the status of the new booking, usually Confirmed, and tick End this workflow.

**2. Nobody marks the appointment.** This is the most common reason a no-show workflow "does nothing". The workflow history is empty because the trigger never fired. Put marking on the front-desk routine, or add a 15-minute-after task reminder, before you blame the copy.

**3. Update Appointment Status runs from the wrong trigger.** If that action runs in a workflow that was not started by an appointment event, it updates the contact's most recent appointment, which may not be the one you meant. Start the marker workflow from an appointment trigger.

**4. The reschedule link is blank.** `{{appointment.reschedule_link}}` and `{{appointment.cancellation_link}}` only populate when the workflow is started by an appointment trigger, and a test send carries no appointment data, so it always looks empty in testing. Test with a real booking. If you want people to choose their own time, use the calendar's permanent booking link instead.

Related: three kinds of link, three different behaviours. A one-time booking link expires after it is used. A permanent calendar booking link can be reused indefinitely. The appointment merge fields only exist inside appointment-triggered workflows.

**5. Stop on Response counts a voicemail.** If the workflow contains a Call action, a call that hits voicemail is treated as a response and the workflow stops. Keep call actions out of the recovery flow, or shorten the timeout.

Smaller things that cost people a week: a STOP reply sets a permanent DND, and workflow SMS skips DND contacts silently. Marking no-shows too early texts people sitting in the waiting room. Showed and No-show statuses are not pushed to Google, Outlook or iCloud calendars, so the event still looks normal there. And do not mark a no-show as Lost in your pipeline. Move the opportunity to a "No Show, Follow Up" stage instead, or you write off pipeline you could still save and destroy your recovery reporting.

## Pacing by business type

| Business type | Messages | Timing | Note |
| --- | --- | --- | --- |
| Dental, medical, med spa | 2 | Within an hour, then day 2 | Keep wording generic, no treatment or condition details |
| Sales consultation (solar, roofing, legal intake) | 3 plus a call | Within minutes, next morning, day 3 call task, day 7 final text | Highest recovery value per booking |
| Home service estimate | 2 plus a call | Within 15 minutes, next-day call | Offer two specific times in the text |
| Fitness class or trial session | 1 to 2 | Same day, day 3 | Send the class schedule, not the original slot |
| Real estate showing | 2 | Within 30 minutes, next day | Name the agent, offer a virtual viewing as the second option |
| Agency discovery call | 2 | Within 10 minutes, next-day email | Reschedule link plus one line on what the call covers |

## Sending windows, A2P and timezones

Marketing-flavoured texts belong between 8:00 and 21:00 local time. Use the Wait action's resume window so a no-show marked at 8pm sends at 9am rather than at 8:05pm.

For US numbers, A2P 10DLC brand and campaign registration is a prerequisite for SMS from local numbers. If registration is not done, nothing else in this article matters.

In Australia, ACMA quiet hours apply: no marketing texts before 9am or after 8pm, and none on public holidays. Early-morning appointments push the T-2h reminder into the previous evening, so check that offset rather than assuming it works.

Timezones are per sub-account, and a calendar can override that. If you serve several states, run one calendar per timezone instead of one calendar with a mixed client base.

## Four numbers that tell you whether it works

- **No-show rate**: No-show appointments divided by all appointments, measured per calendar.
- **Rebook rate**: contacts tagged `no-show` who have a new appointment within 7 days.
- **Time to rebook**: hours between the status change and the new appointment being created.
- **Human share**: the share of no-shows where the day-3 task was completed and the contact later booked.

Tag consistently so these are queryable: `appt-booked`, `appt-confirmed`, `appt-showed`, `no-show`, `no-show-recovered`.

On copy, the evidence is thinner than most vendors suggest. A randomized trial at Clalit Health Services in Israel, covering 161,587 SMS reminders, found no-show rates of 21.1% with generic wording and 14.2% with the best-performing wording. That is a real effect from message wording, measured before the appointment. There is no equivalent controlled study for post-no-show recovery sequences, so treat any percentage a vendor quotes for recovery as their own experience rather than a benchmark.

One more lever if you are near capacity: a small refundable deposit or a Text-2-Pay link reduces no-shows, and it also reduces total bookings. Test it on one calendar for a month before rolling it out.

## Which build to pick

- Texts only, low ticket, high volume: Build 1. The one-time link does the work and the goal event stops it.
- Higher ticket, a person available to call: Build 2, with the task assigned to a named human rather than a queue.
- Team wants an explicit decision point before anyone spends time: Build 3, with the two-day branch and the internal alert.
- Agencies and multi-location operators: one recovery workflow per calendar or calendar group, plus the tag set above, so the numbers mean something across accounts.
- Replies full of free text: add a conversational layer on top of a build that already works. 👉 [Compare Business and Agency message costs](https://app.closebot.com/a?fpr=li87)

Two things to settle before you publish anything. Confirm your A2P 10DLC registration is approved for the numbers you plan to send from, and name the person who marks no-shows every day. Without the second one, you have built a workflow that will never run.

👉 [Check CloseBot's plans and start on the free tier](https://app.closebot.com/a?fpr=li87)
