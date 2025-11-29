# 📊 NOTION DATABASE STRUCTURE - Complete Blueprint

## 🏗️ Template Architecture

This document provides the complete database structure for building the Ultimate Business & Productivity Hub in Notion.

---

## 📋 DATABASE 1: PROJECTS

### Properties

| Property Name | Type | Options/Formula | Description |
|--------------|------|-----------------|-------------|
| **Project Name** | Title | - | Main project identifier |
| **Status** | Select | Planning, In Progress, Review, Completed, On Hold | Current project status |
| **Priority** | Select | 🔴 High, 🟡 Medium, 🟢 Low | Project priority level |
| **Type** | Select | Client Work, Personal, Side Hustle, Learning, Internal | Project category |
| **Client** | Relation | → Clients DB | Link to client |
| **Tasks** | Relation | → Tasks DB | Related tasks |
| **Start Date** | Date | - | Project start date |
| **Due Date** | Date | - | Project deadline |
| **Budget** | Number | Currency: $ | Project budget |
| **Actual Cost** | Number | Currency: $ | Actual spending |
| **Revenue** | Number | Currency: $ | Expected/actual revenue |
| **Profit** | Formula | `prop("Revenue") - prop("Actual Cost")` | Calculated profit |
| **Progress** | Formula | `round(prop("Completed Tasks") / prop("Total Tasks") * 100)` | Completion percentage |
| **Total Tasks** | Rollup | Tasks → Count All | Total task count |
| **Completed Tasks** | Rollup | Tasks → Count where Status = Done | Completed task count |
| **Days Remaining** | Formula | `dateBetween(prop("Due Date"), now(), "days")` | Days until deadline |
| **Status Emoji** | Formula | `if(prop("Status") == "Completed", "✅", if(prop("Status") == "In Progress", "🔄", if(prop("Status") == "Review", "👀", if(prop("Status") == "On Hold", "⏸️", "📋"))))` | Visual status indicator |
| **Description** | Text | - | Project details |
| **Files** | Files & Media | - | Attachments |
| **Notes** | Text | - | Additional notes |
| **Team Members** | Multi-select | - | People involved |
| **Tags** | Multi-select | - | Custom tags |

### Views

#### 1. **Board View (Default)**
- **Group by:** Status
- **Sort:** Priority (Descending), Due Date (Ascending)
- **Filter:** Status ≠ Completed
- **Properties shown:** Project Name, Client, Due Date, Progress, Priority

#### 2. **Table View (All Projects)**
- **Sort:** Due Date (Ascending)
- **Filter:** None
- **Properties shown:** All

#### 3. **Calendar View**
- **Date property:** Due Date
- **Filter:** Status ≠ Completed
- **Properties shown:** Project Name, Client, Status

#### 4. **Gallery View**
- **Card preview:** Files
- **Card size:** Medium
- **Filter:** None
- **Properties shown:** Project Name, Status, Progress

#### 5. **Active Projects**
- **View type:** Table
- **Filter:** Status = In Progress OR Status = Review
- **Sort:** Priority (Descending)

#### 6. **High Priority**
- **View type:** Board
- **Filter:** Priority = High AND Status ≠ Completed
- **Group by:** Status

#### 7. **By Client**
- **View type:** Table
- **Group by:** Client
- **Sort:** Due Date (Ascending)
- **Filter:** Status ≠ Completed

#### 8. **This Month**
- **View type:** Table
- **Filter:** Due Date is within This Month
- **Sort:** Due Date (Ascending)

---

## ✅ DATABASE 2: TASKS

### Properties

