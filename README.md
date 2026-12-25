<img src="assets/hero.svg" width="100%" alt="Bruno Vicente. From raw data to working AI. Animation of raw data points turning into linear and logistic regression, clusters, a decision tree, a neural network, a convolutional network, a recurrent network, an autoencoder and transformer attention. Python, C++, SQL, Prolog and HTML.">

<a href="https://www.linkedin.com/in/bruno-vicente-b35563362"><img src="assets/b_linkedin.svg" height="34" alt="LinkedIn"></a>
<a href="https://mail.google.com/mail/?view=cm&amp;fs=1&amp;to=ldgv7757@gmail.com"><img src="assets/b_gmail.svg" height="34" alt="Email me with Gmail"></a>
<a href="https://outlook.live.com/mail/0/deeplink/compose?to=ldgv7757@gmail.com"><img src="assets/b_outlook.svg" height="34" alt="Email me with Outlook or Hotmail"></a>

<br>

<img src="assets/t_about.svg" width="141" alt="About me">

I'm a third-year **Artificial Intelligence and Data Science** student at **Universidade da Beira Interior**, in Portugal. I like understanding how each part of a system connects to the others, from raw data to the final result, and I check what I build with metrics instead of intuition.

My goal is to grow as a data and AI engineer. If you're working on something similar, write to me at **ldgv7757@gmail.com**.

<a href="https://github.com/rafaelantunes04/Autonomous-Driving-With-Machine-Learning"><img src="assets/w_unseen.svg" width="277" alt="I test on data the model never saw"></a>
<a href="https://github.com/BrunoVicente256/Lusoenergia"><img src="assets/w_base.svg" width="277" alt="I compare against simple baselines"></a>
<a href="https://github.com/BrunoVicente256/llm-interrogation-game"><img src="assets/w_fail.svg" width="277" alt="I write down what went wrong"></a>

<br>

<img src="assets/t_areas.svg" width="141" alt="What I do">

<a href="https://github.com/BrunoVicente256/Lusoenergia"><img src="assets/a_ml.svg" width="277" alt="Machine learning: forecasting next-day electricity use with scikit-learn"></a>
<a href="https://github.com/rafaelantunes04/Autonomous-Driving-With-Machine-Learning"><img src="assets/a_dl.svg" width="277" alt="Deep learning: agents that learn to drive on their own, with PyTorch and Stable-Baselines3"></a>
<a href="https://github.com/BrunoVicente256/Retail-Vision-Intelligence-System"><img src="assets/a_cv.svg" width="277" alt="Computer vision: inspecting store shelves from photos with Gemini and ChromaDB"></a>
<a href="https://github.com/BrunoVicente256/llm-interrogation-game"><img src="assets/a_llm.svg" width="277" alt="LLMs and RAG: local models that can't make up facts, with Qwen3 and Ollama"></a>
<a href="https://github.com/BrunoVicente256/From-Raw-Detections-to-Real-Intelligence"><img src="assets/a_da.svg" width="277" alt="Data analysis: rebuilding customer paths from sensor data with pandas and networkx"></a>
<img src="assets/a_xai.svg" width="277" alt="Explainable AI: seeing why a model made its prediction, with SHAP, LIME and Grad-CAM">

<br>

<img src="assets/t_race.svg" width="240" alt="Featured project">

<a href="https://github.com/rafaelantunes04/Autonomous-Driving-With-Machine-Learning"><img src="assets/race.svg" width="100%" alt="Animated race in Monaco using real results: the fine-tuned SAC laps in 106.7 seconds and SAC in 123.3. PPO-LSTM crashes at 40% of the lap and PPO at 37%."></a>

We trained agents on random tracks, then put them on Monaco. The animation uses the times and crash points of a real evaluation run, with each car moving at its average speed.

**[See the autonomous driving project](https://github.com/rafaelantunes04/Autonomous-Driving-With-Machine-Learning)**, built with Godot, PyTorch and Stable-Baselines3 by Rafael Antunes, Lucas Galveias, Gabriel Souza and me.

<br>

<img src="assets/t_projects.svg" width="121" alt="Projects">

<a href="https://github.com/BrunoVicente256/llm-interrogation-game"><img src="assets/p_game.svg" width="418" alt="LLM Interrogation Game: question three suspects in Portuguese, powered by a local LLM. 0 real information leaks in the final runs."></a>
<a href="https://github.com/BrunoVicente256/Lusoenergia"><img src="assets/p_luso.svg" width="418" alt="LusoEnergia, team project: household electricity analysis with forecasting, alarms and a dashboard. 5.4 kWh average next-day error."></a>
<a href="https://github.com/BrunoVicente256/Retail-Vision-Intelligence-System"><img src="assets/p_retail.svg" width="418" alt="Retail Vision: shelf inspection with a multimodal model and RAG. Issue detection went from 17.5% to 40% by changing the prompt."></a>
<a href="https://github.com/BrunoVicente256/From-Raw-Detections-to-Real-Intelligence"><img src="assets/p_raw.svg" width="418" alt="From Raw Detections: 10,583 full customer journeys rebuilt from 250,015 anonymous sensor events."></a>

<br>

<img src="assets/t_tools.svg" width="80" alt="Tools">

<a href="https://github.com/BrunoVicente256?tab=repositories"><img src="assets/s_data.svg" width="418" alt="Data: pandas, NumPy, scikit-learn, statsmodels, Matplotlib, Plotly"></a>
<a href="https://github.com/BrunoVicente256?tab=repositories"><img src="assets/s_dl.svg" width="418" alt="Deep learning: PyTorch, Stable-Baselines3, Godot"></a>
<a href="https://github.com/BrunoVicente256?tab=repositories"><img src="assets/s_llm.svg" width="418" alt="LLMs: Ollama, Gemini API, ChromaDB, RAG"></a>
<a href="https://github.com/BrunoVicente256?tab=repositories"><img src="assets/s_apps.svg" width="418" alt="Apps: Streamlit, Flask, Jupyter, Git"></a>

<br>

<img src="assets/t_question.svg" width="182" alt="Question me">

In my game, suspects can only answer with facts. The same rule applies here.

#### What went wrong?

Quite a lot, and it's all in the repositories:

- The PPO agents got stuck on level 2 of training and never finished Monaco.
- In the game, Qwen3 gets 98.8% on the question set I used to tune it, but only 52.8% on the one I wrote after the code was done. The second number is the honest one.
- The best Retail Vision prompt still misses 60% of the issues.
- In LusoEnergia, a plain 7-day average forecast the next day as well as our best model.

#### Why don't you let the LLM answer on its own?

In the first version of the game I did, and I couldn't guarantee that the answers matched the case. Now the model only classifies the question, and Python builds the answer from a catalogue I wrote by hand.

#### What are you studying now?

Neural networks and deep learning, natural language processing, interpretability and causality, and audiovisual data processing.
