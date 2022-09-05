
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
- **must** contain a GeoJson object field see ["GeoJSON Object"](https://github.com/ARKultur/naboo/wiki/About-GeoJson/_edit#geojson-object)


- **may** contain a `bbox` field, The value of the bbox field **must** be an array of length 2*n where n is the number of dimensions represented in the contained geometries, with all axes of the most southwesterly point followed by all axes of the more northeasterly point.  The axes order of a bbox follows the axes order of geometries. The `bbox` field values define shapes with edges that follow lines of constant longitude, latitude, and elevation.
    * example of a 2 dimensional bbox: 
        ```json
        "bbox": [-10.0, -10.0, 10.0, 10.0]
        ```
    * **The Connecting Lines**
        
            The four lines of the bounding box are defined fully within the
            coordinate reference system, for a box bounded by the values
            "west", "south", "east", and "north", every point on the northernmost
            line can be expressed as:

            (lon, lat) = (west + (east - west) * t, north) with 0 <= t <= 1.
    * **The Antimeridian** 
        An example will be used to explain the antimeridian:
          
          Consider a set of point Features within the Fiji archipelago,
          straddling the antimeridian between 16 degrees S and 20 degrees S.
          The southwest corner of the box containing these Features is at 20
          degrees S and 177 degrees E, and the northwest corner is at 16
          degrees S and 178 degrees W.  The antimeridian-spanning GeoJSON
          bounding box for this FeatureCollection is
            
            "bbox": [177.0, -20.0, -178.0, -16.0] and covers 5 degrees of longitude.

          The complementary bounding box for the same latitude band, not
          crossing the antimeridian, is 
            
            "bbox": [-178.0, -20.0, 177.0, -16.0] and covers 355 degrees of longitude.

          The latitude of the northeast corner is always greater than the
          latitude of the southwest corner, but bounding boxes that cross the
          antimeridian have a northeast corner longitude that is less than the
          longitude of the southwest corner.
    * **The Poles** When implementing the poles, one should follow the rules listed here:
        
          A bounding box that contains the North Pole extends from a southwest
          corner of "minlat" degrees N, 180 degrees W to a northeast corner of
          90 degrees N, 180 degrees E.  Viewed on a globe, this bounding box
          approximates a spherical cap bounded by the "minlat" circle of
          latitude.

            "bbox": [-180.0, minlat, 180.0, 90.0]
          
          A bounding box that contains the South Pole extends from a southwest
          corner of 90 degrees S, 180 degrees W to a northeast corner of "maxlat" degrees S, 180 degrees E.

            "bbox": [-180.0, -90.0, 180.0, maxlat]

          A bounding box that just touches the North Pole and forms a slice of
          an approximate spherical cap when viewed on a globe extends from a
          southwest corner of "minlat" degrees N and "westlon" degrees E to a
          northeast corner of 90 degrees N and "eastlon" degrees E.

            "bbox": [westlon, minlat, eastlon, 90.0]

          Similarly, a bounding box that just touches the South Pole and forms
          a slice of an approximate spherical cap when viewed on a globe has
          the following representation in GeoJSON.

            "bbox": [westlon, -90.0, eastlon, maxlat]

          Implementers MUST NOT use latitude values greater than 90 or less than -90 to imply an extent that is not a spherical cap.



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

## GeoJSON Object

A GeoJSON object represents a Geometry, Feature, or collection of Features. The following rules applies to it:

- A GeoJSON object is a JSON object.

- A GeoJSON object has a member with the name "type".  The value of the member **MUST** be one of the GeoJSON types.

- A GeoJSON object **MAY** have a "bbox" member, the value of which **MUST** be a bounding box array

- A GeoJSON object **MAY** have other members

### Geometry Object

   A Geometry object represents points, curves, and surfaces in coordinate space.  Every Geometry object is a GeoJSON object no matter where it occurs in a GeoJSON text.

- The value of a Geometry object's "type" member **MUST** be one of the seven geometry types

- A GeoJSON Geometry object of any type other than "GeometryCollection" has a member with the name "coordinates". The value of the "coordinates" member is an array.  The structure of the elements in this array is determined by the type of geometry. GeoJSON processors **MAY** interpret Geometry objects with empty "coordinates" arrays as null objects.

- A position is the fundamental geometry construct.  The "coordinates" member of a Geometry object is composed of either:
  * one position in the case of a Point geometry
  * an array of positions in the case of a LineString or MultiPoint geometry 
  * an array of LineString or linear ring coordinates in the case of a Polygon or MultiLineString geometry
  * an array of Polygon coordinates in the case of a MultiPolygon geometry
- A position is an array of numbers. There **MUST** be two or more elements. The first two elements are longitude and latitude, or easting and northing, precisely in that order and using decimal numbers. Altitude or elevation **MAY** be included as an optional third element.

- Implementations **SHOULD NOT** extend positions beyond three elements because the semantics of extra elements are unspecified and ambiguous. Some implementations have used a fourth element to carry a linear referencing measure (sometimes denoted as "M") or a numerical timestamp, but in most situations a parser will not be able to properly interpret these values. The interpretation and meaning of additional elements is beyond the scope of this specification, and additional elements **MAY** be ignored by parsers.

- A line between two positions is a straight Cartesian line, the shortest line between those two points in the coordinate reference system

#### Geometry examples

- For type "Point", coordinates are in x, y order (easting, northing for projected coordinates, longitude, and latitude for geographic coordinates), the "coordinates" member is a single position:
  ```json
  {
      "type": "Point",
      "coordinates": [100.0, 0.0]
  }
  ```

- For type "MultiPoint", the "coordinates" member is an array of positions:
  ```json
  {
      "type": "MultiPoint",
      "coordinates": [
          [100.0, 0.0],
          [101.0, 1.0]
      ]
  }
  ```
- For type "LineString", the "coordinates" member is an array of two or more positions:
  ```json
  {
         "type": "LineString",
         "coordinates": [
             [100.0, 0.0],
             [101.0, 1.0]
         ]
  }
  ```
- For type "MultiLineString", the "coordinates" member is an array of LineString coordinate arrays:
  ```json
  {
         "type": "MultiLineString",
         "coordinates": [
             [
                 [100.0, 0.0],
                 [101.0, 1.0]
             ],
             [
                 [102.0, 2.0],
                 [103.0, 3.0]
             ]
         ]
  }
  ```
- For type "Polygon", the "coordinates" member **MUST** be an array of linear ring coordinate arrays:
  - For Polygons with more than one of these rings, the first **MUST** be
      the exterior ring, and any others **MUST** be interior rings.  The
      exterior ring bounds the surface, and the interior rings (if
      present) bound holes within the surface.
  - A linear ring is a closed LineString with four or more positions.

  - The first and last positions are equivalent, and they **MUST** contain
      identical values; their representation **SHOULD** also be identical.
  - A linear ring is the boundary of a surface or the boundary of a
      hole in a surface.
  - A linear ring **MUST** follow the right-hand rule with respect to the
      area it bounds, i.e., exterior rings are counterclockwise, and
      holes are clockwise.
  - No holes:
    ```json
    {
         "type": "Polygon",
         "coordinates": [
             [
                 [100.0, 0.0],
                 [101.0, 0.0],
                 [101.0, 1.0],
                 [100.0, 1.0],
                 [100.0, 0.0]
             ]
         ]
    }
    ```
  - With holes:
    ```json
    {
         "type": "Polygon",
         "coordinates": [
             [
                 [100.0, 0.0],
                 [101.0, 0.0],
                 [101.0, 1.0],
                 [100.0, 1.0],
                 [100.0, 0.0]
             ],
             [
                 [100.8, 0.8],
                 [100.8, 0.2],
                 [100.2, 0.2],
                 [100.2, 0.8],
                 [100.8, 0.8]
             ]
         ]
    }
    ```
- For type "MultiPolygon", the "coordinates" member is an array of
   Polygon coordinate arrays:
  ```json
  {
         "type": "MultiPolygon",
         "coordinates": [
             [
                 [
                     [102.0, 2.0],
                     [103.0, 2.0],
                     [103.0, 3.0],
                     [102.0, 3.0],
                     [102.0, 2.0]
                 ]
             ],
             [
                 [
                     [100.0, 0.0],
                     [101.0, 0.0],
                     [101.0, 1.0],
                     [100.0, 1.0],
                     [100.0, 0.0]
                 ],
                 [
                     [100.2, 0.2],
                     [100.2, 0.8],
                     [100.8, 0.8],
                     [100.8, 0.2],
                     [100.2, 0.2]
                 ]
             ]
         ]
  }
  ```
- A GeometryCollection has a member with the name "geometries". The value of "geometries" is an array.
  - Each element of this array is a
   GeoJSON Geometry object.
  - It is possible for this array to be empty.
  ```json
  {
         "type": "GeometryCollection",
         "geometries": [{
             "type": "Point",
             "coordinates": [100.0, 0.0]
         }, {
             "type": "LineString",
             "coordinates": [
                 [101.0, 0.0],
                 [102.0, 1.0]
             ]
         }]
  }
  ```