| Property Name | Type | Options/Formula | Description |
|--------------|------|-----------------|-------------|
| **Task Name** | Title | - | Task description |
| **Status** | Select | ⏸️ To Do, 🔄 In Progress, ✅ Done | Task status |
| **Priority** | Select | 🔴 Urgent, 🟡 High, 🟢 Medium, ⚪ Low | Task priority |
| **Project** | Relation | → Projects DB | Related project |
| **Due Date** | Date | Include time | Task deadline |
| **Completed Date** | Date | - | When task was completed |
| **Time Estimate** | Select | 15min, 30min, 1h, 2h, 4h, 8h+ | Estimated duration |
| **Actual Time** | Number | - | Actual time spent |
| **Energy Level** | Select | ⚡ High, 🔋 Medium, 🪫 Low | Required energy |
| **Context** | Multi-select | @home, @office, @calls, @computer, @errands, @anywhere | Where task can be done |
| **Eisenhower** | Formula | `if(prop("Priority") == "🔴 Urgent", if(prop("Importance") == "High", "🔴 Do First", "🟡 Schedule"), if(prop("Importance") == "High", "🟢 Delegate", "⚪ Eliminate"))` | Priority matrix |
| **Importance** | Select | High, Low | Task importance |
| **Recurring** | Checkbox | - | Is this recurring? |
| **Recurrence** | Select | Daily, Weekly, Monthly | Recurrence pattern |
| **Subtasks** | Text | - | Checklist of subtasks |
| **Notes** | Text | - | Additional details |
| **Tags** | Multi-select | - | Custom tags |
| **Assigned To** | Select | - | Person responsible |
| **Dependencies** | Relation | → Tasks DB | Dependent tasks |
| **Pomodoros** | Number | - | Pomodoro count |
| **Difficulty** | Select | Easy, Medium, Hard | Task difficulty |

### Views

#### 1. **Today**
- **View type:** Table
- **Filter:** (Due Date = Today OR Priority = Urgent) AND Status ≠ Done
- **Sort:** Priority (Descending), Due Date (Ascending)
- **Properties shown:** Task Name, Project, Time Estimate, Energy Level, Status

#### 2. **This Week**
- **View type:** Board
- **Group by:** Status
- **Filter:** Due Date is within This Week AND Status ≠ Done
- **Sort:** Priority (Descending)

#### 3. **Eisenhower Matrix**
- **View type:** Board
- **Group by:** Eisenhower
- **Filter:** Status ≠ Done
- **Sort:** Due Date (Ascending)

#### 4. **By Project**
- **View type:** Table
- **Group by:** Project
- **Filter:** Status ≠ Done
- **Sort:** Priority (Descending)

#### 5. **By Context**
- **View type:** Board
- **Group by:** Context
- **Filter:** Status ≠ Done

#### 6. **Someday/Maybe**
- **View type:** Table
- **Filter:** Due Date is empty AND Status = To Do
- **Sort:** Priority (Descending)

#### 7. **Completed**
- **View type:** Table
- **Filter:** Status = Done
- **Sort:** Completed Date (Descending)

#### 8. **Overdue**
- **View type:** Table
- **Filter:** Due Date is before Today AND Status ≠ Done
- **Sort:** Due Date (Ascending)

#### 9. **High Energy**
- **View type:** Table
- **Filter:** Energy Level = High AND Status ≠ Done
- **Sort:** Priority (Descending)

---

## 💰 DATABASE 3: INCOME

### Properties

| Property Name | Type | Options/Formula | Description |
|--------------|------|-----------------|-------------|
| **Description** | Title | - | Income description |
| **Amount** | Number | Currency: $ | Income amount |
| **Date** | Date | - | Date received |
| **Category** | Select | Client Work, Product Sales, Affiliate, Passive Income, Investments, Consulting, Other | Income category |
| **Client** | Relation | → Clients DB | Related client |
| **Project** | Relation | → Projects DB | Related project |
| **Status** | Select | 💰 Received, ⏳ Pending, 📧 Invoiced | Payment status |
| **Payment Method** | Select | Bank Transfer, PayPal, Stripe, Cash, Check, Crypto | How paid |
| **Invoice Number** | Text | - | Invoice reference |
| **Tax Category** | Select | Taxable, Non-taxable, Tax-exempt | Tax status |
| **Month** | Formula | `formatDate(prop("Date"), "MMMM YYYY")` | Month grouping |
| **Quarter** | Formula | `"Q" + format(ceil(month(prop("Date")) / 3))` | Quarter grouping |
| **Year** | Formula | `formatDate(prop("Date"), "YYYY")` | Year grouping |
| **Notes** | Text | - | Additional details |
| **Receipt** | Files & Media | - | Receipt/invoice file |

### Views

#### 1. **All Income**
- **View type:** Table
- **Sort:** Date (Descending)
- **Properties shown:** All

#### 2. **This Month**
- **View type:** Table
- **Filter:** Date is within This Month
- **Sort:** Date (Descending)
- **Sum:** Amount

#### 3. **By Category**
- **View type:** Table
- **Group by:** Category
- **Sort:** Date (Descending)
- **Sum:** Amount

