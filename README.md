<img src="./frontier/high-noon.svg" width="100%" alt="Syed Muzammil Quadri · Computer Science, AI and machine learning. A revolver twirls above a frontier town at sunset." />

<p align="center">
  <a href="#projects"><img src="./frontier/to-projects.svg" width="31%" alt="Projects" /></a>
  <a href="#skills"><img src="./frontier/to-skills.svg" width="31%" alt="Skills" /></a>
  <a href="#contact"><img src="./frontier/to-contact.svg" width="31%" alt="Contact" /></a>
</p>

I’m **Syed Muzammil Quadri**, a Computer Science student pursuing a **B.E. in Artificial Intelligence and Machine Learning** at Methodist College of Engineering & Technology in Hyderabad (2024–2028). I like testing how language models run on everyday hardware and building Android apps.

I served as **Public Relations Manager at The Literary Society MCET** from April to September 2026. Outside of tech, I’m a little curious about live-action role-playing (LARP).

## Projects

<a href="https://github.com/holysyed/Syntony"><img src="./frontier/syntony-trail.svg" width="100%" alt="Field note 01 · Open Syntony, an LLM inference benchmark" /></a>

**[Syntony](https://github.com/holysyed/Syntony)** · Does a smaller model footprint mean faster generation? My teammates and I used PyTorch and Hugging Face Transformers to benchmark Qwen2.5-0.5B-Instruct on an RTX 5050 Laptop GPU.

<details>
<summary><strong>Read the benchmark</strong> · When was lower precision worth it?</summary>

We tested FP16, INT8 and INT4 with the key-value cache on and off. In the [published results](https://github.com/holysyed/Syntony/blob/main/results/results.csv), cached FP16 generated text fastest. Cached INT4 used less than half as much peak GPU memory as cached FP16.

For this model and laptop, I’d choose FP16 for throughput and consider INT4 when memory is tight. I’d measure again before making that choice on another GPU.

</details>

[Benchmark code](https://github.com/holysyed/Syntony/tree/main/syntony) · [Compare the six runs](https://github.com/holysyed/Syntony#empirical-benchmark-results-nvidia-rtx-5050)

<a href="https://github.com/Enshrouded/datasets-and-plots-for-iris-dataset"><img src="./frontier/iris-trail.svg" width="100%" alt="Field note 02 · Open Iris studies, a machine learning project" /></a>

**[Iris studies](https://github.com/Enshrouded/datasets-and-plots-for-iris-dataset)** · Does more tuning give a better classifier? I compared a linear SVM with grid search and randomized search on the same 45 held-out flowers. The simplest model got the most predictions right on this split.

<details>
<summary><strong>Open the field notes</strong> · How much difference did one flower make?</summary>

The baseline classified **45 of 45** correctly. Randomized search got **44** right and grid search got **43** right. Each flower changes the score by about **2.2 percentage points**.

I’d repeat the comparison on several stratified splits before picking a winner. In the notebook, the confusion matrix shows exactly which species the models mixed up.

</details>

[Model comparison](https://github.com/Enshrouded/datasets-and-plots-for-iris-dataset/blob/main/muzammil.ipynb) · [Clustering and graph analysis](https://github.com/Enshrouded/datasets-and-plots-for-iris-dataset/blob/main/1st%20class%208039.ipynb)

<a href="https://github.com/Enshrouded/Asclepius"><img src="./frontier/asclepius-trail.svg" width="100%" alt="Field note 03 · Open Asclepius, an Android prototype in Kotlin" /></a>

**[Asclepius](https://github.com/Enshrouded/Asclepius)** · I worked with [Mohammed Qutubuddin Mohtashim](https://github.com/mqutubm/Asclepius) and Mohammed Mubashshir Ali Adeeb on this Android health companion. The NVIDIA API edition brings together a wellness dashboard, medication reminders and optional AI-assisted reports. The demo uses a sample account and simulated wearable data.

<details>
<summary><strong>Follow a reminder</strong> · What happens when the time changes?</summary>

The [scheduler](https://github.com/Enshrouded/Asclepius/blob/main/core/reminder/src/main/java/com/health/companion/core/reminder/MedicationReminderScheduler.kt) derives a stable request code from the reminder’s ID. That lets Android replace the existing alarm when the same reminder is rescheduled.

If today’s time has already passed, the next alarm is set for tomorrow. Each alarm fires once. Daily repetition is still an open feature.

</details>

[Dashboard](https://github.com/Enshrouded/Asclepius/blob/main/feature/dashboard/src/main/java/com/health/companion/feature/dashboard/DashboardScreen.kt) · [AI service](https://github.com/Enshrouded/Asclepius/blob/main/core/ai/src/main/java/com/health/companion/core/ai/service/NvidiaHealthAiService.kt) · [Demo setup](https://github.com/Enshrouded/Asclepius#run-a-local-demo)

## Skills

<img src="./frontier/badge-ai.svg" width="25" alt="" align="absmiddle" /> &nbsp; **Language models**  
PyTorch, Hugging Face Transformers, quantization, KV caching and retrieval-augmented generation (RAG)

<img src="./frontier/badge-ml.svg" width="25" alt="" align="absmiddle" /> &nbsp; **Machine learning**  
scikit-learn, support vector machines, cross-validation, PCA, LDA and K-means

<img src="./frontier/badge-data.svg" width="25" alt="" align="absmiddle" /> &nbsp; **Data and graphs**  
Python, Jupyter, pandas, NumPy, Matplotlib, NetworkX and PageRank

<img src="./frontier/badge-android.svg" width="25" alt="" align="absmiddle" /> &nbsp; **Android**  
Kotlin, Jetpack Compose, Room, Hilt, Firebase, coroutines, Flow and OkHttp

<img src="./frontier/badge-code.svg" width="25" alt="" align="absmiddle" /> &nbsp; **Programming and systems**  
C, SQL, HTML, database management and operating systems

## Contact

I’d be happy to compare notebooks, talk about Android development or hear about opportunities in applied machine learning.

<a href="mailto:muzammilsyed640@gmail.com"><img src="./frontier/campfire.svg" width="100%" alt="Send a wire · Email Muzammil" /></a>

<p align="center"><a href="https://www.linkedin.com/in/syedmuzammilquadri/"><strong>LinkedIn</strong></a> &nbsp; · &nbsp; <a href="mailto:muzammilsyed640@gmail.com"><strong>Email</strong></a> &nbsp; · &nbsp; <a href="https://github.com/Enshrouded?tab=repositories">Repositories</a><br />muzammilsyed640@gmail.com</p>
