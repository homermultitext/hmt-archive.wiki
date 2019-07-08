Notes for editors of the `hmt-archive`.

## How to publish a release candidate

When a release candidate is ready to publish:

**1**.  Edit `archive/library.cex`.  Find two lines that look like this entry for `2019_1_rc2` and make appropriate changes:

    name#Homer Multitext project, release 2019, 1, RC 2
    urn#urn:cite2:hmt:publications.cex.2019_1_rc2:all

The `name` property is a human-readable string.  The `urn` property uniquely defines a release of the HMT publications.  The version component (here, `2019_1_rc2`) should follow the convention illustrated here:


    YEAR_RELEASE_rcCANDIDATE



**2**.  From the root directory of this repository, start an `sbt console` and `:load scripts/rc.sc`

**3**.  Generate the release candidate using the `rc` function (as shown when you load the `rc.sc` script).  Its sole argument should be a string formatted as 

    YEAR_RELEASE_rcCANDIDATE

For example, `2019_1_rc2` is the correct identifier for release candidate 2 of release 1 of 2019.  **NB**:  this value should match the version identifier you used in the `library.cex` file in step 1. 


## How to publish a final release

TBA