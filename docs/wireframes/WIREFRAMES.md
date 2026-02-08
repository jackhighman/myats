# myATS - Low-Fidelity Wireframes

## Overview

These wireframes represent the core user flows for Phase 1 MVP. They are intentionally low-fidelity to focus on information architecture and user flow rather than visual design.

---

## 1. Recruiter Dashboard

```
┌─────────────────────────────────────────────────────────────────────────────┐
│  🏢 Acme Corp                                    🔍 Search    🔔 3   👤 Jane │
├─────────────┬───────────────────────────────────────────────────────────────┤
│             │                                                               │
│  Dashboard  │  Good morning, Jane                                           │
│  ─────────  │                                                               │
│  Jobs       │  ┌─────────────────────────────────────────────────────────┐  │
│  Candidates │  │  📋 TASKS REQUIRING ACTION                        12    │  │
│  Interviews │  ├─────────────────────────────────────────────────────────┤  │
│  Offers     │  │  • 5 new applications to review                         │  │
│  Reports    │  │  • 3 candidates awaiting feedback                       │  │
│             │  │  • 2 offers pending approval                            │  │
│  ─────────  │  │  • 2 interviews to schedule                             │  │
│  Settings   │  └─────────────────────────────────────────────────────────┘  │
│             │                                                               │
│             │  ┌──────────────────────┐  ┌──────────────────────┐          │
│             │  │  PIPELINE SUMMARY    │  │  TODAY'S INTERVIEWS  │          │
│             │  ├──────────────────────┤  ├──────────────────────┤          │
│             │  │  Applied      34     │  │  10:00 AM            │          │
│             │  │  Screening    12     │  │  Sarah Chen          │          │
│             │  │  Interview    18     │  │  Sr. Engineer        │          │
│             │  │  Offer         3     │  │  ──────────────────  │          │
│             │  │  ──────────────────  │  │  2:00 PM             │          │
│             │  │  Total Active 67     │  │  Mike Johnson        │          │
│             │  └──────────────────────┘  │  Product Manager     │          │
│             │                            └──────────────────────┘          │
│             │                                                               │
│             │  ┌─────────────────────────────────────────────────────────┐  │
│             │  │  RECENT ACTIVITY                                        │  │
│             │  ├─────────────────────────────────────────────────────────┤  │
│             │  │  • Sarah Chen moved to Interview (2 min ago)            │  │
│             │  │  • New application: John Doe for Sr. Engineer (15m)     │  │
│             │  │  • Offer accepted: Emily Wang (1 hour ago)              │  │
│             │  └─────────────────────────────────────────────────────────┘  │
│             │                                                               │
└─────────────┴───────────────────────────────────────────────────────────────┘
```

---

## 2. Job List View

```
┌─────────────────────────────────────────────────────────────────────────────┐
│  🏢 Acme Corp                                    🔍 Search    🔔 3   👤 Jane │
├─────────────┬───────────────────────────────────────────────────────────────┤
│             │                                                               │
│  Dashboard  │  Jobs                                    [ + Create Job ]     │
│  ─────────  │                                                               │
│  Jobs ←     │  ┌─────────────────────────────────────────────────────────┐  │
│  Candidates │  │ Status: [All ▼]  Dept: [All ▼]  Recruiter: [All ▼]     │  │
│  Interviews │  └─────────────────────────────────────────────────────────┘  │
│  Offers     │                                                               │
│  Reports    │  ┌───────────────────────────────────────────────────────────┐│
│             │  │ STATUS    JOB TITLE              DEPT       CANDIDATES   ││
│             │  ├───────────────────────────────────────────────────────────┤│
│             │  │ 🟢 Open   Senior Software Eng    Engineering    23       ││
│             │  │           San Francisco · Full-time · Posted 5d          ││
│             │  │           HM: Bob Smith  Recruiter: Jane Doe             ││
│             │  ├───────────────────────────────────────────────────────────┤│
│             │  │ 🟢 Open   Product Manager        Product        15       ││
│             │  │           Remote · Full-time · Posted 12d                ││
│             │  │           HM: Alice Johnson  Recruiter: Jane Doe         ││
│             │  ├───────────────────────────────────────────────────────────┤│
│             │  │ 🟡 Draft  UX Designer            Design          0       ││
│             │  │           New York · Full-time · Created 1d              ││
│             │  │           HM: Carol White  Recruiter: Jane Doe           ││
│             │  ├───────────────────────────────────────────────────────────┤│
│             │  │ 🔴 Closed Marketing Lead         Marketing       8       ││
│             │  │           Chicago · Full-time · Closed 3d (Filled)       ││
│             │  │           HM: Dan Brown  Recruiter: Jane Doe             ││
│             │  └───────────────────────────────────────────────────────────┘│
│             │                                                               │
│             │  Showing 4 of 12 jobs                    [1] [2] [3] [→]     │
│             │                                                               │
└─────────────┴───────────────────────────────────────────────────────────────┘
```

