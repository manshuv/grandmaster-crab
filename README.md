# 🦀 GrandmasterCrab

**Strategic meal planning meets chess mastery.**

A collection of Claude Agent Skills for intelligent cooking and meal prep. Like a chess grandmaster planning moves ahead, GrandmasterCrab helps you strategize your weekly meals with precision and creativity.

## 📚 Available Skills

### 🍽️ Meal Prep Assistant
**Location**: `.claude/skills/meal-prep/`

A comprehensive meal planning and shopping assistant that:
- Selects 3 recipes weekly with varied proteins (e.g., 1 vegetarian, 1 chicken, 1 fish)
- Generates categorized shopping lists with combined quantities
- Creates meal prep plans distinguishing Sunday prep from weeknight cooking
- Outputs print-friendly meal plans (fits on one sheet, front and back)

**Usage**: Simply ask Claude "Create my weekly meal plan"

**Features**:
- Smart recipe selection with protein variety
- Organized shopping lists (produce, proteins, dairy, pantry staples)
- Prep identification (what to do Sunday vs. weeknight)
- Quantity combining across recipes
- Print-optimized markdown output

📖 [Read the full documentation](.claude/skills/meal-prep/README.md)

## 🚀 Getting Started

### Installation

This repository is already set up for use with Claude Code. The skills are located in `.claude/skills/` and will be automatically available when you use Claude.

### Using Skills

1. **Meal Prep Assistant**:
   ```
   "Create my weekly meal plan"
   ```

2. **Check Available Skills**:
   ```
   "What Skills are available?"
   ```

3. **View Skill Details**:
   ```
   "Tell me more about the meal-prep-assistant skill"
   ```

## 📁 Repository Structure

```
grandmaster-crab/
├── README.md                          # This file
└── .claude/
    └── skills/                        # Skills directory
        └── meal-prep/                 # Meal prep assistant skill
            ├── SKILL.md               # Skill definition
            ├── README.md              # Detailed documentation
            ├── recipes/               # Recipe collection
            │   ├── _RECIPE_TEMPLATE.md
            │   ├── grilled-steak-sauce-rof.md
            │   ├── lemon-herb-chicken.md
            │   └── mediterranean-chickpea-bowls.md
            └── weekly-meal-plans/     # Generated plans (auto-created)
```

## 🎯 What Are Claude Skills?

Claude Skills are a way to extend Claude's capabilities with specific expertise and workflows. They:

- Provide specialized knowledge and instructions
- Can be shared with your team via git
- Reduce repetitive prompting
- Enable consistent, high-quality outputs
- Work automatically when relevant to your task

Learn more: [Claude Skills Documentation](https://code.claude.com/docs/en/skills)

## 📝 Adding Your Own Skills

### Quick Start

1. Create a new skill directory:
   ```bash
   mkdir -p .claude/skills/my-skill-name
   ```

2. Create a `SKILL.md` file:
   ```yaml
   ---
   name: my-skill-name
   description: What this skill does and when to use it
   allowed-tools: Read, grep_search  # Optional: restrict tools
   ---

   # My Skill Name

   ## Instructions
   Clear guidance for Claude...

   ## Examples
   Show how to use the skill...
   ```

3. Test your skill:
   ```
   Ask Claude to use your skill
   ```

### Skill Best Practices

- **Keep focused**: One skill, one purpose
- **Clear descriptions**: Explain when to use it
- **Provide examples**: Show concrete usage
- **Tool restrictions**: Use `allowed-tools` for safety
- **Test thoroughly**: Verify with different scenarios

## 🍳 Meal Prep Skill Details

### Quick Usage

**Add Recipes**: Place markdown files in `.claude/skills/meal-prep/recipes/`

**Generate Plan**: Ask Claude "Create my weekly meal plan"

**Customize**: Specify preferences like "Create a meal plan with 2 vegetarian recipes"

### Recipe Format

```markdown
# Recipe Name

## Ingredients
**Yield**: 4 servings

- Ingredients list...

## Preparation

### Step 1
Instructions...
```

See `_RECIPE_TEMPLATE.md` for the complete template.

### Example Recipes Included

- **Grilled Steak with Sauce Rof** (Beef)
- **Lemon Herb Roasted Chicken** (Chicken)
- **Mediterranean Chickpea Bowls** (Vegetarian)

## 🔧 Customization

### Meal Prep Skill

- Add your own recipes to `recipes/` folder
- Use the template for consistency
- Customize requests: "Create a meal plan with quick recipes" or "I want fish twice this week"

### Adding More Skills

You can add additional skills to `.claude/skills/` following the same pattern:
- One folder per skill
- `SKILL.md` as the main definition
- Supporting files and documentation as needed

## 📚 Resources

- [Claude Code Documentation](https://code.claude.com/docs/en/skills)
- [Agent Skills Best Practices](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/best-practices)
- [Agent Skills Overview](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview)

## 🤝 Contributing

To add new skills or improve existing ones:

1. Create a new skill in `.claude/skills/`
2. Follow the established patterns
3. Include comprehensive documentation
4. Test thoroughly
5. Update this README

## 📄 License

This repository is for personal use. Feel free to adapt and extend as needed.

## 🆘 Support

For questions about:
- **Using skills**: Check the individual skill README files
- **Claude Skills in general**: See [official documentation](https://code.claude.com/docs/en/skills)
- **Meal prep skill**: See [meal-prep README](.claude/skills/meal-prep/README.md)

---

**Checkmate, hunger! Happy cooking! 🦀♟️**
