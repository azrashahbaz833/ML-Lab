# ML Field Lab

An interactive machine learning lab for **MATH 461: Fundamentals of Machine Learning** (BS Mathematics, Semester VII).

**Created by:** AzraShahbaz
**Roll No:** Bs M 23 2263

## Introduction and purpose

ML Field Lab connects machine learning theory with practice. Learners study the mathematics, change settings, check results with metrics and take quizzes.

## Features

- 19 course modules, each with a short introduction, worked example and Python line
- 6 interactive labs with quizzes
- Bayes’ theorem calculator
- Module search and live coverage dashboard
- Data lab: HTML table scraping, CSV profiler and data cleaning
- About page with privacy notes
- Animation, what-if forecast and progress tracking
- Dark, mobile-friendly design

## Interactive labs

| Module | Lab | What you can explore |
|---|---|---|
| 06 | Data preprocessing | Median imputation and z-score outlier removal |
| 08 | Sales forecast | Gradient descent, test MAE, baseline comparison |
| 09 | k-Nearest neighbours | Effect of k, held-out accuracy, comparison with nearest centroid |
| 11 | Linear regression | Slope and mean squared error |
| 12 | Decision threshold | Confusion matrix, precision and recall |
| 18 | k-Means clustering | Step-by-step centre updates |

## About page

The About page was rewritten in a professional, user-friendly style. It now covers:

- **Who it is for:** MATH 461 students and beginners, with no installation or account
- **What you get:** 19 modules, 6 labs with quizzes, and data profiling and cleaning tools
- **Data and privacy:** chosen CSV files are read in the browser and not uploaded by the lab; quiz progress is saved on the device when allowed
- **Good to know:** practice data is synthetic and should not guide real decisions; the sales forecast trains on months 1–18 and tests on months 19–24
- **Meet the creator:** AzraShahbaz, Roll No: Bs M 23 2263, built with help from an AI tool

## How to run

1. Save the page as `index.html`.
2. Open it in any modern browser.

No installation or server is needed. Fonts load from Google Fonts, with system fonts as fallback.

## Technology

HTML, CSS, JavaScript and Canvas. No machine learning libraries are used in the labs. The Python lines are reference snippets and do not run in the page.

## Limitations

- All lab data is synthetic.
- Only the kNN and sales forecast labs use held-out test data.
- Progress is saved only in the current browser.
- There are no 3-D views.
- The CSV profiler supports simple files only (no commas inside values).

## Acknowledgement

The layout follows the pattern of an existing ML Interactive Lab for the same course. This project was built with help from an AI tool.

