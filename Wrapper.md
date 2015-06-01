Wrapper
AGMadera edited this page 6 hours ago · 1 revision
 Pages 4
Home
E.T.E
Unidad 1
Wrapper
Clone this wiki locally

	 Clone in Desktop
Las clases envolventes tienen dos principales funciones en java:

1) Proveen un mecanismo para envolver (wrap) valores primitivos en un objeto, de esta manera los datos primitivos pueden tener actividades o comportamientos que son reservados solo para los objetos (como ser agregados a una colección o ser retornados de un método como simple Object).

2) Proveen útiles funciones para realizar conversiones: a cadena, cambiar de base numérica(octal, hexadecimal), u otros tipos primitivos.

Existe para cada tipo primitivo una clase envolvente, nombrada igual que su dato primitivo pero su nombre empieza con mayuzcula.

Primitive - Wrapper - Constructors

byte - Byte - byte or String

char - Character - char

double - Double - double or String

Para realizar conversiones podemos utilizar algunos métodos:

xxxValue(): Cuando se necesita el valor númerico de un envolvente a un primitivo podemos utilizar cualquiera de los muchos métodos xxxValue().

Ejemplo:

    Integer var = new Integer(42);

    byte b = var.byteValue();
    short s = var.shortValue();
    double d = var.doubleValue();
Ambos parseXxx() y valueOf() toman un String como argumento y arrojan NumberFormatException si la cadena no esta formada propiamente, y pueden convertir objetos String a diferentes bases numéricas (radix).

parseXxx(): Regresa el primitivo nombrado.

valueOf(): Regresa un nuevo objeto wrapped del tipo del que fue invocado.

Ejemplo:

    double d4 = Double.parseDouble("3.14");

    long L2 = Long.parseLong("101010", 2); // El resultado es 42

    Long L3 = Long.valueOf("101010", 2); // // El resultado es 42
toString(): Obtener una representación significativa de un objeto dado. Este método nos regresa una cadena con el valor del primitivo envuelto en el objeto.

Ejemplo:

     Double d = new Double("3.14");

     System.out.println("d = "+ d.toString() ); //El resuktado es: d = 3.14
