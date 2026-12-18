<img src="./frontier/high-noon.svg" width="100%" alt="Syed Muzammil Quadri · Computer Science, AI and machine learning. A revolver twirls above a frontier town at sunset." />

<p align="center">
  <a href="#projects"><img src="./frontier/to-projects.svg" width="31%" alt="Projects" /></a>
  <a href="#skills"><img src="./frontier/to-skills.svg" width="31%" alt="Skills" /></a>
  <a href="#contact"><img src="./frontier/to-contact.svg" width="31%" alt="Contact" /></a>
</p>

I’m **Syed Muzammil Quadri**, a Computer Science student interested in **AI and machine learning**. I like building Android apps and working out why a model gets one example right and another wrong.

Outside of tech, I’m a little curious about live-action role-playing (LARP).

## Projects

<a href="https://github.com/Enshrouded/datasets-and-plots-for-iris-dataset"><img src="./frontier/iris-trail.svg" width="100%" alt="Field note 01 · Open Iris studies, a machine learning project" /></a>

**[Iris studies](https://github.com/Enshrouded/datasets-and-plots-for-iris-dataset)** · Does more tuning give a better classifier? I compared a linear SVM with grid search and randomized search on the same 45 held-out flowers. The simplest model got the most predictions right on this split.

<details>
<summary><strong>Open the field notes</strong> · How much difference did one flower make?</summary>

The baseline classified **45 of 45** correctly. Randomized search got **44** right and grid search got **43** right. Each flower changes the score by about **2.2 percentage points**.

I’d repeat the comparison on several stratified splits before picking a winner. In the notebook, the confusion matrix shows exactly which species the models mixed up.

</details>

[Model comparison](https://github.com/Enshrouded/datasets-and-plots-for-iris-dataset/blob/main/muzammil.ipynb) · [Clustering and graph analysis](https://github.com/Enshrouded/datasets-and-plots-for-iris-dataset/blob/main/1st%20class%208039.ipynb)

<a href="https://github.com/Enshrouded/Asclepius"><img src="./frontier/asclepius-trail.svg" width="100%" alt="Field note 02 · Open Asclepius, an Android prototype in Kotlin" /></a>

**[Asclepius](https://github.com/Enshrouded/Asclepius)** · The NVIDIA API edition of [Qutubuddin’s Android health companion](https://github.com/mqutubm/Asclepius). The Kotlin and Jetpack Compose prototype brings together a wellness dashboard, medication reminders and optional AI-assisted reports. The demo uses a sample account and simulated wearable data.

<details>
<summary><strong>Follow a reminder</strong> · What happens when the time changes?</summary>

The [scheduler](https://github.com/Enshrouded/Asclepius/blob/main/core/reminder/src/main/java/com/health/companion/core/reminder/MedicationReminderScheduler.kt) derives a stable request code from the reminder’s ID. That lets Android replace the existing alarm when the same reminder is rescheduled.

If today’s time has already passed, the next alarm is set for tomorrow. Each alarm fires once. Daily repetition is still an open feature.

</details>

[Dashboard](https://github.com/Enshrouded/Asclepius/blob/main/feature/dashboard/src/main/java/com/health/companion/feature/dashboard/DashboardScreen.kt) · [AI service](https://github.com/Enshrouded/Asclepius/blob/main/core/ai/src/main/java/com/health/companion/core/ai/service/NvidiaHealthAiService.kt) · [Demo setup](https://github.com/Enshrouded/Asclepius#run-a-local-demo)

## Skills

<img src="./frontier/badge-ml.svg" width="25" alt="" align="absmiddle" /> &nbsp; **Machine learning**  
scikit-learn, support vector machines, cross-validation, PCA, LDA and K-means

<img src="./frontier/badge-data.svg" width="25" alt="" align="absmiddle" /> &nbsp; **Data and graphs**  
Python, Jupyter, pandas, NumPy, Matplotlib, NetworkX and PageRank

<img src="./frontier/badge-android.svg" width="25" alt="" align="absmiddle" /> &nbsp; **Android**  
Kotlin, Jetpack Compose, Navigation, coroutines, Flow and OkHttp

## Contact

I’d be happy to compare notebooks, talk about Android development or hear about opportunities in applied machine learning.

<a href="mailto:muzammilsyed640@gmail.com"><img src="./frontier/campfire.svg" width="100%" alt="Send a wire · Email Muzammil" /></a>

<p align="center"><a href="mailto:muzammilsyed640@gmail.com"><strong>muzammilsyed640@gmail.com</strong></a> &nbsp; · &nbsp; <a href="https://github.com/Enshrouded?tab=repositories">All repositories</a></p>
