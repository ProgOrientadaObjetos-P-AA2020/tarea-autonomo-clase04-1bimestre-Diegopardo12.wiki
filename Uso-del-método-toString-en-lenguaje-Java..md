## **Metodo toString en Java**<br/>

El método **toString()** se usa para crear una representación de **String** de un objeto utilizando el contenido del objeto. Este método debe ser anulado al escribir su clase. **toString()** se llama implícitamente cuando un objeto se concatena a una cadena como en **"hello " + anObject**. Este método también se hereda de java.lang.Object, por lo que deberemos sobrescribir este método.<br/>
**Veamos un ejemplo practico:<br/>**

    public class EmpleadoApp {
    public static void main(String[] args) {
 
        //Creamos dos objetos distintos
        Empleado empleado1=new Empleado("Fernando", "Ureña", 23, 600);
        Empleado empleado2=new Empleado("Antonio", "Lopez", 28, 900);
        Empleado empleado3=new Empleado("Alvaro", "Perez", 19, 800);
 
        //Mostramos la informacion del objeto
        System.out.println(empleado1.toString());
        System.out.println(empleado2.toString());
        System.out.println(empleado3.toString());
	    }	
    }


**Otro ejemplo:<br/>**

    public class User {
    private String firstName;
    private String lastName;
    
    public User(String firstName, String lastName) {
        this.firstName = firstName;
        this.lastName = lastName;
    }
    
    @Override
    public String toString() {
        return firstName + " " + lastName;
    }
    
    public static void main(String[] args) {
        User user = new User("John", "Doe");
        System.out.println(user.toString()); // Prints "John Doe"
	    }   
    }

El método toString() devuelve un String que representa el objeto. El contenido de este String depende del objeto sobre el que se esté aplicando.

El método toString()  **se invoca de forma automática cuando se nuestra un objeto mediante la instrucción System.out.println o System.out.print**

Esto quiere decir que las siguientes instrucciones son equivalentes:

    System.out.println(unObjeto.toString());
    
    System.out.println(unObjeto);

  
**Bibliografia:**<br/>

 - [ ] https://www.discoduroderoer.es/funcion-tostring-para-clases-en-java/<br/>
 - [ ] http://puntocomnoesunlenguaje.blogspot.com/2013/12/clase-object-java.html<br/>
 - [ ] https://www.arquitecturajava.com/java-tostring-overriding-y-eclipse/<br/>