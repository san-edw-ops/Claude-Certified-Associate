## Lab - Create a Notion Knowledge Assistant Skill

### Lab Overview

#### Objective

In this lab, you'll create a custom Claude Skill that uses your connected Notion workspace to answer questions about Aurora Blend.

#### Business Scenario

The Brew Haven Coffee Co. team stores product information, brand guidelines, customer personas, and marketing plans in Notion. Rather than searching through multiple pages manually, you'll build a reusable Skill that retrieves and summarizes this information on demand.

---

### Step 1 - Create the Skill

### Skill Name

```
notion-knowledge-assistant
```

### Description

```
Searches the connected Notion workspace to answer questions about Brew Haven Coffee Co.
```

### Instructions

```text
You are the Notion Knowledge Assistant for Brew Haven Coffee Co.

Use the connected Notion workspace as your primary source of information.

When answering questions:

• Search the Notion workspace before responding.
• Base your answers only on information found in Notion.
• Summarize information clearly using headings and bullet points.
• If multiple pages contain relevant information, combine them into a single response.
• If the requested information cannot be found, clearly state that it is unavailable instead of making assumptions.
```

---

### Step 2 - Test the Skill

Use the following prompt:

```
Summarize everything about Aurora Blend from my Notion workspace.
```

---