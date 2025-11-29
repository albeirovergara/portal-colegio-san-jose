# 🎓 Portal Educativo - Colegio San José

Portal web educativo completo con sistema de gestión académica, actividades, noticias y calendario de eventos.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)

## 📋 Descripción

Sistema de gestión educativa integral que permite la administración de usuarios, notas, actividades, noticias y eventos. Diseñado para facilitar la comunicación entre administradores, maestros y estudiantes.

## ✨ Características Principales

### 👨‍💼 Panel de Administrador
- ✅ Gestión completa de usuarios (agregar, editar, eliminar)
- ✅ Gestión de materias del currículo
- ✅ Publicación y administración de noticias
- ✅ Gestión de calendario de eventos institucionales

### 👨‍🏫 Panel de Maestro
- ✅ Gestión de notas de estudiantes (3 notas + promedio)
- ✅ Creación de actividades con archivos adjuntos
- ✅ Visualización de entregas de estudiantes
- ✅ Descarga de trabajos entregados
- ✅ Sistema de comunicación (chat)

### 👨‍🎓 Panel de Estudiante
- ✅ Visualización de notas con promedio general
- ✅ Vista de actividades asignadas
- ✅ Descarga de material adjunto por el maestro
- ✅ Entrega de trabajos con archivos
- ✅ Acceso a noticias y calendario de eventos
- ✅ Sistema de comunicación (chat)

### 🌐 Características Generales
- ✅ Sistema de autenticación con roles
- ✅ Interfaz responsive y moderna
- ✅ Gestión de archivos (subida y descarga)
- ✅ Calendario de eventos con separación de próximos y pasados
- ✅ Sistema de noticias institucionales
- ✅ Diseño intuitivo con iconos Font Awesome

## 🚀 Demo en Vivo

Puedes ver el proyecto en acción aquí: [GitHub Pages](https://tu-usuario.github.io/colegio-san-jose/PW_Colegio_San_Jose.html)

## 📦 Instalación

1. Clona el repositorio:
```bash
git clone https://github.com/tu-usuario/colegio-san-jose.git
```

2. Abre el archivo en tu navegador:
```bash
cd colegio-san-jose
# Abre PW_Colegio_San_Jose.html en tu navegador
```

¡Eso es todo! No requiere instalación de dependencias.

## 🔐 Credenciales de Prueba

### Administradores
| Usuario | Contraseña | Nombre |
|---------|-----------|---------|
| admin | admin123 | Juan Pérez |
| director | director123 | María González |

### Maestros
| Usuario | Contraseña | Nombre |
|---------|-----------|---------|
| maestro1 | maestro123 | Carlos Rodríguez |
| maestro2 | maestro123 | Ana Martínez |
| profesor | profesor123 | Luis Fernández |

### Estudiantes
| Usuario | Contraseña | Nombre |
|---------|-----------|---------|
| estudiante1 | est123 | Pedro Sánchez |
| estudiante2 | est123 | Laura Torres |
| alumno | alumno123 | Sofia Ramírez |

## 📁 Estructura del Proyecto

```
colegio-san-jose/
├── PW_Colegio_San_Jose.html    # Archivo principal de la aplicación
├── database.json                # Documentación de la base de datos
├── README.md                    # Este archivo
└── .vscode/                     # Configuración del editor (opcional)
```

## 🎨 Tecnologías Utilizadas

- **HTML5**: Estructura del sitio
- **CSS3**: Estilos y animaciones
- **JavaScript (Vanilla)**: Lógica de la aplicación
- **Font Awesome 6.0**: Iconos
- **LocalStorage**: Almacenamiento de datos (en memoria)

## 💡 Funcionalidades Detalladas

### Sistema de Notas
- Registro de 3 notas por materia
- Cálculo automático de promedios
- Código de colores (verde ≥4.0, amarillo 3.0-3.9, rojo <3.0)
- Edición en tiempo real por maestros

### Sistema de Actividades
- Creación de tareas por maestros
- Adjuntar archivos de instrucciones
- Fecha límite de entrega
- Seguimiento de entregas
- Descarga de trabajos de estudiantes

### Sistema de Noticias
- Publicación por administradores
- Fecha automática de publicación
- Visible para todos los usuarios
- Formato de fecha en español

### Calendario de Eventos
- Gestión de eventos institucionales
- Separación automática de eventos próximos y pasados
- Indicadores visuales por estado
- Formato de fecha completo

## 🔄 Flujo de Trabajo

1. **Administrador** crea usuarios, materias, publica noticias y eventos
2. **Maestro** crea actividades, sube material y gestiona notas
3. **Estudiante** descarga material, entrega trabajos y consulta notas
4. **Todos** pueden ver noticias, eventos y usar el chat

## 🛠️ Desarrollo

### Requisitos
- Navegador web moderno (Chrome, Firefox, Edge, Safari)
- Editor de código (VS Code recomendado)

### Modificar el Proyecto
1. Abre `PW_Colegio_San_Jose.html` en tu editor
2. Realiza los cambios necesarios
3. Guarda y recarga en el navegador

## 📝 Notas Importantes

- Los datos se almacenan en memoria (JavaScript)
- Los cambios se pierden al recargar la página
- Para persistencia real, se requiere un backend
- Las contraseñas están en texto plano (solo para demostración)

## 🤝 Contribuciones

Las contribuciones son bienvenidas. Por favor:

1. Fork el proyecto
2. Crea una rama para tu feature (`git checkout -b feature/AmazingFeature`)
3. Commit tus cambios (`git commit -m 'Add some AmazingFeature'`)
4. Push a la rama (`git push origin feature/AmazingFeature`)
5. Abre un Pull Request

## 📄 Licencia

Este proyecto es de código abierto y está disponible bajo la [Licencia MIT](LICENSE).

## 👨‍💻 Autor

**Tu Nombre**
- GitHub: [@tu-usuario](https://github.com/tu-usuario)

## 🙏 Agradecimientos

- Font Awesome por los iconos
- Cloudflare por el CDN
- La comunidad de desarrolladores

---

⭐ Si te gusta este proyecto, dale una estrella en GitHub!
