# INFO 201

Coursework and the final group project for INFO 201 at the University of Washington.

## View the work

- [Course website](https://faltunuw.github.io/INFO201/)
- [Kickstarter assignment](https://faltunuw.github.io/INFO201/A7-Kickstarter.html)
- [Final group project: Twitter bot analysis and dashboard](https://faltunuw.github.io/INFO201/final-project/FinalProject_DataAnalysisandDashboard.html)

## Final group project

The project examines Twitter account and bot activity, including follower counts, following counts, geographic regions, and follower-level groups. It includes the written analysis, visualizations, and dashboard.

**Group members:** Ethan Larson, Michael Jiang, and Faruk Altun.

- [Quarto source](final-project/FinalProject_DataAnalysisandDashboard.qmd)
- [Rendered report and dashboard](final-project/FinalProject_DataAnalysisandDashboard.html)

The final project was originally maintained in [Final-Group-Project-twitter-bot-analysis-dashboard](https://github.com/faltunUW/Final-Group-Project-twitter-bot-analysis-dashboard). It was consolidated here with its original commit history and author credits preserved.

## Repository contents

| Location | Contents |
| --- | --- |
| `index.html` | Course website homepage |
| `about.html` | About page |
| `A7-Kickstarter.html` | Rendered Kickstarter assignment |
| `final-project/` | Final group project's Quarto source and rendered HTML |
| `index_files/` and `style.css` | Existing website assets and styles |

## View locally

From the repository folder, run:

```sh
python3 -m http.server 8000
```

Open `http://localhost:8000/`. The HTML reports can be viewed without rerunning the R analysis. Rerendering the final project's `.qmd` requires R, Quarto, the packages listed in the source, and access to its external data sources.
