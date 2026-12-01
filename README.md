# Kitabify

**An AI-powered, personalized eBook app**

An Android Final Year Project in software engineering at COMSATS University Islamabad, Sahiwal Campus. Kitabify brings book discovery, curated summaries, audio narration, and book-specific study tools into one reading experience.

![Kitabify showcase with the summary reader and the storyboard study view](assets/hero.png)

## Problem

Kitabify was designed for time-constrained readers in Pakistan. A single learning session can span a reader or audio app, a note-taking app, and a separate tool for asking questions or practicing recall. That switching interrupts the reading flow and makes it harder to return to the ideas that matter.

Kitabify puts the next step next to the book. Readers can discover a title, read its curated summary or listen to the narration, and use the book’s study tools to revisit key ideas.

## The reader journey

| Discover | Read |
| --- | --- |
| <img src="assets/discover.png" alt="Kitabify Explore screen with search, authors, and book categories" width="230"> | <img src="assets/reader.png" alt="Kitabify summary reader with progress, chapter navigation, and reading controls" width="230"> |
| Explore books by category or author, or start with recommendations informed by preferences and activity. | Read a chapter-based summary, continue from saved progress, highlight passages, and translate summary text to Urdu. |

| Listen | Study |
| --- | --- |
| <img src="assets/audio.png" alt="Kitabify audio player with chapter playback and speed controls" width="230"> | <img src="assets/study-quiz.png" alt="Kitabify quiz screen showing a practice question and four answer options" width="230"> |
| Listen to narrated summaries with chapter navigation and speed controls. | Ask book-specific questions or review key insights, flashcards, quizzes, and storyboards. |

Reader groups add a place to discuss books and share ideas. The discovery, reading, and audio images come from the submitted FYP report. The quiz and the hero storyboard were rendered from the original Flutter widgets with demo content.

## Engineering decisions

**Separate the interface from app state and data access.** Kitabify organizes its Flutter code by feature, with views, models, view models or providers, and repositories. Provider keeps screen state separate from widgets. Firebase Authentication handles sign-in, Firestore stores app data, and Firebase Storage serves media. A companion Flutter web dashboard supports catalog management for books and authors.

**Personalize discovery with the data available.** The hybrid recommender starts with onboarding preferences or popular items when there is little activity. When readers interact with the app, the ranking combines content preferences, the recency of interactions, and co-occurrence patterns across users. Cached recommendations can be reused between updates.

**Keep AI study tools in the book context.** The mobile client sends a book context and a study action to a callable Firebase Cloud Function. The function builds the prompt and calls Groq. Flutter presents the response in a format suited to the task, such as a quiz or a storyboard, alongside the chat interface.

## Project contribution

I designed the interfaces and implemented Kitabify’s features, including the Flutter reader, recommendation workflow, and AI study tools. My teammate contributed to the project documentation.

The project was presented for final university evaluation. The submitted report documents checks for core workflows, including reading and audio playback, AI-assisted study, and personalized discovery.
