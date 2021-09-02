- Update method inheriting its configuration
```java
@Mapper
public interface CarMapper {

    @Mapping(target = "numberOfSeats", source = "seatCount")
    Car carDtoToCar(CarDto car);

    @InheritConfiguration
    void carDtoIntoCar(CarDto carDto, @MappingTarget Car car);
}
```

In case more than one method is applicable as source for the inheritance, the method name must be specified within the annotation:  
```java
@InheritConfiguration( name = "carDtoToCar" ).
```