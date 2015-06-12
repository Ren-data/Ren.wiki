Purpose:
Points are an n-tuple of numeric values used to denote spatial coordinates.

> Rebol: A pair! datatype is used to indicate spatial coordinates, such as positions on a display. They are used for both positions and sizes. Pairs are used primarily in REBOL/View.

Goals:
Do as much as we can with as little syntax as possible. By this, I mean that a relatively general format can cover a lot of ground, and be used in more specific dialects with extended information. e.g., to do geo points, we really need more information to go with the coordinate ([spatial reference](http://en.wikipedia.org/wiki/Spatial_reference_system), [coordinate system](http://en.wikipedia.org/wiki/Universal_Transverse_Mercator_coordinate_system), [datum](http://en.wikipedia.org/wiki/Geodetic_datum), etc.).


Possible formats:
- Redbol pair!, extended
  - Pros
    - Atomic (visually as well as lexically)
    - Compatible with Rebol and Red for 2-axis values (integer values only for R2)
    - Limits values to numeric
    - Identifiable as a type with meaning, as opposed to a generic block
    - Numeric only. No compass directions to make it geo specific.
  - Cons
    - Not easy to read with multiple decimal values?
    - Most systems use bracketed values (though they don't agree on what brackets to use).
- Block format
  - Pros
  - Cons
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
- Degrees DecimalMinutes
  - Pros
  - Cons
    - lat-lon is two [int dec] pairs
- WGS84
  - Pros
  - Cons

Part Names:
- X Y Z 
- Rotation
- Measure

Thoughts:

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

    points: [40°26'46''N-79°58'56''W 40°26'46''N-79°58'57''W 40°26'46''N-79°58'58''W 40°26'46''N-79°58'59''W]
    points: [[-97.06138 32.837] [-97.06133 32.836] [-97.06124 32.834] [-97.06127 32.832]]
    points: [ -97.06138x32.837   -97.06133x32.836   -97.06124x32.834   -97.06127x32.832 ]
    points: [-97.06138x32.837 -97.06133x32.836 -97.06124x32.834 -97.06127x32.832]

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

References:

[Coordinate System] (http://en.wikipedia.org/wiki/Coordinate_system)
> In geometry, a coordinate system is a system which uses one or more numbers, or coordinates, to uniquely determine the position of a point or other geometric element on a manifold such as Euclidean space.[1][2] The order of the coordinates is significant and they are sometimes identified by their position in an ordered tuple and sometimes by a letter, as in "the x-coordinate".

[Well Known Text] (http://en.wikipedia.org/wiki/Well-known_text)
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