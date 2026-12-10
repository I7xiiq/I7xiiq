<!-- ============================================================
  AHMED MAGD: GitHub profile README
  1) Create a PUBLIC repo named exactly like your GitHub username (tick "Add a README").
  2) Upload this README.md AND the whole "assets" folder to the root of that repo.
  3) Done: links are already set to I7xiiq.
============================================================ -->

<div align="center">

<img src="assets/banner.svg" alt="AHMED MAGD: AI Undergraduate" width="100%" />

<br/>

<a href="https://linkedin.com/in/ahmed-magd-43998b37b"><img src="assets/icons/linkedin.svg" width="52" alt="LinkedIn" /></a>&nbsp;
<a href="https://github.com/I7xiiq?tab=repositories"><img src="assets/icons/github.svg" width="52" alt="GitHub" /></a>

</div>

<img src="assets/divider.svg" width="100%" alt="" />

## ✦ About Me

I am a second-year **Artificial Intelligence undergraduate** at Kafrelsheikh University, specializing in turning complex datasets into clear business insights and training foundational Machine Learning models.

- **What drives me:** Understanding how data, algorithms, and models fit together to solve real-world problems. I enjoy moving past basic metrics to uncover deep patterns, structural inefficiencies, and predictive trends.
- **My path:** Currently sharpening my skills in **Exploratory Data Analysis (EDA)** and classical **Machine Learning (ML)**, with upcoming plans to dive deeply into **Natural Language Processing (NLP)** and **Deep Learning (DL)**.
- **Beyond coding:** I maintain strict daily discipline, whether sticking to rigorous technical study schedules or following progression in weight training. I believe continuous, consistent execution is what builds mastery.

<img src="assets/divider.svg" width="100%" alt="" />

## 🛠️ Tech Stack

#### 💻 Languages & Development

<p align="left">
  <img src="assets/icons/python.svg" width="64" alt="Python" />&nbsp;
  <img src="assets/icons/cpp.svg" width="64" alt="C++" />&nbsp;
  <img src="assets/icons/c.svg" width="64" alt="C" />
</p>

**Programming:** Python · C++ · C

#### 📊 Data Science & Machine Learning

<p align="left">
  <img src="assets/icons/pandas.svg" width="64" alt="Pandas" />&nbsp;
  <img src="assets/icons/numpy.svg" width="64" alt="NumPy" />&nbsp;
  <img src="assets/icons/sklearn.svg" width="64" alt="Scikit-Learn" />&nbsp;
  <img src="assets/icons/matplotlib.svg" width="64" alt="Matplotlib" />&nbsp;
  <img src="assets/icons/seaborn.svg" width="64" alt="Seaborn" />&nbsp;
  <img src="assets/icons/opencv.svg" width="64" alt="OpenCV" />
</p>

**Libraries:** Pandas · NumPy · Scikit-Learn · Matplotlib · Seaborn · OpenCV

#### 🌐 Web & Apps

<p align="left">
  <img src="assets/icons/flask.svg" width="64" alt="Flask" />&nbsp;
  <img src="assets/icons/html5.svg" width="64" alt="HTML5" />
</p>

**Web:** Flask · HTML5 Canvas

#### ⚙️ DevOps & Tools

<p align="left">
  <img src="assets/icons/docker.svg" width="64" alt="Docker" />&nbsp;
  <img src="assets/icons/git.svg" width="64" alt="Git" />&nbsp;
  <img src="assets/icons/github.svg" width="64" alt="GitHub" />&nbsp;
  <img src="assets/icons/vscode.svg" width="64" alt="VS Code" />&nbsp;
  <img src="assets/icons/jupyter.svg" width="64" alt="Jupyter" />
</p>

**Tools:** Docker · Git · GitHub · VS Code · Jupyter Notebook

#### 🧠 Technical Foundations

`Data Structures` · `Algorithms` · `Object-Oriented Programming (OOP)` · `Exploratory Data Analysis (EDA)` · `Machine Learning Fundamentals` · `Problem Solving`

<img src="assets/divider.svg" width="100%" alt="" />

## 📂 Featured Projects

