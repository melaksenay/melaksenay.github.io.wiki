# Welcome to the home page of the wiki for melaksenay.github.io! 

 - melaksenay.github.io was created to practice GitHub website applications.
 - I'm going to make some more pages to talk about other stuff now.

# New Stuff

Ok, now I am trying to do some syntax formatting (formatting by language). This will be in Ruby:

```ruby
require 'redcarpet'

markdown= Redcarpet.new("Hello")
puts markdown.to_html 

```
This one is in Java. Copy pasting my candy class code!
```java
public class Candy {
// Define Variables
	
	final private String  type;
	
	private double weight;
	
	private double isprice;
	
	private boolean isSold;

	//Default Constructor that initializes everything
	public Candy () {
		
		this.weight=0;
		 this.isprice=0;
		this.type="";
		this.isSold=false;
		
		
	}
	//Constructors
	public Candy (String givenType, double numWeight, double numPrice, boolean sold) {
		
		this.type=givenType;
		this.weight=numWeight;
		this.isprice=numPrice;
		this.isSold=sold;
		
	}
		
	public Candy (String type, double weight, double price) {
		
		this.type=type;
		this.weight=weight;
		this.isprice=price;
		this.isSold=false;
		
	}
	
	//Getter methods
	public String getType() {
		
	return this.type;
		
		
	}
	
	public double getWeight() {
	
	return this.weight;

		
	}
	
	public double getPrice() {
		
	return this.isprice;

		
	}
	
	public boolean isSold() {
		
	return this.isSold;

		
	}
	
	
		
	//Setter methods
	public void sell() {
		
		this.isSold = true;
	}
	
	
	
	public void setPrice(double price) {
		
		isprice=price;
	}
		
	}
	
```