---

## 3. Create/Edit Job Form

```
┌─────────────────────────────────────────────────────────────────────────────┐
│  🏢 Acme Corp                                    🔍 Search    🔔 3   👤 Jane │
├─────────────┬───────────────────────────────────────────────────────────────┤
│             │                                                               │
│  ← Back     │  Create New Job                                               │
│             │                                                               │
│             │  ┌─────────────────────────────────────────────────────────┐  │
│             │  │  BASIC INFORMATION                                      │  │
│             │  ├─────────────────────────────────────────────────────────┤  │
│             │  │                                                         │  │
│             │  │  Job Title *                                            │  │
│             │  │  ┌─────────────────────────────────────────────────┐    │  │
│             │  │  │ Senior Software Engineer                        │    │  │
│             │  │  └─────────────────────────────────────────────────┘    │  │
│             │  │                                                         │  │
│             │  │  Department              Hiring Manager                 │  │
│             │  │  ┌───────────────────┐   ┌───────────────────────┐      │  │
│             │  │  │ Engineering    ▼  │   │ Bob Smith          ▼  │      │  │
│             │  │  └───────────────────┘   └───────────────────────┘      │  │
│             │  │                                                         │  │
│             │  │  Location               Location Type                   │  │
│             │  │  ┌───────────────────┐   ┌───────────────────────┐      │  │
│             │  │  │ San Francisco, CA │   │ ○ Onsite             │      │  │
│             │  │  └───────────────────┘   │ ● Hybrid             │      │  │
│             │  │                          │ ○ Remote             │      │  │
│             │  │                          └───────────────────────┘      │  │
│             │  │                                                         │  │
│             │  │  Employment Type         Headcount                      │  │
│             │  │  ┌───────────────────┐   ┌───────────────────────┐      │  │
│             │  │  │ Full-time      ▼  │   │ 1                     │      │  │
│             │  │  └───────────────────┘   └───────────────────────┘      │  │
│             │  │                                                         │  │
│             │  └─────────────────────────────────────────────────────────┘  │
│             │                                                               │
│             │  ┌─────────────────────────────────────────────────────────┐  │
│             │  │  JOB DESCRIPTION                                        │  │
│             │  ├─────────────────────────────────────────────────────────┤  │
│             │  │  Description *                                          │  │
│             │  │  ┌─────────────────────────────────────────────────┐    │  │
│             │  │  │                                                 │    │  │
│             │  │  │ We're looking for a Senior Software Engineer   │    │  │
│             │  │  │ to join our growing team...                    │    │  │
│             │  │  │                                                 │    │  │
│             │  │  └─────────────────────────────────────────────────┘    │  │
│             │  │                                                         │  │
│             │  │  Requirements                                           │  │
│             │  │  ┌─────────────────────────────────────────────────┐    │  │
│             │  │  │                                                 │    │  │
│             │  │  │ • 5+ years of experience...                    │    │  │
│             │  │  │                                                 │    │  │
│             │  │  └─────────────────────────────────────────────────┘    │  │
│             │  └─────────────────────────────────────────────────────────┘  │
│             │                                                               │
│             │  ┌─────────────────────────────────────────────────────────┐  │
│             │  │  COMPENSATION (Optional)                                │  │
│             │  ├─────────────────────────────────────────────────────────┤  │
│             │  │  Salary Range            ☐ Show on career site          │  │
│             │  │  ┌─────────┐  to  ┌─────────┐   Currency                │  │
│             │  │  │ 150,000 │      │ 200,000 │   ┌─────────┐             │  │
│             │  │  └─────────┘      └─────────┘   │ USD  ▼  │             │  │
│             │  │                                  └─────────┘             │  │
│             │  └─────────────────────────────────────────────────────────┘  │
│             │                                                               │
│             │                [ Save Draft ]  [ Submit for Approval ]       │
│             │                                                               │
└─────────────┴───────────────────────────────────────────────────────────────┘
```

