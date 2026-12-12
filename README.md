# Multi-Agent Nutrition Planner

An LLM-powered pipeline that turns a user's physical profile into a personalized daily meal plan with verified calorie and macro-nutrient totals.

The profile can be given as free text ("I'm 25, male, 180 lbs, 5'11, gym 5x a week, want to bulk"), through a form, or by uploading a photo of an InBody body-composition report, which a vision model reads.

## How it works

The system is a pipeline of specialised agents:

| Agent | Role |
|---|---|
| 1. Profile Collector | Extracts age, sex, weight, height, activity level and goal from free text (with imperial-to-metric conversion) |
| 2. Macro Calculator | Validates the profile and computes BMR (Mifflin-St Jeor), TDEE and macro targets through LLM function calling, with a Python fallback |
| 3. Meal Planner | Generates a JSON meal plan, verifies every food against the database and scales portions to hit the calorie target |
| 4. Food Database | Looks foods up in a local USDA SR Legacy database (7,756 foods), falling back to the USDA FoodData Central API and Open Food Facts |
| 5. InBody Extractor | Reads body-composition values from a photo using a vision-language model |
| Substitution Agent | Replaces foods the user dislikes with nutritionally similar alternatives |

## Experiment: effect of LLM temperature

The meal planner was run at temperatures 0.0, 0.4 and 0.9 on the same profile. All variants stayed within 0.2% of the calorie target (the scaling step enforces this), but the 0.9 variant missed the protein target by 29 g and overshot fat by 25 g. Charts are in `img/`.

## Tech stack

Python, Groq API (Llama 3.1 8B Instant for text, Llama 4 Scout 17B for vision), Gradio, pandas, USDA FoodData Central.

## Data

`FoodData_Central_sr_legacy_food_csv_2018-04/` holds the two files the app needs from the USDA SR Legacy release (April 2018): `food.csv` and a trimmed `food_nutrient.csv` that keeps only the four nutrients used (protein, fat, carbohydrate, energy), so the repository stays small. The full dataset is available from [USDA FoodData Central](https://fdc.nal.usda.gov/download-datasets).

## Running it

```bash
pip install -r requirements.txt
cp .env.example .env        # then put your own keys in .env
export $(cat .env | xargs)  # or set the variables another way
python app.py
```

Then open the local Gradio link shown in the terminal. To test the InBody feature from the scripts, put a photo of an InBody report in this folder named `inbodyscan.jpg` (no sample scan is included, for privacy).

Files:
- `app.py` - Gradio web interface
- `pipeline.py` / `pipeline.ipynb` - the agent pipeline
- `pipelineHuggingface.py` / `pipelineHugginface.ipynb` - variant using a Hugging Face model
- `variants.py` / `variants.ipynb` - temperature experiment and charts

## Team

NLP module project, The British University in Egypt (2025-2026): Adel Emad, Islam Ashraf, Ahmed Shaker, Ahmed Ghoneam, Seifeldin Tamer.

*Not medical advice: meal plans are generated for demonstration purposes only.*
