# Questions 1: Introduction/Business Problem
## Determining Which New York City Post Code To Launch a New Spanish Restaurant

A client wishes to determine which area in New York City they should open their new Spanish Restaurant. The restaurant is intended to be an upmarket establishment; however not on the extreme upper end of the scale (Average entrée will be $25-40 USD).
The owner is agnostic to exactly where the restaurant should be, so is open to the restaurant being established in all 5 boroughs.
The owner is convinced due to the celebrity chef that they have partnered with that they will be successful if the restaurant is created in a location that has a high level of foot traffic. The cost of the property lease or staff is not an issue, provided the location can assure a high number of well to do patrons live/visit the area.

Important factors for establishing an upmarket restaurant are as follows:
* The restaurant should be established in an area that has a high number population living the area code. This will provide the restaurant with enough local foot traffic from local residents to ensure its success.
* The area that the restaurant should be established should be safe so people feel safe traveling to the location. Locations where the average salary of the residents is high, generally correlate to areas that have low rate of violent crime.
* The area should have a local populace with a high average household income. This would entail that the local population would have disposable income to enjoy the services offered by the desired establishment.
* Certain areas in New York such as West Village, East Village, Soho and Williamsburg are go-to restaurant destinations. This means they enjoy clients who live locally and also benefit from having clients who live outside of the area coming to visit. Consequently, areas that have a high number of other restaurants is a good place to open a new restaurant as these areas are already on the radar of non-local clients.
* The client does not want to open a restaurant in an area that already has many Spanish restaurants. Ideally, no direct competition would ideal, however, the client is prepared to deal with 1 or 2 competitors if other factors are high
* Setting up a restaurant in areas that have high foot traffic provides free advertising to the establishment. Once an area is selected, the restaurant should be on a street with lots of commerce.

# Question 2: Data 
## What Data will be used for this analysis
The following data will be used to determine which area of New York City the restaurant should be established in:
* Zip Codes: New York City will be broken down into postcodes to determine the best area to establish the restaurant. http://zipatlas.com/ provides a list of zip codes for this purpose
* Population by Zip Code: http://zipatlas.com/ provides population in each zip code. The higher the population, the better the target location.
* Average salary per household: http://zipatlas.com/ provides average salary per household. The higher the average salary, the better the target location.
* Number of Restaurants in Postcode: FourSquare will be used to determine how many restaurants are in each area postcode. A 500m radius will be used as API calls to FourSquare max out at 100. When the results are delivered only venues that have 'restaurant; in the category name will be counted. Fast Food, burger joints, bakeries, etc will not be counted.

All rows from this dataset that have '0' in any category will be excluded as the dataset will be incomplete.

Based on the above criteria, K-means clustering will be used to determine a set of zip codes that have the following categories:
* High local population
* High average household income
* High number of restaurants in the areas to attract non-local clients

The k-mean group size will be set to 10 to determine quite granularly which collection of target postcodes to establish the restaurant.
These will be manually reviewed and classified to determine which cluster is most suitable.
The selected area will have high numbers in all 3 of the above categories.

However, once the cluster has been identified the selected postcode will be the one that has the lowest [Restaurant] / [Population] number.
This will represent the postcode that has the lowest number of restaurants to cater to the local population.

Once the target postcode is selected FourSquare will be used to determine that there are no other Spanish restaurants within a 500m radius of the area.
If a Spanish restaurant is in the postcode, then the next most suitable postcode in the cluster will be targeted. This process will be repeated till a postcode without a Spanish restaurant is found. If all postcodes have Spanish restaurants in a 500m radius then the postcode that has the lowest number of Spanish restaurants will be selected.

Once the postcode has been selected to determine the best street within the postcode to establish the restaurant; a histogram will be created of each street in the zip code listing the number of FourSqaure ‘Drinks’, ‘Coffee’ and ‘Shops’ venues on each street. 
The street with the highest number of commerce on it would be the best place to establish a restaurant.