---

## 4. Pipeline View (Kanban)

```
┌─────────────────────────────────────────────────────────────────────────────┐
│  🏢 Acme Corp                                    🔍 Search    🔔 3   👤 Jane │
├─────────────┬───────────────────────────────────────────────────────────────┤
│             │                                                               │
│  ← Jobs     │  Senior Software Engineer                   [⚙️] [📊] [✉️]    │
│             │  Engineering · San Francisco · 23 candidates                  │
│             │                                                               │
│             │  ┌────────────────────────────────────────────────────────────┤
│             │  │ [Kanban] [List]        Source: [All ▼]  Rating: [All ▼]  │
│             │  └────────────────────────────────────────────────────────────┤
│             │                                                               │
│             │  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────┐│
│             │  │ APPLIED  │ │ SCREEN   │ │INTERVIEW │ │  OFFER   │ │ HIRED││
│             │  │    8     │ │    6     │ │    7     │ │    2     │ │   0  ││
│             │  ├──────────┤ ├──────────┤ ├──────────┤ ├──────────┤ ├──────┤│
│             │  │┌────────┐│ │┌────────┐│ │┌────────┐│ │┌────────┐│ │      ││
│             │  ││John Doe││ ││Sarah C ││ ││Mike J  ││ ││Emily W ││ │      ││
│             │  ││⭐⭐⭐   ││ ││⭐⭐⭐⭐  ││ ││⭐⭐⭐⭐⭐││ ││⭐⭐⭐⭐⭐││ │      ││
│             │  ││Indeed  ││ ││Referral││ ││LinkedIn││ ││Direct  ││ │      ││
│             │  ││2d ago  ││ ││5d ago  ││ ││1w ago  ││ ││2w ago  ││ │      ││
│             │  │└────────┘│ │└────────┘│ │└────────┘│ │└────────┘│ │      ││
│             │  │┌────────┐│ │┌────────┐│ │┌────────┐│ │┌────────┐│ │      ││
│             │  ││Jane S  ││ ││Bob T   ││ ││Alice K ││ ││Tom H   ││ │      ││
│             │  ││⭐⭐     ││ ││⭐⭐⭐   ││ ││⭐⭐⭐⭐  ││ ││Pending ││ │      ││
│             │  ││Agency  ││ ││Indeed  ││ ││Direct  ││ ││approval││ │      ││
│             │  ││1d ago  ││ ││3d ago  ││ ││4d ago  ││ ││        ││ │      ││
│             │  │└────────┘│ │└────────┘│ │└────────┘│ │└────────┘│ │      ││
│             │  │┌────────┐│ │┌────────┐│ │┌────────┐│ │          │ │      ││
│             │  ││+ 6 more││ ││+ 4 more││ ││+ 5 more││ │          │ │      ││
│             │  │└────────┘│ │└────────┘│ │└────────┘│ │          │ │      ││
│             │  └──────────┘ └──────────┘ └──────────┘ └──────────┘ └──────┘│
│             │                                                               │
│             │  💡 Drag cards to move candidates between stages              │
│             │                                                               │
└─────────────┴───────────────────────────────────────────────────────────────┘
```

