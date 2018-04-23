The base unit of the geonames.org dataset is the GEO.
This is a stripped down GEO from the REST call : http://api.geonames.org/getJSON?geonameId=6252001&username=[insertYourUserName]
```json
{
    "bbox": {
        "east": -66.954811,
        "south": 18.913685,
        "north": 71.390656,
        "west": 172.454697,
        "accuracyLevel": 0
    },
    "asciiName": "United States",
    "astergdem": 532,
    "countryId": "6252001",
    "fcl": "A",
    "srtm3": 543,
    "countryCode": "US",
    "lat": "39.76",
    "fcode": "PCLI",
    "continentCode": "NA",
    "adminCode1": "00",
    "lng": "-98.5",
    "geonameId": 6252001,
    "toponymName": "United States",
    "population": 310232863,
    "wikipediaURL": "en.wikipedia.org/wiki/United_States",
    "adminName5": "",
    "adminName4": "",
    "adminName3": "",
    "adminName2": "",
    "name": "United States",
    "fclName": "country, state, region,...",
    "countryName": "United States",
    "fcodeName": "independent political entity",
    "adminName1": ""
}
```
[[GaiaViz|GaiaViz]] will support a subset of this example
```c
struct NPgvGeo {
  char asciiName[kNPgvGeoMaxAsciiName]
  int countryId;
  char countryCode[kNPgvGeoMaxCountryCode]
  float lat, lon;
  int geonameId;
  char fcode[kNPgvGeoMaxFcode];
  char continentName[kNPgvGeoMaxContinentName];
  double population;
};
typedef struct NPgvGeo NPgvGeo;
typedef NPgvGeo* pNPgvGeo;
```
