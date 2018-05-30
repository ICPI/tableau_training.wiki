* When you first import a dataset, check that your variables have imported properly. A general suggestion is to check that your categorical variables, such as country and indicator are set to Dimensions and numerical variables such as FY2017APR/FY2018Q2 and any results/targets/values are set to Measures.
    * Dimensions are color coded blue
    * Measures are color coded green
    * Both Dimensions and Measures can be created into Cacluations within Tableau
    * Both Dimensions and Measures can be given a geographic role. For example, Country is a Dimension and can be given a geographic role in Tableau and Tableau will generate latitude and longitude for that variable if it exists in the OpenStreetMap database.  
* Creating an extract of your dataset within Tableau (or subsetting it prior to importing) will improve processing. You can extract/subset based on indicator, fiscal year, country, etc.
* Name your sheets as you develop them
* Use Captions to show what manipulations were done to create the visual 
* Keep track of calculations - consider using “Calc.” in front of the newly created variable
* Use folders & categories to group variables 
* Review your viz; have someone else review it
* Document why you’re using certain calculations, filters, etc. 
* What was the question you were trying to answer? Did you answer it? Who is the audience for your product? Pilot your dashboards/visuals with others who haven’t been involved in developing the product. 
* Use the Tableau Community Forum - lots of information and questions that you have, that were probably asked already - some may be answered, others you can vote up to encourage Tableau developers to make updates for the next version.
