
# GeoJson

## What is GeoJson
GeoJSON is an open standard format designed for representing simple geographical features, along with their non-spatial attributes. It is based on the JSON format. A GeoJson object contains the following fields:
- **must** contain a `type` field with the following possible values: ``"Feature", "FeatureCollection", "Point", "MultiPoint", "LineString",
      "MultiLineString", "Polygon", "MultiPolygon",
      "GeometryCollection"``
    * example of a type field:
        ```json
        "type": "FeatureCollection"
        ```
- **must** contain a GeoJson object field see "GeoJSON Object"


- **may** contain a `bbox` field, The value of the bbox field **must** be an array of length 2*n where n is the number of dimensions represented in the contained geometries, with all axes of the most southwesterly point followed by all axes of the more northeasterly point.  The axes order of a bbox follows the axes order of geometries. The `bbox` field values define shapes with edges that follow lines of constant longitude, latitude, and elevation.
    * example of a 2 dimensional bbox: 
        ```json
        "bbox": [-10.0, -10.0, 10.0, 10.0]
        ```
    * **The Connecting Lines**
        todo
    * **The Antimeridian**
        todo
    * **The Poles**
        todo



- **may** contain other fields than the ones describes above, those fields do not need to follow GeoJSON semantics, the same applies to their descendants, regardless of their names and values.
    * example of a "foreign field":
        ```json
        {
           "type": "Feature",
           "id": "f2",
           "geometry": { },
           "properties": { },
           "centerline": {
               "type": "LineString",
               "coordinates": [
                   [-170, 10],
                   [170, 11]
               ]
           }
        }
        ``` 
          the `centerline` field is not a GeoJson field but it is allowed inside a GeoJson object
