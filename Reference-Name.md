To easily retrieve models, it is recommended to create an `enum` containing the different model reference names:

```java
public enum ModelReference {

  MODEL_NAME_1("model name 1"),
  MODEL_NAME_2("model name 2");

  private final String name;

  ModelReference(String name){
    this.name = name;
  }

  public String getName(){
    return this.name;
  }

}
```