# Kitabify

**An AI-powered, personalized eBook app for Android**

Kitabify helps time-constrained readers discover a book, read or listen to its curated summary, and revisit key ideas with book-specific AI study tools. I designed and implemented the app for my B.S. Software Engineering final-year project at COMSATS University Islamabad, Sahiwal Campus.

![Read, listen, and learn with Kitabify. The summary reader, audio player, and AI quiz show three ways to work through the same book.](assets/hero.png)

## The problem

The project focused on readers in Pakistan who want to learn from books but have limited time. A short session can involve switching between a reading or audio app, a place to save notes, and a tool for asking questions or practicing recall. Kitabify keeps those actions attached to the same book so readers can move from taking in an idea to reviewing it in one session.

## The reader journey

| Discover | Read |
| --- | --- |
| <img src="assets/discover.png" alt="Kitabify Explore screen with search, authors, and book categories" width="230"> | <img src="assets/reader.png" alt="Kitabify summary reader with progress, chapter navigation, and reading controls" width="230"> |
| Explore books by category or author, or start with recommendations informed by preferences and activity. | Read a chapter-based summary, continue from saved progress, highlight passages, and translate summary text to Urdu. |

| Listen | Learn |
| --- | --- |
| <img src="assets/audio.png" alt="Kitabify audio player with chapter playback and speed controls" width="230"> | <img src="assets/study-quiz.png" alt="Kitabify quiz screen showing a practice question and four answer options" width="230"> |
| Listen to narrated summaries with chapter navigation and speed controls. | Ask book-specific questions or review key insights, flashcards, quizzes, and storyboards. |

Reader groups provide a space to discuss books and share ideas. The screenshots show the project’s Flutter layouts rendered with a demo catalog, sample reading and quiz content, and a simulated playback state.

## Engineering decisions

**Separate the interface from app state and data access.** Kitabify organizes its Flutter code by feature, with views, models, view models or providers, and repositories. Provider keeps screen state separate from widgets. Firebase Authentication handles sign-in, Firestore stores app data, and Firebase Storage serves media. A companion Flutter web dashboard supports catalog management for books and authors.

**Personalize discovery with the data available.** The hybrid recommender starts with onboarding preferences or popular items when there is little activity. When readers interact with the app, the ranking combines content preferences, the recency of interactions, and co-occurrence patterns across users. Cached recommendations can be reused between updates.

**Keep AI study tools in the book context.** The mobile client sends a book context and a study action to a callable Firebase Cloud Function. The function builds the prompt and calls Groq. Flutter presents the response in a format suited to the task, such as a quiz or a storyboard, alongside the chat interface.

## Contribution and evaluation

My work covered mobile UI design, feature implementation, and integration of the catalog, recommendation workflow, and AI study tools. My teammate helped with the project documentation. I presented the completed project for final university evaluation. The submitted report documents functional checks for reading and audio playback, AI-assisted study, and personalized discovery.
