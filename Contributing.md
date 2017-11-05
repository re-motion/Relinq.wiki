Contributions to re-linq must follow the following guidelines in order to keep up the standards and quality of re-linq:
## Integration Tests
* Integration tests must be provided in UnitTests/Parsing/QueryParserIntegrationTests
* The integration tests check that the LINQ-query corresponds to the expected expression tree

## Code Style
* The coding style and formatting must follow the setup shown in the rest of re-linq. To help with this, a ReSharper settings file is part of the project.
* New files are fitted with a license header. This is usually done automatically via [LicenseHeaderManager](https://github.com/rubicon-oss/LicenseHeaderManager/)
* There must be unit tests written in test first (or at least, be indistinguishable from a test first approach) for each change to the library code.
* Public and protected members must provide argument checks (see existing code). Simple argument checks (e.g. not-null or string-not-empty) are not explictly tested.

## License
re-linq is available under the Apache Software License (SAL) v2.0. 
First-time contributors are asked to sign a [Contributor Assignment Agreement](https://www.re-motion.org/web/?page_id=82).