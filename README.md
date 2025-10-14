# Earthquake_analysis

## Goal
- Analysis: evaluate trends and correlations in the data
- AI Prediction: model predicting the likelihood an earthquake will cause a tsunami based on its geographic location and intensity

## Dataset
File: [earthquake_1995-2023.csv](dataset/earthquake_1995-2023.csv)

Source: I found the dataset on [Kaggle](https://www.kaggle.com/datasets/warcoder/earthquake-dataset) but the source of the data is the USGS (United States Geological Survey), and the information was obtained via API requests ([source](https://earthquake.usgs.gov/earthquakes/search/))

Additional documentation associated with the data are here: [docs](https://earthquake.usgs.gov/data/comcat/)

Datasets contain records of 1000 earthquakes from 5/5/1995 to 1/1/2023. The meaning of all columns is as follows:

- title: title name given to the earthquake
- magnitude: The magnitude of the earthquake
- date_time: date and time
- cdi: The maximum reported intensity for the event range
- mmi: The maximum estimated instrumental intensity for the event
- alert: The alert level - “green”, “yellow”, “orange”, and “red”. The alert level is based on the PAGER earthquake impact scale.
- tsunami: "1" for events in oceanic regions and "0" otherwise
- sig: A number describing how significant the event is. Larger numbers indicate a more significant event. This value is determined on a number of factors, including: magnitude, maximum - MMI, felt reports, and estimated impact
- net: The ID of a data contributor. Identifies the network considered to be the preferred source of information for this event.
- nst: The total number of seismic stations used to determine earthquake location.
- dmin: Horizontal distance from the epicenter to the nearest station
- gap: The largest azimuthal gap between azimuthally adjacent stations (in degrees). In general, the smaller this number, the more reliable is the calculated horizontal position of the - earthquake. Earthquake locations in which the azimuthal gap exceeds 180 degrees typically have large location and depth uncertainties
- magType: The method or algorithm used to calculate the preferred magnitude for the event
- depth: The depth where the earthquake begins to rupture. This depth may be relative to the WGS84 geoid, mean sea-level, or the average elevation of the seismic stations which provided arrival-time data for the earthquake location. The depth is measured in kilometers.
- latitude / longitude: coordinate system by means of which the position or location of any place on Earth's surface can be determined and described
- location: location within the country
- continent: continent of the earthquake hit country
- country: affected country
