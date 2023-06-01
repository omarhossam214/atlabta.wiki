## **Crime Data Analysis in Atlanta**

This project is an analysis of crime data in Atlanta, Georgia. The goal of this project is to provide insights into crime patterns and trends in the city, using data from the Atlanta Police Department.

**Getting Started**

To run this project, you will need to have Jupyter Notebook installed on your local machine. You can download and install Anaconda, which includes Jupyter Notebook, from the following link: https://www.anaconda.com/products/individual

Once you have Jupyter Notebook installed, you can download the project files from the GitHub repository at https://github.com/omarhossam214/atlabta.git

**Data Source**

The data used in this analysis was obtained from the Atlanta Police Department's Open Data Portal, which provides access to a wide range of crime data from 2009 to the present. The data is provided in CSV format, and includes information about the type of crime, the location, the date and time, and other relevant details.

**Analysis**

The analysis of the crime data in Atlanta includes the following steps:

Data Cleaning: The data was cleaned and preprocessed to remove any missing or erroneous values, and to convert the date and time information into a format that can be analyzed.

Data Exploration: Various charts and graphs were created to explore the data and identify any patterns or trends. These included bar charts, pie charts, and heat maps.

Crime Trends Analysis: The data was analyzed to identify trends in crime over time, such as changes in the overall crime rate, seasonal variations, and changes in the types of crimes committed.

Geospatial Analysis: The data was also analyzed geospatially to identify crime hotspots and patterns in different areas of the city. This included creating heat maps and using clustering algorithms to identify areas with high crime rates.

**Clustering Atlanta into Safe and Danger Zones**

In order to divide Atlanta into safe and danger zones, we used the HDBSCAN clustering model. HDBSCAN is a density-based clustering algorithm that identifies clusters of arbitrary shape in a dataset. It works by calculating the density of points in the dataset based on a distance metric and clustering points that are close together into "clumps." HDBSCAN is advantageous over other clustering algorithms because it does not require the user to pre-specify the number of clusters, and can identify clusters of arbitrary shape. It can also detect outliers in the dataset, which is useful for identifying points that are not part of any cluster.

We used the HDBSCAN outliers detector to determine which area has low crime density and identified these as safe zones. We used the remaining areas as danger zones. The resulting map shows the safe and danger zones in Atlanta.

**Results**

The analysis of the crime data in Atlanta revealed several interesting insights, including:

The overall crime rate in Atlanta has been decreasing over the past few years, but there are still areas of the city with high crime rates.
Property crimes, such as theft and burglary, are the most common types of crime in Atlanta.
Crime rates tend to be higher in the summer months, and lower in the winter months.
Certain areas of the city, particularly in the downtown and midtown areas, have higher crime rates than others.

**Conclusion**

This analysis provides valuable insights into crime patterns and trends in Atlanta, and can be used to inform policy decisions and resource allocation for law enforcement agencies in the city. Further analysis could include exploring the relationship between crime rates and socioeconomic factors, as well as the effectiveness of different policing strategies in reducing crime rates.