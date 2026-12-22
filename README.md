# sistema-de-reserva-de-laboratorio



Application developed by students as part of an academic project, in order to improve and apply their software development knowledge.
System that handles reservations for 2 laboratories, where you can choose a scheduled time between 19:00 and 21:30.

This is a laboratory reservation management application that allows users to register, log in, and manage their reservations in a local database. The system provides the ability to choose between two laboratories (Laboratório A and Laboratório B) and includes differentiated permissions for users and administrators.

Features:

User Registration: Allows new users to register as Employees or Administrators.
Login: Users can log in to access their accounts.
Reservations: Users can reserve laboratories and view their current reservations.
Viewing and Deleting Reservations: Users can view their reservations and delete them when needed.
Scheduling Rules:

The same laboratory cannot be reserved on the same day.
A laboratory can only be reserved again after an interval of 15 days.
Employee (User):

Can schedule laboratory reservations.
Has limited access to their own reservations.
Administrator:

Can view all reservations made by all users.
Has the ability to delete any user's reservations.
Instructions for connecting to the database:

Have XAMPP installed on your machine and start the 'Apache' and 'MySQL' services.
Open the phpMyAdmin panel through XAMPP by clicking 'Admin' on the MySQL row, and create a database named 'x5'.
In the database, click the 'SQL' tab and run the command below:
CREATE TABLE Usuarios ( id_usuario INT AUTO_INCREMENT PRIMARY KEY, nome VARCHAR(100) NOT NULL, email VARCHAR(100) NOT NULL UNIQUE, senha VARCHAR(255) NOT NULL, tipo ENUM('admin', 'usuario') NOT NULL, usuario_name VARCHAR(50) NOT NULL );

-- Tabela de Laboratórios CREATE TABLE Laboratorio ( id_laboratorio INT AUTO_INCREMENT PRIMARY KEY, nome VARCHAR(100) NOT NULL, descricao TEXT, localizacao VARCHAR(100) NOT NULL );

-- Tabela de Reservas CREATE TABLE Reservas ( id_reserva INT AUTO_INCREMENT PRIMARY KEY, id_usuario INT NOT NULL, id_laboratorio INT NOT NULL, data_reserva DATE NOT NULL, hora_inicio TIME NOT NULL, hora_fim TIME NOT NULL, status ENUM('confirmada', 'pendente', 'cancelada') NOT NULL, FOREIGN KEY (id_usuario) REFERENCES Usuarios(id_usuario) ON DELETE CASCADE, FOREIGN KEY (id_laboratorio) REFERENCES Laboratorio(id_laboratorio) ON DELETE CASCADE );

-- Tabela de Disponibilidades CREATE TABLE Disponibilidades ( id_disponibilidade INT AUTO_INCREMENT PRIMARY KEY, id_laboratorio INT NOT NULL, data DATE NOT NULL, hora_inicio TIME NOT NULL, hora_fim TIME NOT NULL, nome varchar(30) NOT NULL, numero_paciente varchar(30) NOT NULL, FOREIGN KEY (id_laboratorio) REFERENCES Laboratorio(id_laboratorio) ON DELETE CASCADE );

Then click 'Go' and run another command:
INSERT INTO laboratorio (id_laboratorio, nome) VALUES (1, 'Laboratório A'), (2, 'Laboratório B');

Make sure XAMPP is running in the background. The application is ready to use.
Application developed in Python with a MySQL database, using the phpMyAdmin panel.