#### 4. **Pending Payments**
- **View type:** Table
- **Filter:** Status = Pending OR Status = Invoiced
- **Sort:** Date (Ascending)

#### 5. **By Client**
- **View type:** Table
- **Group by:** Client
- **Sort:** Date (Descending)
- **Sum:** Amount

#### 6. **Monthly Summary**
- **View type:** Table
- **Group by:** Month
- **Sort:** Date (Descending)
- **Sum:** Amount

---

## 💸 DATABASE 4: EXPENSES

### Properties

| Property Name | Type | Options/Formula | Description |
|--------------|------|-----------------|-------------|
| **Description** | Title | - | Expense description |
| **Amount** | Number | Currency: $ | Expense amount |
| **Date** | Date | - | Date of expense |
| **Category** | Select | Software/Tools, Marketing, Education, Office Supplies, Travel, Meals, Equipment, Subscriptions, Utilities, Other | Expense category |
| **Project** | Relation | → Projects DB | Related project |
| **Budget Category** | Select | - | Budget allocation |
| **Payment Method** | Select | Credit Card, Debit Card, Cash, Bank Transfer, PayPal | Payment method |
| **Recurring** | Checkbox | - | Is recurring? |
| **Recurrence** | Select | Monthly, Yearly, Quarterly | Recurrence pattern |
| **Tax Deductible** | Checkbox | - | Can be deducted? |
| **Status** | Select | Paid, Pending, Overdue | Payment status |
| **Vendor** | Text | - | Who was paid |
| **Month** | Formula | `formatDate(prop("Date"), "MMMM YYYY")` | Month grouping |
| **Quarter** | Formula | `"Q" + format(ceil(month(prop("Date")) / 3))` | Quarter grouping |
| **Year** | Formula | `formatDate(prop("Date"), "YYYY")` | Year grouping |
| **Notes** | Text | - | Additional details |
| **Receipt** | Files & Media | - | Receipt file |

### Views

#### 1. **All Expenses**
- **View type:** Table
- **Sort:** Date (Descending)
- **Properties shown:** All

#### 2. **This Month**
- **View type:** Table
- **Filter:** Date is within This Month
- **Sort:** Date (Descending)
- **Sum:** Amount

#### 3. **By Category**
- **View type:** Table
- **Group by:** Category
- **Sort:** Amount (Descending)
- **Sum:** Amount

#### 4. **Recurring Expenses**
- **View type:** Table
- **Filter:** Recurring = Checked
- **Sort:** Date (Ascending)

#### 5. **Tax Deductible**
- **View type:** Table
- **Filter:** Tax Deductible = Checked
- **Sort:** Date (Descending)
- **Sum:** Amount

#### 6. **Monthly Summary**
- **View type:** Table
- **Group by:** Month
- **Sort:** Date (Descending)
- **Sum:** Amount

---

## 🎯 DATABASE 5: GOALS

### Properties

| Property Name | Type | Options/Formula | Description |
|--------------|------|-----------------|-------------|
| **Goal Name** | Title | - | Goal description |
| **Category** | Select | 💼 Business, 💪 Health, 🎨 Personal, 💰 Financial, 📚 Learning, 🌍 Travel | Goal category |
| **Type** | Select | Annual, Quarterly, Monthly, Weekly | Goal timeframe |
| **Status** | Select | 🎯 Not Started, 🔄 In Progress, ✅ Achieved, ❌ Abandoned | Goal status |
| **Start Date** | Date | - | When started |
| **Target Date** | Date | - | Target completion |
| **Progress** | Number | - | Manual progress % |
| **Auto Progress** | Formula | `if(prop("Total Tasks") > 0, round(prop("Completed Tasks") / prop("Total Tasks") * 100), 0)` | Calculated progress |
| **Tasks** | Relation | → Tasks DB | Related tasks |
| **Total Tasks** | Rollup | Tasks → Count All | Total tasks |
| **Completed Tasks** | Rollup | Tasks → Count where Status = Done | Completed tasks |
| **Key Results** | Text | - | Measurable outcomes |
| **Why** | Text | - | Motivation |
| **Obstacles** | Text | - | Potential challenges |
| **Resources Needed** | Text | - | What's required |
| **Accountability Partner** | Text | - | Who's helping |
| **Reward** | Text | - | Celebration plan |
| **Progress Bar** | Formula | `if(prop("Auto Progress") >= 100, "✅✅✅✅✅ Complete!", if(prop("Auto Progress") >= 75, "🟢🟢🟢🟢⚪ 75%", if(prop("Auto Progress") >= 50, "🟡🟡🟡⚪⚪ 50%", if(prop("Auto Progress") >= 25, "🟠🟠⚪⚪⚪ 25%", "🔴⚪⚪⚪⚪ Started"))))` | Visual progress |
| **Days Remaining** | Formula | `dateBetween(prop("Target Date"), now(), "days")` | Time left |
| **Notes** | Text | - | Additional notes |

