# Kitabify

**An AI-powered, personalized eBook app for Android**

Kitabify helps time-constrained readers discover a book, read or listen to its curated summary, and check what they remember with book-specific AI quizzes. I designed and built the app for my B.S. Software Engineering final-year project at COMSATS University Islamabad, Sahiwal Campus.

![Read, listen, and learn. The Kitabify summary reader, audio player, and AI quiz are shown with the same demo book.](assets/hero.png)

## Why I built Kitabify

The project focused on readers in Pakistan who want to learn from books in short sessions. Reading or listening, saving an idea, and checking what they understood can mean moving between several apps. I made the book page the starting point for all three activities, so a reader can choose how to spend a session and pick up where they left off.

## The reader journey

| Discover a book | Read at your own pace |
| --- | --- |
| <img src="assets/discover.png" alt="Explore screen showing author portraits, book categories, and familiar titles in Top Picks" width="230"> | <img src="assets/reader.png" alt="Summary reader showing saved progress, chapter text, translation, and reading controls" width="230"> |
| Browse by author or category, search for a title, or start with recommendations informed by your preferences and activity. | Read a chapter-based summary, save highlights, or switch the summary to Urdu. Resume from your saved place on the next visit. |

| Listen to a summary | Check what you remember |
| --- | --- |
| <img src="assets/audio.png" alt="Kitabify audio player with chapter playback and speed controls" width="230"> | <img src="assets/study-quiz.png" alt="Kitabify quiz screen showing a practice question and four answer options" width="230"> |
| Play the narrated summary, jump between segments, or adjust playback speed. | Ask a question about the book, revisit key insights as flashcards or a storyboard, or take a quiz. |

*Screenshots were rendered from Kitabify’s Flutter layouts. Deep Focus is a sample book, and the audio screen shows a simulated playback state. The Discover screen uses original showcase covers for recognizable titles.*

<details>
<summary>Discover portrait credits</summary>

- Cal Newport portrait by Penny Gray Photography, cropped. [Cal Newport’s media kit](https://calnewport.com/media-kit/)
- James Clear portrait by James Clear, cropped. [Original photograph](https://commons.wikimedia.org/wiki/File:James_Clear_in_2010.jpg) · [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- Robert Greene portrait by Author Robert Greene, cropped. [Original photograph](https://commons.wikimedia.org/wiki/File:Robert_Greene_B%26W.jpg) · [CC BY-SA 2.0](https://creativecommons.org/licenses/by-sa/2.0/)

</details>

## Designing the mobile experience

- **Keep the next action easy to find.** The book page puts reading, listening, and asking AI about that title together. A Continue Reading card on Home makes it easy to return to an unfinished summary. Reader groups give readers a place to discuss books.
- **Let readers adjust the experience where they use it.** Text size, line spacing, Urdu translation, and highlights are available inside the reader. The player shows the current segment and keeps skip and speed controls with playback.
- **Give each kind of review its own interface.** Chat supports open-ended book questions, flashcards present short prompts, and quizzes guide readers through one question at a time.

## How I built it

| Area | Implementation and purpose |
| --- | --- |
| Flutter architecture | Feature-based folders organize views, models, providers, and repositories. Provider keeps application state outside the screen widgets. |
| Reading and playback | The reader and the `just_audio` player use a shared continue-reading provider to save a reader’s place as they move through pages or audio segments. |
| Personalization | The hybrid recommender starts with onboarding preferences or popular titles. As activity builds up, it ranks books using content preferences, interaction recency, and patterns across users. Recommendations are cached between updates. |
| Book-specific AI | A callable Firebase Cloud Function builds a prompt from the selected book and review action, then calls Groq. Flutter presents the result as chat, a quiz, flashcards, or a storyboard. |
| Catalog and accounts | Firebase Authentication handles sign-in, Firestore stores app data, and Firebase Storage serves media. A companion Flutter web dashboard supports book and author management. |

## Delivery and evaluation

I led the project’s UI/UX design and implemented the mobile features, including the reader, playback, recommendations, and AI-assisted review. My teammate helped with documentation.

I demonstrated the Android app at the university’s final evaluation. The submitted report documents functional checks across the reader journey, including personalized discovery, reading, audio playback, and book-specific AI review.
