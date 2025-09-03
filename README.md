# Proyecto.Libros
public class Libro {
    private String titulo;
    private String autor;
    private int numEjemplares;
    private int numPrestados;

    public Libro() {
        this.titulo = "";
        this.autor = "";
        this.numEjemplares = 0;
        this.numPrestados = 0;
    }

    public Libro(String titulo, String autor, int numEjemplares, int numPrestados) {
        this.titulo = titulo;
        this.autor = autor;
        this.numEjemplares = numEjemplares;
        this.numPrestados = numPrestados;
    }

    public String getTitulo() { return titulo; }
    public void setTitulo(String titulo) { this.titulo = titulo; }

    public String getAutor() { return autor; }
    public void setAutor(String autor) { this.autor = autor; }

    public int getNumEjemplares() { return numEjemplares; }
    public void setNumEjemplares(int numEjemplares) { this.numEjemplares = numEjemplares; }

    public int getNumPrestados() { return numPrestados; }
    public void setNumPrestados(int numPrestados) { this.numPrestados = numPrestados; }

    public boolean prestar() {
        if (numPrestados < numEjemplares) {
            numPrestados++;
            return true;
        }
        return false;
    }

    public boolean devolver() {
        if (numPrestados > 0) {
            numPrestados--;
            return true;
        }
        return false;
    }

    @Override
    public String toString() {
        return "Título: " + titulo +
               ", Autor: " + autor +
               ", Ejemplares: " + numEjemplares +
               ", Prestados: " + numPrestados;
    }
}


public class Main {
    public static void main(String[] args) {
        // Crear libro con datos
        Libro libro1 = new Libro("Cien años de soledad", "Gabriel García Márquez", 5, 0);

        // Mostrar datos
        System.out.println(libro1);

        // Prestar ejemplares
        if (libro1.prestar()) {
            System.out.println("Se prestó un ejemplar.");
        } else {
            System.out.println("No hay ejemplares disponibles.");
        }

        // Devolver ejemplares
        if (libro1.devolver()) {
            System.out.println("Se devolvió un ejemplar.");
        } else {
            System.out.println("No hay ejemplares prestados para devolver.");
        }

        // Mostrar nuevamente datos
        System.out.println(libro1);
    }
}


public class Main {
    public static void main(String[] args) {
        // Crear libro con datos
        Libro libro1 = new Libro("Cien años de soledad", "Gabriel García Márquez", 5, 0);

        // Mostrar datos
        System.out.println(libro1);

        // Prestar ejemplares
        if (libro1.prestar()) {
            System.out.println("Se prestó un ejemplar.");
        } else {
            System.out.println("No hay ejemplares disponibles.");
        }

        // Devolver ejemplares
        if (libro1.devolver()) {
            System.out.println("Se devolvió un ejemplar.");
        } else {
            System.out.println("No hay ejemplares prestados para devolver.");
        }

        // Mostrar nuevamente datos
        System.out.println(libro1);
    }
}
