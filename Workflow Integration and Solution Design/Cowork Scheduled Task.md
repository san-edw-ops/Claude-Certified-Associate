## Lab - Create a Scheduled Project Summary

### Lab Overview

#### Objective

In this lab, you'll use Claude to create a scheduled task that automatically summarizes project updates from your connected Gmail and Notion accounts.

#### Business Scenario

The Aurora Blend launch involves emails, meeting notes, and project documentation spread across multiple applications.

Rather than manually reviewing everything each morning, you'll configure Claude to automatically generate a daily project summary highlighting important updates and upcoming work.

---

### Step 1 - Create a Scheduled Task

Fill with the following details:

`Title`: Daily Briefing for Aurora Blend Launch
`Description`: Automatically summarize updates from Gmail and Notion related to the Aurora Blend launch.

Use the following prompt:

```
Every morning at 9:00 AM, summarize updates from my Gmail and Notion related to Aurora Blend.

Include:

- Key deliverables
- Upcoming tasks
- Important emails
- Project risks

Notify me with a concise daily summary in the form of a "Aurora Blend Summary {yyyy-mm-dd}.docx" word document created in my "Downloads" folder of my device
```

---