# Course Finder

Personalized course recommendations for students · Data Mining Project 2

## التشغيل السريع على Windows وVS Code

1. فك الضغط وافتح مجلد المشروع بالكامل. سيب الكود وملف البيانات في نفس المجلد وبنفس الأسماء.
2. استخدم Python 3.12 مع إضافتي Python وJupyter في VS Code. لو جهازك لسه فيه Python 3.7، اختار 3.12 للمشروع ده.
3. افتح Terminal داخل المجلد ونفّذ الأمرين دول مرة واحدة.

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

4. افتح `6.Flask_Interface.ipynb` واضغط **Select Kernel** واختار Python من مجلد `.venv`، وبعدها **Run All**. الملف السادس بيشغّل اللي قبله بالترتيب. استنى لحد ما تظهر **All interface checks passed** وبعدها **Open Course Finder** تحت آخر خلية.
5. افتح الرابط على نفس الجهاز وسيب النوتبوك شغال. الرابط محلي ورقم المنفذ بيتغير عند إعادة التشغيل. لإيقاف الموقع اختار **Shut Down Kernel**. لو حابب تراجع مرحلة لوحدها افتح نوتبوك المرحلة واضغط **Run All**.

For macOS or Linux with Python 3.12 and the VS Code Python and Jupyter extensions, create the environment with `python3.12 -m venv .venv` and run `.venv/bin/python -m pip install -r requirements.txt`. Select that kernel and run all cells of notebook 6. For standalone JupyterLab, install it in the same environment with `python -m pip install jupyterlab` after activating the environment. Start JupyterLab from this directory.

## تجربة سريعة للمناقشة

- اختار الطالب **S0005** واضغط **Recommend Courses**. جرّب Collaborative Filtering ثم Apriori. افتح **Student history and previous grades** وقارن الكورسات السابقة بالمقترحة. الأرقام درجات ترتيب لكل طريقة ومش نسب نجاح.
- اختار **Intermediate** و**Beginner** وفعّل **Matches Interests** واضغط **Predict**. راجع **Evaluation** وقارن مع التوقع الثابت. **Retrain Models** بيعيد تدريب النموذجين بنفس التقسيم والإعدادات.
- من **Explorer** اختار **Clean course data**. اختار فلتر `completion_status` واكتب `completed`، ثم عمود `study_hours` وعمود تاني `grade` واختر **Scatter** ثم **Apply**. فيه 942 تسجيل مكتمل و817 منهم عندهم القياسين. من تحت الرسم نزّل التقرير أو البيانات أو الرسم.
- جرّب **Try Iris Dataset** أو ارفع CSV أو XLSX. جرّب إزالة التكرار والتعويض أو الحذف، ثم الترميز والتقييس. **Original Dataset** بيرجع الداتا الخام. رفع ملف للاستكشاف مش بيغير بيانات الترشيح أو التدريب.

## Requirements and evidence

| Requirement | Where to find it and what to check |
| --- | --- |
| 3.1 Data exploration | Notebook 1 and Explorer show rows, columns, head, tail, types, numeric and categorical fields, missing cells and descriptive statistics. Upload CSV or XLSX with a header. |
| 3.2 Data quality | Notebook 1 corrects labels, dates and invalid ranges, resolves unambiguous profile values and flags outliers. The app offers text trimming, numeric conversion, duplicate removal, missing-value choices and a quality table. |
| 3.3 Statistical analysis | Notebook 2 reports counts, mean, mode, median, standard deviation, range, group comparisons, correlations, single-variable distributions and relationships involving several variables. |
| 3.4 Visualization | Notebooks 1–5 cover plots before and after preparation. The explorer offers exact filters, counts, histograms, box plots and scatter plots with selectable axes. |
| 3.5 Preprocessing | Notebook 3 encodes ordered levels and multiple interests, computes level gap and interest match, then prepares a separate numeric copy using training medians and Min-Max scaling. Notebook 5 uses balanced classes and preprocessing within validation folds. |
| Project 2 | Notebook 4 ranks unseen courses from earlier completions, grades, hours, ratings and interests. It compares item-based collaborative filtering, pairwise Apriori rules and popularity on identical histories. |
| 3.6 A–B Models | Notebook 5 defines completed versus dropped, groups rows by student, compares depths 3 and 5, and selects a model using grouped validation. |
| 3.6 C–E Evaluation and ensemble | Notebook 5 compares logistic regression, a 100-tree random forest and a constant reference. It includes confusion matrices, accuracy, macro precision, recall and F1, ROC curves, AUC and feature importance. The report discusses limitations and improvements. |
| 3.6 F and 4 Application | Notebook 6 contains the Flask dashboard, course recommendations, profile-based prediction, retraining, comparison, data explorer, cleaning, analysis, visualization, preparation and downloads. |
| 5 Export | Download course records, prepared data, Apriori rules, ranking scores, classifier metrics and fitted models from Downloads. The explorer exports the selected tables, quality checks, descriptive statistics, PNG chart and TXT/PDF reports. |
| 6 Independent tests | Notebook 6 checks Iris CSV and XLSX import, a separate Wine CSV, filtering, prediction, invalid uploads and model reload. The independent browser test below uses a different dataset. |
| 7 Optional features | Automatic field quality checks, an on-demand PDF report and automatic course features in notebook 3. |
| 8 Deliverables | Six source notebooks, the original CSV, Flask app in notebook 6, project report, presentation, this README and dependencies. The hosting account supplies the GitHub URL. |
| 9 Discussion | The report and slides summarize the evidence. Use the demonstration above to discuss the results and limitations. |

## Reproduction

The original input is `student_course_interactions_messy.csv`. Its 1,650 rows include 25 exact duplicates. The cleaned 1,625 rows describe 300 students and 20 courses. The measured table deliberately keeps missing observations when a final grade or other measurement is unavailable. The separate prepared numeric copy uses training medians. Unresolved outcomes never receive invented labels.

We hold out every fifth sorted student ID, starting at index zero. For recommendations, we hide each eligible test student's last completed course by enrollment date and use strictly earlier enrollments. The test includes 50 students. Collaborative filtering hits 17, popularity 8 and Apriori 5. Enrollment dates alone cannot establish actual completion timing.

We use grouped three-fold validation and random state 42 for the classifiers. The 873 training and 219 test enrollments contain both outcomes. On the test set, macro F1 is 0.4301 for the forest, 0.3632 for logistic regression and 0.4645 for always predicting completion. Treat completion prediction as an experiment. The ranking method runs independently.

To repeat the extra browser test, run the following in a separate notebook cell and upload the resulting CSV to Explorer.

```python
from sklearn.datasets import load_diabetes
load_diabetes(as_frame=True).frame.to_csv("independent.csv", index=False)
```

Expect 442 rows and 11 fields. Select `bmi`, Histogram and Min-Max Scaling, then Apply. This is a file compatibility test only. The course models remain unchanged.

The local app accepts requests up to 12 MB and keeps up to five recent explorer sessions in memory. Save downloaded results before restarting the kernel. The app recreates models when run. **Save trained models** downloads a Joblib bundle containing both fitted pipelines, their feature names, the selected model, course statistics, similarities and rules. Keep the course history separately. Only load bundles that you created and trust.

## Team and data source

| Item | Details |
| --- | --- |
| Team member 1 | |
| Team member 2 | |
| Team member 3 | |
| Team member 4 | |
| Team member 5 | |
| Original source and collection method | |
| Permission or license | |

Keep student records private. Confirm the original data source, collection method and permission before wider distribution. The project report includes fillable fields on page 1 for the team and the source.
