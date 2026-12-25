# Wadrobe-AI
An AI stylist app that suggests outfits from the clothes you already own. In development.
# Wardrobe AI

A mobile app that helps you decide what to wear using the clothes you already own.

You add photos of your clothes, tell it where you're going, and it suggests outfits based on the occasion, the weather and what you like.

> **Status:** in development. The screens below are early designs, not the finished app.

<p>
  <img width="78" height="160" alt="image" src="https://github.com/user-attachments/assets/a887c53d-538b-457c-a73d-7d687788951b" />
  <img width="78" height="160" alt="image" src="https://github.com/user-attachments/assets/24611545-4011-4483-b729-b15a195dc3e5" />

</p>

## The plan

- [ ] Add clothes by taking a photo
- [ ] Sort them automatically by type
- [ ] Search your wardrobe in plain words
- [ ] Get outfit suggestions for an occasion
- [ ] Take the weather and personal style into account
- [ ] Save favourite looks to a lookbook
- [ ] Learn from likes and what you actually wear
- [ ] Release on iOS and Android

## How it will work

1. You upload a photo of something you own.
2. In the background, the app finds the garment, works out its type and colour, and saves it to your wardrobe.
3. You ask for an outfit, like "something for a friend's engagement".
4. The stylist puts together a few outfits, checks which pieces go together and ranks them for you.
5. Your likes and wear history improve the next suggestion.

## Architecture

<img width="583" height="493" alt="image" src="https://github.com/user-attachments/assets/fdafa99b-abdf-4dc1-b53d-f080a3c084d3" />


The backend also reads and writes to the database directly for accounts, wardrobe edits and feedback.

## Planned tech

- **App:** React Native, Expo, TypeScript
- **Backend:** Python, FastAPI, background job queue
- **AI:** PyTorch, vision models, image and text embeddings, LangGraph, OpenAI API
- **Data:** PostgreSQL, pgvector, object storage

## Source code

The code is private, so this page is only for sharing progress. If you'd like to know more, email me at harshipaluru@gmail.com.

© 2026 Harshitha Paluru. All rights reserved.
