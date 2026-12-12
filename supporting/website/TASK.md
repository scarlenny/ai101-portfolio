# Redesign Alvernia for a Real Student — Veteran Student Hub

## My design brief (completed before implementation)
- **Student:** Scarlenny Guaragna
- **Audience:** Current and prospective veteran and military-connected Alvernia students.
- **Visitor task:** Find the right official contact or page for education benefits, military transfer credit, or the Veterans Center without guessing which office handles it.
- **Observed problem:** The official Veterans Center and Veterans' Benefits pages separately hold useful contact information; a visitor with a question must navigate between them. This is an observation of page organization, not a measured usability failure.
- **Evidence:** [Veterans Center](https://www.alvernia.edu/student-experience/veterans-center), [Veterans' Benefits](https://www.alvernia.edu/admissions-aid/office-student-financial-services/veterans-benefits), and my [Canvas redesign pitch](https://alvernia.instructure.com/courses/7167/assignments/144410). A before screenshot of the classroom starter is saved separately.
- **Improvement:** Add a task-based Veteran Student Hub with verified official links and a fallback contact, linked from the starter's navigation.
- **Why it matters:** A student can begin with their question rather than knowing Alvernia's office structure.
- **Out of scope:** Eligibility determination, accepting records, live chat, maps, five new resources, 3D buildings, and notifications.

## Chosen path and decision
The discussion pitch considered a task-based hub and a veteran FAQ. I chose the **hub** because it routes a visitor to existing official information and contacts rather than restating benefits rules that may change. This is a student-designed proposal, not an official university service. The page organizes links, not advice or eligibility decisions.

## Project boundaries
- **Files to change:** `index.html` (entry links), new `veterans.html` and `veterans.css`, `TASK.md`, `AI_USE.md`, `TEST_LOG.md`, and `SOURCES.md` (citation list).
- **Features to preserve:** Campus map, carousel, resource tools, token controls, AI Center, credits, fallbacks, and the student-prototype label.
- **Sources:** Official Alvernia Veterans Center, Veterans' Benefits, VA education-benefits steps, and undergraduate transfer-student pages. Facts and contacts must link to their source; check again before real-world reliance.
- **Labels:** This hub is a student prototype. Benefit eligibility and policies remain on official sites. No personal military records are collected.

## Three acceptance tests
1. From the starter home page, selecting **Veteran student hub** opens a page where the benefit-contact task leads to the official benefits page and a visible certifying-official contact.
2. At 375px width and by keyboard alone, all task links and contact links remain readable, reachable and visibly focused; the page has no horizontal overflow.
3. If a visitor's question does not fit a listed task, a visible **Not sure where to start?** section offers a general Veterans Center contact and an official source link instead of a dead end.

## Bounded workflow
Read `README.md` and `AGENTS.md`; preserve the existing site's identity and functionality. Build the chosen task-based hub, run `node test-core.js`, check browser desktop/phone/keyboard and link destinations, record failures and fix one concrete issue. Do not claim a peer test without one. Stop after three build/test rounds and report any remaining peer/publication work.

## Evidence checklist
- [ ] Working site URL and repository URL, or instructor-approved ZIP fallback (not yet published).
- [x] Completed design brief before implementation.
- [x] Before reference and after desktop/narrow screenshots in `evidence/` (the official page is a separate site, not the same page state).
- [ ] 60–90-second demo recording or instructor-approved in-class equivalent (student action).
- [x] TEST_LOG.md agent-run results (peer result still pending).
- [x] AI_USE.md decision, limitation, and evidence.
- [ ] Peer task, observation, revision and retest (requires a real peer).

## Non-negotiable rules
Do not invent university services, office hours, eligibility, accessibility, or building status; do not collect student records or publish secrets. Keep official source links and the prototype label. Do not modify map/token/3D functionality for this task.
## Release brief — recorded before release implementation, 2026-12-10
- User-approved direction: hybrid concepts 1 + 5, realized by the approved combined preview. This is the user's design decision, not a claim of student research or lived experience.
- Keep the campus explorer homepage; its existing prominent hub links remain. Create standalone veterans.html/css/js without app.js. Preserve all campus JavaScript and style.css unchanged.
- Match white header, seated-man photo hero, gold CTA to certifying official, cream starting-point section with three working accessible tabs and three steps each, and maroon two-role contact band. No resource cards or extra quicklinks.
- Rechecked official sources today: Joseph Berardi is the campus certifying official. Deb Geiger's role and phone are user-provided, pending official confirmation; the official center page still names Bret Krotee. Display and document the discrepancy, not invented email/hours.
- Acceptance 1: actual homepage link → hub → benefits contact → official benefits page.
- Acceptance 2: distinct three-step tabs at 320/390/768/1440; keyboard Tab/arrows/Home/End and visible focus; no horizontal overflow.
- Acceptance 3: JavaScript-off remains useful with all three paths and official links visible; unknown details route to human contacts.
- Actual baseline: evidence/release-2026-12-10/starter-before-desktop.png captured from inherited classroom starter on local HTTP before edits. Not the official Alvernia site. Approved visual inspected directly.
- At most three build/test rounds. Real peer observation/revision, personal reflection, demo recording, publishing and published-link retest remain pending unless genuinely completed. No remote changes authorized.
