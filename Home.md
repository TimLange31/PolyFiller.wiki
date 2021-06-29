# Welcome to the PolyFiller wiki!

- [Mapbox Token](https://github.com/TimLangePN/PolyFiller/wiki#polyfiller-uses-the-mapbox-api-to-generate-street-names-out-of-the-corresponding-coordinates)
- [KML Attributes](https://github.com/TimLangePN/PolyFiller/wiki#checking-for-attributes-in-the-kml-file)
- [Exporting in QGIS](https://github.com/TimLangePN/PolyFiller/wiki#kml-export-in-qgis)
- [Using PolyFiller](https://github.com/TimLangePN/PolyFiller/wiki#using-polyfiller)

# 

<br>

> ## _Polyfiller uses the Mapbox API to generate street names out of the corresponding coordinates_

To get an usable API Key for PolyFiller follow these steps:
- Create an account on the [Mapbox Website](https://www.mapbox.com/)<br>
- Copy the token from the [Account Page](https://account.mapbox.com/)<br>
_PolyFiller stores this token into a KEY file so you don't have to insert it multiple times._

#

<br>

> ## _Checking for attributes in the KML File_

### The name header and name of the file:
Check that **both** the file name and header are `country_prefix + city_name` (e.g. FR_Toulouse) <br>
> _KML Example_:
```html
<name>FR_Toulouse</name>
```

<br>

### The polygon attributes:
Check the following fields:
- `zone_code` in _name_
- `tariff_range` in _description_
- `styleUrl` _#style6_ or less (_more than 6 styles is useless in our case_)

> _KML Example_:
```html
<name>55</name>
<description><![CDATA[<p>4 - 4,99</p>]]></description>
<styleUrl>#style4</styleUrl>                   
```

<br>

### The coordinates:
Only use KML files with non overlapping polygons.
> _KML Example_:
```html
<coordinates>
    1.4296621437324202,43.59769370449716,0.000
    1.4297810655126266,43.59739690720332,0.000
    1.4233531058265607,43.59631504510464,0.000
    1.4232247343,43.5966013783,0.000
    1.4296621437324202,43.59769370449716,0.000
</coordinates>
```

#

<br>

> ## _KML export in QGIS_
Exporting your SHP File to a KML can be a bit tricky, but by using the following settings you should have no issues with PolyFiller:
> _QGIS 3.16 Example_:

![QGIS Export](https://cdn.discordapp.com/attachments/794375869573365794/859409704811626496/QGIS-EXPORT-SS.png)

#

<br>

> ## _Using PolyFiller_

### You can download PolyFiller from [this link](https://github.com/TimLangePN/PolyFiller/releases) <br>
Using PolyFiller is very straightforward, when opening the tool for the first time it will ask you for a Mapbox API key. <br>
That you get from [Mapbox](https://account.mapbox.com/) <br>
Once the API Key has been validated you see the main screen where you can insert a KML and the amount of POI's that you want to see generated per Polygon. <br>
The .csv will automatically be created within the same folder as the KML.