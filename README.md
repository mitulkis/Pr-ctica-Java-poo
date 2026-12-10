# Pr-ctica-Java-poo
Act 06
public class GestorInventario {
    private static final double BASE_PORCENTUAL = 100.0;
    private double precioUnitario;
    private int cantidadStock;

    public GestorInventario(String nombreArticulo, double precioUnitario, int cantidadStock) {
        setNombreArticulo(nombreArticulo);
        setPrecioUnitario(precioUnitario);
        setCantidadStock(cantidadStock);
    }

    public String getNombreArticulo() {
        return nombreArticulo;
    }
    public void setNombreArticulo(String nombreArticulo) {
        if (nombreArticulo == null || nombreArticulo.trim().isEmpty()) {
            throw new IllegalArgumentException("El nombre del artículo no puede estar vacío.");
        }
        this.nombreArticulo = nombreArticulo.trim();
    }
    public double getPrecioUnitario() {
        return precioUnitario;
    }
    public void setPrecioUnitario(double precioUnitario) {
        if (precioUnitario < 0) {
            throw new IllegalArgumentException("El precio unitario no puede ser negativo.");
        }
        this.precioUnitario = precioUnitario;
    }
    public int getCantidadStock() {
        return cantidadStock;
    }

    public void setCantidadStock(int cantidadStock) {
        if (cantidadStock < 0) {
            throw new IllegalArgumentException("La cantidad en stock no puede ser negativa.");
        }
        this.cantidadStock = cantidadStock;
    }


    public double calcularTotalConDescuento(double porcentajeDescuento) {
        if (porcentajeDescuento < 0 || porcentajeDescuento > BASE_PORCENTUAL) {
            throw new IllegalArgumentException("El porcentaje de descuento debe estar entre 0 y 100.");
        }
        double factorDescuento = 1.0 - (porcentajeDescuento / BASE_PORCENTUAL);
        return (precioUnitario * cantidadStock) * factorDescuento;
    }

    public void actualizarStock(int cantidadVendida) {
        if (cantidadVendida <= 0) {
            throw new IllegalArgumentException("La cantidad a descontar debe ser mayor a cero.");
        }
        if (cantidadVendida > cantidadStock) {
            throw new IllegalStateException("Stock insuficiente para realizar la operación.");
        }
        this.cantidadStock -= cantidadVendida;
    }


    public void imprimirDetalleInventario(double porcentajeDescuento) {
        double totalFinal = calcularTotalConDescuento(porcentajeDescuento);
        System.out.println("=== Resumen de Inventario ===");
        System.out.println("Artículo: " + nombreArticulo);
        System.out.printf("Precio unitario: $%.2f%n", precioUnitario);
        System.out.println("Stock disponible: " + cantidadStock + " unidades");
        System.out.printf("Total con %.1f%% de descuento: $%.2f%n", porcentajeDescuento, totalFinal);
    }

    public static void main(String[] args) {
        GestorInventario gestor = new GestorInventario("Teclado Mecánico", 850.00, 10);

        gestor.imprimirDetalleInventario(15.0);

        gestor.actualizarStock(3);
        System.out.println("\n--- Tras vender 3 unidades ---");
        gestor.imprimirDetalleInventario(15.0);
    }
}
