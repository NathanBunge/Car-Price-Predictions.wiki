# Car Price Predictions

## Data Mining Task:
### Purpose/Motivation
Buying a car can be a large investment, whether new or used. Finding a good deal is often a priority for consumers, and one of the major factor’s effect a deal is value over time. Cars usually can be re-sold later in their life for a portion of what it was originally bought for, and thus, consumers that are on a lookout for a good deal will take into account the car’s depreciation over time.
### Scope
This project aims to predict car prices in both the present and future, essentially predicting their depreciation over time, providing the user with insight on how much their car’s value will lose over time. In addition, other parameters such as location can be changed so that users can see how buying or selling their car in different areas will affect it’s price. 
### Goal
A user will be able to select a car’s make and model, location, year, Kilometers driven, fuel type, transmission type, number of owners, miles per gallon, engine displacement, engine horsepower, and number of seats. They will then be given a predicted price of the car. The user will then be able to change one or more of these parameters to see how it effects the predicted price of the car. 
Use Case: One example of a use case for this program would be that person A is looking for a car X. This car is 2 years old, only has 10,000 KM, and cots $9000. They are also interested in buying car Y, a similar priced car that is made from another manufacturer. It is also 2 years old, has 10,000 KM, and costs $9000. They could run both car X and Y through the program with the current statistics, and it should output $9000 for both cars respectively. However, they could then run the program with the same data but change both odometer values to 150,000 KM driven. The program could then predict car X being valued at $4000, while car Y could be valued at $6000. Even though the cars were worth the same price at the start, car Y retained a lot more of it’s value due to other cars of the same manufacturer retaining more of their values on average.

## Methodology Overview: 
### Dataset
The following data was used to create the models in this project: https://www.kaggle.com/datasets/avikasliwal/used-cars-price-prediction 
Data Wrangling and Cleaning: First, data must be wrangled and cleaned. This is so that extreme outliers can be taken out of the dataset. Also, any cars that have missing data have to either be filled in with similar data or deleted. Finally, values that are numerical need to be converted to be so, and categorical values need to be encoded.

### Compare machine learning models
After wrangling and cleaning, multiple machine learning algorithms will be used to learn and predict car prices. Decision trees, decision forests, nearest neighbor, and regression will be used to predict prices. These will be tested, rated, and compared to each other to determine which preforms the best. The best preforming algorithm will then be used in the final product, which will predict the prices of cars as explained in the previous section.



## Technical Approach:
### Data Wrangling and Cleaning
The screenshot below shows how data was read in, processed, and cleaned. 
First, data was read in from the csv files. Then, some of the columns were dropped because they were not necessary for this project. Next, some of the make and model of cars names were extremely long. One example from the dataset is “BMW X5 2014-2019 xDrive 30d Design Pure Experience 7 Seater”. This has a lot of unnecessary information, because the year, engine type, and seat data are in other columns. So the names were shorted to just 2 words: Make and Model. For the last example, this means we shorted the name to “BMW X5”. Not only is easier to look at, it helps the label encoder that is used in the future.
 

The next screenshot shows how the columns were organized and converted to numerical values if necessary.
 
After column organization, the training and test data were both put into a Pandas Dataframes. This makes working with the data much easier in the future.
  
 

Next, we must assign numerical values to the values that are words, such as Make and model. This is so that the machine learning algorithm that needs numerical values can make a model better. A dictionary is made from all the labels, and then the dictionary is used to encode those labels.
   

The final step in the data processing is returning either the training or testing data.
 
### Comparing Machine Learning models
To save runtime, the best machine model was chosen first. Then, the actual program only uses that model when making predictions, so that all the models are not created every time the program was run. 
A very good article was written already written for this exact dataset, where they compared 5 different machine learning algorithms, and they determined that the Gradient Boosting Regressor had the highest training and testing accuracy. The screenshot below shows their results. 
 
With this information, the current project will use the Gradient Boosting Regressor as it’s main algorithm in making predictions.

Creating Gradient Boosting Regressor Model: Creating the Gradient Boosting Regressor model was fairly straightforward. The sklearn library was used to build the model. 
Model used: https://scikit-learn.org/stable/modules/generated/sklearn.ensemble.GradientBoostingRegressor.html 
The features “X” and labels “y” are passed into the function, and the GBR 
 



## Evaluation:
Evaluating the Gradient Boosting Regressor: The tests.csv dataset was used to evaluate the model. The previous sections already showed how the test data was imported, cleaned, and prepared. Now, using the sets data is as simple as calling model.predict from the sklearn library. 
    
Then, to show the accuracy, various metrics are displayed to terminal, such as error and accuracy. This model had as 99% accuracy on the training data, and 96% accuracy on the testing data.
 
 
The following graphs also show the predictions compared to the actual values.  

Evaluating custom predictions: The evaluation method for custom predictions, such as future predictions, is not as straightforward as the train vs test data. This is because custom predictions do not have actual values to compare to for accuracy. This is due to the fact that the car that is being predicted does not actually exist.
For example, in the use case described in earlier sections involving Person A debating between car A and B, they cannot verify the predictions made on the future of the cars. The only way to verify it would be to drive the car that many miles and then see it’s value over time on the market. 
As a result, the evaluation for the custom predictions must be more subjective more then anything. This will be shown more in the final project section, where screenshots of the program will be shown, as well as example car predictions. 

 
## Final product:
The final product consists of a UI that allows users to select a car’s make and model, location, year, Kilometers driven, fuel type, transmission type, number of owners, miles per gallon, engine displacement, engine horsepower, and number of seats. It will then use the GBR model to predict the price of the given car. The screenshot below shows the program.
 


The next grouping of screenshots shows all of the options that the user can select while making a custom prediction. The categorical values are parsed from the training dataset so that you can pick any of the options, such as the make a model.  
              

The last screenshot showed the predicted price of $5938.61. 
 


Further demonstration of the final program will be shown during the in-class presentation for the project. This will include more examples of predictions, as well as showing how increasing or decreasing each feature will effect the predicted price of a car.

Note: When running the code, it takes a while to build the model. Once the model is built, the graph is displayed. After closing the graph, the actual program window will open.

 
## Sources Used:
https://www.kaggle.com/datasets/austinreese/craigslist-carstrucks-data 
https://www.kaggle.com/datasets/avikasliwal/used-cars-price-prediction 
https://scikit-learn.org/stable/modules/generated/sklearn.ensemble.GradientBoostingRegressor.html 
https://www.kaggle.com/code/winternguyen/used-car-price-estimation-96-accuracy/notebook 

External Libraries Used:
Sklean: https://scikit-learn.org/ 
Pandas: https://pandas.pydata.org/ 
Numpy:  https://numpy.org/ 
Matplot: https://matplotlib.org/ 
Ploty: https://plotly.com/ 
Scipy: https://scipy.org/ 
