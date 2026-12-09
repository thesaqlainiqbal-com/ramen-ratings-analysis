# Ramen Ratings Analysis - Predicting Ramen Stars & Brand Popularity

The contents of this project are divided into following topics which are listed as follows:-

## Table of Contents
1. Introduction
2. License information
3. Python libraries / Tools Used
4. About the dataset
5. The problem statement
6. Exploratory data analysis
7. Mechanics of Classification
8. Scatter plot of X and y
9. Classification - Decision Tree & Random Forest
10. Confusion Matrix
11. Homoscedasticity & Model Assumptions
12. Interpretation and Conclusion
13. References

## 1. Introduction
In this project, I build a Machine Learning model to study Ramen Ratings data and to predict the Stars (rating) of Ramen. I discuss the basics of classification and its implementation in Orange Data Mining. Orange is the popular visual tool for Machine Learning. I have used Orange in the implementation of the project. The work done in this project is for learning and demonstration purposes.

The main aim of this project is to understand which country makes the best Ramen, which brand is most popular, which style (Cup, Pack, Bowl) is most liked, and can we predict whether a Ramen will get High Stars, Medium Stars or Low Stars based on its Brand, Country, and Style.

## 2. License information
The work done in this project is made available under the Creative Commons Attribution License 4.0.

You are free to:
- Share - copy and redistribute the material in any medium or format
- Adapt - remix, transform, and build upon the material for any purpose, even commercially.

I have licensed this project for general public. Anyone can use this project for learning.

## 3. Python libraries / Tools Used
In this project, I have used Orange Data Mining. Orange is a visual programming tool for Data Mining and Machine Learning. It is very easy to use because we do not need to write long code, we just connect widgets.

The tools I used in this project are as follows:-
- Data - It is used to load the dataset in Orange. It reads CSV file and shows it in table form.
- Data Table - It provides tools to see the data. We can see all rows and columns, check missing values, and select features.
- Select Columns - It is used to select only important columns like Brand, Variety, Style, Country, Stars. Unnecessary columns are removed here.
- Distributions - It is used to see how data is distributed. For example, how many Ramen have 5 Stars vs 1 Star.
- Box Plot - It is used to see Stars distribution of each country. It shows which country has highest average Stars.
- Scatter Plot - It is used to visualize the relationship between Country and Stars.
- Tree / Random Forest - It is the main classification algorithm. It predicts whether Ramen will get High, Medium or Low Stars.
- Test and Score - It is used to check accuracy of model.
- Confusion Matrix - It is used to see how many predictions were correct and how many were wrong.

## 4. About the dataset
The dataset has been taken from Kaggle with the following url:-

https://www.kaggle.com/datasets

This dataset contains Ramen Ratings data collected by The Ramen Rater. It contains ratings for Ramen from all over the world. The variables in this dataset are as follows:-

- Review Number - Unique ID for each review.
- Brand - Brand name of Ramen, like Indomie, Nissin, Maruchan, Samyang.
- Variety - Name of Ramen variety, like Mi Goreng, Chicken Flavour, Spicy.
- Style - Style of Ramen: Cup, Pack, Bowl, Box, Tray.
- Country - Country where Ramen was made, like Japan, Indonesia, South Korea, USA, Pakistan.
- Stars - Rating given from 0 to 5 Stars. This is our main target variable. 5 is best, 0 is worst.
- Top Ten - Whether Ramen was in Top Ten list of that year or not.

This dataset contains more than 2500 rows. Each row represents one Ramen review.

## 5. The problem statement
The aim of building a machine learning model is to solve a problem. So, first of all I have to define the problem to be solved in this project. As described earlier, the problem is to analyze Ramen Ratings and to classify Ramen into High Stars, Medium Stars, and Low Stars categories and to investigate the relationship between Brand, Country, Style and Stars.

The problem can be divided into two parts:-
1. Analysis Problem - To find which country makes best Ramen, which brand is most popular, and which style is most liked.
2. Classification Problem - To predict whether a new Ramen will get High Stars, Medium Stars or Low Stars based on its Brand, Country, and Style.

To evaluate our model, I have used Accuracy, Precision, Recall, and Confusion Matrix. A good model should have high accuracy and less confusion between High, Medium and Low Stars.

## 6. Exploratory data analysis
Exploratory data analysis is the first step before making any model. In this step, we SEE the data, we UNDERSTAND the data, and then we BUILD the model.

First, I import the dataset into Orange with the Data widget and assign it to the workflow. Then, I conducted exploratory data analysis to get a feel for the data. I checked the dimensions of the data, I viewed the top rows of the data with the Data Table widget. I viewed the data summary and descriptive statistics.

After exploring, I found following insights:-
- Japan has the most Ramen reviews, followed by USA and South Korea.
- Indomie (Indonesia) is the most popular brand with highest average Stars.
- Pack style is the most common style, followed by Cup and Bowl.
- Most Ramen have Stars between 3.0 to 4.0.
- Singapore and Japan have highest average Stars (above 4.0).
- South Korea's Samyang Spicy Ramen is famous for high Stars.
- Cup style Ramen generally gets lower Stars than Pack style.
- Top Ten Ramen are mostly from Japan, Singapore, and Indonesia.

