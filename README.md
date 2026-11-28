# Maven API integration and MCP server: connect Maven to ChatGPT, Claude and any AI agent

**Maven API integration and MCP server by Cotlet.dev: yes, Claude, ChatGPT and other AI agents can work in your Maven account.** Maven has no official MCP server and no ChatGPT or Claude app, and no public REST API; its help center describes only outgoing webhooks set in the course, with Zapier Catch Hook recommended (checked 27 Nov 2026). Cotlet.dev connects your own signed-in Maven account to any AI agent, so you ask in plain words and the AI helps you review applications to a cohort, write to the waitlist and drop-offs, put students in a sheet, find at-risk students after a session and check discount codes.

## What you can ask

> List the people who applied to my next cohort and have not been accepted or declined, with the date and their answers. Draft an accept or decline note for each. Send nothing yet.

> Write a short email to the people on my waitlist and to those who dropped off at the payment step, and show me the group sizes before I send.

> Put every student of my cohorts into a sheet with enrollment stage, date and amount paid, so I can see who is still unpaid or incomplete.

> From the last Zoom session report, list who missed two sessions in a row and who was most active in chat, and draft a check-in message for the at-risk ones.

> Which newly enrolled students have not completed their profile or opened the student portal yet? Draft a welcome nudge for each.

## What instructors who run cohort courses, workshops and Lightning Lessons on Maven ask their AI to do in Maven

From instructors who run cohort courses, workshops and Lightning Lessons on Maven' posts on Reddit, forums, review sites and the Maven help center (checked 27 Nov 2026).

| Job | Ask your AI | Make it repeat |
|---|---|---|
| Applications waiting for review | "List the people who applied to my next cohort and have not been accepted or declined, with the date and their answers. Draft an accept or decline note for each. Send nothing yet." | When you ask |
| Email the waitlist and drop-offs | "Write a short email to the people on my waitlist and to those who dropped off at the payment step, and show me the group sizes before I send." | When you ask |
| Student list into a sheet | "Put every student of my cohorts into a sheet with enrollment stage, date and amount paid, so I can see who is still unpaid or incomplete." | Your own endpoint, called from a sheet or n8n |
| Attendance and at-risk students after each session | "From the last Zoom session report, list who missed two sessions in a row and who was most active in chat, and draft a check-in message for the at-risk ones." | Weekly |
| Welcome checklist for new students | "Which newly enrolled students have not completed their profile or opened the student portal yet? Draft a welcome nudge for each." | Daily |
| Check my earnings and payouts | "Show this cohort's paid enrollments, Maven's 10 percent fee and what Stripe has paid out so far, per cohort." | When you ask |
| Discount codes and payment plans | "List my active discount codes, how many students used each, and which cohort price needs a payment plan coupon." | When you ask |
| Post the session recording and announcement | "After each live session, check that the recording is posted for students and write the announcement for the Announcements channel with the next session link." | Weekly |

Your AI asks you before it sends, books, replies or changes anything. Payments stay in your hands.

## Maven API

Maven has no public REST API we could find; its help center describes outgoing webhooks you set in the course settings, for events such as waitlist joins, applications and payments (checked 27 Nov 2026). With Cotlet.dev you build your own Maven API: show your AI agent a job once in your signed-in Maven account, save it as an endpoint and call it from n8n, Make, Zapier or your own code. How it works: https://cotlet.dev/integrations/api/maven

Endpoints you can build in a few minutes (none of them exists until you build it):

- `maven-students`: Students with the enrollment stage and the amount paid
- `maven-applications`: Applications not yet accepted or declined
- `maven-at-risk`: Students who missed two sessions in a row
- `student-emails`: Send an email to a group of students after your OK

Call one with your Cotlet API key: `POST https://cotlet.dev/api/v1/custom/maven-students`. One call runs up to 90 seconds, writes wait for your OK, payments are blocked.

## Connect in 2 minutes

Get your API key at https://cotlet.dev/app and export it as `COTLET_API_KEY`.

### Claude Code

```bash
claude mcp add --transport http cotlet https://cotlet.dev/mcp/v1 --header "Authorization: Bearer $COTLET_API_KEY"
```

### ChatGPT

