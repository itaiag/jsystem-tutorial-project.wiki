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
For this purpose we have the JSystem annotations. With the annotation we can change the way the building block is presented in the JSystem UI.
