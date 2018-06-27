**TBD**

***


# Unexpected validation error on counterclockwise polygon. 
## Problem
The validation error states that the outer ring of the polygon is not counter clockwise while in fact it is counter clockwise.
## Answer:
this is a bug and the test has to be updated for coordinates in a left-handed CRS (like ETRS89 lat/lon).
## See Issues: 
#60, #137, #147