---

## 5. Candidate Profile

```
┌─────────────────────────────────────────────────────────────────────────────┐
│  🏢 Acme Corp                                    🔍 Search    🔔 3   👤 Jane │
├─────────────┬───────────────────────────────────────────────────────────────┤
│             │                                                               │
│  ← Pipeline │  ┌──────────────────────────────────────────────────────────┐ │
│             │  │  👤  Sarah Chen                           [✉️] [📅] [⋮]  │ │
│             │  │      sarah.chen@email.com · (555) 123-4567              │ │
│             │  │      San Francisco, CA                                   │ │
│             │  │      🔗 LinkedIn  🔗 Portfolio                           │ │
│             │  │                                                          │ │
│             │  │  ┌─────────────────────────────────────────────────────┐ │ │
│             │  │  │ Applying for: Senior Software Engineer              │ │ │
│             │  │  │ Stage: Interview · Status: Active · Rating: ⭐⭐⭐⭐  │ │ │
│             │  │  │ Source: Referral (Bob Smith) · Applied: Jan 15      │ │ │
│             │  │  └─────────────────────────────────────────────────────┘ │ │
│             │  │                                                          │ │
│             │  │  [ Move Stage ▼ ]  [ Schedule Interview ]  [ Reject ]   │ │
│             │  └──────────────────────────────────────────────────────────┘ │
│             │                                                               │
│             │  ┌────────────────────────────────────────────────────────────┤
│             │  │ [Resume]  [Timeline]  [Interviews]  [Notes]  [Emails]    │
│             │  └────────────────────────────────────────────────────────────┤
│             │                                                               │
│             │  ┌──────────────────────────────────────────────────────────┐ │
│             │  │  RESUME                                    [📄 Download] │ │
│             │  ├──────────────────────────────────────────────────────────┤ │
│             │  │                                                          │ │
│             │  │  EXPERIENCE                                              │ │
│             │  │  ─────────────────────────────────────────────────────── │ │
│             │  │  Software Engineer · TechCorp · 2021-Present             │ │
│             │  │  • Led development of microservices architecture         │ │
│             │  │  • Reduced API latency by 40%                            │ │
│             │  │                                                          │ │
│             │  │  Junior Developer · StartupXYZ · 2019-2021               │ │
│             │  │  • Built customer-facing React applications              │ │
│             │  │                                                          │ │
│             │  │  EDUCATION                                               │ │
│             │  │  ─────────────────────────────────────────────────────── │ │
│             │  │  BS Computer Science · Stanford University · 2019        │ │
│             │  │                                                          │ │
│             │  │  SKILLS                                                  │ │
│             │  │  ─────────────────────────────────────────────────────── │ │
│             │  │  [Ruby] [Rails] [React] [PostgreSQL] [AWS] [Docker]     │ │
│             │  │                                                          │ │
│             │  └──────────────────────────────────────────────────────────┘ │
│             │                                                               │
└─────────────┴───────────────────────────────────────────────────────────────┘
```

---

## 6. Candidate Timeline Tab

