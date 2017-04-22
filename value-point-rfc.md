## Purpose
Points are an n-tuple of numeric values used to denote spatial coordinates.

## Goals
Do as much as we can with as little syntax as possible. By this, I mean that a relatively general format can cover a lot of ground, and be used in more specific dialects with extended information. e.g., to do geo points, we really need more information to go with the coordinate ([spatial reference](http://en.wikipedia.org/wiki/Spatial_reference_system), [coordinate system](http://en.wikipedia.org/wiki/Universal_Transverse_Mercator_coordinate_system), [datum](http://en.wikipedia.org/wiki/Geodetic_datum), etc.).

## Thoughts

As with other values, there is a tradeoff in applying constraints. For example, a simple grammar rule of 

<dt><i>point</i> ::= <i>number</i>&nbsp;<tt><sub>some</sub></tt><i>axis</i></dt>
<dt><i>axis</i> ::= <b><tt>x</tt></b> <i>number</i></dt><br>
    
means points can have 2 or more axes, with no upper limit. While that offers flexibility, there is less value added with each axis and the coordinate semantics become lost. 4-axis (quad) values will be used in some domains, but 3-axis values (triplet) and 2-axis values (pair) values will be common. Limiting point values to a maximum of 4, or even 3 axes will likely not prove too limiting in practice. i.e.

<dt><i>point</i> ::= <i>number</i>&nbsp;<tt><sub>1 to 3</sub></tt><i>axis</i></dt>
<dt><i>axis</i> ::= <b><tt>x</tt></b> <i>number</i></dt><br>

Tighter constraints imposed now also ensure that existing data won't be invalidated if more axes are allowed in the future.

We also need to remember that there are multiple ways Ren is used; the matrix of man-machine exchanges. Constraints we apply for humans should not excessively limit machine exchanges, especially if a majority of human interaction scenarios are not impacted by relaxed constraints. That is, if people use and see integer pairs 95% of the time, we should not say that 4-axis decimal values should be entirely disallowed. We also need to consider how it might be implemented. Are 3 axes much harder than 2? 4 versus 3? Unlimited versus limited?

## Recommendation

- Base the format on the Rebol pair! notation, using `x` as the delimiter
- Allow decimal values, including group separators between digits
- When used for Geo coordinates, values represent decimal degrees
- Limit points to a maximum of 4 parts (i.e. 4-axis values)
- Use the names `pair`, `triplet`, and `quad` for 2, 3, and 4-axis values respectively
- Use the name `point` or `any-point` to encompass all of the above

-------------------------

# Votes

Add your name in the appropriate column.

> If you vote -1, you MUST include an improved proposal or specific suggestion. If you vote +1 or 0, you MAY include an improved proposal or specific suggestion.

| +1          | 0           | -1          | Date       | Comment |
|-------------|-------------|-------------|------------|------------------------------------------|
| Gregg Irwin |             |             | 2015-06-14 | Author |
|             |             |             |            | |
|             |             |             |            | |
|             |             |             |            | |
|             |             |             |            | |
|             |             |             |            | |
|             |             |             |            | |
|             |             |             |            | |
|             |             |             |            | |
|             |             |             |            | |

-------------------------
# Background

## Possible formats

> Rebol: A pair! datatype is used to indicate spatial coordinates, such as positions on a display. They are used for both positions and sizes. Pairs are used primarily in REBOL/View.

- Redbol pair!, extended
  - Pros
    - Atomic (visually as well as lexically)
    - Compatible with Rebol and Red for 2-axis values (integer values only for R2)
    - Limits values to numeric
    - Identifiable as a type with meaning, as opposed to a generic block
    - Numeric only. No compass directions to make it geo specific.
    - `x` is intuitively interpreted as `by`
  - Cons
    - Not as easy to read with multiple decimal values
    - Most systems use bracketed values (though they don't agree on what brackets to use).

- Block format
  - Pros
    - No limit on values
    - More readable because there is whitespace between values
  - Cons
    - Less readable, as far as grouping, if there are nested groups of values
    - Doesn't provide any semantic or visual clue for meaning
    - Not atomic

- Degrees Minutes Seconds
  - Pros
    - Standard (unless we replace the space to make it atomic)
  - Cons
    - Special symbols (degree) are hard to type on US keyboards
    - If we use plain single and double quotes, it doesn't match the rest of Ren
    - Only has meaning for lat-lon values
    - Mixes numeric and compass direction text values
    - 4 delimiter types in a single value [° ' ['' | "] -]

- Decimal Degrees
  - Pros
    - lat-lon is a simple numeric pair
  - Cons
    - Standard formats include degree symbol and commas
    - Not atomic

- Degrees DecimalMinutes
  - Pros
  - Cons
    - lat-lon is two [int dec] pairs
    - Standard formats include degree symbol and commas
    - Not atomic

- WGS84
  - Pros
    - Standard in Geodesy domains
  - Cons
    - Covers, and requires, more than just numeric coordinates for meaning
    - Not atomic

## Part Names
- X Y Z   M   R T P   U V Z
- Rotation
- Measure

## Thoughts

If we fix the size for pair, triplet, and quad values, they can be structs when mapped to languages. Otherwise they could be vectors/arrays.

Examples:

> Latitude	40°26'46''N

> Longitude	79°58'56''W

> Calculated Values - based on Degrees Lat Long to seven decimal places.

> Position Type	Lat Lon

> Degrees Lat Long 	40.4461111°, -079.9822222°

> Degrees Minutes	40°26.76667', -079°58.93333'

> Degrees Minutes Seconds 	40°26'46.0000", -079°58'56.0000"

> UTM	17T 586309mE 4477770mN

> MGRS	17TNE8630977770

> Grid North	0.7°

> GARS	201LW11

> Maidenhead	FN00AK27DB26

> GEOREF	GJLL01062676


    lat-lon: 40°26'46''N-79°58'56''W 
    lat-lon: [40x26x46 -79x58x56]
    lat-lon: [40.26.46 -79.58.56] ; Unless tuple parts have to be [0-255]
    lat-lon: 40.4461111x-079.9822222
    lat-lon: [40x26.76667 -079x58.93333]
    lat-lon: [(40, 26.76667) (-079, 58.93333)]

    pos: [lat 40.26.46 long -79.58.56]
    pos: [x 40.26.46 y -79.58.56 z 817]

    pos: [lat 40x26x46 long -79x58x56]
    pos: [x 40x26x46 y -79x58x56 z 817]

    points: [40°26'46''N-79°58'56''W 40°26'46''N-79°58'57''W 40°26'46''N-79°58'58''W 40°26'46''N-79°58'59''W]
    points: [[-97.06138 32.837] [-97.06133 32.836] [-97.06124 32.834] [-97.06127 32.832]]
    points: [ -97.06138x32.837   -97.06133x32.836   -97.06124x32.834   -97.06127x32.832 ]
    points: [-97.06138x32.837 -97.06133x32.836 -97.06124x32.834 -97.06127x32.832]
    points: [(-97.06138, 32.837) (-97.06133, 32.836) (-97.06124, 32.834) (-97.06127, 32.832)]

    coordinates: [
        [[[102.0 2.0] [103 2.0] [103.0 3] [102.0 3.0] [102.0 2.0]]]
        [[[100 0] [101 0] [101 1] [100 1] [100 0]]
        [[100.2 0.2] [100.8 0.2] [100.8 0.8] [100.2 0.8] [100.2 0.2]]]
    ]
    coordinates: [
        [102.0x2.0 103x2.0 103.0x3 102.0x3.0 102.0x2.0]
        [[100x0 101x0 101x1 100x1 100x0]
        [100.2x0.2 100.8x0.2 100.8x0.8 100.2x0.8 100.2x0.2]]
    ]
    coordinates: [
        [(102.0, 2.0) (103, 2.0) (103.0 ,3) (102.0, 3.0) (102.0, 2.0)]
        [[(100, 0) (101, 0) (101, 1) (100, 1) (100, 0)]
        [(100.2,0.2) (100.8, 0.2) (100.8, 0.8) (100.2, 0.8) (100.2, 0.2)]]
    ]

## References:

[Coordinate System] (http://en.wikipedia.org/wiki/Coordinate_system)
> In geometry, a coordinate system is a system which uses one or more numbers, or coordinates, to uniquely determine the position of a point or other geometric element on a manifold such as Euclidean space.[1][2] The order of the coordinates is significant and they are sometimes identified by their position in an ordered tuple and sometimes by a letter, as in "the x-coordinate".

[Well Known Text] (http://en.wikipedia.org/wiki/Well-known_text) | 
[WKT2] (http://docs.opengeospatial.org/is/12-063r5/12-063r5.html)

> The WKT string is a representation of the definition of a CRS or coordinate operation. A string describes one CRS or coordinate operation object. Each object is represented by a token comprised of a keyword followed by a set of attributes of the object, the set enclosed by delimiters. Some objects are composed of other objects so the result may be a nested structure. Nesting may continue to any depth.

    EXAMPLE         KEYWORD1[attribute1,KEYWORD2[attribute2,attribute3]]

> Coordinates for geometries may be 2D (x, y), 3D (x, y, z), 4D (x, y, z, m) with an m value that is part of a linear referencing system or 2D with an m value (x, y, m).

    POINT (30 10)
    POINT ZM (1 1 5 60)
    POINT M (1 1 80)
    MULTIPOLYGON (((40 40, 20 45, 45 30, 40 40)),
    ((20 35, 10 30, 10 10, 30 5, 45 20, 20 35),
    (30 20, 20 15, 20 25, 30 20)))
    CURVEPOLYGON(CIRCULARSTRING(-2 0,-1 -1,0 0,1 -1,2 0,0 2,-2 0),(-1 0,0 0.5,1 0,0 1,-1 0))

[arcgis text] (http://help.arcgis.com/en/geodatabase/10.0/sdk/arcsde/concepts/geometry/representations/text.htm)

> A geographic coordinate system object contains the following information:
- Name
- Datum
- Angular unit of measure
- Prime meridian

> A projected coordinate system contains the geographic coordinate system information and the following:
- Linear unit of measure
- Map projection
- Projection parameters

> Many analysis techniques and data are designed for two-dimensional or planar coordinates. Three-dimensional geographic data is converted to planar coordinates via a map projection.

[arcgis REST API] (http://resources.arcgis.com/en/help/arcgis-rest-api/index.html#//02r3000001m9000000)

[IBM Spatial text] (http://www-01.ibm.com/support/knowledgecenter/SSGU8G_12.1.0/com.ibm.spatial.doc/ids_spat_267.htm)

[Wolfram Coordinates] (http://reference.wolfram.com/language/VectorAnalysis/ref/Coordinates.html)

    Coordinates []
    {Xx, Yz, Zz}
    Coordinates [Spherical]
    {Rr, Ttheta, Pphi}
    Coordinates [Bipolar]
    {Uu, Vv, Zz}

[geojson] (http://geojson.org/geojson-spec.html)

    { "type": "Point", "coordinates": [100.0, 0.0] }

    { "type": "MultiPolygon",
      "coordinates": [
        [[[102.0, 2.0], [103.0, 2.0], [103.0, 3.0], [102.0, 3.0], [102.0, 2.0]]],
        [[[100.0, 0.0], [101.0, 0.0], [101.0, 1.0], [100.0, 1.0], [100.0, 0.0]],
        [[100.2, 0.2], [100.8, 0.2], [100.8, 0.8], [100.2, 0.8], [100.2, 0.2]]]
      ]
    }

[ISO 6709](https://en.wikipedia.org/wiki/ISO_6709) Standard representation of geographic point location by coordinates is the international standard for representation of latitude, longitude and altitude for geographic point locations.

A geographical point is specified by the following four items:

- First horizontal coordinate (x), such as latitude
- Second horizontal coordinate (y), such as longitude
- Vertical coordinate, i.e. height or depth (optional)
- Identification of coordinate reference system (CRS) (optional)

Order, positive direction, and units of coordinates are supposed to be defined by the CRS. When CRS identification is missing, the data must be interpreted by the following conventions:

- Latitude comes before longitude
- North latitude is positive
- East longitude is positive
- **Fraction of degrees is preferred in digital data exchange, while sexagesimal notation is tolerated for compatibility**

There is no such interpretation rule for vertical coordinates.

A string expression of a point consists of latitude, longitude, height or depth, CRS identifier, and trailing solidus (/) without any delimiting character. When height or depth is used, there must be CRS identifier.

**Latitude/Longtidue are numbers preceded by a sign character. The integer part of the number is a fixed length. The number of digits in that part indicates the units, thus leading zero(es) must be filled when necessary. The fractional part must have the appropriate number of digits to represent the required precision of the coordinate.**

- Atlantic Ocean +00-025/
- France +46+002/
  - Paris +48.52+002.20/
    - Eiffel Tower +48.8577+002.295/
- Mount Everest +27.5916+086.5640+8850CRSWGS_84/
- South Pole -90+000+2800CRSWGS_84/
- United States +38-097/
  - New York City +40.75-074.00/
    - Statue of Liberty +40.6894-074.0447/

> This is an interesting format, being fixed size, and with lat/long having even/odd lengths. That's not very
easy for people to scan though. Fractional decimals make much more sense. Requiring the sign, which is used as a delimiter, doesn't match the rest of Ren very well. Using an explicit delimiter is better. "CRS" is their delimiter for the Coordinate Reference System, but it then blends into the system ID that follows. `/` is their end mark delimiter, which we don't need.

[W3 org Geo] (http://www.w3.org/2005/Incubator/geo/Wiki/LatitudeLongitudeAltitude) *Inactive. Based on ISO6709*