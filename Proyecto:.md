Diagrama de clases (propuesta inicial)

1. Clase Principal
•	Contendrá el main() y será el punto de entrada del programa.
•	Se encargará de crear los objetos (doctores, pacientes, citas) y coordinar las operaciones.
2. Clase Persona (abstracta)
•	Atributos comunes: nombre, edad, sexo, telefono.
•	Métodos abstractos o genéricos: mostrarInformacion().
•	Se usará como clase padre para Doctor y Paciente.
3. Clase Doctor (hereda de Persona)
•	Atributos: especialidad, cedulaProfesional.
•	Métodos: atenderPaciente(), agendarCita().
4. Clase Paciente (hereda de Persona)
•	Atributos: idPaciente, historialMedico.
•	Métodos: solicitarCita(), mostrarHistorial().
5. Clase Cita
•	Atributos: idCita, fecha, hora, Doctor doctor, Paciente paciente.
•	Métodos: mostrarCita(), cancelarCita().
6. Clase Usuario (abstracta o interfaz)
•	Puede representar a cualquier persona que use el sistema (ej. administrador, doctor, paciente).
•	Interfaz IUsuario con métodos como iniciarSesion() y cerrarSesion().
7. Clase Administrador (hereda de Usuario o Persona)
•	Atributos: idAdmin, nivelAcceso.
•	Métodos: registrarDoctor(), registrarPaciente(), generarReporte().
8. Interfaz Pagable (ejemplo de polimorfismo con interfaces)
•	Método: procesarPago().
•	Puede ser implementada por clases como Cita (si tiene costo) o Factura.
Uso de herencia y polimorfismo
•	Herencia: Doctor y Paciente heredan atributos de Persona.
•	Polimorfismo:
	Se podría tener un método mostrarInfo() que funciona diferente en Doctor y Paciente.
	Interfaces como Pagable permiten que distintas clases (Cita, Factura, etc.) implementen su propia versión de procesarPago().
<img width="567" height="554" alt="image" src="https://github.com/user-attachments/assets/98d7c30f-de7c-4d49-a1ce-94f6622f8f47" />
