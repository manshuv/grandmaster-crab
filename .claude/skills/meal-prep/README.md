# 🍽️ Meal Prep & Shopping Assistant

A Claude skill that helps you plan your weekly meals by selecting recipes with varied proteins, generating organized shopping lists, and creating actionable meal prep plans.

## 🎯 What This Skill Does

This skill automatically:
1. **Selects 3 recipes** from your collection with varied proteins (e.g., 1 vegetarian, 1 chicken, 1 fish)
2. **Generates a categorized shopping list** with combined quantities, organized by produce, proteins, dairy, and pantry staples
3. **Creates a meal prep plan** that distinguishes what you can prep on Sunday vs. what needs to be cooked fresh on weeknights
4. **Outputs everything** in a clean, printable markdown file that fits on one sheet of paper (front and back)

## 📁 Repository Structure

```
meal-prep/
├── SKILL.md                           # The skill definition
├── README.md                          # This file
├── recipes/                           # Your recipe collection
│   ├── _RECIPE_TEMPLATE.md           # Template for new recipes
│   ├── grilled-steak-sauce-rof.md    # Example: Beef
│   ├── lemon-herb-chicken.md         # Example: Chicken
│   └── mediterranean-chickpea-bowls.md # Example: Vegetarian
└── weekly-meal-plans/                # Generated meal plans (created automatically)
    └── weekly-meal-plan-YYYY-MM-DD.md
```

## 🚀 Quick Start

### 1. Add Your Recipes
- Store all recipes as `.md` files in the `recipes/` folder
- Use the `_RECIPE_TEMPLATE.md` as a guide
- Format should include:
  - Recipe name as main heading
  - Ingredients section with yield/servings
  - Preparation steps
  - Optional tips section

### 2. Generate Your Weekly Plan
Simply ask Claude:
```
"Create my weekly meal plan"
```

or

```
"Generate this week's meal prep plan"
```

### 3. Print and Use
Claude will create a `weekly-meal-plan-[date].md` file that you can:
- Open and print directly
- Convert to PDF
- View on your phone while shopping

## 📝 Recipe Format

Recipes should follow this markdown structure:

```markdown
# Recipe Name

## Ingredients

**Yield**: 4 servings

- Amount ingredient name
- Amount ingredient name

## Preparation

### Step 1
Step description.

### Step 2
Step description.

## Tips (optional)
Helpful information
```

**Important Notes:**
- Include a `**Yield**: X servings` line (defaults to 4 if missing)
- Use clear, specific ingredient quantities
- Number your preparation steps
- The skill will automatically detect protein type from ingredients

## 🥗 Protein Variety

The skill automatically selects recipes to ensure variety:

- **Vegetarian/Vegan**: No meat, poultry, or fish
- **Chicken**: Chicken breasts, thighs, whole chicken
- **Fish**: Salmon, cod, tilapia, etc.
- **Seafood**: Shrimp, scallops, mussels
- **Beef**: Steaks, ground beef, roasts
- **Pork**: Pork chops, tenderloin, bacon
- **Lamb**: Lamb chops, ground lamb

The skill aims to select 3 different protein types each week for variety.

## 🛒 Shopping List Categories

Your shopping list will be organized into:

### Produce
Fresh vegetables, fruits, herbs, and aromatics

### Proteins
Meat, poultry, fish, tofu, main protein sources

### Dairy & Eggs
Milk, cheese, yogurt, eggs, butter

### Pantry Staples (Check if you have)
- Oils and vinegars
- Dried spices and seasonings
- Salt and pepper
- Flour, sugar, baking supplies
- Soy sauce, hot sauce, condiments
- Canned goods

### Other
Specialty items, wines for cooking, unique ingredients

**Smart Quantity Combining**: If multiple recipes need eggs, the skill will combine them (e.g., "2 eggs + 3 eggs = 5 eggs total")

## 🍳 Meal Prep Strategy

