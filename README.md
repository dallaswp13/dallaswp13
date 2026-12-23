# Dallas Plumley

**AI Solutions Engineer.** I build AI systems for operations teams, instrument them so the result can be measured, and train the people who run them.

I lead the AI work at LA Yellow Cab, a taxi fleet of 1,800+ drivers across five offices. B.S. in Cognitive Science, UC Santa Cruz. Based in Long Beach, California.

[LinkedIn](https://www.linkedin.com/in/dallas-plumley/) &nbsp;·&nbsp; [Portfolio](https://dallasplumley.com) &nbsp;·&nbsp; [dallaswp13@gmail.com](mailto:dallaswp13@gmail.com)

## Help Desk

**Driver support by text and voice with an AI first line. LA Yellow Cab, in production since September 2026.**

A driver texts or calls one number. The system works out what is wrong, fixes the common problems itself, and hands everything else to the right person with the conversation attached. I took it from requirements through rollout, training and documentation as a solo builder, and I run it today.

<a href="https://dallasplumley.com/read#help-desk-demo"><img src="assets/help-desk-demo.jpg" width="100%" alt="Watch the Help Desk demo video, 2 minutes 48 seconds"></a>

<sub><b><a href="https://dallasplumley.com/read#help-desk-demo">Watch the Help Desk demo</a> (2:48, voices: elevenlabs.io).</b> Names and data are for demonstration purposes only.</sub>

<table>
  <tr>
    <td align="center" width="25%"><h3>6,000+</h3>driver messages</td>
    <td align="center" width="25%"><h3>60%</h3>handled by the bot</td>
    <td align="center" width="25%"><h3>6 sec</h3>median bot reply</td>
    <td align="center" width="25%"><h3>13 min</h3>median staff reply</td>
  </tr>
  <tr>
    <td align="center"><h3>1,000+</h3>remote device reboots</td>
    <td align="center"><h3>650+</h3>issues closed by automation</td>
    <td align="center"><h3>340+</h3>tickets resolved</td>
    <td align="center"><h3>40</h3>staff accounts</td>
  </tr>
</table>

<sub>Totals from the first message in August 2026 to 16 December 2026, rounded. Each uses the definition on the system's own dashboard.</sub>

#### What it does

- **Triage.** Claude classifies every message against an issue taxonomy, in English or Spanish, and chooses one of four moves: answer, act, ask for the cab number, or escalate.
- **Self-repair.** The most common fault is an in-cab payment terminal that goes offline. The system fixes it with a remote reboot through the IBM MaaS360 API, with no person involved. About four in ten of these reboots happen outside office hours.
- **Handoff.** What the bot cannot settle goes to staff with the conversation attached. Tickets carry response and resolution deadlines.
- **Outbound.** Broadcast texts, reminders before compliance documents and inspections expire, and documents collected by text and reviewed by staff.
- **Measurement.** One dashboard for volume, outcomes, response time, issue types, vehicles with repeat faults, team workload and cost per vendor.
- **Evaluation.** An offline test scores how the bot reads a message: 50+ labeled driver messages, precision and recall for each action, and mistakes priced by harm to the driver. A needless handoff costs 1, a wrong remote action 10. [How it works](https://dallasplumley.com/read#help-desk-evals)

#### Lobby

Added in December 2026: the company's first office check-in system. A bilingual tablet kiosk, 13 function queues, a text that tells each driver their place in line, and a waiting-room screen that calls them up. The kiosk runs as a locked Android app.

`Next.js` `TypeScript` `Supabase Postgres` `Anthropic API` `Twilio` `IBM MaaS360` `Vercel`

<sub>The code belongs to my employer and is private.</sub>

## Other work

<table>
  <tr>
    <td width="190" valign="top"><b>Pilot</b><br><sub>Personal · private repository</sub></td>
    <td>My own operations dashboard, in daily use. A Next.js app, a Supabase Postgres database and a Python worker on an always-on Mac mini that gathers data from outside services and runs Claude to sort, summarize and act on it. Claude reaches it through an MCP connector I wrote. 1,500+ commits.</td>
  </tr>
  <tr>
    <td width="190" valign="top"><b>Bubbles</b><br><sub>Personal · <a href="https://dallasplumley.com">live site</a></sub></td>
    <td>A folder browser drawn as glass bubbles in three.js. It doubles as my portfolio and ships as a Mac app.</td>
  </tr>
  <tr>
    <td width="190" valign="top"><b>AI consulting</b><br><sub>Independent · 2026 to present</sub></td>
    <td>Retained by a mortgage quality-control firm to bring agentic AI into its hiring operations. I coached the firm's CTO one-on-one in Claude Cowork and built a screening workflow that processes thousands of résumés.</td>
  </tr>
</table>

## How I work

- **Applied, not research.** I build on top of large language models: agents, tool use, retrieval and orchestration. I do not train models.
- **AI-assisted development.** I ship production software with Claude Code and say so. My part is the problem definition, the system design and the decision about what to measure.
- **Measure first.** A system that cannot show its resolution rate, its escalations and its cost is not finished.
- **Adoption is part of the build.** Everything I ship comes with training and documentation for the people who will run it.

## Tools

<table>
  <tr>
    <td width="120"><b>AI</b></td>
    <td>Claude and the Anthropic API · agents and tool use · MCP · retrieval with pgvector · prompt design · offline evaluation</td>
  </tr>
  <tr>
    <td width="120"><b>Build</b></td>
    <td>TypeScript · Python · SQL · Next.js · Supabase · Vercel · REST and webhook integration</td>
  </tr>
  <tr>
    <td width="120"><b>Operations</b></td>
    <td>MDM (IBM MaaS360, Esper, Scalefusion, Samsung Knox) · Android Enterprise · Twilio · Zapier · Make</td>
  </tr>
</table>
