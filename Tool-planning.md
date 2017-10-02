# Stellar density tool

`sdt <target> <start> <end> <step> <m_limit> --output={density,number,surface brightness}`

1. Call HORIZONS for target to get ephemeris.
1. For each epoch, find nearest 4 tiles.
1. Lookup tiles in database and retrieve Sigma given magnitude bins of interest.
1. Compute mean Sigma weighted by distance.
1. Output to user.

```
date RA  Dec  Sigma(<R)  Sigma(<J)  ...
---- --  ---  ---------  ---------  ---
```

# Stellar appulse tool

`bst <target> <end> <step> <m_limit>`

1. Call HORIZONS for target to get ephemeris.
1. For each epoch, find nearest 4 tiles.
1. Lookup tiles in database and retrieve star lists given magnitude bins of interest.
1. Find nearest N stars.
1. Output to user.

# Database format
* 10 x 10 arcmin2 bins produces ~1.5e6 tiles.
* Look at HEALPix http://adsabs.harvard.edu/abs/2005ApJ...622..759G http://astropy-healpix.readthedocs.io/en/latest/
* About 44e6 stars brighter than 14th mag in the sky.  An integer index plus three doubles (RA, Dec, magnitude), yields ~1.5 GB.
* Testing with Sqlite's R*tree query, used in geospatial queries.  It requires min and max for each coordinate (they can be equal).  This doubles the database volume.