### Sunday Prep (What You Can Do Ahead)
- ✅ Chop vegetables
- ✅ Make marinades and sauces
- ✅ Marinate proteins
- ✅ Pre-measure ingredients
- ✅ Wash and dry greens
- ✅ Make spice blends

### Weeknight Cooking (Must Be Done Fresh)
- 🔥 Final grilling, sautéing, or roasting
- 🔥 Frying or searing
- 🔥 Adding fresh herbs and garnishes
- 🔥 Tossing salads
- 🔥 Plating and serving

## 📋 Example Output

The generated meal plan will look like this:

```markdown
# Weekly Meal Plan - Week of November 25, 2024

## 📋 This Week's Recipes

### Recipe 1: Mediterranean Chickpea Bowls (Vegetarian)
- Servings: 4
- Weeknight: Monday or Tuesday

### Recipe 2: Lemon Herb Roasted Chicken (Chicken)
- Servings: 4
- Weeknight: Wednesday or Thursday

### Recipe 3: Grilled Steak with Sauce Rof (Beef)
- Servings: 4
- Weeknight: Friday

## 🛒 Shopping List
[Organized by category with checkboxes]

## 🍳 Sunday Meal Prep Plan
[Step-by-step prep instructions for each recipe]

## 👩‍🍳 Weeknight Cooking Guide
[Quick cooking instructions for each night]
```

## 💡 Tips for Best Results

1. **Keep Recipes Organized**: Store only recipes you actually want to make in the `recipes/` folder
2. **Include Details**: The more detailed your recipes, the better the meal prep suggestions
3. **Update Regularly**: Add new recipes and remove ones you don't enjoy
4. **Standardize Format**: Use the template for consistency
5. **Note Timing**: Include marinating times and prep times in your recipes

## 🔧 Customization

### Want Different Protein Distribution?
When asking Claude, you can specify:
```
"Create my weekly meal plan with 2 vegetarian recipes and 1 fish recipe"
```

### Need More or Fewer Recipes?
```
"Create a meal plan with 4 recipes this week"
```

### Specific Requests?
```
"Create my weekly meal plan, but I want something quick and easy"
```

## 📊 Skill Features

- ✅ **Automatic Recipe Detection**: Finds all `.md` files in recipes folder
- ✅ **Smart Protein Variety**: Ensures different protein types each week
- ✅ **Quantity Combining**: Intelligently combines ingredient amounts
- ✅ **Category Organization**: Groups shopping items logically
- ✅ **Prep Identification**: Distinguishes advance prep from fresh cooking
- ✅ **Print-Optimized**: Formatted to fit on one sheet (front/back)
- ✅ **Checkbox Lists**: Easy to check off while shopping

## 🐛 Troubleshooting

**Issue**: Skill doesn't find my recipes
- **Solution**: Ensure recipes are `.md` files in the `recipes/` folder

**Issue**: Wrong protein type detected
- **Solution**: Make protein more explicit in ingredients (e.g., "1 pound chicken breast" instead of just "breast")

**Issue**: Shopping list quantities are off
- **Solution**: Use standard measurements in recipes (cups, tablespoons, pounds, etc.)

**Issue**: Meal prep suggestions aren't helpful
- **Solution**: Add more detail to your recipe steps, especially timing and method

## 📚 Additional Resources

- [Claude Skills Documentation](https://code.claude.com/docs/en/skills)
- Recipe format guide: See `_RECIPE_TEMPLATE.md`
- Example recipes in the `recipes/` folder

## 🔄 Version History

- **v1.0.0** (2024-11-21): Initial release
  - Recipe selection with protein variety
  - Categorized shopping list generation
  - Sunday prep vs weeknight cooking identification
  - Print-optimized output format

## 🤝 Contributing

Feel free to:
- Add more example recipes
- Suggest improvements to the output format
- Share tips for better meal prep organization

---

**Happy Meal Prepping! 🥘**
