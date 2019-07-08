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


**4**.  The `rc` function will generate a single CEX file, then try to load the generated CEX as a CITE library.  If it loads successfully, you should commit and push the newly created file.  It will be in the `release-candidates` directory, and will be named `hmt-YEAR_RELEASE_rcCANDIDATE.cex`.

>**NB**:  when `rc` loads the CEX as a CITE library, it will display messages about non-fatal errors detected in the CEX.  These errors are collected and used as the source for human-readable reports in the final release publication process. Release candidates are defined as "valid CITE libraries," and do not need to be rejected because of these errors in higher-order validation.

**5**: Document the publication of the release candidate by updating the repository's `README.md` file with the new release-candidate version, and by editing `release-candidates/README.md` with a one-line summary of what's new in this release candidate.

## How to publish a final release

TBA