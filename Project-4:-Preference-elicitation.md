## Overview
Project 4 focuses on designing a movie recommender that can quickly learn the preferences of a new user using the **IMDB 5000 Movie Dataset**.

The project compares two preference elicitation methods:

- **Pairwise preference elicitation** – the user chooses between two movies.
- **Ranking-based preference elicitation** – the user ranks 10 movies from most preferred to least preferred.

The user study is designed but is **not actually conducted**. The goal is to design a rigorous experimental protocol and implement the corresponding interactive interface.

---

## Task 1: Movie Feature Representation

Each movie is represented using:

- Genres
- Duration
- Release year
- IMDb score
- Content rating

Genres are multi-hot encoded, content ratings are one-hot encoded, and numerical features are standardized.

The user preference is modeled as:

$$
U(x)=w^Tx
$$

where `x` is the movie feature vector and `w` represents the user's latent preferences.

Missing numerical values are replaced using the median before standardization. Actors and directors are excluded from the preference vector to keep the representation compact and suitable for learning from a limited number of interactions.

---

## Task 2: Preference Models

### Bradley-Terry Model
The **Bradley-Terry model** is used for pairwise movie preferences.

The participant is shown two movies and selects the one they would rather watch. The model estimates the user's latent preference vector from these choices.

### Plackett-Luce Model
For ranking multiple movies, the Bradley-Terry model is extended using the **Plackett-Luce model**.

The participant ranks 10 movies from most preferred to least preferred. The ranking is modeled as a sequence of preference choices among the remaining movies.

Both preference elicitation methods estimate the same user preference vector `w`.

---

## Task 3: User Study Design

A **within-subject study design** is used, meaning every participant completes both preference elicitation methods.

To reduce order effects, participants are randomly assigned to one of two orders:

- Pairwise → Ranking
- Ranking → Pairwise

### Study Setup

| Method | Tasks | Movie Exposure |
|---|---:|---:|
| Pairwise | 15 comparisons | 30 movies |
| Ranking | 3 rankings of 10 movies | 30 movies |
| Evaluation | 10 new comparisons | 20 unseen movies |

Movies are selected uniformly at random from the dataset.

Movies used in the final evaluation are kept separate from those used during preference elicitation.

### Research Question
Which preference elicitation method learns a user's movie preferences more effectively and efficiently?

### Evaluation Measures
The two methods are compared using:

- Held-out prediction accuracy
- Negative log loss
- Completion time
- Ease of expressing preferences
- Mental demand
- Confidence in responses

### Participants and Recruitment
If the study were conducted, adult participants familiar with movies could be recruited through university mailing lists, student networks, or online announcements.

Participants provide informed consent and are identified using an anonymous participant ID.

---

## Task 4: Interactive User Study Interface

A complete participant-facing **Django interface** is implemented so that the proposed user study could be conducted in practice.

### Landing Page
The Project 4 landing page provides:

- **Download PDF Report**
- **Start Study**

The PDF report contains the implemented methods for Tasks 1 and 2 and the complete study design for Task 3.

### Participant Information and Consent
Before starting the study, participants are shown:

- Study purpose
- Study procedure
- Privacy information
- Consent option

The study starts only after consent is provided.

### Pairwise Preference Interface
Participants are repeatedly shown two movies and choose the one they would rather watch.

Displayed movie information includes:

- Movie title
- Genres
- Release year
- Duration
- Content rating
- Director, when available

A total of **15 pairwise comparisons** are completed.

### Ranking Preference Interface
Participants are shown a set of **10 movies** and rank them from most preferred to least preferred.

A drag-and-drop interface is used to reorder the movies.

A total of **3 ranking tasks** are completed.

### Post-Condition Questionnaire
After each elicitation method, participants answer a short questionnaire measuring:

- Ease of expressing preferences
- Mental demand
- Confidence in their responses

### Held-Out Evaluation
After both elicitation methods, participants complete **10 additional pairwise comparisons** using movies that were not shown during preference elicitation.

These responses are used to evaluate both learned preference models.

### Completion Page
After completing all study stages, the participant reaches a final completion page.

Study responses are stored using an anonymous participant session.

### Study Workflow

```text
Landing Page
    ↓
Participant Information & Consent
    ↓
First Preference Method
    ↓
Questionnaire
    ↓
Second Preference Method
    ↓
Questionnaire
    ↓
Held-Out Evaluation
    ↓
Model Evaluation
    ↓
Completion Page
```

---

## Key Functionalities

- IMDB 5000 movie metadata preprocessing
- Movie feature extraction and encoding
- Bradley-Terry pairwise preference modeling
- Plackett-Luce ranking preference modeling
- Counterbalanced within-subject study design
- Uniform random movie selection
- Pairwise movie-choice interface
- Drag-and-drop ranking of 10 movies
- Post-condition questionnaires
- Held-out preference evaluation
- Anonymous participant study sessions
- Completion-time measurement
- Automatic PDF report generation
- Downloadable report from the Project 4 landing page