# Kitabify

**An AI-powered, personalized eBook app for Android**

Kitabify helps time-constrained readers discover a book, read or listen to its curated summary, and check what they remember with book-specific AI quizzes. I designed and built the app for my B.S. Software Engineering final-year project at COMSATS University Islamabad, Sahiwal Campus.

![Read, listen, and learn. The Kitabify summary reader, audio player, and AI quiz are shown with the same demo book.](assets/hero.png)

## Why I built Kitabify

The project focused on readers in Pakistan who want to learn from books in short sessions. Reading or listening, saving an idea, and checking what they understood can mean moving between several apps. I designed the book page around that sequence, with the summary, narration, and AI review all available from the same title.

## The reader journey

| Discover a book | Read at your own pace |
| --- | --- |
| <img src="assets/discover.png" alt="Explore screen showing author portraits, book categories, and familiar titles in Top Picks" width="230"> | <img src="assets/reader.png" alt="Summary reader showing saved progress, chapter text, translation, and reading controls" width="230"> |
| Browse by author or category, search for a title, or start with recommendations informed by your preferences and activity. | Read a chapter-based summary, save highlights, or switch the summary to Urdu. Resume from your saved place on the next visit. |

| Listen to a summary | Check what you remember |
| --- | --- |
| <img src="assets/audio.png" alt="Kitabify audio player with chapter playback and speed controls" width="230"> | <img src="assets/study-quiz.png" alt="Kitabify quiz screen showing a practice question and four answer options" width="230"> |
| Play the narrated summary, jump between segments, or adjust playback speed. | Ask a question about the book, revisit key insights as flashcards or a storyboard, or take a quiz. |

*Kitabify’s Flutter screens, rendered with demo content and a sample playback state.*

## Designing the mobile experience

- **Make short sessions easy to resume.** Home surfaces an unfinished title in a Continue Reading card, so readers can return to it without browsing the catalog again.
- **Keep adjustments close to the content.** The reader offers text size, line spacing, highlights, and Urdu translation in the reading view. The player keeps the current segment, skip controls, and playback speed together.
- **Match the interface to the review task.** Chat leaves room for open-ended questions. Flashcards use short prompts, and quizzes present one question at a time. Reader groups give readers a place to discuss books with one another.

## How I built it

| Engineering decision | Implementation | What it enables |
| --- | --- | --- |
| Organize Flutter by feature | Feature folders group views, models, providers, and repositories. Provider manages application state outside screen widgets. | Each feature owns its UI while data access and state stay separate from rendering. |
| Save progress through a shared flow | The summary reader and `just_audio` player write page or playback progress through the same provider. | Home can surface an unfinished title from either mode. |
| Personalize discovery as usage grows | The hybrid recommender starts with onboarding preferences or popular titles, then combines content preferences, recent interactions, and patterns across users. It caches rankings between updates. | New readers have a starting point, and suggestions can adapt as they use the app. |
| Keep AI requests tied to a book | A callable Firebase Cloud Function builds a prompt from the selected book and action, then calls Groq. Flutter displays the response in the matching review view. | Readers can ask a question or practice recall in the context of the title they chose. |

Firebase Authentication handles sign-in, Firestore stores application data, and Firebase Storage serves media. A companion Flutter web dashboard supports book and author management.

## What I delivered

I designed the mobile interface and implemented the Flutter app, from discovery and recommendations through the reader, audio player, and book-specific AI review. My teammate helped prepare the project documentation.

I presented the completed Android app at the university’s final evaluation. The submitted report documents functional checks for the full reader journey, from finding a relevant title to reading or listening to its summary and reviewing what it covered.
