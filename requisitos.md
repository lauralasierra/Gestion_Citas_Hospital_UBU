# 🏥 Sistema de Gestión de Citas Médicas - Hospital UBU

Este documento contiene la especificación de requisitos para la nueva plataforma de gestión de citas de médicos especialistas.

## 1. Introducción
El objetivo es optimizar la asignación de citas y mejorar la comunicación entre los especialistas y los pacientes del hospital.

## 2. Requisitos Funcionales (RF)
| ID | Requisito | Descripción |
| :--- | :--- | :--- |
| **R1-01** | **Búsqueda de Especialistas** | El sistema permitirá filtrar médicos por nombre, especialidad o centro médico. |
| **RF-02** | **Reserva de Citas** | El paciente podrá seleccionar un hueco libre en la agenda y recibir confirmación inmediata. |
| **RF-03** | **Gestión de Agenda** | El médico especialista podrá bloquear horarios para cirugías o formación. |
| **RF-04** | **Cancelación Automática** | El sistema liberará automáticamente el hueco cuando un paciente cancele con >24h de antelación. |
| **RF-05** | **Notificaciones** | Envío de recordatorios vía email o SMS 48 horas antes de la consulta. |

## 3. Requisitos No Funcionales (RNF)
* **RNF-01 (Seguridad):** Los datos médicos deben estar encriptados según la normativa RGPD.
* **RNF-02 (Disponibilidad):** El sistema debe estar operativo el 99.9% del tiempo.
* **RNF-03 (Usabilidad):** La interfaz debe ser accesible para personas con discapacidad visual.

## 4. Actores del Sistema
* **Paciente:** Persona que solicita, consulta o cancela sus citas.
* **Médico Especialista:** Usuario que gestiona su agenda y consulta los datos del paciente.
* **Administrador:** Personal del hospital que gestiona las altas y bajas de facultativos.