### Views

#### 1. **All Goals**
- **View type:** Table
- **Sort:** Target Date (Ascending)
- **Properties shown:** All

#### 2. **Active Goals**
- **View type:** Board
- **Group by:** Status
- **Filter:** Status ≠ Achieved AND Status ≠ Abandoned
- **Sort:** Target Date (Ascending)

#### 3. **By Category**
- **View type:** Table
- **Group by:** Category
- **Filter:** Status ≠ Achieved
- **Sort:** Progress (Descending)

#### 4. **Annual Goals**
- **View type:** Gallery
- **Filter:** Type = Annual
- **Sort:** Progress (Descending)

#### 5. **Quarterly OKRs**
- **View type:** Table
- **Filter:** Type = Quarterly
- **Sort:** Target Date (Ascending)

#### 6. **This Month**
- **View type:** Table
- **Filter:** Target Date is within This Month
- **Sort:** Progress (Descending)

#### 7. **Achieved**
- **View type:** Gallery
- **Filter:** Status = Achieved
- **Sort:** Target Date (Descending)

---

## 📝 DATABASE 6: CONTENT CALENDAR

### Properties

| Property Name | Type | Options/Formula | Description |
|--------------|------|-----------------|-------------|
| **Content Title** | Title | - | Content name |
| **Platform** | Multi-select | YouTube, Instagram, Twitter, LinkedIn, TikTok, Blog, Facebook, Pinterest | Where to publish |
| **Status** | Select | 💡 Idea, 📝 Outline, ✍️ Draft, 📅 Scheduled, 🚀 Published | Content status |
| **Content Type** | Select | Video, Post, Article, Story, Reel, Thread, Carousel, Newsletter | Content format |
| **Publish Date** | Date | Include time | When to publish |
| **Published Date** | Date | - | Actual publish date |
| **Topic** | Select | - | Main topic |
| **Tags** | Multi-select | - | Content tags |
| **Target Audience** | Select | - | Who it's for |
| **Goal** | Select | Awareness, Engagement, Traffic, Sales, Education | Content goal |
| **Views** | Number | - | View count |
| **Likes** | Number | - | Like count |
| **Comments** | Number | - | Comment count |
| **Shares** | Number | - | Share count |
| **Engagement Rate** | Formula | `if(prop("Views") > 0, round((prop("Likes") + prop("Comments") + prop("Shares")) / prop("Views") * 100, 2), 0)` | Engagement % |
| **Performance** | Formula | `if(prop("Engagement Rate") > 5, "🔥 Viral", if(prop("Engagement Rate") > 3, "🟢 Great", if(prop("Engagement Rate") > 1, "🟡 Good", "🔴 Poor")))` | Performance rating |
| **Script/Outline** | Text | - | Content outline |
| **Caption** | Text | - | Post caption |
| **Hashtags** | Text | - | Hashtags to use |
| **Thumbnail** | Files & Media | - | Thumbnail image |
| **Assets** | Files & Media | - | Related files |
| **URL** | URL | - | Published link |
| **Notes** | Text | - | Additional notes |

### Views

#### 1. **Content Calendar**
- **View type:** Calendar
- **Date property:** Publish Date
- **Filter:** Status ≠ Idea
- **Properties shown:** Content Title, Platform, Status

#### 2. **Kanban Board**
- **View type:** Board
- **Group by:** Status
- **Sort:** Publish Date (Ascending)

#### 3. **This Week**
- **View type:** Table
- **Filter:** Publish Date is within This Week
- **Sort:** Publish Date (Ascending)

#### 4. **Ideas Bank**
- **View type:** Gallery
- **Filter:** Status = Idea
- **Sort:** Created Time (Descending)

#### 5. **By Platform**
- **View type:** Table
- **Group by:** Platform
- **Filter:** Status ≠ Idea
- **Sort:** Publish Date (Descending)

