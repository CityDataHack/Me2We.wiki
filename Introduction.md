CityDataHack March 2018# 

The problem the team chose to work on was Social Isolation

There is limited data available around Social Isolation therefore it has been necessary to combine data available from Tombolo Digital Connector and Space Syntax to understand the connection between Spatial Isolation and Risk factors contributing to Social Isolation.

# Spatial Isolation

The following map shows the roads in Barking and Dagenham by their integration score. The thicker the line the more integrated it is.
![road layer](https://github.com/CityDataHack/Me2We/blob/master/Maps/Road%20network%20Spatial%20Isolation.png)


Using data from Space Syntax it has been possible to aggregate the integration of the roads at LSOA level by taking the mean value from score per road which falls wholly or partially within that LSOA.
![spatial LSOA](https://github.com/CityDataHack/Me2We/blob/master/Maps/Spatial%20Isolation%20LSOA%20level.png)

# Social Isolation Index

Using a revised recipe for social isolation from the Tombolo digital connector a risk of social isolation index was created and mapped at LSOA level (below).

![LSOA Social Isolation](https://github.com/CityDataHack/Me2We/blob/master/Maps/Social%20Isolation%20LSOA%20level.png)



# Development of Socio-Spatial Isolation Matrix

The Spatial risk and Social risk index / scores where classified against each other in tertiles. This was put together in a bivariate choropleth map following the methodology found here [http://www.joshuastevens.net/cartography/make-a-bivariate-choropleth-map/](bivariate choropleth example)

# Here is the Socio-Spatial Isolation map

![Socio-Spatial](https://github.com/CityDataHack/Me2We/blob/master/Maps/Socio-Spatial%20Isolation.png)


# Weather map

The **app** that has been created will store user generated 'weather' data into a database that can be aggregated to ward level to show the average *'feeling'*.

## Weather map plain
![weathermap No back](https://github.com/CityDataHack/Me2We/blob/master/Maps/weather%20map%20no%20base.png)

This data can be compared to the risk matrix that was previously created to get an idea of areas with high risk and poor weather.

## Weather map with background risk 
![weathermap](https://github.com/CityDataHack/Me2We/blob/master/Maps/weather%20map%20with%20matrix.png)