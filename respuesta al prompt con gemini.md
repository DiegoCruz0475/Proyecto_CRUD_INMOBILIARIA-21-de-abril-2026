¡Hola! Como desarrollador senior, me encanta este desafío. Vamos a construir **crudcasas** utilizando una arquitectura moderna. 

Un punto importante: **Antigravity** es un framework de orquestación de agentes de IA. Para un CRUD funcional, lo utilizaremos como la "capa inteligente" que gestiona la lógica de negocio, mientras que Flutter y Firebase se encargan de la interfaz y la persistencia.

---

## 🏗️ Metodología de Trabajo: Agentes y Flujo

En esta práctica guiada, no solo programaremos; diseñaremos un ecosistema de agentes que gestionen las operaciones de las casas.

### 1. Definición de Agentes (Roles y Skills)
Diseñaremos dos agentes principales dentro de la lógica de tu App:

| Agente | Rol | Skill (Habilidad) |
| :--- | :--- | :--- |
| **Broker Agent** | Validador de Datos | Verificar que el precio sea positivo y la ubicación sea válida. |
| **Storage Agent** | Gestor de Firestore | Ejecutar las llamadas asíncronas a Firebase (CRUD). |

---

## 📂 Estructura del Proyecto

```text
crudcasas/
├── lib/
│   ├── agents/          # Definición de agentes Antigravity
│   │   ├── house_agent.dart
│   ├── models/          # Modelo de datos (Casa)
│   │   ├── house_model.dart
│   ├── services/        # Configuración Firebase
│   │   ├── firebase_service.dart
│   ├── ui/              # Interfaz de usuario
│   │   ├── home_screen.dart
│   └── main.dart
├── pubspec.yaml
```

---

## 🛠️ Paso 1: Configuración Inicial (Firebase y Librerías)

1.  **Consola Firebase:** Crea un proyecto en [Firebase Console](https://console.firebase.google.com/), añade una app Flutter y descarga el archivo `google-services.json`.
2.  **Firestore:** Habilita "Cloud Firestore" en modo prueba y crea una colección llamada `casas`.

En tu archivo `pubspec.yaml`, agrega las dependencias necesarias:

```yaml
dependencies:
  flutter:
    sdk: flutter
  firebase_core: ^3.0.0
  cloud_firestore: ^5.0.0
  antigravity: ^1.0.0 # Framework de agentes
```

---

## 🤖 Paso 2: Implementación de Código

### El Modelo (`models/house_model.dart`)
```dart
class House {
  String id;
  String nombre;
  String ubicacion;
  double precio;

  House({required this.id, required this.nombre, required this.ubicacion, required this.precio});

  Map<String, dynamic> toMap() => {
    "nombre": nombre,
    "ubicacion": ubicacion,
    "precio": precio,
  };
}
```

### El Agente Antigravity (`agents/house_agent.dart`)
Aquí definimos el **flujo de trabajo**. El agente recibe la orden y decide cómo interactuar con Firestore.

```dart
import 'package:antigravity/antigravity.dart';
import 'package:cloud_firestore/cloud_firestore.dart';

class HouseAgent extends Agent {
  final CollectionReference _db = FirebaseFirestore.instance.collection('casas');

  // Skill: Crear Casa con validación
  Future<void> createHouse(String nombre, String ubicacion, double precio) async {
    if (precio > 0) {
      await _db.add({'nombre': nombre, 'ubicacion': ubicacion, 'precio': precio});
    }
  }

  // Skill: Leer Casas
  Stream<QuerySnapshot> get housesStream => _db.snapshots();

  // Skill: Actualizar
  Future<void> updateHouse(String id, String nombre, String ubicacion, double precio) async {
    await _db.doc(id).update({'nombre': nombre, 'ubicacion': ubicacion, 'precio': precio});
  }

  // Skill: Borrar
  Future<void> deleteHouse(String id) async {
    await _db.doc(id).delete();
  }
}
```

---

## 📱 Paso 3: Interfaz de Usuario (`ui/home_screen.dart`)

Implementamos un `StreamBuilder` para que la lista se actualice en tiempo real cuando el Agente modifique Firestore.

```dart
import 'package:flutter/material.dart';
import '../agents/house_agent.dart';

class HomeScreen extends StatelessWidget {
  final HouseAgent agent = HouseAgent(); // Instancia del agente

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text("CRUD Casas - Antigravity")),
      body: StreamBuilder(
        stream: agent.housesStream,
        builder: (context, snapshot) {
          if (!snapshot.hasData) return Center(child: CircularProgressIndicator());
          var docs = snapshot.data!.docs;
          return ListView.builder(
            itemCount: docs.length,
            itemBuilder: (context, i) {
              return ListTile(
                title: Text(docs[i]['nombre']),
                subtitle: Text("${docs[i]['ubicacion']} - \$${docs[i]['precio']}"),
                trailing: IconButton(
                  icon: Icon(Icons.delete, color: Colors.red),
                  onPressed: () => agent.deleteHouse(docs[i].id),
                ),
              );
            },
          );
        },
      ),
      floatingActionButton: FloatingActionButton(
        onPressed: () => _showForm(context),
        child: Icon(Icons.add),
      ),
    );
  }

  void _showForm(BuildContext context) {
    // Aquí abrirías un modal para capturar Nombre, Ubicación y Precio
    // Al guardar, llamarías a: agent.createHouse(n, u, p);
  }
}
```

---

## 🚀 Guía para Estudiantes: Metodología Paso a Paso

Para que tus alumnos dominen esta práctica, diles que sigan este orden lógico:

1.  **Fase de Orquestación:** Antes de tocar Flutter, definan en papel qué hará cada agente. (Ej: "¿Quién valida que el precio no sea cero? El Agente").
2.  **Fase de Infraestructura:** Configurar Firebase. Sin el `google-services.json` correctamente puesto en `android/app`, nada funcionará.
3.  **Fase de Implementación de Skills:** Programar las funciones del Agente una a una. Primero `Create`, probarlo en la consola de Firebase, y luego seguir con el resto.
4.  **Fase de Integración:** Conectar el `StreamBuilder` de la UI con el flujo del Agente.

> **Nota para el éxito:** Asegúrate de inicializar Firebase en el `main.dart` antes de lanzar la app:
> ```dart
> void main() async {
>   WidgetsFlutterBinding.ensureInitialized();
>   await Firebase.initializeApp();
>   runApp(MyApp());
> }
> ```

¿Te gustaría que desarrollemos el código detallado del formulario modal para completar la funcionalidad del botón "Agregar"?
