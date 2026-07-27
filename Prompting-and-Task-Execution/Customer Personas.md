## Lab - Generate Customer Personas

### Lab Overview

#### Objective

In this lab, you'll use Claude to generate customer personas for Aurora Blend, Brew Haven Coffee Co.'s newest premium coffee product.

These personas will be reused throughout the rest of the course when creating marketing campaigns, landing pages, blogs, social media posts, and email campaigns.

#### Business Scenario

Brew Haven Coffee Co. is preparing to launch Aurora Blend, a premium medium-dark roast coffee targeted at customers seeking a high-quality café experience at home.

The marketing department needs detailed customer personas before they can begin creating advertisements and marketing content.

As the company's AI Marketing Associate, you've been asked to use Claude to create these personas.

### Step 1 - Define the Customer Persona Requirements

Use the following prompt for Claude to generate the customer personas:
```
You are a senior marketing strategist working for Brew Haven Coffee Co.

We are preparing to launch a new premium coffee blend named Aurora Blend.

Aurora Blend is positioned as:

• Premium medium-dark roast
• Ethically sourced beans
• Smooth chocolate and caramel flavor notes
• Ideal for professionals working from home
• Subscription available
• Mid-premium pricing

Generate three detailed customer personas.

For each persona include:

- Full Name
- Age
- Occupation
- Income Level
- Location
- Lifestyle
- Daily Routine
- Coffee Consumption Habits
- Pain Points
- Buying Motivations
- Preferred Marketing Channels
- Preferred Social Media Platforms
- Objections before purchasing
- Messaging that would convince them to buy Aurora Blend
```

### Step 2 - Output Formatting

Prompt Claude to output the personas in a markdown table format:
```
Present the personas in a markdown table format with the following columns:
| Full Name | Age | Occupation | Income Level | Location | Lifestyle | Daily Routine | Coffee Consumption Habits | Pain Points | Buying Motivations | Preferred Marketing Channels | Preferred Social Media Platforms | Objections before purchasing | Messaging that would convince them to buy Aurora Blend |
```

### Step 3 - Improve the Prompt

Improve the prompt by narrowing the target audience

```
Modify the personas so they only represent remote professionals between the ages of 25 and 40 who purchase premium coffee online at least once per month.

Include an additional section explaining why each persona is likely to purchase Aurora Blend.
```

### Step 4 - Generate a CSV File

Prompt Claude to generate a CSV file with the following columns:
```
Generate a downloadable CSV file with the following columns for the three customer personas:

Full Name,Age,Occupation,Income Level,Location,Lifestyle,Daily Routine,Coffee Consumption Habits,Pain Points,Buying Motivations,Preferred Marketing Channels,Preferred Social Media Platforms,Objections before purchasing,Messaging that would convince them to buy Aurora Blend
```