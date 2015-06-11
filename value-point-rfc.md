Purpose:

Rebol: A pair! datatype is used to indicate spatial coordinates, such as positions on a display. They are used for both positions and sizes. Pairs are used primarily in REBOL/View.

Goals:
Do as much as we can with as little as possible. By this, I mean that a relatively general format can cover a lot of ground, and be used in more specific dialects with extended information.


Possible formats:
- Redbol pair!, extended
  - Pros
  - Cons
- Block format
  - Pros
  - Cons
- Degrees Minutes Seconds
  - Pros
  - Cons
- Decimal Degrees
  - Pros
  - Cons
- Degrees DecimalMinutes
  - Pros
  - Cons
- WGS84
  - Pros
  - Cons

Part Names:
- X Y Z 
- Rotation
- Measure

Examples:

    points: [[-97.06138 32.837] [-97.06133 32.836] [-97.06124 32.834] [-97.06127 32.832]]

    points: [ -97.06138x32.837   -97.06133x32.836   -97.06124x32.834   -97.06127x32.832 ]

    points: [-97.06138x32.837 -97.06133x32.836 -97.06124x32.834 -97.06127x32.832]


References:

[Coordinate System] (http://en.wikipedia.org/wiki/Coordinate_system): In geometry, a coordinate system is a system which uses one or more numbers, or coordinates, to uniquely determine the position of a point or other geometric element on a manifold such as Euclidean space.[1][2] The order of the coordinates is significant and they are sometimes identified by their position in an ordered tuple and sometimes by a letter, as in "the x-coordinate".

[Well Known Text] (http://en.wikipedia.org/wiki/Well-known_text): Coordinates for geometries may be 2D (x, y), 3D (x, y, z), 4D (x, y, z, m) with an m value that is part of a linear referencing system or 2D with an m value (x, y, m).

    POINT (30 10)
    POINT ZM (1 1 5 60)
    POINT M (1 1 80)
    MULTIPOLYGON (((40 40, 20 45, 45 30, 40 40)),
    ((20 35, 10 30, 10 10, 30 5, 45 20, 20 35),
    (30 20, 20 15, 20 25, 30 20)))
    CURVEPOLYGON(CIRCULARSTRING(-2 0,-1 -1,0 0,1 -1,2 0,0 2,-2 0),(-1 0,0 0.5,1 0,0 1,-1 0))

[arcgis text] (http://help.arcgis.com/en/geodatabase/10.0/sdk/arcsde/concepts/geometry/representations/text.htm)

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