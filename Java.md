# Java

## Géneral
https://medium.com/tag/java

## Releases
1. docs: https://docs.oracle.com/en/java/javase/index.html
2. history: https://dev.java/download/releases/
3. LTS versions roadmap: https://www.oracle.com/java/technologies/java-se-support-roadmap.html#:~:text=Java%20SE%207%2C%208%2C%2011,Java%2021%20in%20September%202023.
 
## Evolution
https://dev.java/evolution/

## Laguages updates
- Java 9 -  Modular dev : https://www.youtube.com/watch?v=rfOjch4p0Po
- article-Java 8 à 11 : https://blog.engineering.publicissapient.fr/2018/09/25/de-java-8-a-11-nouveautes-et-conseils-pour-migrer/
- v9 to v19 : https://docs.oracle.com/en/java/javase/19/language/java-language-changes.html#GUID-1D8E4E08-A03C-4462-9801-26152159EE55

### Keywords:
- v9 : `modules Jigsaw`, `try-with-resources`, `@SafeVarargs`, `Anonymous class : diamond <>`, `naming : Underscore`, `interface : private method`
- v10 : `type inference : var ✅`
- v11 LTS : `type inference lambda : var ✅`
- v12 : `switch (preview) 🌀`
- v13 : `switch (preview) 🌀`, `text blocks (preview) 🌀`
- v14 : `switch ✅`, `text blocks (preview) 🌀`, `records classes (preview) 🌀`, `instanceof (preview) 🌀`
- v15 : `sealed classes (preview) 🌀`, `record classes (preview) 🌀`, `instanceof (preview) 🌀`, `text blocks ✅`
- v16 : `sealed classes (preview) 🌀`, `record classes ✅`, `instanceof ✅`, `text blocks ✅`
- v17 LTS: `sealed classes ✅`, `matching switch (preview) 🌀`
- v18 : `matching switch (preview) 🌀`
- v19 : `matching switch (preview) 🌀`, `record patterns (preview) 🌀`
- v20 : (coming soon) march 2023 📆 
- v21 LTS : (coming soon) sept 2023 📆 

### Java 9 example
```java
package kevkidev.demo.java9;

public class PizzaV9 {

	private static class Pizzeria implements AutoCloseable {

		@Override
		public void close() throws Exception {
			System.out.println("Pizzeria closed.");
		}

		@SafeVarargs // before v9 : only to methods that cannot be overridden and
		private void build(String... pizzaNames) {// now it's possible on private methods
			for (String name : pizzaNames) {
				System.out.println("Building " + name);
			}
		}
	}

	private interface IPizzeria<T> {
		public void open(T value);

		/*
		 * Private interface methods are supported. This support allows nonabstract
		 * methods of an interface to share code between them.
		 */
		private void commonCode() {

		}

		default void method() {
			commonCode();
		}
	}

	public static void main(String[] args) throws Exception {
		System.out.println("Starting...");

		// final pizzeria
		Pizzeria pizzeria = new Pizzeria();
		// effectivily final pizzeria
		final Pizzeria pizzeria2 = new Pizzeria();

		// java 8
		try (Pizzeria p1 = pizzeria; Pizzeria p2 = pizzeria2;) {
			System.out.println("with v8");
		}

		// java 9
		try (pizzeria; pizzeria2) {
			System.out.println("with v9+");
			pizzeria.build("Rene", "Royale", "Orientale");
		}

		// You can use diamond syntax in conjunction with anonymous inner classes.
		IPizzeria<String> oo = new IPizzeria<>() { // <> not possible before v9

			@Override
			public void open(String value) {
				// TODO Auto-generated method stub
			}
		};

		// The underscore character is not a legal name.
		int _ = 0; // it doesn't compile
	}
}

```

### Java 10+ example (in progress...)
```java
package kevkidev.demo.java10;

import java.util.Arrays;

public class PizzaV10Next {

	@FunctionalInterface
	private static interface Make {
		void make(int value);
	}

	private static class Pizzeria implements AutoCloseable {

		@Override
		public void close() throws Exception {
			System.out.println("Closed");
		}

		void make(Make maker) {
			maker.make(5);
		}

	}

	private static class Var {

	}

	// private static interface var { // wrong
	// }

	public static void main(String[] args) throws Exception {
		System.out.println("Starting v10...");

		// A new identifier named var is now available for local variables with non-null
		// initializers. Using this identifier, the type of the variable is inferred
		// from the context. The code from the previous example can be rewritten as
		// shown in the following example:
		var pizzeria = new Pizzeria();

		// var is a reserved type name, not a keyword, which means that existing code
		// that uses var as a variable, method, or package name is not affected
		{
			var var = 0; // it's okay
		}

		{
			var var = new Var(); // it's okay
		}

		Var var = new Var(); // it's okay

		var pizzas = Arrays.asList("Rene", "Royale", "Orientale");

		// var with try
		try (var piz = new Pizzeria();) {
			System.out.println("with v10+");
		}

		var piz = new Pizzeria();
		Make callback = (var val) -> { // var possible from v11
			System.out.println(val);
		};
		piz.make(callback);
	}
}
```