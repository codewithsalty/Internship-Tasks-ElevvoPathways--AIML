<p align="center"><a href="https://students-score-predictor.streamlit.app"><img src="assets/readme/hero.svg" width="100%" alt="Elevvo ML Lab: four machine learning apps from one internship"/></a></p>

<p align="center"><a href="https://students-score-predictor.streamlit.app"><img src="assets/readme/stats.svg" width="100%" alt="Task 1 R2 0.989, Task 2 four segments, Task 4 two models, Task 7 five models"/></a></p>

<br/>

<h3><a href="#readme"><img src="assets/readme/s-apps.svg" width="100%" alt="The apps"/></a></h3>

I built these during my AI/ML internship at Elevvo Pathways. Each task has a notebook, trained models and a Streamlit app that takes single inputs or a CSV.

| Task | App | Models | Demo |
|---|---|---|---|
| **1** | [Student score prediction](Task_1_Student_Score_Prediction) | Linear Regression | [Open](https://students-score-predictor.streamlit.app/) |
| **2** | [Customer segmentation](Task_2_Customer_Segmentation) | K-Means, k = 4 | [Open](https://finscore.streamlit.app/) |
| **4** | [Loan approval](Task_4_Loan_Approval_Prediction) | Logistic Regression, Decision Tree | [Open](https://approveyourloan.streamlit.app/) |
| **7** | [Sales forecasting](Task_7_Sales_Forecasting) | Linear, Tree, Forest, XGBoost, LightGBM | [Open](https://forcasting-sales.streamlit.app/) |

<br/>

<h3><a href="#readme"><img src="assets/readme/s-results.svg" width="100%" alt="Results"/></a></h3>

| Task | Metric | Score | Read it with care |
|---|---|---:|---|
| 1 | R2 | 0.989 | Only 25 student records |
| 2 | Inertia | 73,679.79 | 200 mall customers |
| 4 | Accuracy | 100% | Tiny test set of 25, so expect less on real data |
| 7 | R2 | 0.155 | Best was Linear Regression, on synthetic data |

<br/>

<h3><a href="#readme"><img src="assets/readme/s-stack.svg" width="100%" alt="Tech stack"/></a></h3>

<p align="center"><a href="#readme"><img src="assets/readme/stack.svg" width="100%" alt="Python 3.10, scikit-learn, Pandas, NumPy, XGBoost, LightGBM, Plotly, Streamlit"/></a></p>

<br/>

<h3><a href="#readme"><img src="assets/readme/s-start.svg" width="100%" alt="Quick start"/></a></h3>

Use Python 3.10, because the saved models depend on the pinned package versions.

```bash
git clone https://github.com/codewithsalty/Internship-Tasks-ElevvoPathways--AIML.git
cd Internship-Tasks-ElevvoPathways--AIML/Task_1_Student_Score_Prediction
pip install -r requirements.txt
streamlit run app.py
```

Swap the folder name to run another task.

<br/>

<h3><a href="#readme"><img src="assets/readme/s-notes.svg" width="100%" alt="Engineering notes"/></a></h3>

| Problem | Fix |
|---|---|
| Segmentation faults on Streamlit Cloud | Retrained with the exact versions the host runs |
| `No module named numpy._core` | Added a small compatibility shim to each app |
| Task 2 put everyone in one cluster | Removed a scaler the model was never trained with |
| Task 7 could not find its columns | Added store and item inputs to the forecast form |

<br/>

<p align="center"><a href="https://github.com/codewithsalty"><img src="assets/readme/footer.svg" width="100%" alt="Built by Salman Khan"/></a></p>

<p align="center">
  <a href="https://github.com/codewithsalty">GitHub</a> &nbsp;·&nbsp; <a href="https://www.linkedin.com/in/s4lmankhan">LinkedIn</a> &nbsp;·&nbsp; <a href="https://salman-khan.dev">Portfolio</a> &nbsp;·&nbsp; <a href="mailto:codewithsalty@gmail.com">Email</a>
</p>
