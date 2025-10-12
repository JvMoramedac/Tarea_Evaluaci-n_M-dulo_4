# 🚀 Tarea Evaluación 4: Interfaz de Recarga de Abonos de Transporte

[![Java](https://img.shields.io/badge/Java-11%2B-blue?logo=java)](https://www.oracle.com/java/)
[![Swing](https://img.shields.io/badge/Swing-GUI-orange)](https://docs.oracle.com/javase/tutorial/uiswing/)
[![Maven](https://img.shields.io/badge/Maven-Build-red?logo=apachemaven)](https://maven.apache.org/)
[![GitHub Repo stars](https://img.shields.io/github/stars/RamaFer2/Tarea_Evaluacion_Modulo_4?logo=github)](https://github.com/RamaFer2/Tarea_Evaluacion_Modulo_4)

¡Bienvenidos al repositorio de nuestro proyecto colaborativo para la **Tarea Evaluación 4**! Desarrollamos interfaces gráficas intuitivas en **Java Swing** para recargar abonos de transporte público: **Bonobús** (autobús) y **Bonotren** (tren). Usamos componentes como `JComboBox`, `JTextField`, `JButton` y `JOptionPane` para una experiencia simple y funcional. 

Este trabajo destaca la colaboración en equipo mediante GitHub, con ramas individuales para evitar conflictos y commits coordinados.

## 📋 Descripción del Proyecto
Imagina una app para recargar tarjetas de transporte de forma rápida. El usuario selecciona el mes/tipo de abono, ingresa el importe y confirma. Al pulsar el botón, se muestra una confirmación con los datos (ej: "¡Recarga de Bonobús para Abril - Importe: 10€!").

- **Objetivos**:
  - Crear interfaces diferenciadas (Bus: urbana y verde; Tren: paisajes otoñales y azul).
  - Integrar selección de meses en español (Enero-Diciembre).
  - Validar entradas y mostrar mensajes de éxito/error.

- **Tecnologías**:
  - **Java Swing**: Para la GUI.
  - **Maven**: Gestión de dependencias (incluye JUnit para tests).
  - **GitHub**: Control de versiones colaborativo.

## 👥 Autores y Colaboradores
| Nombre | Rol | GitHub |
|--------|-----|--------|
| **Fernando Tejado Muñoz** | Desarrollador Bonotren & Git Workflow | [@fernando21](https://github.com/fernando21) |
| **Francisco Javier Mora Lucena** | Desarrollador Bonobús & UI/UX | [@ramajavier](https://github.com/ramajavier) |
| **Contribuciones adicionales** | | [@JvMoramedac](https://github.com/JvMoramedac), [@RamaFer2](https://github.com/RamaFer2) |

¡Trabajamos en ramas paralelas (ej: `fernando21`, `ramajavier`) para un flujo eficiente!

## ✨ Características Principales
- **Selección de Mes/Tipo**: `JComboBox` con meses en español (usando array: `{"Enero", "Febrero", ...}`).
- **Campos de Entrada**: `JTextField` para número de tarjeta e importe.
- **Acciones**: Botón "Ingresar Dinero" / "Confirmar" con `ActionListener` para validar y mostrar `JOptionPane`.
- **Diferenciación Visual**:
  - **Bonobús**: Icono de autobús rojo, fondo urbano.
  - **Bonotren**: Icono de tren en paisaje otoñal, botones para tipos (Diario 3.80€, Mensual 45.99€, Trimestral 120€).
- **Extras**: Tooltips, validación de campos vacíos, cierre con confirmación (`WindowListener`).

### Screenshots
#### Bonobús - Vista Principal
![Bonobús Interface](https://via.placeholder.com/600x400?text=Recarga+Bus+Screenshot)  
*(Ventana con dropdown de meses, campos para importe/tarjeta y botón "Ingresar Dinero". Icono de bus rojo.)*

#### Bonotren - Vista Principal
![Bonotren Interface](https://via.placeholder.com/600x400?text=Recarga+Tren+Screenshot)  
*(Ventana con botones de tipos de bono, dropdown de meses y fondo de tren en otoño.)*

#### Confirmación de Recarga
![Confirmation Dialog](https://via.placeholder.com/300x200?text=Recarga+Confirmada:+Abril+-+10€)  
*(JOptionPane: "¡Su abono ha sido recargado para el mes de: Abril!")*

## 🛠️ Instalación y Ejecución
1. **Clona el Repositorio**:
   ```
   git clone https://github.com/RamaFer2/Tarea_Evaluacion_Modulo_4.git
   cd Tarea_Evaluacion_Modulo_4
   ```

2. **Compila con Maven**:
   ```
   mvn clean compile
   ```

3. **Ejecuta**:
   - Para Bonobús: `mvn exec:java -Dexec.mainClass="Bonobus"`
   - Para Bonotren: `mvn exec:java -Dexec.mainClass="Bonotren"`

   O abre en **IntelliJ IDEA** y usa el GUI Form Designer para editar.

**Requisitos**: Java 11+, Maven 3.6+.

## 📂 Estructura del Código
```
Tarea_Evaluacion_Modulo_4/
├── pom.xml                  # Dependencias (JUnit, etc.)
├── src/
│   ├── main/
│   │   └── java/
│   │       ├── Bonobus.java # Interfaz Bus: JComboBox, JTextFields, ActionListener
│   │       └── Bonotren.java # Interfaz Tren: Botones de tipos, JComboBox meses
│   └── test/                # Tests unitarios
├── .gitignore               # Archivos ignorados
└── README.md                # ¡Este archivo!
```

### Ejemplo de Código (Bonotren - Fragmento)
```java
import javax.swing.*;

public class Bonotren {
    private JPanel principal;
    private JButton bonoDiario380€Button;
    private JButton bonoMensual4599€Button;
    private JButton bonoTrimestra12000€Button;
    private JComboBox<String> comboBox1; // Meses: Enero-Diciembre
    private JButton confirmarButton;

    public static void main(String[] args) {
        JFrame frame = new JFrame("Bonotren");
        frame.setContentPane(new Bonotren().principal);
        frame.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
        frame.pack();
        frame.setVisible(true);
    }

    // ActionListener para confirmar
    private void confirmarAction() {
        String mes = (String) comboBox1.getSelectedItem();
        if (mes != null) {
            JOptionPane.showMessageDialog(null, "¡Recarga confirmada para: " + mes + "!");
        }
    }
}
```

## 🔗 GitHub y Colaboración
- **Repositorio Principal**: [Tarea_Evaluacion_Modulo_4](https://github.com/RamaFer2/Tarea_Evaluacion_Modulo_4)
- **Ramas Activas**: `main`, `fernando21` (2 commits ahead), `ramajavier` (actualizaciones recientes).
- **Historial**: Commits iniciales de @JvMoramedac (hace 2h), merges de @RamaFer2 (hace 36min).
- **Mejoras Sugeridas**: Añadir README inicial (¡hecho!), más tests y assets (imágenes en `/resources/`).

Usamos Git para trabajo paralelo: Cada uno en su rama, merges sin conflictos. ¡Eficiencia total! 🚀



## 💡 Conclusión
¡Hemos aprendido a crear menús sencillos y útiles con Swing! Con más imágenes y colores, estas interfaces pueden volverse impresionantes para apps reales de transporte. Este proyecto fortalece nuestras habilidades en GUI y trabajo en equipo.