Settings → Apps → add connector URL `https://cotlet.dev/mcp/v1`, then sign in with Cotlet.dev. No API key needed.

### Cursor

Copy `.cursor/mcp.json` from this repo into your project:

```json
{
  "mcpServers": {
    "cotlet": {
      "url": "https://cotlet.dev/mcp/v1",
      "headers": {
        "Authorization": "Bearer ${COTLET_API_KEY}"
      }
    }
  }
}
```

## Run it locally (stdio)

This repo is a real MCP server. It speaks MCP over stdio, lists its Maven tools without any key, and forwards every tool call to the hosted Cotlet.dev server. The hosted URL above stays the recommended way. Use this when your client only starts local servers.

```json
{"mcpServers":{"maven":{"command":"uvx","args":["maven-cotlet-mcp"],"env":{"COTLET_API_KEY":"your-key"}}}}
```

Or with Docker:

```bash
docker build -t maven-mcp .
docker run -i --rm -e COTLET_API_KEY maven-mcp
```

Tools: `maven_guide`, `maven_status`, `maven_open`, `maven_read`, `maven_click`, `maven_type`, `maven_close`. Without `COTLET_API_KEY` a tool call answers: "Set COTLET_API_KEY. Get a key at https://cotlet.dev/app".

## Command line

Python 3.10+, nothing else to install. From PyPI:

```bash
pip install maven-cotlet-mcp        # or run it once: uvx maven-cotlet-mcp connect
maven-cotlet-mcp connect
```

Or straight from this repo:

```bash
export COTLET_API_KEY="your-key"
python3 maven_agent.py connect   # ready config for Claude Code, Cursor, ChatGPT
python3 maven_agent.py status    # is Maven ready in your Cotlet.dev account
python3 maven_agent.py guide     # Maven screens and sign-in link
python3 maven_agent.py read      # open Maven, read the page, close the browser
python3 maven_agent.py tools     # list Cotlet.dev tools
python3 maven_agent.py serve     # start the stdio MCP server (same as no argument)
```

## What you can ask your AI to do in Maven

These are real jobs Maven users asked about. Cotlet lets ChatGPT, Claude or any MCP client do them in your own signed-in Maven account.

### Applications and waitlist

#### How can ChatGPT or Claude help me review the applications waiting for my next Maven cohort?

Yes. With Cotlet, ChatGPT or Claude opens the Applications tab of your Maven course, lists people not yet accepted or declined with their answers and date, and drafts an accept or decline note for each. Nothing is sent until you say yes.

Ask your agent: "List the people who applied to my next Maven cohort and have not been accepted or declined, with their answers. Draft a note for each. Send nothing."

As an API endpoint: Yes. Save the application list as an endpoint in Cotlet and call it every morning from n8n, Make or Zapier to get new applications by email.

#### How can ChatGPT or Claude help me email my Maven waitlist and the people who dropped off at payment?

Yes. With Cotlet, your agent reads the Students tab of your Maven course, counts the waitlisted and dropped-off students and drafts one short email for each group in Emails. Nothing is sent until you say yes.

Ask your agent: "Show me how many people are on my Maven waitlist and how many dropped off at payment, then draft a short email for each group. Do not send."

### Students and sessions

#### How can ChatGPT or Claude put every Maven student into a sheet with enrollment stage and amount paid?

Yes. Maven's Students tab lets you export student lists by status. With Cotlet, your agent reads the Students tab for all your cohorts and gives you one sheet with stage, date and amount paid, so unpaid or incomplete students stand out.

Ask your agent: "Put every student of all my Maven cohorts into one sheet with enrollment stage, date and amount paid, and mark who is unpaid or incomplete."

As an API endpoint: Yes. Save the student read as an endpoint in Cotlet and call it every week from n8n, Make or Zapier to refresh a Google Sheet.

#### How can ChatGPT or Claude find at-risk students in Maven after each session and draft a check-in?

Partly. Maven points you to the Zoom attendance report and chat log for this. With Cotlet, your agent downloads them from Zoom, lists who missed two sessions in a row and who chatted most, and drafts a check-in for each at-risk student. Nothing is sent until you say yes.

