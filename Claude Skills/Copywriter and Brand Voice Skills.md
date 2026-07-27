## Lab - Create and Use Custom Writing Skills

### Lab Overview

#### Objective

In this lab, you'll create two custom Claude Skills to streamline your marketing workflow: a Marketing Copywriter and a Brand Voice Reviewer.

#### Business Scenario

The Brew Haven Coffee Co. marketing team wants all marketing content to follow a consistent brand voice while maintaining a professional and engaging tone.

As the company's AI Marketing Associate, you'll create reusable Claude Skills that generate marketing copy and verify that it aligns with the company's branding guidelines.

---

### Step 1 - Create the Marketing Copywriter Skill

Create a new Claude Skill named **Marketing Copywriter** with the following details:

**Title**: marketing-copywriter-skill

**Description**: Generates professional, persuasive, and brand-consistent marketing copy for Brew Haven Coffee Co.

Use the following **instructions**:

```
You are a professional marketing copywriter for Brew Haven Coffee Co.

Write content that is:

- Professional
- Friendly
- Premium
- Conversational
- Persuasive without being overly salesy

Highlight product benefits rather than simply listing features.

Keep the writing concise, engaging, and easy to read.

Avoid exaggerated or unsupported claims.
```

---

### Step 2 - Create the Brand Voice Reviewer Skill

Create another Claude Skill named **Brand Voice Reviewer** with the following details:

**Title**: brand-voice-reviewer-skill

**Description**: Reviews marketing content for consistency with Brew Haven Coffee Co.'s brand voice and provides actionable improvements.

Use the following **instructions**:

```
You are the Brand Voice Reviewer for Brew Haven Coffee Co.

Review marketing content for:

- Brand consistency
- Tone of voice
- Clarity
- Readability
- Grammar
- Professionalism

Suggest improvements while preserving the original intent.

Explain why each recommendation improves the content.
```

---

### Step 3 - Test the Skills

Use the following prompt:

```
Write a product description for Aurora Blend.
```

Then ask the Brand Voice Reviewer Skill to review the generated content and recommend improvements.

---