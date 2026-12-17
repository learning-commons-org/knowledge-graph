## Changelog

## Knowledge Graph [v1.18.0](https://github.com/learning-commons-org/knowledge-graph/compare/v1.17.0...v1.18.0) (2026-12-17)

**December 17, 2026**

### Data v1.18.0

#### Data updates

- Updated [U.S. academic standards crosswalks](https://docs.learningcommons.org/knowledge-graph/datasets/standards/us-academic-standards-crosswalks) to count learning components aligned to substandards
  - Added Math and English Language Arts (ELA) crosswalks for standards whose learning components are on their substandards
  - Updated scores on existing Math crosswalks
- Made fixes and updates to [Math learning components](https://docs.learningcommons.org/knowledge-graph/datasets/learning-components/math-learning-components/dataset)
  - New Jersey
    - Updated 7 alignments to learning components (learning components unchanged)
    - Removed 13 alignments on 7 standards that are no longer in the state's standards frameworks (3.MD.C.5, 3.MD.C.5a, 3.MD.C.5b, 3.MD.C.6, 3.MD.C.7, K.MD.B.3, N.RN.B.3)
    - Pointed standards 7.SP.A.1 and 7.SP.A.2 back to their current IDs
  - Completed alignments to South Carolina standards for all grades, with crosswalks to Common Core State Standards (CCSS) standards in [U.S. academic standards crosswalks](https://docs.learningcommons.org/knowledge-graph/datasets/standards/us-academic-standards-crosswalks)
  - Realigned North Carolina standards that were split into substandards
- Added `status` and `dateRetired` fields to [`LearningComponent`](https://docs.learningcommons.org/knowledge-graph/schemas/learning-components#learningcomponent) entities and [`supports`](https://docs.learningcommons.org/knowledge-graph/schemas/learning-components#supports) relationships
- Added pending 2026 standards frameworks for Ohio (Social Studies), Oregon (English Language Arts (ELA)), South Dakota (Math), and Washington (English Language Arts (ELA)) to [U.S. academic standards](https://docs.learningcommons.org/knowledge-graph/datasets/standards/us-academic-standards)
- Implemented changes to make standards framework and standards framework item identifiers stable across all future releases
  - [`StandardsFramework`](https://docs.learningcommons.org/knowledge-graph/schemas/standards#standardsframework) and [`StandardsFrameworkItem`](https://docs.learningcommons.org/knowledge-graph/schemas/standards#standardsframeworkitem) identifiers are now based on `caseIdentifierUUID` only, so they no longer change when a publisher's CASE URI or statement code changes
  - Relationship identifiers no longer include `description`, so they no longer change when description text is edited

## Knowledge Graph [v1.17.0](https://github.com/learning-commons-org/knowledge-graph/compare/v1.16.0...v1.17.0) (2026-11-10)

**November 11, 2026**

### Data v1.17.0

- Added the [New Meridian Mastery Statistics](https://docs.learningcommons.org/knowledge-graph/datasets/learning-components/new-meridian-mastery-statistics) dataset, which estimates the difficulty of mastering Math learning components and Common Core standards (grades 3–8 and high school)
- Added **Language Development standards** to the [U.S. academic standards](https://docs.learningcommons.org/knowledge-graph/datasets/standards/us-academic-standards) dataset
  - Includes data included in the now-removed English Language Development Standards Framework dataset (WIDA ELD 2020)
  - Added English language development standards for Arizona, California, Florida, Montana, North Carolina, and Texas
  - Added Spanish language development standards (Marco DALE)
  - Added **English Language Development** and **Spanish Language Development** to [`AcademicSubjectENUM`](https://docs.learningcommons.org/knowledge-graph/schemas/enums-and-formats#academicsubjectenum)
  - Added **Pending Implementation** to [`AdoptionStatusENUM`](https://docs.learningcommons.org/knowledge-graph/schemas/enums-and-formats#adoptionstatusenum)
- Updated the [ELA learning components](https://docs.learningcommons.org/knowledge-graph/datasets/learning-components/ela-learning-components) dataset
  - Corrected the `attributionStatement` on [`supports`](https://docs.learningcommons.org/knowledge-graph/schemas/learning-components#supports) relationships to Common Core ELA standards

## Knowledge Graph [v1.16.0](https://github.com/learning-commons-org/knowledge-graph/compare/v1.15.0...v1.16.0) (2026-10-21)

**October 21, 2026**

### Data v1.16.0

- Updated the [U.S. academic standards](https://docs.learningcommons.org/knowledge-graph/datasets/standards/us-academic-standards) dataset from Common Good Learning Tools (CGLT) data
  - Added current standards frameworks for Kentucky (ELA) and Tennessee (Science)
  - Updated Kentucky (ELA, 2019) and Tennessee (Science, 2017) frameworks to be superseded frameworks (existing relationships to other entities preserved)
  - Added pending standards frameworks for Louisiana (Mathematics), Louisiana (ELA), North Carolina (ELA), Ohio (ELA), and Washington (Mathematics)
- Fixed [U.S. academic standards](https://docs.learningcommons.org/knowledge-graph/datasets/standards/us-academic-standards) data issues
  - Arkansas: Removed orphaned, superseded standards
  - Minnesota: Gave unique identifiers to standards that shared a UUID
- Made fixes and updates to [Math learning components](https://docs.learningcommons.org/knowledge-graph/datasets/learning-components/math-learning-components)
  - Aligned to South Carolina (K–8, Algebra 1, Geometry with Statistics, and Algebra 2 with Probability) standards in [U.S. academic standards](https://docs.learningcommons.org/knowledge-graph/datasets/standards/us-academic-standards), with crosswalks to Common Core State Standards (CCSS) in [U.S. academic standards crosswalks](https://docs.learningcommons.org/knowledge-graph/datasets/standards/us-academic-standards-crosswalks)
  - Added alignments to more Arkansas, California, Georgia, Mississippi, and Utah standards (text matches an already-aligned standard)
  - Realigned one Arizona standard
  - Realigned two Grade 7 learning components about slicing three-dimensional figures from Common Core State Standards (CCSS) 7.G.B.5 (and matching state standards) to 7.G.A.3

## Knowledge Graph [v1.15.0](https://github.com/learning-commons-org/knowledge-graph/compare/v1.14.0...v1.15.0) (2026-10-14)

**October 14, 2026**

### Data v1.15.0

- Changed the format of [IM® v.360](https://docs.learningcommons.org/knowledge-graph/datasets/curriculum/im-v360) instructional materials from HTML to Markdown
  - Applies to the `content` property on [`Material`](https://docs.learningcommons.org/knowledge-graph/schema-reference/curriculum#material) entities
  - Math notation is kept as LaTeX
  - Image descriptions that were in screen-reader-only markup are now in the Markdown image alt text
  - IM® v.360 available as a gated dataset in the [Dataset catalog](https://platform.learningcommons.org/dataset-catalog)&nbsp;↗
- Fixes and updates to [Math Learning Components](https://docs.learningcommons.org/knowledge-graph/datasets/learning-components/math-learning-components)
  - Aligned to [U.S. academic standards](https://docs.learningcommons.org/knowledge-graph/datasets/standards/us-academic-standards) for Alaska, Arizona, Oklahoma, and Virginia, with crosswalks to <Tooltip tip="Common Core State Standards">CCSS</Tooltip>
  - Realigned to [U.S. academic standards](https://docs.learningcommons.org/knowledge-graph/datasets/standards/us-academic-standards) for North Carolina, Texas, and Wisconsin
  - Removed Montana cultural-context learning components from <Tooltip tip="Common Core State Standards">CCSS</Tooltip> and other states' standards

## Knowledge Graph [v1.14.0](https://github.com/learning-commons-org/knowledge-graph/compare/v1.13.1...v1.14.0) (2026-09-22)

**September 22, 2026**

### Data v1.14.0

- Added new datasets to Knowledge Graph
  - [English Learners Success Forum Guidelines](https://docs.learningcommons.org/knowledge-graph/datasets/instructional-guidance/english-learners-success-forum-guidelines)
  - [Eedi Misconceptions Graph](https://docs.learningcommons.org/knowledge-graph/datasets/learning-components/eedi-misconceptions-graph)
  - [OpenSciEd](https://docs.learningcommons.org/knowledge-graph/datasets/curriculum/openscied) available as a gated dataset in the [Dataset catalog](https://platform.learningcommons.org/dataset-catalog)&nbsp;↗
- Fixes and updates to the [U.S. academic standards](https://docs.learningcommons.org/knowledge-graph/datasets/standards/us-academic-standards) dataset
  - Filled in missing `statementType` and `normalizedStatementType` fields
  - Made some reclassifications (e.g. "Standard Grouping" → "Standard")
  - `gradeLevel` corrections in Indiana Science (e.g., K-12 by default → more specific grade bands)
  - Fixed `inLanguage` values for Indiana Science, South Carolina Social Studies, Illinois Science, and Indiana Social Studies standards (English standards were mislabeled as Spanish)

### Platform updates

- New [Dataset catalog](https://platform.learningcommons.org/dataset-catalog) for easy downloading of Knowledge Graph datasets

### Github updates

- Update license + README ([#54](https://github.com/learning-commons-org/knowledge-graph/issues/54)) ([69591b0](https://github.com/learning-commons-org/knowledge-graph/commit/69591b0a39f5bb2bc9e28cda95fe41a6af64105b))

## Knowledge Graph [v1.13.1](https://github.com/learning-commons-org/knowledge-graph/compare/v1.13.0...v1.13.1) (2026-09-09)

**September 9, 2026**

### Data v1.13.1

- Restored the [`jaccard`](https://docs.learningcommons.org/knowledge-graph/schema-reference/standards#understanding-the-jaccard-score) property on [`hasStandardAlignment`](https://docs.learningcommons.org/knowledge-graph/schema-reference/standards#hasstandardalignment) relationships (unintentionally removed in [v1.12.0](https://github.com/learning-commons-org/knowledge-graph/blob/main/CHANGELOG.md#data-v1120))

## Knowledge Graph [v1.13.0](https://github.com/learning-commons-org/knowledge-graph/compare/v1.12.0...v1.13.0) (2026-08-27)

**August 27, 2026**

### Data v1.13.0

- Updated the [US academic standards](https://docs.learningcommons.org/knowledge-graph/datasets/us-academic-standards) dataset from <Tooltip tip="Common Good Learning Tools">CGLT</Tooltip> data
  - Added new standards frameworks for Iowa (Social Studies), Maryland (Social Studies), Minnesota (Mathematics), Minnesota (Social Studies), Montana (<Tooltip tip="English Language Arts">ELA</Tooltip>), Oklahoma (Science), Oregon (Social Science), and South Dakota (<Tooltip tip="English Language Arts">ELA</Tooltip>)
  - Any superseded frameworks have `isCurrent=false` (existing relationships to other entities preserved)
  - Updated [`adoptionStatus`](https://docs.learningcommons.org/knowledge-graph/schema-reference/standards#standardsframework) for Alabama Science (2023) from "Pending Implementation" to "Adopted"
- Fixed [US academic standards](https://docs.learningcommons.org/knowledge-graph/datasets/us-academic-standards) data issues
  - North Dakota (<Tooltip tip="English Language Arts">ELA</Tooltip>) — Incorrect `statementType` and `normalizedStatementType` for a standard
  - Ohio (<Tooltip tip="English Language Arts">ELA</Tooltip>) — Incorrect `statementType` and `normalizedStatementType` for a standard
  - Montana (Social Studies) — Incorrect `statementType` and `normalizedStatementType` for several standards
  - Updated `author` and `attributionStatement` for Indiana Mathematics

## Knowledge Graph [v1.12.0](https://github.com/learning-commons-org/knowledge-graph/compare/v1.11.0...v1.12.0) (2026-08-12)

**August 12, 2026**

### Data v1.12.0

- Added [Carnegie Skills Progressions](https://docs.learningcommons.org/knowledge-graph/datasets/carnegie-skills-progressions) dataset
  - Employer-recognized skills progressions for high school students
  - Sourced from the [Carnegie Foundation for the Advancement of Teaching](https://www.carnegiefoundation.org/) and [ETS](https://www.ets.org/)&nbsp;↗'s _Skills Progressions, Vol. 1_
- Added [XQ Competencies](https://docs.learningcommons.org/knowledge-graph/datasets/xq-competencies) dataset
  - Competencies for high school students
  - Sourced from the [XQ Institute](https://xqsuperschool.org/)&nbsp;↗'s _XQ Competencies_
- Updated [US academic standards](https://docs.learningcommons.org/knowledge-graph/datasets/us-academic-standards) from <Tooltip tip="Common Good Learning Tools">CGLT</Tooltip> data
  - Refreshed existing standards frameworks' content
  - Added new standards frameworks with new UUIDs and `isCurrent=true`
      - New frameworks are not yet aligned with [Learning components](https://docs.learningcommons.org/knowledge-graph/schema-reference/learning-components).
         Currently, all [Learning components](https://docs.learningcommons.org/knowledge-graph/schema-reference/learning-components) → [Standards](https://docs.learningcommons.org/knowledge-graph/schema-reference/standards) alignments still reference the old standards.
  - Deprecated old standards frameworks with `isCurrent=false` (preserved existing relationships)
  - Removed `isCurrent` from [`StandardsFrameworkItem`](https://docs.learningcommons.org/knowledge-graph/schema-reference/standards#standardsframeworkitem) (remains on [`StandardsFramework`](https://docs.learningcommons.org/knowledge-graph/schema-reference/standards#standardsframework))
  - Updated [`adoptionStatus`](https://docs.learningcommons.org/knowledge-graph/schema-reference/standards#standardsframework) to reflect <Tooltip tip="Common Good Learning Tools">CGLT</Tooltip> values
  - Updated [`gradeLevel`](https://docs.learningcommons.org/knowledge-graph/schema-reference/standards#standardsframeworkitem) values to match <Tooltip tip="Common Good Learning Tools">CGLT</Tooltip> source values

## Knowledge Graph [v1.11.0](https://github.com/learning-commons-org/knowledge-graph/compare/v1.10.1...v1.11.0) (2026-07-09)

**July 09, 2026**

### Data v1.11.0

#### Added and updated [Academic Standards](/knowledge-graph/graph-reference/academic-standards) fields

- [`StandardsFrameworkItem`](https://docs.learningcommons.org/knowledge-graph/graph-reference/academic-standards#standardsframeworkitem)
  - Added optional `alternateStatementCode` field for statement codes that are not included in the [CASE specification](https://www.imsglobal.org/activity/case)&nbsp;↗ but are commonly used by publishers, teachers, and other edtech practitioners – Currently populated for [Texas Essential Knowledge and Skills (TEKS)](https://tea.texas.gov/curriculum-and-instruction/texas-essential-knowledge-and-skills-teks) and various other states' standards
- [`StandardsFramework`](https://docs.learningcommons.org/knowledge-graph/graph-reference/academic-standards#standardsframework) and [`StandardsFrameworkItem`](https://docs.learningcommons.org/knowledge-graph/graph-reference/academic-standards#standardsframeworkitem)
  - Updated `author` and `attributionStatement` fields to include mention of the state
  - Added `isCurrent` field that indicates whether the record is the most up-to-date version for the state-subject pair

## Knowledge Graph [v1.10.1](https://github.com/learning-commons-org/knowledge-graph/compare/v1.10.0...v1.10.1) (2026-07-01)

**July 01, 2026**

### Data v1.10.1

#### Fixed missing math Crosswalks

Restored math Standards Crosswalks between Texas and CCSS that were incorrectly removed in v1.9.0. Both the JSONL downloads and REST API have been updated. No other data was affected.

If you downloaded the Knowledge Graph JSONL files or queried the standards crosswalks during v1.9.0 or v1.10.0, re-download or re-query to pick up the restored data.

## Knowledge Graph [v1.10.0](https://github.com/learning-commons-org/knowledge-graph/compare/v1.9.0...v1.10.0) (2026-06-18)

**June 18, 2026**

### Data v1.10.0

#### English Language Arts (ELA) Learning Components

License and attribution statement values have been updated for each individual row.

#### Illustrative Mathematics

Improved data quality:

- Trimmed whitespace from fields
- Fixed `inLanguage` and `gradeLevel` fields where they didn't match `ENUM`
- Removed duplicate `hasChild` and `hasReference` relationships
- Updated `mutuallyExclusiveWith` relationship to always be bi-directional
- Added missing `Material` entities

#### Standards fixes

- Montana Social Studies - Several standards had `normalizedStatementType` incorrectly set to null
- New York Math - One standard had `statementType` and `normalizedStatementType` incorrectly set to null and was missing some Learning Component aligments
- Indiana Science - Some standards had `subject` incorrectly set to "Other"
- Removed a few Learning Components that were duplicated and causing inaccurate Jaccard scores for state Standards Crosswalks

## Knowledge Graph [v1.9.0](https://github.com/learning-commons-org/knowledge-graph/compare/v1.8.0...v1.9.0) (2026-05-27)

**May 27, 2026**

### Data v1.9.0

#### English Language Arts Learning Components

We've added Learning Components for English Language Arts, authored by Choice-filled Lives Network. The first release covers grades K–2 and is aligned to Common Core State Standards for ELA along with ELA standards from 12 states. Coverage now spans both Mathematics and English Language Arts.

#### Learning Component aligned states

We've added alignments to Learning Components for ELA standards from:
  - Connecticut
  - Delaware
  - Illinois
  - Maryland
  - Michigan
  - Mississippi
  - Nevada
  - New Hampshire
  - Vermont
  - Washington
  - Washington, D.C.
  - Wyoming

## Knowledge Graph [v1.8.0](https://github.com/learning-commons-org/knowledge-graph/compare/v1.7.0...v1.8.0) (2026-04-23)

**March 26, 2026**

### API updates
Added a curriculum dependency map endpoint for getting dependencies and prerequisites between Lesson Groupings.

### Data v1.8.0
#### Learning component aligned states

We've added alignments to learning components and crosswalks to Common Core for standards from:

* Alabama
* Arkansas
* Missouri
* North Dakota
* Oregon
* Wyoming

We also completed the alignments to learning components from Texas for grades K-1, which completes all grades for Texas.

## Knowledge Graph [v1.7.0](https://github.com/learning-commons-org/knowledge-graph/compare/v1.6.0...v1.7.0) (2026-03-26)

**March 26, 2026**

### Learning component aligned states

We’ve added alignments to learning components and crosswalks to Common Core for standards from:

* Georgia
* Iowa
* Kentucky
* Tennessee
* West Virginia

### Data quality improvements

We’ve updated some of the alignments between learning components and the state standards from the following states to address inconsistencies:

* Utah
* South Dakota
* Mississippi
* Idaho
* Ohio

### Addition of `publisherIdentifier`

We added a new property `publisherIdentifier` for content nodes in Illustrative Mathematics. This property contains the ID that was originally assigned by Illustrative Mathematics. The field is available in both flat file downloads and REST API responses.

## Knowledge Graph [v1.6.0](https://github.com/learning-commons-org/knowledge-graph/compare/v1.5.0...v1.6.0) (2026-03-12)

**March 12, 2026**

### Learning component aligned states

We’ve added alignments to learning components and crosswalks to Common Core for standards from:

* Kansas

### Data quality improvements

* We've updated some of the alignments between learning components and Massachusetts state standards in order to fix some inconsistent alignments.
* We've fixed the direction of the hasDependency relationship between curriculum components in Illustrative Mathematics content.

## Knowledge Graph [v1.5.0](https://github.com/learning-commons-org/knowledge-graph/compare/v1.4.0...v1.5.0) (2026-02-26)

**February 26, 2026**

### Learning component aligned states

We’ve added alignments to learning components and crosswalks to Common Core for standards from:

* North Carolina

### Curriculum scope and sequence REST API endpoints

We’ve introduced a new set of curriculum endpoints and expanded our academic standards lookup capabilities.

**Curriculum**

* New endpoints provide structured access to curriculum metadata for Illustrative Math’s IM360 scope and sequence  
* Access courses, scope and sequence, lesson groupings (units/modules), lessons, activities, and assessments  
* View academic standards aligned to lessons, activities, and assessments  
* Note: instructional materials (lesson/activity/assessment content) are not included  

**Academic Standards**

* Added three new endpoints to retrieve lessons, activities, and assessments aligned to a specific academic standard by CASE UUID

## Knowledge Graph [v1.4.0](https://github.com/learning-commons-org/knowledge-graph/compare/v1.3.0...v1.4.0) (2026-02-12)

**February 12, 2026**

This release adds new aligned states.

## **Updates**

### Learning component aligned states

We’ve added alignments to learning components and crosswalks to Common Core for standards from:

* Florida
* Idaho
* Mississippi
* Ohio
* South Dakota
* Utah

## **Knowledge Graph [v1.3.0](https://github.com/learning-commons-org/knowledge-graph/compare/v1.2.0...v1.3.0) (2026-01-28)**

**January 28, 2026**

This release adds a new aligned state, makes the Illustrative Mathematics 360 curriculum’s scope and sequence available under CC-BY 4.0, and the Knowledge Graph is now available for download in newline delimited jsonl format with UTF-8 encoding.

## **Updates**

### **Learning component aligned states**

We've added alignment between learning components and standards for the following states:

* Massachusetts

### **Illustrative Mathematics scope and sequence (CC BY-4.0)**

The scope and sequence for the Illustrative Mathematics 360 curriculum is now available under a CC BY-4.0 license. 

### **Learner Variability Navigator**

We’ve added the relevantToStandard relationship that links a Factor to a StandardFrameworkItem for Common Core ELA standards. 

### **Graph-native JSON**

The Knowledge graph data is available for download in newline delimited jsonl format with UTF-8 encoding.

### **CSV deprecation**

The Knowledge Graph can no longer be downloaded as CSV flat files from v1.3.0 onwards. Any CSV flat files that were previously downloaded will be unaffected.

## **Knowledge Graph [v1.2.0](https://github.com/learning-commons-org/knowledge-graph/compare/v1.1.0...v1.2.0) (2025-12-08)**

**December 8, 2025**

This release adds a new learning component aligned state and a new relationship for Standards crosswalks.

## Updates

### Learning component aligned states

We’ve added alignment between learning components and standards for the following states:

* Wisconsin

### Crosswalks

You can now compare the individual state standards to their alignment to Common Core state standards using four new fields. Learn more [here](https://docs.learningcommons.org/knowledge-graph/v1-2-0/entity-and-relationship-reference/crosswalks).

### Learner Variability Navigator

The Learner Variability Navigator dataset from Digital Promise is now available to the private beta.

### Attribution statement

We’ve updated our attribution statement to reflect the name Learning Commons.

## **Knowledge Graph [v1.1.0](https://github.com/learning-commons-org/knowledge-graph/compare/v1.0.0...v1.1.0) (2025-10-30)**

**October 30, 2025**

This release adds new learning component aligned states and a new state academic standards framework.

## **Updates**

### **Learning component aligned states**

We've added alignment between learning components and standards for the following states:

* Louisiana  
* Montana  
* Pennsylvania  
* Washington, D.C.

### **Academic standards**

We've added academic standards for Washington, D.C
