## JSystem Annotations

What if we will have another test method (building block) in the same class with different parameters? For example:

```java
public class BuildingBlocksExamples extends SystemTestCase4 {

	private int number;

	private String animal;

	@Test
	public void guessANumber() {
		report.report("You guessed: " + number);
	}

	@Test
	public void guessAnAnimal() {
		report.report("You guessed: " + animal);
	}

	public int getNumber() {
		return number;
	}

	public void setNumber(int number) {
		this.number = number;
	}

	public String getAnimal() {
		return animal;
	}

	public void setAnimal(String animal) {
		this.animal = animal;
	}
}
```
For this purpose we have the JSystem annotations *@TestProperties*. With the annotation we can change the way the building block is presented in the JSystem UI.

For example, we can filter the parameters and tell JSystem to show only specific parameters for a specific test.
In the previous example we can do

```java
	@Test
	@TestProperties(paramsInclude = {"number"})
	public void guessANumber() {
		report.report("You guessed: " + number);
	}
````
This way, we will see only the parameters that are relevant to this specific building block.

We can also use the *@TestProperties* annotation for setting a more friendly and informative name to the building block. We can set a name using the *@TestProperties* annotation name element

```java
	@Test
	@TestProperties(name = "Guessing the number '${number}'",paramsInclude = {"number"})
	public void guessANumber() {
		report.report("You guessed: " + number);
	}
````
Let's try out this and a few other cool JSystem features