#### 6. **Performance Dashboard**
- **View type:** Table
- **Filter:** Status = Published
- **Sort:** Engagement Rate (Descending)
- **Properties shown:** Content Title, Platform, Views, Engagement Rate, Performance

#### 7. **Top Performers**
- **View type:** Gallery
- **Filter:** Performance = Viral OR Performance = Great
- **Sort:** Engagement Rate (Descending)

---

## 👥 DATABASE 7: CLIENTS

### Properties

| Property Name | Type | Options/Formula | Description |
|--------------|------|-----------------|-------------|
| **Client Name** | Title | - | Client/company name |
| **Contact Person** | Text | - | Main contact |
| **Email** | Email | - | Email address |
| **Phone** | Phone | - | Phone number |
| **Company** | Text | - | Company name |
| **Website** | URL | - | Website URL |
| **Status** | Select | 🎯 Lead, ✅ Active, ⏸️ Inactive, ✨ Past, ❌ Lost | Client status |
| **Industry** | Select | - | Industry type |
| **Projects** | Relation | → Projects DB | Related projects |
| **Total Projects** | Rollup | Projects → Count All | Project count |
| **Active Projects** | Rollup | Projects → Count where Status ≠ Completed | Active project count |
| **Total Revenue** | Rollup | Projects → Sum of Revenue | Total revenue |
| **Contract Status** | Select | ✅ Signed, ⏳ Pending, 📝 Draft, ❌ Expired | Contract status |
| **Contract Start** | Date | - | Contract start date |
| **Contract End** | Date | - | Contract end date |
| **Retainer Amount** | Number | Currency: $ | Monthly retainer |
| **Payment Terms** | Select | Net 15, Net 30, Net 60, Upfront, 50/50, Milestone | Payment terms |
| **Last Contact** | Date | - | Last communication |
| **Next Follow-up** | Date | - | Next scheduled contact |
| **Communication Log** | Text | - | Notes on interactions |
| **Address** | Text | - | Physical address |
| **Social Media** | Text | - | Social profiles |
| **Referral Source** | Select | - | How they found you |
| **Priority** | Select | 🔴 High, 🟡 Medium, 🟢 Low | Client priority |
| **Satisfaction** | Select | 😍 Excellent, 😊 Good, 😐 Neutral, 😞 Poor | Client satisfaction |
| **Testimonial** | Text | - | Client testimonial |
| **Files** | Files & Media | - | Contracts, docs |
| **Notes** | Text | - | Additional notes |

### Views

#### 1. **All Clients**
- **View type:** Table
- **Sort:** Client Name (Ascending)
- **Properties shown:** All

#### 2. **Active Clients**
- **View type:** Gallery
- **Filter:** Status = Active
- **Sort:** Total Revenue (Descending)

#### 3. **Leads**
- **View type:** Board
- **Filter:** Status = Lead
- **Group by:** Priority
- **Sort:** Last Contact (Descending)

#### 4. **By Status**
- **View type:** Board
- **Group by:** Status
- **Sort:** Total Revenue (Descending)

#### 5. **Follow-ups Needed**
- **View type:** Table
- **Filter:** Next Follow-up is not empty AND Next Follow-up is before or on Today
- **Sort:** Next Follow-up (Ascending)

#### 6. **Top Clients**
- **View type:** Table
- **Filter:** Status = Active
- **Sort:** Total Revenue (Descending)
- **Limit:** 10

#### 7. **Contract Renewals**
- **View type:** Table
- **Filter:** Contract End is within Next Month
- **Sort:** Contract End (Ascending)

---

## 📚 DATABASE 8: KNOWLEDGE BASE

### Properties

| Property Name | Type | Options/Formula | Description |
|--------------|------|-----------------|-------------|
| **Title** | Title | - | Note title |
| **Type** | Select | 📝 Note, 📚 Resource, 💡 Idea, 📖 Article, 🎥 Video, 🎧 Podcast, 📊 Research | Content type |
| **Category** | Multi-select | Business, Marketing, Design, Development, Productivity, Finance, Health, Personal | Categories |
| **Tags** | Multi-select | - | Custom tags |
| **Status** | Select | 📥 To Review, 📖 Reading, ✅ Completed, ⭐ Reference | Status |
| **Source** | URL | - | Original source |
| **Author** | Text | - | Content author |
| **Date Added** | Date | - | When added |
| **Date Reviewed** | Date | - | Last reviewed |
| **Rating** | Select | ⭐⭐⭐⭐⭐, ⭐⭐⭐⭐, ⭐⭐⭐, ⭐⭐, ⭐ | Quality rating |
| **Key Takeaways** | Text | - | Main insights |
| **Action Items** | Text | - | What to do |
| **Related Notes** | Relation | → Knowledge Base DB | Related notes |
| **Related Projects** | Relation | → Projects DB | Related projects |
| **Files** | Files & Media | - | Attachments |
| **Notes** | Text | - | Full notes |

