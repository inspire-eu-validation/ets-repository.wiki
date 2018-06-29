# TOC
[Unexpected error in polygon geometry](https://github.com/inspire-eu-validation/ets-repository/wiki/FAQ/#unexpected-error-in-polygon-geometry)

***

# FAQs

## Unexpected error in polygon geometry
### Problem
The validation error states that the outer ring of the polygon is not counter-clockwise while in fact it is counter-clockwise.
### Answer:
This is a bug and the test has to be updated for coordinates in a left-handed CRS (like ETRS89 lat/lon).
### See Issues: 
[#60](https://github.com/inspire-eu-validation/ets-repository/issues/60), [#137](https://github.com/inspire-eu-validation/ets-repository/issues/137), [#147](https://github.com/inspire-eu-validation/ets-repository/issues/147)