Ask your agent: "From the last Zoom session report, list who missed two sessions in a row and who was most active in chat, and draft a check-in for the at-risk ones."

As an API endpoint: Yes. Save the attendance check as an endpoint in Cotlet and call it every week after your session from n8n, Make or Zapier.

#### How can ChatGPT or Claude find new Maven students who have not finished their profile or opened the student portal?

Yes. With Cotlet, your agent reads the Students tab of your Maven course, lists newly enrolled students who have not completed their profile or opened the portal and drafts a short welcome nudge for each. Nothing is sent until you say yes.

Ask your agent: "List my newly enrolled Maven students who have not completed their profile or opened the student portal, and draft a welcome nudge for each."

As an API endpoint: Yes. Save the new-student check as an endpoint in Cotlet and call it every day from n8n, Make or Zapier.

#### How can ChatGPT or Claude post my Maven session recording and write the announcement after each live session?

Partly. With Cotlet, your agent opens Events in your Maven course, checks that the recording is posted for students and drafts the announcement with the next session link for the Announcements channel. Nothing is posted until you say yes.

Ask your agent: "Check that the recording of my last Maven session is posted and write the announcement with the next session link. Do not post it yet."

As an API endpoint: Yes. Save the recording check as an endpoint in Cotlet and call it after each session from n8n, Make or Zapier.

### Earnings and discount codes

#### How can ChatGPT or Claude check my Maven earnings and payouts for each cohort?

Yes. With Cotlet, your agent reads the Earnings page in your signed-in Maven account, which needs a School Admin role, and shows each cohort's paid enrollments, Maven's fee and what Stripe has paid out so far. It only reads and never pays anything.

Ask your agent: "Show this cohort's paid enrollments, Maven's 10 percent fee and what Stripe has paid out so far, per cohort."

As an API endpoint: Yes. Save the earnings read as an endpoint in Cotlet and call it on the first of each month from n8n, Make or a script.

#### How can ChatGPT or Claude review my Maven discount codes and payment plans?

Yes. With Cotlet, your agent opens Discount codes in your Maven course settings, lists the active codes with how many students used each and shows which cohort price may need a payment plan coupon. Nothing changes until you say yes.

Ask your agent: "List my active Maven discount codes, how many students used each, and which cohort price needs a payment plan coupon."

## Questions from Maven users

**Does Maven have an API?**

Maven has no public REST API we could find; its help center describes outgoing webhooks you set in the course settings, for events such as waitlist joins, applications and payments (checked 27 Nov 2026). With Cotlet.dev you build your own Maven API on your signed-in account and call it from n8n, Make or your own code: https://cotlet.dev/integrations/api/maven

**How do I connect Maven to ChatGPT?**

Add Cotlet.dev as an app in ChatGPT (Settings → Apps, connector URL `https://cotlet.dev/mcp/v1`), sign in to Maven once in your Cotlet.dev Cloud Browser, and ask ChatGPT in plain words. No code and no Maven API key.

**Is there a way to use Claude with Maven?**

Yes. In Claude Code run the one-line `claude mcp add` command above; in the Claude app add `https://cotlet.dev/mcp/v1` as a custom connector. Claude then works in your own Maven account.

**Is there a Maven MCP server?**

Maven has no official MCP server for your account. Cotlet.dev is a hosted MCP server that works in your own Maven account for you, with Claude, ChatGPT, Cursor, Codex, n8n, Make and Zapier.

**Does Maven have an API or MCP server I can use for my course?**

Maven has no official MCP server and no public REST API we could find. Its help center describes outgoing webhooks set in the course (checked 27 Nov 2026). Cotlet.dev works in your Maven instructor account in a browser, with no key.

**Can ChatGPT or Claude help me run a Maven cohort?**

It can read your Students tab, applications and session reports and draft emails and follow-ups. Anything that sends or changes data waits for your approval.

## Find it on

