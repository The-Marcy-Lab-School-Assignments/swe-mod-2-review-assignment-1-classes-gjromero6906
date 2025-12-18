# Short Response

## Question 1

For each scenario, identify whether the relationship is **inheritance** or **composition**, and provide a brief explanation.

For example, a `Song` and a `MediaItem` have an inheritance relationship because "a song is a type of media item". Meanwhile a team and player have a composition relationship because "a team has many players".

1. A `Car` class and an `Engine` class, where a car contains an engine
2. A `Dog` class and an `Animal` class, where a dog is a type of animal
3. A `Classroom` class and a `Student` class, where a classroom contains multiple students
4. A `Rectangle` class and a `Shape` class, where a rectangle is a type of shape
5. A `Computer` class and a `CPU` class, where a computer contains a CPU
6. A `Manager` class and an `Employee` class, where a manager is a type of employee

### Response 1

1. Composition because a car has an engine. The engine is a part of the car but is not a type of car.
2. Inheritance because dog is a type of animal
3. Composition a class room can have many students
4. Inheritance because a square can be a type of rectangle
5. Composition because a computer has a CPU as one of its components.
6. Composition because a manger can have many employee

---

## Question 2

In Problem 1, you are asked to implement a `Song`, `Podcast`, and `Audiobook` classes that all extend the `MediaItem` base class. Each class has their own `play()` method. This demonstrates **polymorphism**.

In your own words, explain what polymorphism means and why it is useful. Use the `MediaItem` example from this assignment to support your explanation.

### Response 2

`Polymorphism` means that different classes can share the same method name but have different implementations of that method. This allows objects to be treated as instances of a common base class while still behaving differently.

In the `MediaItem` example, `Song`, `Podcast`, and `Audiobook` all extend `MediaItem` and each has its own `play()` method. Even though they all respond to `play()`, each class plays its media in a different way. This is useful because it allows code to be more flexible and reusable—such as calling `play()` on any MediaItem without needing to know its specific type.

---

## Question 3

In JavaScript classes, properties and methods can be either **instance-level** or **static**.

a) What is the difference between an instance property and a static property?

b) Give an example of when you would want to use a static property or method instead of an instance property or method.

### Response 3

a) `An instance property or method` belongs to a specific object created from a class, and each instance has its own copy. A `static property or method` belongs to the class itself and is shared across all instances.

b) You would use a` static property or method` when the data or behavior should apply to the class as a whole rather than to individual objects. For example, a static method could be used to keep track of how many `Employee` objects have been created, since that information does not belong to any one employee but to the class itself.