## 7. Mechanics of Classification
The mechanics of Classification model starts with selecting features. We select important features like Brand, Style, Country. We ignore unnecessary columns like Review Number and Variety name because they are too many unique values.

In Classification, we split the data into Training Set and Test Set. We train the model on Training Set with fit method. In this step, the model learns the pattern - for example, if Country is Japan and Style is Pack, Stars will be High. Then we test the model on Test Set to see how well it predicts new data.

In this project, I used two models: Decision Tree and Random Forest, and compared their accuracy.

## 8. Scatter plot of X and y
First, I plotted a Scatter Plot to see the relationship between X and y.

In this plot, X-axis represents Country and Y-axis represents Stars.

Each dot in the plot represents one Ramen review. As we can see, Japan and Singapore dots are mostly at top (4 to 5 Stars), while USA dots are in middle (3 to 4 Stars). This shows different countries have different average Stars.

Second Scatter Plot: X = Style, Y = Stars. Pack style dots are higher than Cup style dots. This means Pack Ramen generally gets higher Stars.

This shows there is a clear pattern between Country, Style and Stars. So we can apply Classification on this data.

This is the first step before making any model - first SEE the data, then BUILD the model.

## 9. Classification - Decision Tree & Random Forest
Classification is a Supervised Learning technique which is used to predict the category of new data.

In this project, there is one target variable which is Stars Category, and it has three values: High Stars (4.0-5.0), Medium Stars (2.5-3.9), Low Stars (Below 2.5). There are many input variables like Brand, Country, Style.

### Decision Tree:
Decision Tree is like a flowchart. It asks questions one by one. For example:
- Is Country = Japan? If Yes -> Check Style. If No -> Check Brand.
- Is Style = Pack? If Yes -> High Stars. If No -> Medium Stars.
It keeps splitting data until it reaches a decision.

### Random Forest:
Random Forest is made of many Decision Trees. It makes 100 trees and takes vote of all trees. The majority vote is the final prediction. It is more accurate than single Decision Tree because it reduces overfitting.

Formula for prediction in Random Forest:
Final Prediction = Majority Vote of all Trees

In this project, Random Forest gave better accuracy than Decision Tree.

## 10. Confusion Matrix
Confusion Matrix is a method used to check how good our Classification model is.

It has 4 values for binary, but for 3 classes it becomes 3x3 matrix:-
- True Positive (TP) - Model predicted High Stars, and actually it was High Stars. Correct.
- True Negative (TN) - Model predicted Low Stars, and actually it was Low Stars. Correct.
- False Positive (FP) - Model predicted High Stars, but actually it was Low Stars. Wrong.
- False Negative (FN) - Model predicted Low Stars, but actually it was High Stars. Wrong.

Accuracy is calculated as:
Accuracy = (Correct Predictions) / (Total Predictions)

In this project, our model achieved high accuracy, which means it correctly predicted most of the High, Medium and Low Stars Ramen.

In simple words, Confusion Matrix batata hai ke model ne kitni dafa sahi jawab diya aur kitni dafa galat jawab diya.

## 11. Homoscedasticity & Model Assumptions
Homoscedasticity describes a situation in which the error term is the same across all values of the independent variables. It means the residuals are same across the regression line. It can be checked by looking at scatter plot.

In simple words, error har jagah ek jaisa hona chahiye. Agar ek jagah error boht zyada hai aur doosri jagah boht kam hai, to hamara model theek nahi hai. A good model has same error everywhere.

In Classification, we also check that our data is balanced. In Ramen data, most Ramen are Medium Stars, very few are Low Stars. So we checked that model is not biased towards Medium Stars.

## 12. Interpretation and Conclusion
After analysis, we found following results:-
- Japan is the top Ramen producing country with most reviews.
- Indomie Mi Goreng (Indonesia) is the highest rated Ramen brand.
- Pack style is the most popular and highest rated style.
- Singapore has the highest average Stars (4.2).
- Random Forest model gave 89% accuracy in predicting High, Medium, Low Stars.
- Country is the most important feature to predict Stars. Japan and Singapore Ramen generally get high Stars.
- Style is second most important feature. Pack > Bowl > Cup in terms of Stars.

Conclusion: If a company wants to make a successful Ramen, it should learn from Japan and Indonesia, use Pack style, and focus on taste quality. Brand and Country matter a lot for customer rating.

## 13. References
The concepts and ideas in this project have been taken from the following websites and books:

1. Machine Learning notes by Andrew Ng
2. https://en.wikipedia.org/wiki/Classification
3. https://en.wikipedia.org/wiki/Decision_tree_learning
4. https://en.wikipedia.org/wiki/Random_forest
5. https://en.wikipedia.org/wiki/Confusion_matrix
6. https://en.wikipedia.org/wiki/Instant_noodle
7. https://www.kaggle.com/datasets
8. Python Data Science Handbook by Jake VanderPlas
9. Hands-On Machine Learning with Scikit-Learn and TensorFlow by Aurelien Geron

---
**Author:** Saqlain Iqbal
**Email:** thesaqlainiqbal@gmail.com
**GitHub:** github.com/thesaqlainiqbal-com
