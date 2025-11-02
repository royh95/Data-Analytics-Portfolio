🏥 1. Medical Cost Data Analysis
Objective:
Explore the relationships between demographic and lifestyle factors (age, BMI, smoking status, region) and overall medical costs, and build a predictive regression model.
Key Analyses:
Data preprocessing and cleaning (tidyverse)
Normality checks (Shapiro–Wilk test)
Variance homogeneity check (Levene’s Test)
Non-parametric testing (Wilcoxon rank-sum test for smokers vs. non-smokers)
ANOVA with Tukey’s HSD for regional differences
Multiple Linear Regression modeling
Findings:
Smokers incur significantly higher medical costs.
Age and BMI are strong predictors of cost.
Regional differences are minimal except between the Southeast and Southwest.
Regression model predictions closely match realistic expectations.
Tools: R, tidyverse, ggplot2, car, MASS, GGally
🐚 2. APA Statistical Analysis – Abalone Dataset
Objective:
Conduct a formal APA-style statistical analysis on the Abalone dataset to assess differences in mean shell height across sexes.
Key Analyses:
Conducted ANOVA to test mean height differences by sex
Verified model assumptions using residual plots
Applied Tukey’s HSD post-hoc test
Reported results in APA format (F-statistics, p-values, confidence intervals)
Findings:
Statistically significant mean height differences exist across all sexes.
Model assumptions were met, with minimal variance concerns.
Provided clear, APA-compliant interpretation of the biological relevance of results.
Tools: R, tidyverse, car, MASS
🚗 3. MTCars Dataset Analysis
Objective:
Analyze the classic mtcars dataset to investigate the relationships between car performance metrics and fuel efficiency (miles per gallon, MPG).
Key Analyses:
Exploratory data visualization (ggplot2)
Correlation analysis between variables such as horsepower, weight, and MPG
Multiple Linear Regression modeling to predict fuel efficiency
Model diagnostics including residual plots, Q–Q plots, and homoscedasticity checks
Comparison of nested models using ANOVA
Findings:
Weight and horsepower are the strongest negative predictors of MPG.
Manual transmission cars generally achieve higher MPG.
Final regression model provides accurate predictions and meets linear model assumptions.
Tools: R, tidyverse, ggplot2, car, dplyr
Interpretation:
The analysis demonstrates the application of linear modeling principles and diagnostic evaluation on a well-known dataset — showcasing both technical understanding and interpretive ability.
🧩 Skills Demonstrated
Data cleaning and preparation
Exploratory Data Analysis (EDA) and visualization
Statistical testing (parametric and non-parametric)
Linear regression and model comparison
ANOVA and post-hoc testing
APA-style scientific reporting
Reproducible research using R Markdown
Communication of statistical insights in both academic and applied contexts
🛠️ How to Run These Projects
Clone or download this repository
Open any .Rmd file in RStudio
Install required packages:
install.packages(c("tidyverse", "ggplot2", "car", "MASS", "GGally", "dplyr"))
Knit each R Markdown file to HTML or PDF to view the full report and outputs
📈 About This Portfolio
These projects represent a blend of academic rigor and applied analytics:
The Medical Cost and MTCars analyses demonstrate practical modeling and decision-making skills.
The APA Abalone study showcases formal statistical writing and methodological precision.
Together, they illustrate a strong foundation in statistical reasoning, reproducibility, and clear communication — essential for both research and professional data roles.
📫 Contact
Author: Roy Hartigan
Date: November 2025
Email: royhartigan@gmail.com
Linkedin Profile: https://www.linkedin.com/feed/?trk=guest_homepage-basic_google-one-tap-submit](https://www.linkedin.com/in/roy-hartigan-0b2165188/
Email: (optional)
LinkedIn: (optional)
