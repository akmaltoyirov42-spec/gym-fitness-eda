# gym members data — cleaning + EDA

a beginner data analysis project on a gym members dataset (age, gender, BMI, workout type, calories burned, experience level). i cleaned the data, made a couple of new columns, and explored it with charts to find patterns. this was me practicing the basic data workflow — load, clean, explore, visualize.

## what i did

- loaded the dataset and looked at its shape, info, and summary stats
- checked for **missing values** and **duplicate rows**
- made two **derived columns**:
  - `BMI_Category` (underweight / normal / overweight / obese)
  - `Calorie_Level` (low / medium / high based on calories burned)
- then made a bunch of charts to actually understand the data

## some of the charts

age distribution:

![age distribution](images/age_distribution.png)

calories burned by workout type:

![calories by workout](images/calories_boxplot.png)

age vs calories burned (colored by gender):

![age vs calories](images/age_vs_calories.png)

correlation heatmap of the numeric columns:

![correlation heatmap](images/correlation_heatmap.png)

calories burned by experience level:

![experience violin](images/experience_violin.png)

## a few things i noticed

- calories burned depends a lot on workout type and experience level
- there's a clear relationship between age and how many calories people burn
- the numeric features (weight, BMI, session duration) correlate in ways that make sense

## run it

```bash
git clone https://github.com/akmaltoyirov42-spec/gym-fitness-eda.git
cd gym-fitness-eda
pip install -r requirements.txt
jupyter notebook eda.ipynb
```

the notebook reads `data/gym_members.csv` — it's the **Gym Members Exercise Dataset** (available on Kaggle). drop the csv into the `data/` folder and run.

## what's next

- turn the cleaning steps into a reusable function
- predict `Calories_Burned` from the other features with a simple model
- add a few more charts (BMI category counts, gender split per workout)
