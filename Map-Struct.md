## Table of Contents
Preface
1. Introduction  
2. Set up  
2.1. Apache Maven  
2.2. Gradle  
2.3. Apache Ant  
2.4. Configuration options  
2.5. Using MapStruct on Java 9  
3. Defining a mapper  
3.1. Basic mappings  
3.2. Mapping Composition (experimental)  
3.3. [[Adding custom methods to mappers]]  
3.4. Mapping methods with several source parameters  
3.5. Mapping nested bean properties to current target  
3.6. Updating existing bean instances  
3.7. Mappings with direct field access  
3.8. Using builders  
3.9. Using Constructors  
4. Retrieving a mapper  
4.1. The Mappers factory (no dependency injection)  
4.2. Using dependency injection  
4.3. Injection strategy  
5. Data type conversions  
5.1. Implicit type conversions  
5.2. Mapping object references  
5.3. Controlling nested bean mappings  
5.4. Invoking custom mapping method  
5.5. Invoking other mappers  
5.6. Passing the mapping target type to custom mappers  
5.7. Passing context or state objects to custom methods  
5.8. Mapping method resolution  
5.9. Mapping method selection based on qualifiers  
6. Mapping collections  
6.1. Mapping maps  
6.2. Collection mapping strategies  
6.3. Implementation types used for collection mappings  
7. Mapping Streams  
8. Mapping Values  
8.1. Mapping enum to enum types  
8.2. [[Mapping enum-to-String or String-to-enum]]  
8.3. Custom name transformation  
9. Object factories  
10. Advanced mapping options  
10.1. [[Default values and constants]]  
10.2. [[Expressions]]  
10.3. Default Expressions  
10.4. Determining the result type  
10.5. Controlling mapping result for 'null' arguments  
10.6. Controlling mapping result for 'null' properties in bean mappings (update mapping methods only).  
10.7. Controlling checking result for 'null' properties in bean mapping  
10.8. Source presence checking  
10.9. Exceptions  
11. Reusing mapping configurations  
11.1. [[Mapping configuration inheritance]]  
11.2. Inverse mappings  
11.3. [[Shared configurations]]  
12. Customizing mappings  
12.1. Mapping customization with decorators  
12.2. Mapping customization with before-mapping and after-mapping methods  
13. Using the MapStruct SPI  
13.1. Custom Accessor Naming Strategy  
Mapping Exclusion Provider  
13.2. Custom Builder Provider  
13.3. Custom Enum Naming Strategy  
13.4. Custom Enum Transformation Strategy  
14. Third-party API integration  
14.1. Non-shipped annotations  
14.2. Lombok  