<table>
<tr>
<td width="50%" align="center">
<a href="https://github.com/I7xiiq/superstore-eda"><img src="assets/project-superstore.svg" alt="EDA: Superstore Sales" width="100%" /></a>
</td>
<td width="50%" align="center">
<a href="https://github.com/I7xiiq/quickdraw-ml-classifier"><img src="assets/project-quickdraw.svg" alt="Quick, Draw! Sketch Classifier" width="100%" /></a>
</td>
</tr>
<tr>
<td colspan="2" align="center">
<a href="https://github.com/I7xiiq/computer_vision_opencv"><img src="assets/project-opencv.svg" alt="Computer Vision with OpenCV" width="50%" /></a>
</td>
</tr>
</table>

<details>
<summary><b>✦ EDA: Superstore Sales: Business findings & technical highlights</b></summary>

<br>

**Business findings**
- Sales reached **$2.30M** with **$286K** profit (**12.47%** margin). Sales grew **+29%** in 2016 and **+20%** in 2017 after a small dip in 2015 (-2.8%).
- Discounts **above 20%** lose about **$135K** without increasing the quantity bought (it stays around 3.6-4.1 items).
- **Furniture** has a weak **2.49%** margin (vs. about 17% for Technology and Office Supplies), pulled down by **Tables** (-$17.7K) and **Bookcases** (-$3.5K). Tables are profitable with no discount (+$13K) but lose money at 30-50% discounts.
- **Central** is the weakest region (7.92% margin), and **Champions + At Risk** customers drive about **61%** of revenue.

**Technical highlights**
- Fixed the file encoding error (`windows-1252`), cleaned the data, and engineered `Year`, `Month`, `Profit Margin`, and `Shipping Days`.
- `groupby`, `agg`, `pivot_table`, and seaborn heatmaps for category, region, and discount analysis.
- RFM customer segmentation with `qcut` and `np.select`, plus a "Toxic VIP" check for high-sales customers with negative profit.
- Closing section with business insights and recommendations (cap discounts at 20%, fix Furniture pricing, win back At Risk customers).

[**Repository ↗**](https://github.com/I7xiiq/superstore-eda) · [**Live Report ↗**](https://i7xiiq.github.io/superstore-eda/)

</details>

<details>
<summary><b>✦ Quick, Draw! Sketch Classifier: Features & technical highlights</b></summary>

<br>

- **345-class sketch recognition** from the Quick, Draw! dataset, with live **Top-5** probabilities.
- **HOG (Histogram of Oriented Gradients)** feature extraction (9 orientations, 7x7 cells, 2x2 blocks) so the model learns shapes, not raw pixel positions.
- **SGDClassifier** (scikit-learn) with weights exported to NumPy arrays, so inference works across Python and scikit-learn versions without pickle errors.
- **Canvas-to-28x28 preprocessing:** grayscale, invert colors, crop the drawing, center it, resize, and show a live preview of what the model sees.
- **Flask + HTML5 Canvas** web app with mouse and touch drawing, adjustable brush size, Undo, and Clear.

[**Repository ↗**](https://github.com/I7xiiq/quickdraw-ml-classifier)

</details>

<details>
<summary><b>✦ Computer Vision with OpenCV: Topics & technical highlights</b></summary>

<br>

- **Image and video basics:** reading, saving, and webcam capture.
- **Processing:** grayscale, blur, Canny edge detection, resizing, cropping, and image blending.
- **Detection:** color detection and masking, basic shape detection, and face detection in images and live video.
- **Interactive Paint App:** a drawing board built with OpenCV GUI features, with **trackbars** for RGB color and brush radius, and mouse events for smooth drawing.
- **Mobile IP camera stream:** connects to a phone camera over Wi-Fi and streams the feed to the computer.

[**Repository ↗**](https://github.com/I7xiiq/computer_vision_opencv)

</details>

<sub>All projects are academic and learning projects, not production systems.</sub>

<img src="assets/divider.svg" width="100%" alt="" />

## 🎯 Learning Roadmap

<img src="assets/roadmap.svg" width="100%" alt="Roadmap: EDA, Machine Learning, NLP, Deep Learning" />

<br/>

<div align="center">

*Continuous, consistent execution is what builds mastery.*

</div>
