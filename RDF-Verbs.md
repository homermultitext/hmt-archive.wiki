# RDF Vocabulary of the Homer Multitext

This is a list of RDF verbs used in the CITE/CTS Infrastructure, as developed for and implemented by the Homer Multitext.

## RDF Namespace

| Verb | Comment|
|------|--------|
| http://www.w3.org/1999/02/22-rdf-syntax-ns#label | Every `ttl` subject should have an `rdf:label`  |
| http://www.w3.org/1999/02/22-rdf-syntax-ns#type | Every `ttl` subject should have an `rdf:type` |

## DC Namespace

| Verb | Comment|
|------|--------|
| http://purl.org/dc/terms/title | Titles of TextGroups, Works, Editions, and Translations in CTS  |

## OLO Namespace

| Verb | Comment|
|------|--------|
| http://purl.org/ontology/olo/core#item | The sequence number of an item in an ordered CITE Collection   |
| http://purl.org/ontology/olo/core#next | The sequence number of the next item in an ordered CITE Collection |
| http://purl.org/ontology/olo/core#previous | The sequence number of the previous item in an ordered CITE Collection |

## OWL Namespace

| Full URI | Verb | Comment|  
|  ------	| ------	| ------	|  
| http://www.w3.org/2002/07/owl#sameAs     |   **sameAs** | Used in equating citations of analytical exemplars with (possibly sub-referenced) URNs in the source version    |






## CITE Namespace

| Verb | Comment|
|------|--------|
| http://www.homermultitext.org/cite/rdf/abbreviatedBy | Used only for CITE Collection namespaces  |
| http://www.homermultitext.org/cite/rdf/canonicalId | Identifies the property in a CITE Object whose value expresses the canonical id (URN)  |
| http://www.homermultitext.org/cite/rdf/orderedBy | Identifies the property that expresses sequence in an ordered CITE Collection |
| http://www.homermultitext.org/cite/rdf/collProperty | Identifies a property of an object in a CITE Collection  |
| http://www.homermultitext.org/cite/rdf/propLabel | The labelling string for each property of a CITE Collection  |
| http://www.homermultitext.org/cite/rdf/propType | Identifies the data type of a property  |
| http://www.homermultitext.org/cite/rdf/possesses | Describes the relationship between a CITE Collection and its member-object  |
| http://www.homermultitext.org/cite/rdf/inherits | The subject is a CITE Collection object that inherits all of the properties of the object (another CITE Collection object) | 
| http://www.homermultitext.org/cite/rdf/isInheritedBy | All of the properties of the subject (a CITE Collection object) are inherited by the object of this verb (another CITE Collection Object |
| http://www.homermultitext.org/cite/rdf/inherits | The subject is a CITE Collection object that inherits all of the properties of the object (another CITE Collection object) | 


| Verb | Comment|
|------|--------|
| http://www.homermultitext.org/cite/rdf/belongsTo | Expresses the relationshp between an object in a CITE Collection and the CITE Collection |
| http://www.homermultitext.org/cite/rdf/ordered | Appears on every CITE object. Review?  |
| http://www.homermultitext.org/cite/rdf/prev | The URN value of the previous object in an ordered CITE Collection |
| http://www.homermultitext.org/cite/rdf/next | The URN value of the next object in an ordered CITE Collection  |
| http://www.homermultitext.org/cite/rdf/hasExtendedRef | Identifies the relationship of a CITE Collection URN to the same URN with an extended reference |
| http://www.homermultitext.org/cite/rdf/isExtendedRef | Identifies the relationship of a CITE Collection URN with an extended reference to that URN without the extended reference. |


## DSE Namespace

| Verb | Comment|
|------|--------|
| http://www.homermultitext.org/dse/rdf/appearsOn | An object (any URN) appears on a physical surface (CITE URN) |
| http://www.homermultitext.org/dse/rdf/hasOnIt | A physical surface (CITE URN) has an object (any URN) on it |
| http://www.homermultitext.org/dse/rdf/illustratedBy | An object (any URN) is illustrated by an image or region of an image (CITE URN for a CITE Image object) |
| http://www.homermultitext.org/dse/rdf/illustrates | An image or region of an image (CITE URN for a CITE Image object) illustrates an object (any URN) |
| http://www.homermultitext.org/dse/rdf/occursInText | Maps an analysis (any URN) to a passage of text (CTS URN)
| http://www.homermultitext.org/dse/rdf/analyzedAs | Maps a passage of text (CTS URN) to an analysis (any URN) |

### Additions to CITE Verbs

- The relationship of a collection (and all of its objects) to another collection. E.g. _folios_ to _codex_ , where every member of Folios implicitly has the properties of an object in Codex. 

| Verb | Comment|
|------|--------|
|      |        |

## CTS Namespace

These verbs capture the OHCO2 characterisics of texts.

| Verb | Comment|
|------|--------|
| http://www.homermultitext.org/cts/rdf/abbreviatedBy | Maps an XML namespace to an abbreviation |
| http://www.homermultitext.org/cts/rdf/belongsTo |  |
| http://www.homermultitext.org/cts/rdf/citationDepth |  |
| http://www.homermultitext.org/cts/rdf/containedBy |  |
| http://www.homermultitext.org/cts/rdf/contains |  |
| http://www.homermultitext.org/cts/rdf/hasSequence |  |
| http://www.homermultitext.org/cts/rdf/hasTextContent |  |
| http://www.homermultitext.org/cts/rdf/lang |  |
| http://www.homermultitext.org/cts/rdf/possesses |  |
| http://www.homermultitext.org/cts/rdf/translationLang |  |
| http://www.homermultitext.org/cts/rdf/xmlns |  |

## HMT Namespace

| Verb | Comment|
|------|--------|
| http://www.homermultitext.org/hmt/rdf/commentsOn | The relationship between scholia and text  |
| http://www.homermultitext.org/hmt/rdf/commentedOnBy | The relationship between text and scholia |
| http://www.homermultitext.org/hmt/rdf/hasDefaultImage | Should be in `dse:`  |
| http://www.homermultitext.org/hmt/rdf/isDefaultImage | Should be in `dse:` |
| http://www.homermultitext.org/hmt/rdf/editStatus | Editorial status of a text-bearing surface (the units by which the HMT collaborators edit)  |
| http://www.homermultitext.org/hmt/rdf/statusOf | The inverse of `hmt:editStatus`   |
| http://www.homermultitext.org/hmt/rdf/path | Specific to the HMT implementation of CITE Image Collections, expresses the path (local to a server) to binary image files  |
| http://www.homermultitext.org/hmt/rdf/imageCaptionProperty | Specific to the HMT implementation of CITE Image Collections, identifies the property in a CITE Collection that holds image-caption information. |
| http://www.homermultitext.org/hmt/rdf/imageRightsProperty | Specific to the HMT implementation of CITE Image Collections, identifies the property in a CITE Collection that holds image-rights information. |
| http://www.homermultitext.org/hmt/rdf/xmlOpen | Specific to the HMT implementation of CTS, maps a specific XML file's structure to a tabular representation |
| http://www.homermultitext.org/hmt/rdf/xpTemplate | Specific to the HMT implementation of CTS, maps a specific XML file's structure to a tabular representation |