### Views

#### 1. **All Notes**
- **View type:** Table
- **Sort:** Date Added (Descending)

#### 2. **By Category**
- **View type:** Board
- **Group by:** Category
- **Sort:** Date Added (Descending)

#### 3. **To Review**
- **View type:** Table
- **Filter:** Status = To Review
- **Sort:** Date Added (Ascending)

#### 4. **Reference Library**
- **View type:** Gallery
- **Filter:** Status = Reference
- **Sort:** Rating (Descending)

#### 5. **Ideas Vault**
- **View type:** Gallery
- **Filter:** Type = Idea
- **Sort:** Date Added (Descending)

#### 6. **By Type**
- **View type:** Table
- **Group by:** Type
- **Sort:** Date Added (Descending)

---

## ✨ DATABASE 9: HABITS

### Properties

| Property Name | Type | Options/Formula | Description |
|--------------|------|-----------------|-------------|
| **Habit Name** | Title | - | Habit description |
| **Category** | Select | 🏃 Health, 🧠 Mindset, 💼 Work, 📚 Learning, 🎨 Creative, 💰 Financial | Habit category |
| **Frequency** | Select | Daily, Weekly, Monthly | How often |
| **Time of Day** | Select | Morning, Afternoon, Evening, Anytime | When to do |
| **Duration** | Select | 5min, 10min, 15min, 30min, 1h+ | How long |
| **Streak** | Number | - | Current streak |
| **Best Streak** | Number | - | Longest streak |
| **Total Completions** | Number | - | Total times done |
| **Start Date** | Date | - | When started |
| **Last Completed** | Date | - | Last done |
| **Status** | Select | ✅ Active, ⏸️ Paused, ❌ Stopped | Habit status |
| **Why** | Text | - | Motivation |
| **Trigger** | Text | - | What prompts it |
| **Reward** | Text | - | What you get |
| **Notes** | Text | - | Additional notes |

### Views

#### 1. **Daily Habits**
- **View type:** Table
- **Filter:** Frequency = Daily AND Status = Active
- **Sort:** Time of Day

#### 2. **Weekly Habits**
- **View type:** Table
- **Filter:** Frequency = Weekly AND Status = Active

#### 3. **By Category**
- **View type:** Board
- **Group by:** Category
- **Filter:** Status = Active

#### 4. **Streak Leaderboard**
- **View type:** Table
- **Sort:** Streak (Descending)
- **Filter:** Status = Active

---

## 📅 DATABASE 10: TIME BLOCKS

### Properties

| Property Name | Type | Options/Formula | Description |
|--------------|------|-----------------|-------------|
| **Block Name** | Title | - | Time block name |
| **Date** | Date | Include time | When scheduled |
| **Duration** | Select | 30min, 1h, 2h, 3h, 4h | Block length |
| **Type** | Select | 🎯 Deep Work, 📞 Meetings, 📧 Admin, 🎨 Creative, 🧘 Break, 📚 Learning | Block type |
| **Project** | Relation | → Projects DB | Related project |
| **Tasks** | Relation | → Tasks DB | Related tasks |
| **Energy Level** | Select | ⚡ High, 🔋 Medium, 🪫 Low | Energy required |
| **Location** | Select | Office, Home, Coworking, Cafe, Remote | Where |
| **Status** | Select | ⏳ Planned, 🔄 In Progress, ✅ Completed, ❌ Cancelled | Status |
| **Actual Duration** | Number | - | Actual time spent |
| **Productivity** | Select | 🔥 Excellent, 🟢 Good, 🟡 Average, 🔴 Poor | How productive |
| **Notes** | Text | - | Reflection notes |

### Views

#### 1. **This Week**
- **View type:** Calendar
- **Date property:** Date
- **Filter:** Date is within This Week

