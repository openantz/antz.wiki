Is a visualization of the Earth, its Life, and its resources.
It also has a game component...objectives being:
 - Increasing the biodiversity of the planet
 - Decreasing Environmental Destruction and increasing Environmental Resilience
 - Minimizing conflict between countries / Establishing healthy boundary conditions
 - Decision making and support with comprehension of complex systems
 - Efficient Resource Usage

Data Sources:
 - Geonames.org (Countries and Sub-divisions)
 - http://data.un.org/
 - World Factbook (https://github.com/factbook/factbook.json)
 - Climate Data (https://datahelpdesk.worldbank.org/knowledgebase/articles/902061-climate-data-api)
 - Fishbase (Ocean Data)
 - Encyclopedia of Life (EOL.org)
 - FRED (Fossil Record & Geologic Record) (https://fred.org.nz/)
 - Flight Tracker
 - GBIF (Global Biodiversity Information Facility)
 - NCEAS (National Center For Ecological Analysis and Synthesis)
 - HealthMap.org (Global Health, Local Knowledge)
 - Political Landscape/Taxonomy
 - World Emotional State (wefeelfine.org/)
 - Communications Infrastructure and IOT
 - Economics / Global Trade
 - Agriculture
 - Treaties

Requires:
 - Creation of antzYYMMDDHHMMSScountries.csv
 - ...

[[GaiaViz Base Unit|GaiaViz Base Unit]] is the NPgvGeo
```c
#define kNPgvMaxGeos 128
struct NPgv {
  int run;
  NPgvGeo geo[kNPgvMaxGeos];
  int numGeos;
  pNPnode nodes[kNPgvMaxGeos];
  int numNodes;
};
typedef struct NPgv NPgv;
typedef NPgv* pNPgv;

struct NPgvCountry {
  pNPgvGeo this;
  char languages[kNPgvCountryMaxLanguages];
  char isoAlpha3[kNPgvCountryMaxIsoAlpha3];
  char isoNumeric[kNPgvCountryMaxIsoNumeric];
  double areaInSqKm;
  char currencyCode[kNPgvCountryMaxCurrencyCode];
};
```

```c
#define kNPgvGeoMaxAsciiName 128
#define kNPgvGeoMaxCountryCode 128
#define kNPgvGeoMaxFcode 128
#define kNPgvGeoMaxContinentName 128

struct NPgvGeo {
  pNPnode node;
  char asciiName[kNPgvGeoMaxAsciiName];
  int countryId;
  char countryCode[kNPgvGeoMaxCountryCode];
  float lat, lon;
  int geonameId;
  char fcode[kNPgvGeoMaxFcode];
  char continentName[kNPgvGeoMaxContinentName];
  double population;
  pNPgvGeo parent;
  pNPgvGeo child;
  int numChildren;
};
typedef struct NPgvGeo NPgvGeo;
typedef NPgvGeo* pNPgvGeo;

void npgvGetByGeonameId_test(pNPgv gv, void* dataRef);
pNPgvGeo npgvGetByGeonameId(pNPgv gv, int geonameId, void* dataRef);

void npgvGetByCountryCode_test(pNPgv gv, void* dataRef);
pNPgvGeo npgvGetByCountryCode(pNPgv gv, char* countryCode, void* dataRef);

void npgvGetByFipsCode_test(pNPgv gv, void* dataRef);
pNPgvGeo npgvGetByFipsCode(pNPgv gv, char* fipsCode, void* dataRef);

#define kNPgvTypeChildren 1
#define kNPgvTypeHierarchy 2
#define kNPgvTypeNeighbors 3
#define kNPgvTypeSiblings 4
#define #define kNPgvGeonamesBaseURL "api.geonames.org/"

int npgvInit(void* dataRef);
int npgvInit(void* dataRef){
	pData data = (pData) dataRef;
	pNPgv gv = NULL;
	int i = 0;

	data->io.gaiaViz = (pNPgv)malloc(sizeof(NPgv));
	if(!data->io.gaiaViz){
		printf("Could not allocate gaiaViz\n");
		return 1;
	}
	gv = (pNPgv)data->io.gaiaViz;
 
	gv->numGeos = 0;
	for(i = 0; i < kNPgvMaxGeos; i++){
		npgvGeoInit(&gv->geo[i], dataRef);
	}
	gv->nodes = malloc(sizeof(pNPnode) * kNPgvMaxGeos);
	if(!gv->nodes){
		printf("could not allocate pointers for gv->nodes\n");
		return 1;
	}
	gv->numNodes = 0;
	return 0;
}

int npgvCountryInit(void* dataRef);
int npgvGeoInit(pNPgvGeo geo, void* dataRef);

pNPgvGeo npgvGetGeoHierarchy(pNPgv gv, int type, pNPgvGeo geo, int* retNum, void* dataRef);
pNPgvGeo npgvGetHierarchyByGeonameId(pNPgv gv, int type, int geonameId, int* retNum, void* dataRef);
pNPgvGeo npgvSetCO2emissions(pNPgv gv, pNPgvGeo geo, void* (*getCO2emissions)(void* obj, void* dataRef), void* dataRef);
pNPgvGeo npgvSetGDP(pNPgv, pNPgvGeo geo, void* (*getGDP)(void* obj, void* dataRef), void* dataRef);
pNPgvGeo npgvSetLiteracyRates(pNPgv, pNPgvGeo geo, void* (*getLiteracy)(void* obj, void* dataRef), void* dataRef);
pNPgvGeo npgvSetElectricitySources(pNPgv, pNPgvGeo geo, void* (*getElectricitySources)(void* obj, void* dataRef), void* dataRef);
```

----
Writing out of [[NPgvGeo|GaiaViz]]
```
id, geonameId, fcode, asciiName, continentName, countryId, countryCode, lat, lon, population
```

Make GIS related terms conform to PostGIS

----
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