# Welcome to the PolyFiller wiki!

- [Mapbox API](https://github.com/TimLangePN/PolyFiller/wiki#polyfiller-uses-the-mapbox-api-to-generate-street-names-out-of-the-corresponding-coordinates)
- [KML Attributes](https://github.com/TimLangePN/PolyFiller/wiki#checking-for-attributes-in-the-kml-file)
- [Saving in QGIS](https://github.com/TimLangePN/PolyFiller/wiki#saving-a-kml-in-qgis)

# 

<br>

> ## _Polyfiller uses the Mapbox API to generate street names out of the corresponding coordinates_

To get an usable API Key for PolyFiller follow these steps:
- Go to the [Mapbox Website](https://www.mapbox.com/) and create an account. <br>
- After that go the [Mapbox Account Page](https://account.mapbox.com/) and copy that Token into PolyFiller. <br>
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
Check the following attributes:
- `zone_code` in name header
- `tariff_range` in description field
- `styleUrl` _#style6_ or less (more than 6 styles is useless in our Usecase)

> _KML Example_:
```html
<name>55</name>
<description><![CDATA[<p>4 - 4,99</p>]]></description>
<styleUrl>#style4</styleUrl>                   
```

<br>

### The coordinates:
Please make sure to only use KML files with non overlapping polygons.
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

<br>

> ## _Saving a KML in QGIS_

![QGIS Export](https://cdn.discordapp.com/attachments/794375869573365794/859409450071097384/QGIS-EXPORT-SS.png)