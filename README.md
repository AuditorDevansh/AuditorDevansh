![Devansh Mishra — Salesforce automation and integrations](./assets/profile-grid.svg)

# Devansh Mishra

**I like building systems that know when to stop.** A scheduling assistant should record an approved absence, but not silently move five appointments. An offline app should save your report, not make you start over when the network drops.

I came to development through CRM support. Now I’m pursuing an MCA and building with Salesforce Flow, Apex and MCP.

[🌐 Portfolio](https://3-d-portfolio-world.vercel.app) · [☁️ Trailhead](https://www.salesforce.com/trailblazer/devanshm29) · [↗ LinkedIn](https://www.linkedin.com/in/devansh-mishra-013426253/)

## 🔎 Field test: what should the agent *not* do?

![Healthcare scheduling demo: approval-gated Flow records an absence; the read-only Apex tool returns options for staff to review. Test result: five affected appointments, zero confirmed alternatives, and no appointments moved.](./assets/scheduling-field-test.svg)

**The interesting result wasn’t a booking.** My synthetic AIforce League demo found five affected appointments, but no verified alternative slots. It sent all five for staff review rather than guessing.

<details>
<summary><strong>Open the build notes →</strong></summary>

1. **Log the absence only after approval.** An autolaunched Flow records it once or returns the existing record for an exact retry.
2. **Plan without changing data.** Invocable Apex reads the schedule and considers availability and patient preferences. It cannot book, cancel or reschedule.
3. **Keep the two paths separate.** The MCP server exposes the write and read-only actions as different tools.

</details>

## 🎛️ Pick a project

<table>
<tr>
<td width="50%" valign="top">
<h3><a href="https://github.com/AuditorDevansh/Offline-first-local-issue-reporter---Ground-Truth-">01 · Ground Truth ↗</a></h3>
<p><strong>What if the network drops halfway through?</strong></p>
<p>Draft an issue report offline. The app queues it locally and syncs it later. Built for First Commit at Bharat Builds.</p>
</td>
<td width="50%" valign="top">
<h3><a href="https://3-d-portfolio-world.vercel.app">02 · 3D Portfolio ↗</a></h3>
<p><strong>What if a portfolio felt like a place?</strong></p>
<p>A browser experience that lets visitors explore projects instead of scrolling through another gallery.</p>
</td>
</tr>
</table>

[**03 · A to Z DSA ↗**](https://github.com/AuditorDevansh/A_to_Z_DSA) · My C++ practice log, including merge sort and quicksort.

### 📡 Project Pulse

![Last push dates for Ground Truth, 3D Portfolio, and A to Z DSA.](./assets/project-pulse.svg)

*Refreshed weekly by [GitHub Actions](https://github.com/AuditorDevansh/AuditorDevansh/actions/workflows/project-pulse.yml). Shows last pushes to these public repositories, not private activity.*

## 🧭 Trailhead to hands-on

**Learn** → Completed Astrea winter training in Data Cloud, Marketing Cloud Next and Tableau. Reached Trailhead Ranger, completed three quests, and finished the AIforce Foundations **prep trail**.

**Build** → Passed all six Week 1 and four Week 2 AIforce League Build tasks. In the Slackforce client-onboarding exercise, my takeaway was simple: **received is not approved.**

**Give back** → Recognized during AIforce League for helping peers troubleshoot. I also [reported four broken learning links](https://github.com/microsoft/AI-For-Beginners/issues/645) in Microsoft’s AI for Beginners repo; a maintainer fixed them.

---

**Open to entry-level Salesforce admin, development, and implementation roles.** If you’re building with Flow, Apex, or MCP, [say hello](https://www.linkedin.com/in/devansh-mishra-013426253/). Outside the editor: chess, especially reviewing the move I was sure was right.
