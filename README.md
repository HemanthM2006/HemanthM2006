## Hi, I'm Hemanth

I'm a 3rd-year Computer Science student in Bengaluru. I like taking a machine learning idea apart until I understand every step, then building it back up myself.

My portfolio, with every project explained and its real results: **[hemanthm.dev](https://hemanthm.dev)**

Right now I'm an AI/ML intern at [AgenticEd Academy](https://agenticedacademy.com), writing their **LLM Fundamentals course**. I started on their [RAG course](https://github.com/AgenticEdOrg/AgenticEd/pull/14), then built interactive labs on how LLMs work. In one of them, I made splitting 2,000 characters of Japanese into tokens go from about 4 seconds to 30 milliseconds.

I'm open to ML and AI internships and jobs: on-site or hybrid in Bengaluru, remote from anywhere else.

### What I've built

**[Scam Call Guard](https://github.com/HemanthM2006/fraud-detection-pipeline)**
Listens to a phone call in Hinglish or English and warns you, while you're still talking, if the caller is trying to scam you. Team project: I trained the autoencoder, XLM-RoBERTa, HingRoBERTa and turn-level models, wrote the rule-based system, and connected the GPT-OSS API as a second opinion.
**97%** of scam calls caught in testing, with **5.6%** of normal calls flagged by mistake. Trained and tested on synthetic calls, not recordings of real people.

**[Plant Disease Detector](https://github.com/HemanthM2006/crop-aware-resnet18-plant-disease)**
A ResNet-18 written from scratch in PyTorch that names 82 diseases across 18 crops, with a separate classifier for each crop. Before trusting the score, I found that 1,397 of the 9,550 test pictures were copies of training pictures, removed them and tested again.
Accuracy **91.16%** on the 8,153 clean pictures.

**[Jet engine life prediction with RNN, GRU and LSTM](https://github.com/HemanthM2006/nasa-cmapss-fd002-rul-lstm-gru)**
Reads the last 30 cycles of an aircraft engine's sensors and estimates how many cycles it has left, using NASA's C-MAPSS FD002 data. I trained a plain RNN, a GRU and an LSTM in PyTorch with the same settings, split by engine so every test engine is one the model has never seen.
The LSTM won: **16.69 RMSE** and **12.55 MAE** on 259 test engines, capped at 125. My earlier [KNN model](https://github.com/HemanthM2006/knn-cmapss-fd002-rul), scored the same way, came within half a cycle: 17.12.

Also: a [character-level RNN that invents names](https://github.com/HemanthM2006/character-level-rnn-name-generator), a [Fashion-MNIST classifier](https://github.com/HemanthM2006/fashion-mnist-classifier-pytorch) (86.57%) and [my first neural network](https://github.com/HemanthM2006/mnist-digit-recognition-pytorch) (97.79% on MNIST). Everything, with how it works: [hemanthm.dev/projects](https://hemanthm.dev/projects/)

### What I'm working on

- The LLM Fundamentals course at AgenticEd
- Writing short [notes](https://hemanthm.dev/notes/) on what my projects got wrong and what the numbers really mean
- Data structures and algorithms on [LeetCode](https://leetcode.com/HemanthM06/)

### Tools I use

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![HTML](https://img.shields.io/badge/HTML-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS-1572B6?style=flat-square&logo=css3&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![C](https://img.shields.io/badge/C-00599C?style=flat-square&logo=c&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)

### Get in touch

I'm open to ML and AI internships. The quickest way to reach me is email or LinkedIn.

[![Email](https://img.shields.io/badge/hemimpana@gmail.com-D14836?style=flat-square&logo=gmail&logoColor=white)](mailto:hemimpana@gmail.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/hemanth-m-349a51329)
[![LeetCode](https://img.shields.io/badge/LeetCode-FFA116?style=flat-square&logo=leetcode&logoColor=black)](https://leetcode.com/HemanthM06/)

<br>

<p>
  <img src="./profile/stats.svg" alt="Hemanth's GitHub stats" height="165">
  <img src="./profile/top-langs.svg" alt="Most used languages" height="165">
</p>