- [Maven on Cotlet.dev](https://cotlet.dev/integrations/mcp/maven?utm_source=github&utm_medium=readme&utm_campaign=maven&utm_content=find)
- [PyPI package maven-cotlet-mcp](https://pypi.org/project/maven-cotlet-mcp/)
- [Odel](https://odel.app/modules/cotlet/maven)
- [mcpbeat](https://mcpbeat.com/mcp-servers/cotlet/maven/)

## Also works with

- [Mangomint MCP](https://github.com/cotlet-connect/mangomint-mcp)
- [Wanderlog MCP](https://github.com/cotlet-connect/wanderlog-mcp)
- [SmugMug MCP](https://github.com/cotlet-connect/smugmug-mcp)
- [Garmin Connect MCP](https://github.com/cotlet-connect/garmin-mcp)
- [Housecall Pro MCP](https://github.com/cotlet-connect/housecall-pro-mcp)
- [Medium MCP](https://github.com/cotlet-connect/medium-mcp)
- [Crexi MCP](https://github.com/cotlet-connect/crexi-mcp)
- [DistroKid MCP](https://github.com/cotlet-connect/distrokid-mcp)
- [LinkedIn MCP](https://github.com/cotlet-connect/linkedin-mcp)
- [EstimateOne MCP](https://github.com/cotlet-connect/estimateone-mcp)
- [Google Search Console MCP](https://github.com/cotlet-connect/google-search-console-mcp)
- [Lichess MCP](https://github.com/cotlet-connect/lichess-mcp)
- [Strava MCP](https://github.com/cotlet-connect/strava-mcp)
- [StreamElements MCP](https://github.com/cotlet-connect/streamelements-mcp)
- [Meetup MCP](https://github.com/cotlet-connect/meetup-mcp)
- [AccuRanker MCP](https://github.com/cotlet-connect/accuranker-mcp)
- [GetYourGuide MCP](https://github.com/cotlet-connect/getyourguide-mcp)
- [Idealista MCP](https://github.com/cotlet-connect/idealista-mcp)
- [Riverside MCP](https://github.com/cotlet-connect/riverside-mcp)
- [Udemy MCP](https://github.com/cotlet-connect/udemy-mcp)
- [Faire MCP](https://github.com/cotlet-connect/faire-mcp)
- [Teachable MCP](https://github.com/cotlet-connect/teachable-mcp)
- [Vagaro MCP](https://github.com/cotlet-connect/vagaro-mcp)
- [Buildertrend MCP](https://github.com/cotlet-connect/buildertrend-mcp)
- [Zoopla MCP](https://github.com/cotlet-connect/zoopla-mcp)
- [Dribbble MCP](https://github.com/cotlet-connect/dribbble-mcp)
- [Hostelworld MCP](https://github.com/cotlet-connect/hostelworld-mcp)
- [Mashvisor MCP](https://github.com/cotlet-connect/mashvisor-mcp)
- [Rent Manager MCP](https://github.com/cotlet-connect/rent-manager-mcp)
- [ThriveCart MCP](https://github.com/cotlet-connect/thrivecart-mcp)
- [Fresha MCP](https://github.com/cotlet-connect/fresha-mcp)
- [Booksy MCP](https://github.com/cotlet-connect/booksy-mcp)
- [BookingKoala MCP](https://github.com/cotlet-connect/bookingkoala-mcp)
- [Milanote MCP](https://github.com/cotlet-connect/milanote-mcp)
- [Partiful MCP](https://github.com/cotlet-connect/partiful-mcp)
- [Contractor Foreman MCP](https://github.com/cotlet-connect/contractor-foreman-mcp)
- [Pixieset MCP](https://github.com/cotlet-connect/pixieset-mcp)
- [GlossGenius MCP](https://github.com/cotlet-connect/glossgenius-mcp)
- [ZenMaid MCP](https://github.com/cotlet-connect/zenmaid-mcp)
- [AroFlo MCP](https://github.com/cotlet-connect/aroflo-mcp)
- [Simpro MCP](https://github.com/cotlet-connect/simpro-mcp)
- [Workiz MCP](https://github.com/cotlet-connect/workiz-mcp)
- [Kickserv MCP](https://github.com/cotlet-connect/kickserv-mcp)
- [Service Autopilot MCP](https://github.com/cotlet-connect/service-autopilot-mcp)
- [Mindbody MCP](https://github.com/cotlet-connect/mindbody-mcp)
- [DaySmart MCP](https://github.com/cotlet-connect/daysmart-mcp)
- [Acuity Scheduling MCP](https://github.com/cotlet-connect/acuity-scheduling-mcp)
- [Jane App MCP](https://github.com/cotlet-connect/jane-app-mcp)
- [FieldEdge MCP](https://github.com/cotlet-connect/fieldedge-mcp)
- [Phorest MCP](https://github.com/cotlet-connect/phorest-mcp)
- [DINGG MCP](https://github.com/cotlet-connect/dingg-mcp)
- [Invoice Simple MCP](https://github.com/cotlet-connect/invoice-simple-mcp)
- [PhotoShelter MCP](https://github.com/cotlet-connect/photoshelter-mcp)
- [RazorSync MCP](https://github.com/cotlet-connect/razorsync-mcp)
- [ShootProof MCP](https://github.com/cotlet-connect/shootproof-mcp)
- [Invoice2go MCP](https://github.com/cotlet-connect/invoice2go-mcp)
- [Appointy MCP](https://github.com/cotlet-connect/appointy-mcp)
- [Contractor+ MCP](https://github.com/cotlet-connect/contractor-plus-mcp)
- [Petpooja MCP](https://github.com/cotlet-connect/petpooja-mcp)
- [Teachers Pay Teachers MCP](https://github.com/cotlet-connect/teachers-pay-teachers-mcp)
- [Bloom MCP](https://github.com/cotlet-connect/bloom-mcp)
- [hipages MCP](https://github.com/cotlet-connect/hipages-mcp)
- [ServiceSeeking MCP](https://github.com/cotlet-connect/serviceseeking-mcp)
- [MyJobQuote MCP](https://github.com/cotlet-connect/myjobquote-mcp)
- [MyBuilder MCP](https://github.com/cotlet-connect/mybuilder-mcp)
- [Yelp for Business MCP](https://github.com/cotlet-connect/yelp-for-business-mcp)
- [Rosie MCP](https://github.com/cotlet-connect/rosie-mcp)
- [Roofr MCP](https://github.com/cotlet-connect/roofr-mcp)
- [FieldPulse MCP](https://github.com/cotlet-connect/fieldpulse-mcp)
- [YourTradebase MCP](https://github.com/cotlet-connect/yourtradebase-mcp)
- [JobNimbus MCP](https://github.com/cotlet-connect/jobnimbus-mcp)
- [Ascora MCP](https://github.com/cotlet-connect/ascora-mcp)
- [eLocal MCP](https://github.com/cotlet-connect/elocal-mcp)
- [Alto MCP](https://github.com/cotlet-connect/alto-mcp)
- [Rightmove Plus MCP](https://github.com/cotlet-connect/rightmove-plus-mcp)
- [TurboTenant MCP](https://github.com/cotlet-connect/turbotenant-mcp)
- [Innago MCP](https://github.com/cotlet-connect/innago-mcp)
- [Property Finder MCP](https://github.com/cotlet-connect/property-finder-mcp)
- [LoopNet MCP](https://github.com/cotlet-connect/loopnet-mcp)
- [Dotloop MCP](https://github.com/cotlet-connect/dotloop-mcp)
- [SkySlope MCP](https://github.com/cotlet-connect/skyslope-mcp)
- [ShowingTime MCP](https://github.com/cotlet-connect/showingtime-mcp)
- [connectMLS MCP](https://github.com/cotlet-connect/connectmls-mcp)
- [WebPT MCP](https://github.com/cotlet-connect/webpt-mcp)
- [Tebra MCP](https://github.com/cotlet-connect/tebra-mcp)
- [ChiroTouch MCP](https://github.com/cotlet-connect/chirotouch-mcp)
- [ChiroFusion MCP](https://github.com/cotlet-connect/chirofusion-mcp)
- [Semble MCP](https://github.com/cotlet-connect/semble-mcp)
- [Nookal MCP](https://github.com/cotlet-connect/nookal-mcp)
- [Cliniko MCP](https://github.com/cotlet-connect/cliniko-mcp)
- [Gentu MCP](https://github.com/cotlet-connect/gentu-mcp)
- [splose MCP](https://github.com/cotlet-connect/splose-mcp)
- [Physitrack MCP](https://github.com/cotlet-connect/physitrack-mcp)
- [ALLDATA MCP](https://github.com/cotlet-connect/alldata-mcp)
- [Mitchell 1 ProDemand MCP](https://github.com/cotlet-connect/mitchell1-mcp)
- [Identifix MCP](https://github.com/cotlet-connect/identifix-mcp)
- [Worldpac speedDIAL MCP](https://github.com/cotlet-connect/worldpac-mcp)
- [RepairLink MCP](https://github.com/cotlet-connect/repairlink-mcp)
- [PartsTech MCP](https://github.com/cotlet-connect/partstech-mcp)
- [Fullbay MCP](https://github.com/cotlet-connect/fullbay-mcp)
- [Shopmonkey MCP](https://github.com/cotlet-connect/shopmonkey-mcp)
- [HotSchedules MCP](https://github.com/cotlet-connect/hotschedules-mcp)
- [Homebase MCP](https://github.com/cotlet-connect/homebase-mcp)
- [Sling MCP](https://github.com/cotlet-connect/sling-mcp)
- [Tanda MCP](https://github.com/cotlet-connect/tanda-mcp)
- [Rotaready MCP](https://github.com/cotlet-connect/rotaready-mcp)
- [Clover MCP](https://github.com/cotlet-connect/clover-mcp)
- [Epos Now MCP](https://github.com/cotlet-connect/eposnow-mcp)
- [SpotOn MCP](https://github.com/cotlet-connect/spoton-mcp)
- [Olo MCP](https://github.com/cotlet-connect/olo-mcp)
- [SevenRooms MCP](https://github.com/cotlet-connect/sevenrooms-mcp)
- [MaidCentral MCP](https://github.com/cotlet-connect/maidcentral-mcp)
- [Launch27 MCP](https://github.com/cotlet-connect/launch27-mcp)
- [WinTeam MCP](https://github.com/cotlet-connect/winteam-mcp)
- [CleanTelligent MCP](https://github.com/cotlet-connect/cleantelligent-mcp)
- [Clean Smarts MCP](https://github.com/cotlet-connect/cleansmarts-mcp)
- [CleanerPlanner MCP](https://github.com/cotlet-connect/cleanerplanner-mcp)
- [Squeegee MCP](https://github.com/cotlet-connect/squeegee-mcp)
- [MoeGo MCP](https://github.com/cotlet-connect/moego-mcp)
- [Gingr MCP](https://github.com/cotlet-connect/gingr-mcp)
- [PawFinity MCP](https://github.com/cotlet-connect/pawfinity-mcp)
- [Groomer.io MCP](https://github.com/cotlet-connect/groomerio-mcp)
- [PetExec MCP](https://github.com/cotlet-connect/petexec-mcp)
- [Revelation Pets MCP](https://github.com/cotlet-connect/revelationpets-mcp)
- [Kennel Connection MCP](https://github.com/cotlet-connect/kennelconnection-mcp)
- [ProPet MCP](https://github.com/cotlet-connect/propet-mcp)
- [PetLinx MCP](https://github.com/cotlet-connect/petlinx-mcp)
- [Taplink MCP](https://github.com/cotlet-connect/taplink-mcp)
- [Ko-fi MCP](https://github.com/cotlet-connect/kofi-mcp)
- [Paperbell MCP](https://github.com/cotlet-connect/paperbell-mcp)
- [CoachAccountable MCP](https://github.com/cotlet-connect/coachaccountable-mcp)
- [Kartra MCP](https://github.com/cotlet-connect/kartra-mcp)
- [WebinarJam MCP](https://github.com/cotlet-connect/webinarjam-mcp)
- [Crowdcast MCP](https://github.com/cotlet-connect/crowdcast-mcp)
- [Heartbeat MCP](https://github.com/cotlet-connect/heartbeat-mcp)
- [Demio MCP](https://github.com/cotlet-connect/demio-mcp)
- [All apps connected through Cotlet.dev](https://github.com/cotlet-connect)

---

More: https://cotlet.dev/integrations/mcp/maven?utm_source=github&utm_medium=readme&utm_campaign=maven

Start free: https://cotlet.dev/signup?app=maven&utm_source=github&utm_medium=readme&utm_campaign=maven