```
┌──────────────────────────────────────────────────────────────────────────────┐
│  [Resume]  [Timeline] ←  [Interviews]  [Notes]  [Emails]                    │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  ACTIVITY TIMELINE                                                           │
│                                                                              │
│  ┌─ Jan 20, 2026 ────────────────────────────────────────────────────────┐  │
│  │  🔄 Moved to Interview stage                                          │  │
│  │     by Jane Doe                                                       │  │
│  │     "Strong technical background, proceeding to technical interview"  │  │
│  └───────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
│  ┌─ Jan 18, 2026 ────────────────────────────────────────────────────────┐  │
│  │  📞 Phone Screen completed                                            │  │
│  │     with Jane Doe · 30 min                                            │  │
│  │     Rating: ⭐⭐⭐⭐ (4/5)                                               │  │
│  │     "Excellent communication skills, clear technical understanding"    │  │
│  └───────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
│  ┌─ Jan 17, 2026 ────────────────────────────────────────────────────────┐  │
│  │  📅 Phone Screen scheduled                                            │  │
│  │     by Jane Doe                                                       │  │
│  │     Jan 18 at 10:00 AM                                                │  │
│  └───────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
│  ┌─ Jan 16, 2026 ────────────────────────────────────────────────────────┐  │
│  │  🔄 Moved to Screening stage                                          │  │
│  │     by Jane Doe                                                       │  │
│  └───────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
│  ┌─ Jan 15, 2026 ────────────────────────────────────────────────────────┐  │
│  │  📥 Application received                                              │  │
│  │     Applied via Referral (Bob Smith)                                  │  │
│  │     Resume: sarah_chen_resume.pdf                                     │  │
│  └───────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
└──────────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Rejection Modal

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                                                                             │
│     ┌─────────────────────────────────────────────────────────────────┐     │
│     │                                                           [✕]   │     │
│     │  Reject Candidate                                               │     │
│     │                                                                 │     │
│     │  You are about to reject Sarah Chen for the position of        │     │
│     │  Senior Software Engineer.                                      │     │
│     │                                                                 │     │
│     │  ─────────────────────────────────────────────────────────────  │     │
│     │                                                                 │     │
│     │  Rejection Reason *                                             │     │
│     │  ┌─────────────────────────────────────────────────────────┐   │     │
│     │  │ Select a reason...                                   ▼  │   │     │
│     │  ├─────────────────────────────────────────────────────────┤   │     │
│     │  │ Not qualified - lacks required skills                   │   │     │
│     │  │ Not qualified - insufficient experience                 │   │     │
│     │  │ Timing - position filled                                │   │     │
│     │  │ Timing - position closed                                │   │     │
│     │  │ Compensation - expectations too high                    │   │     │
│     │  │ Culture fit - not aligned                               │   │     │
│     │  │ Candidate withdrew                                      │   │     │
│     │  │ Other                                                   │   │     │
│     │  └─────────────────────────────────────────────────────────┘   │     │
│     │                                                                 │     │
│     │  Internal Notes                                                 │     │
│     │  ┌─────────────────────────────────────────────────────────┐   │     │
│     │  │                                                         │   │     │
│     │  │ Does not meet the 5+ years experience requirement.     │   │     │
│     │  │ Consider for junior role if one opens.                  │   │     │
│     │  │                                                         │   │     │
│     │  └─────────────────────────────────────────────────────────┘   │     │
│     │  These notes are internal only and will not be shared.         │     │
│     │                                                                 │     │
│     │  ☐ Send rejection email to candidate                           │     │
│     │    (Will be sent after 48 hour delay per company policy)       │     │
│     │                                                                 │     │
│     │  ─────────────────────────────────────────────────────────────  │     │
│     │                                                                 │     │
│     │                        [ Cancel ]  [ Reject Candidate ]        │     │
│     │                                                                 │     │
│     └─────────────────────────────────────────────────────────────────┘     │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Career Site - Job Listing

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                                                                             │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                                                                     │   │
│  │              🏢  ACME CORP                                          │   │
│  │                  Careers                                            │   │
│  │                                                                     │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │  🔍 Search jobs...                           [ Search ]             │   │
│  │                                                                     │   │
│  │  Location: [All Locations ▼]  Department: [All Departments ▼]      │   │
│  │  Type: [All Types ▼]                                                │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
│  Showing 8 open positions                                                   │
│                                                                             │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │  Senior Software Engineer                                           │   │
│  │  Engineering · San Francisco, CA · Hybrid · Full-time              │   │
│  │                                                                     │   │
│  │  We're looking for a Senior Software Engineer to join our          │   │
│  │  growing team and help build the next generation of our...         │   │
│  │                                                         [ Apply → ] │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │  Product Manager                                                    │   │
│  │  Product · Remote · Full-time                                       │   │
│  │                                                                     │   │
│  │  Join our product team to define and deliver features that         │   │
│  │  delight our customers and drive business growth...                │   │
│  │                                                         [ Apply → ] │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │  UX Designer                                                        │   │
│  │  Design · New York, NY · Onsite · Full-time                        │   │
│  │                                                                     │   │
│  │  We're seeking a talented UX Designer to create intuitive and      │   │
│  │  beautiful user experiences across our product suite...            │   │
│  │                                                         [ Apply → ] │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
│                                                                             │
│  ─────────────────────────────────────────────────────────────────────────  │
│  © 2026 Acme Corp · Privacy Policy · Terms of Service                      │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Career Site - Application Form

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                                                                             │
│  ← Back to Jobs           🏢  ACME CORP                                     │
│                                                                             │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                                                                     │   │
│  │  Apply for Senior Software Engineer                                 │   │
│  │  Engineering · San Francisco, CA · Hybrid · Full-time              │   │
│  │                                                                     │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │  YOUR INFORMATION                                                   │   │
│  │                                                                     │   │
│  │  First Name *                   Last Name *                         │   │
│  │  ┌─────────────────────────┐   ┌─────────────────────────┐         │   │
│  │  │ Sarah                   │   │ Chen                    │         │   │
│  │  └─────────────────────────┘   └─────────────────────────┘         │   │
│  │                                                                     │   │
│  │  Email *                        Phone                               │   │
│  │  ┌─────────────────────────┐   ┌─────────────────────────┐         │   │
│  │  │ sarah@email.com         │   │ (555) 123-4567          │         │   │
│  │  └─────────────────────────┘   └─────────────────────────┘         │   │
│  │                                                                     │   │
│  │  Location                                                           │   │
│  │  ┌───────────────────────────────────────────────────────┐         │   │
│  │  │ San Francisco, CA                                     │         │   │
│  │  └───────────────────────────────────────────────────────┘         │   │
│  │                                                                     │   │
│  │  Resume *                                                           │   │
│  │  ┌───────────────────────────────────────────────────────┐         │   │
│  │  │  📄 sarah_chen_resume.pdf                    [Remove] │         │   │
│  │  │                                                       │         │   │
│  │  │     or drag and drop a file (PDF, DOC, DOCX)         │         │   │
│  │  └───────────────────────────────────────────────────────┘         │   │
│  │                                                                     │   │
│  │  LinkedIn Profile (optional)                                        │   │
│  │  ┌───────────────────────────────────────────────────────┐         │   │
│  │  │ https://linkedin.com/in/sarahchen                     │         │   │
│  │  └───────────────────────────────────────────────────────┘         │   │
│  │                                                                     │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │  ADDITIONAL QUESTIONS                                               │   │
│  │                                                                     │   │
│  │  How did you hear about this position? *                            │   │
│  │  ┌───────────────────────────────────────────────────────┐         │   │
│  │  │ Referral from current employee                     ▼  │         │   │
│  │  └───────────────────────────────────────────────────────┘         │   │
│  │                                                                     │   │
│  │  Are you authorized to work in the United States? *                 │   │
│  │  ● Yes  ○ No                                                        │   │
│  │                                                                     │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
│  ☐ I agree to the Privacy Policy and consent to the processing of my      │
│    personal data for recruitment purposes.                                 │
│                                                                             │
│                                  [ Submit Application ]                    │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## 10. Application Confirmation

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                                                                             │
│                          🏢  ACME CORP                                      │
│                                                                             │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                                                                     │   │
│  │                           ✓                                         │   │
│  │                                                                     │   │
│  │             Application Submitted Successfully                      │   │
│  │                                                                     │   │
│  │  Thank you for applying to Senior Software Engineer                │   │
│  │                                                                     │   │
│  │  ─────────────────────────────────────────────────────────────────  │   │
│  │                                                                     │   │
│  │  What happens next?                                                 │   │
│  │                                                                     │   │
│  │  1. Our team will review your application                          │   │
│  │  2. If there's a match, we'll reach out to schedule a call         │   │
│  │  3. You'll receive updates at sarah@email.com                      │   │
│  │                                                                     │   │
│  │  ─────────────────────────────────────────────────────────────────  │   │
│  │                                                                     │   │
│  │  Track your application status:                                     │   │
│  │                                                                     │   │
│  │  ┌───────────────────────────────────────────────────────────────┐ │   │
│  │  │  https://careers.acme.com/status/abc123xyz                    │ │   │
│  │  │                                            [ Copy Link ]       │ │   │
│  │  └───────────────────────────────────────────────────────────────┘ │   │
│  │                                                                     │   │
│  │  We've also sent this link to your email.                          │   │
│  │                                                                     │   │
│  │                       [ View More Jobs ]                           │   │
│  │                                                                     │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
│                                                                             │
│  ─────────────────────────────────────────────────────────────────────────  │
│  Voluntary Self-Identification                                              │
│                                                                             │
│  We invite you to complete the optional survey below. This information     │
│  will not be used in any hiring decision and is collected for federal      │
│  reporting purposes only.                                                   │
│                                                                             │
│                  [ Complete Survey ]  [ No Thanks ]                        │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Navigation Flow Summary

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                          RECRUITER FLOW                                      │
│                                                                             │
│  Dashboard ──→ Jobs List ──→ Job Detail/Pipeline ──→ Candidate Profile      │
│      │              │               │                       │               │
│      │              ↓               │                       ↓               │
│      │        Create Job            │              Schedule Interview       │
│      │              │               │                       │               │
│      │              ↓               │                       ↓               │
│      │        Submit for            │                 Move Stage            │
│      │         Approval             │                       │               │
│      │                              │                       ↓               │
│      └──────────────────────────────┴─────────────→ Reject / Hire           │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────────────┐
│                          CANDIDATE FLOW                                      │
│                                                                             │
│  Career Site ──→ Job Listing ──→ Job Detail ──→ Application Form            │
│                                                        │                    │
│                                                        ↓                    │
│                                                  Confirmation               │
│                                                        │                    │
│                                                        ↓                    │
│                                               EEOC Survey (optional)        │
│                                                        │                    │
│                                                        ↓                    │
│                                               Status Tracking Page          │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Responsive Considerations

### Mobile Breakpoints

- **< 640px**: Single column, bottom navigation, full-width cards
- **640-1024px**: Condensed sidebar, 2-column grid
- **> 1024px**: Full sidebar, multi-column layouts

### Mobile Pipeline View

On mobile, the Kanban board collapses to a list view with stage tabs:

```
┌───────────────────────────────────┐
│  Senior Software Engineer         │
│  ─────────────────────────────────│
│  [Applied] [Screen] [Interview]   │
│  ─────────────────────────────────│
│  ┌───────────────────────────────┐│
│  │ Sarah Chen          ⭐⭐⭐⭐   ││
│  │ Referral · 5d in stage        ││
│  │               [Actions ▼]     ││
│  └───────────────────────────────┘│
│  ┌───────────────────────────────┐│
│  │ Bob Thompson        ⭐⭐⭐     ││
│  │ Indeed · 3d in stage          ││
│  │               [Actions ▼]     ││
│  └───────────────────────────────┘│
└───────────────────────────────────┘
```

---

## Component Library Reference

These wireframes assume a component library with:

- **Navigation**: Sidebar (desktop), Bottom tabs (mobile)
- **Cards**: Candidate cards, Job cards, Stat cards
- **Forms**: Input fields, Select dropdowns, File upload
- **Modals**: Confirmation, Forms, Alerts
- **Tables**: Sortable, Filterable, Paginated
- **Buttons**: Primary, Secondary, Destructive, Icon
- **Status indicators**: Badges, Pills, Progress bars
