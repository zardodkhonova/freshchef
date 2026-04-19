
# 1.FreshChef (Flask) – AI Cooking Assistant

FreshChef is a web app that helps users generate recipes using ingredients they already have.
The goal is to reduce food waste by creating meals from leftovers, fridge items, and pantry ingredients.

The application is built using Flask (Python) and uses the Groq API to generate recipes with AI.


#2. Main Features

###a.Fridge Image Upload

Users can upload a picture of their fridge.
The app detects ingredients from the image.




###b. Manual Ingredient Input

Users can manually add ingredients and generate recipe based of the ingredients.



###c. Smart Pantry

The app includes a  pantry system where users can store ingredients they commonly have.

Pantry items are saved in a SQLite database and used when generating recipes.

Users can:

* add pantry ingredients
* delete pantry ingredients
* include pantry items automatically in recipe generation



### d.AI Recipe Generator

FreshChef generates recipes using the Groq AI API.

Recipes are created based on:

* detected fridge ingredients
* manually added ingredients
* pantry ingredients

The AI returns structured JSON recipes, which are displayed in recipe lists and detailed recipe pages.



###e.Cooking Mode

Recipes can be followed step-by-step using a cooking mode.

Features:

* step navigation
* optional voice commands using the Web Speech API.



### f.Favorite Recipes

Users can save recipes they like.

Favorites are stored in SQLite and can be accessed later.



### g.AI Chef Chat

While viewing a recipe, users can chat with an AI chef assistant.

The assistant answers questions based on the current recipe.



# Quick Start

## 1. Create Virtual Environment

```bash
python3 -m venv .venv
source .venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```



## 2. Configure Environment

Edit the `.env` file and add your Groq API key:

```
GROQ_API_KEY=your_api_key_here
```

This enables ingredients generation and AI Chef bot.




## 3. Run the App

```bash
python run.py
```

Open in browser:

Welcome page:

```
http://localhost:5051/
```

Main application:

```
http://localhost:5051/app
```



# Project Structure

```
app/
  __init__.py        # Flask app initialization
  config.py          # environment configuration

  routes/            # web routes and API endpoints
  services/          # business logic (AI, recipes, image upload)
  models/            # database models (PantryItem, FavoriteRecipe)
  utils/             # prompts and validators

  templates/         # HTML templates
  static/            # CSS and JavaScript
```




# API Endpoints

Ingredient detection:

```
POST /api/detect-ingredients
```

Generate recipes:

```
POST /api/generate-recipes
```

Recipe assistant chat:

```
POST /api/chat-recipe
```

Pantry management:

```
GET /api/pantry
POST /api/pantry
DELETE /api/pantry/<item>
```

Favorites:

```
GET /api/favorites
POST /api/favorites
DELETE /api/favorites/<id>
```


# Example Request

Generate recipes using curl:

```bash
curl -X POST http://localhost:5051/api/generate-recipes \
-H "Content-Type: application/json" \
-d '{
  "mode": "pantry+fridge",
  "manual_ingredients": [],
  "detected_ingredients": ["egg","tomato"],
  "pantry_ingredients": ["pasta","cheese"],
  "count": 6
}'
```



# Groq API

The project uses the Groq OpenAI-compatible API.

Base URL:

```
https://api.groq.com/openai/v1
```

Endpoint:


/chat/completions


The app enforces JSON-only responses so the recipes can be parsed correctly.



# Future Improvements

Possible improvements for the project:
* nutrition analysis
* meal planning
* shopping list generator

