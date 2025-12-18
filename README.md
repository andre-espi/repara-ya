# ReparaYa 🛠️📱

**ReparaYa** es una aplicación móvil desarrollada en **Java** utilizando **Android Studio**. La plataforma conecta a "Maestros" (plomeros, albañiles, electricistas) con clientes que necesitan servicios técnicos en su hogar de forma rápida y confiable.

## 🚀 Funcionalidades Principales

### Para el Maestro (Prestador de Servicios)
* **Perfil Profesional:** Espacio para mostrar trabajos anteriores, especialidad y ubicación.
* **Gestión de Agenda:** Sistema automático que impide la sobreposición de citas. Si una hora ya está agendada, el sistema bloquea la disponibilidad.

### Para el Cliente (Usuario)
* **Geolocalización:** Visualización de los maestros más cercanos según su ubicación.
* **Agendamiento Inteligente:** Selección de día y hora según la disponibilidad real del maestro.
* **Transparencia de Precios:** El costo del servicio es calculado automáticamente por la aplicación para garantizar tarifas justas.

## 🛠️ Stack Tecnológico
* **Lenguaje:** Java
* **Entorno de Desarrollo:** Android Studio
* **Gestión de Dependencias:** Gradle.

## ⚙️ Lógica de Negocio Destacada
* **Algoritmo de Disponibilidad:** Se implementó una validación lógica donde `if (hora_solicitada == hora_ocupada)` el sistema retorna un estado de error, protegiendo la agenda del trabajador.
* **Cálculo de Tarifas:** El precio es gestionado íntegramente por la lógica del backend de la app, estandarizando los cobros por tipo de servicio y tiempo estimado.

## 🏗️ Instalación y Uso
1. Clona el repositorio: `git clone https://github.com/andre-espi/repara-ya.git`
2. Abre el proyecto en **Android Studio**.
3. Sincroniza los archivos de **Gradle**.
4. Ejecuta en un emulador con API nivel 24 o superior.
