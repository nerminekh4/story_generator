# StoryGrow

**Des histoires illustrées pour enfants qui s'adaptent à l'enfant, pas l'inverse.**

On remplit le profil de l'enfant (âge, niveau de lecture, centres d'intérêt, besoins, objectif), on choisit un personnage et un thème : StoryGrow écrit l'histoire, l'illustre scène par scène, la lit à voix haute, pose des questions à choix et garde la trace de ce que l'enfant apprend dans un espace parents.

![Une scène d'histoire : le texte, l'audio et l'illustration générée](docs/img/histoire.jpg)

## Ce que fait l'application

| | |
|---|---|
| **Profil enfant** | Âge (3 à 12 ans), niveau de lecture, centres d'intérêt, besoins (par exemple timidité ou peur du noir), objectif pédagogique. Le vocabulaire et le style de l'histoire en dépendent. |
| **Histoire** | Un LLM (Groq) rend l'histoire en JSON strict : un titre, des scènes, des mots cibles répétés pour la mémorisation, et régulièrement une question avec deux choix. |
| **Illustrations** | Une image par scène, générée par l'API d'inférence Hugging Face (SDXL), en style « livre pour enfants », sans texte ni filigrane. |
| **Audio** | Chaque scène est lue avec gTTS, dans la langue affichée. |
| **6 langues** | Français, anglais, espagnol, italien, arabe et chinois. La traduction passe par Groq, en un seul appel par histoire, puis reste en cache. |
| **Export PDF** | L'histoire et ses images en PDF (ReportLab), dans la langue affichée. |
| **Espace parents** | Histoires générées, mots appris, émotions abordées, choix de l'enfant et historique. |

![L'espace parents : progression, vocabulaire, thèmes](docs/img/espace-parents.jpg)

## Comment ça marche

```mermaid
flowchart LR
    P[Profil enfant<br/>+ thème choisi] --> L[LLM Groq<br/>histoire en JSON]
    L --> V{Validation<br/>Pydantic}
    V --> I[Hugging Face<br/>une image par scène]
    V --> A[gTTS<br/>audio par scène]
    V --> T[Traduction Groq<br/>6 langues]
    I & A & T --> UI[Lecture interactive<br/>Streamlit]
    UI --> C[Choix de l'enfant] --> D[Espace parents]
    UI --> PDF[Export PDF]
```

## Lancer le projet

```bash
git clone https://github.com/nerminekh4/story_generator.git
cd story_generator
python3 -m venv .venv && source .venv/bin/activate   # Windows : .venv\Scripts\activate
pip install -r requirements.txt

cp .env.example .env          # puis renseigner GROQ_API_KEY et HF_API_TOKEN
streamlit run app.py
```

**Sans clé API**, l'interface s'ouvre quand même : le bouton **Revoir la dernière histoire** relit l'histoire enregistrée dans `outputs/` (texte, audio et illustration de la première scène), ce qui suffit pour une démonstration.

## Organisation du code

```
app.py                       interface principale (profil, création, lecture, choix, PDF)
pages/2_Dashboard_Parents.py espace parents
story/
  models.py                  modèles Pydantic : profil, scène, histoire
  prompts.py                 consignes envoyées au LLM
  story_generator.py         génération de l'histoire (Groq, JSON strict)
  image_generator.py         illustrations (Hugging Face)
  tts.py                     audio (gTTS)
  translator.py              traduction (Groq)
  export_pdf.py              export PDF (ReportLab)
  profile_store.py           profil enregistré
  progress_store.py          progression de l'enfant
outputs/                     dernière histoire, images, audio, PDF
```

## Pile technique

Python · Streamlit · Groq (Llama 3.3 70B) · Hugging Face Inference (SDXL) · gTTS · ReportLab · Pydantic

## Pistes d'amélioration

- Que les choix de l'enfant changent vraiment la scène suivante (petite arborescence narrative).
- Un profil qui évolue tout seul avec les préférences et la progression.
- Un fond sonore doux et des bruitages selon le lieu de l'histoire.
- Des recommandations d'activités dans l'espace parents.
