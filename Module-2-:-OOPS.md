## Encapsulation

Encapsulation is defined as the wrapping up of data under a single unit. It is the mechanism that binds together code and the data it manipulates. Another way to think about encapsulation is, that it is a protective shield that prevents the data from being accessed by the code outside this shield. 

`// fields to calculate area`
`class Area {`

`int length;`
`int breadth;`

`// constructor to initialize values`
`Area(int length, int breadth) {`
	`this.length = length;`
	`this.breadth = breadth;`
`}`

`// method to calculate area`
`public void getArea() {`
	`int area = length * breadth;`
	`System.out.println("Area: " + area);`
`}`
`}`

`class Main {`
`public static void main(String[] args) {`

	`Area rectangle = new Area(2, 16);`
	`rectangle.getArea();`
`}`
`}`


## Inheritance
## Polymorphism
## Overriding/Overloading