#### 2. **Today**
- **View type:** Timeline
- **Filter:** Date = Today
- **Sort:** Date (Ascending)

#### 3. **By Type**
- **View type:** Table
- **Group by:** Type
- **Filter:** Date is within This Week

---

## 🏠 DASHBOARD PAGE STRUCTURE

### Dashboard Components

```
🏠 DASHBOARD
│
├── 👋 Welcome Section
│   ├── Greeting with name
│   ├── Today's date
│   └── Motivational quote
│
├── 📊 Quick Stats
│   ├── Tasks Today (Linked DB)
│   ├── Active Projects (Linked DB)
│   ├── Revenue This Month (Linked DB)
│   └── Goals Progress (Linked DB)
│
├── 🎯 Today's Focus
│   ├── Top 3 Priorities (Manual)
│   ├── Today's Tasks (Linked DB - Filtered)
│   └── Today's Time Blocks (Linked DB - Filtered)
│
├── 📅 This Week
│   ├── Weekly Goals (Manual)
│   ├── This Week's Tasks (Linked DB - Filtered)
│   └── Upcoming Deadlines (Linked DB - Filtered)
│
├── 💰 Financial Snapshot
│   ├── Income This Month (Linked DB - Sum)
│   ├── Expenses This Month (Linked DB - Sum)
│   └── Profit This Month (Formula)
│
├── 🚀 Quick Actions
│   ├── ➕ New Task
│   ├── ➕ New Project
│   ├── ➕ Log Income
│   ├── ➕ Log Expense
│   └── ➕ Quick Note
│
├── 🔗 Quick Links
│   ├── → Projects
│   ├── → Tasks
│   ├── → Finances
│   ├── → Goals
│   ├── → Content
│   ├── → Clients
│   ├── → Knowledge Base
│   ├── → Habits
│   └── → Time Blocking
│
└── 📝 Quick Capture
    └── Inbox for quick notes/ideas
```

---

## 🔗 DATABASE RELATIONS

### Relationship Map

```
PROJECTS ←→ TASKS
PROJECTS ←→ CLIENTS
PROJECTS ←→ INCOME
PROJECTS ←→ EXPENSES
PROJECTS ←→ TIME BLOCKS
PROJECTS ←→ KNOWLEDGE BASE

TASKS ←→ GOALS
TASKS ←→ TIME BLOCKS

CLIENTS ←→ INCOME

CONTENT CALENDAR (standalone)
HABITS (standalone)
```

---

## 📝 TEMPLATE PAGES TO CREATE

### 1. Meeting Notes Template
- Meeting title
- Date & time
- Attendees
- Agenda
- Notes
- Action items (linked to Tasks)
- Next meeting date

### 2. Project Brief Template
- Project name
- Client
- Objectives
- Scope
- Timeline
- Budget
- Team members
- Success criteria

### 3. Weekly Review Template
- Week of [date]
- Wins this week
- Challenges faced
- Lessons learned
- Next week's priorities
- Goals progress
- Gratitude

### 4. Monthly Review Template
- Month & year
- Goals achieved
- Financial summary
- Key metrics
- Highlights
- Lowlights
- Next month's focus

### 5. Client Proposal Template
- Client name
- Project overview
- Scope of work
- Timeline
- Pricing
- Terms & conditions
- Next steps

---

## 🎨 DESIGN ELEMENTS

### Color Scheme Suggestions

**Professional Blue:**
- Primary: #2E5EAA
- Secondary: #4A90E2
- Accent: #7FB3D5

**Creative Purple:**
- Primary: #6B46C1
- Secondary: #9F7AEA
- Accent: #D6BCFA

**Energetic Orange:**
- Primary: #DD6B20
- Secondary: #ED8936
- Accent: #FBD38D

**Minimal Grayscale:**
- Primary: #2D3748
- Secondary: #4A5568
- Accent: #718096

### Icon Recommendations

- Projects: 📁 or 🎯
- Tasks: ✅ or 📝
- Finances: 💰 or 📊
- Goals: 🎯 or 🏆
- Content: 📝 or 🎨
- Clients: 👥 or 🤝
- Knowledge: 📚 or 🧠
- Habits: ✨ or 🔄
- Time: ⏰ or 📅

---

This complete database structure provides everything needed to build a professional, interconnected Notion template system. Each database is designed to work together seamlessly while maintaining flexibility for customization.

