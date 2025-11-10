# 🎓 UniPass

> Tu universidad en tu bolsillo

**UniPass** es una aplicación móvil segura para gestionar y verificar credenciales estudiantiles digitales de forma instantánea.

## 📋 Descripción

**UniPass** permite a los estudiantes universitarios llevar su credencial estudiantil en formato digital, facilitando el acceso a instalaciones mientras proporciona un sistema robusto de verificación de identidad para el personal de seguridad.

Desarrollada con Flutter, UniPass combina seguridad de nivel empresarial con una experiencia de usuario fluida y moderna.

## 🎯 Criterios de Éxito

### 1. 🔐 Seguridad y Verificación de Identidad
- **Autenticación biométrica** (huella, Face ID) para acceder a la credencial
- **Códigos QR dinámicos** que cambian cada pocos segundos para evitar fraudes
- **Verificación en dos pasos** durante el registro inicial
- **Encriptación end-to-end** de los datos del estudiante
- Detección de dispositivos comprometidos (rooted/jailbroken)

### 2. ⚡ Velocidad de Verificación
- Verificación en **menos de 3 segundos**
- Escaneo de QR instantáneo
- Funcionamiento **offline** (sincronización previa de datos)
- Interfaz clara con foto visible inmediatamente

### 3. 🛡️ Prevención de Fraude
- **Marca de agua digital** visible en la credencial
- Protección contra screenshots con marcas visibles
- **Timestamp visible** que demuestra que la credencial está activa
- Validación de integridad de la aplicación

### 4. 📱 Usabilidad para Estudiantes
- **Acceso rápido**: máximo 2 toques desde pantalla de bloqueo
- Funciona con **batería baja** (modo de emergencia)
- Brillo automático aumentado al mostrar credencial
- Modo oscuro para diferentes condiciones de luz
- Soporte multiidioma

### 5. 🔄 Confiabilidad Técnica
- **Disponibilidad 99.9%** del sistema
- Funcionalidad offline completa después de activación inicial
- Sincronización automática de datos (vigencia, suspensiones)
- Backup automático de credenciales

### 6. 🔒 Privacidad y Cumplimiento
- Solo muestra **información necesaria** al verificador
- Registro de auditoría de accesos
- Cumplimiento con regulaciones de protección de datos (GDPR/CCPA)
- Control granular de datos visibles

### 7. 👥 Gestión Administrativa
- Dashboard para **revocar credenciales** inmediatamente
- Emisión masiva de credenciales para nuevos estudiantes
- Reportes detallados de uso y accesos
- Actualización de datos sin reemitir credenciales

### 8. ✨ Experiencia de Usuario
- **Onboarding simple** (menos de 5 minutos)
- Accesibilidad completa (lectores de pantalla)
- Notificaciones de vencimiento o actualizaciones
- Diseño intuitivo y moderno

## 📊 Métricas de Éxito Objetivo

| Métrica | Objetivo |
|---------|----------|
| Tiempo promedio de verificación | < 3 segundos |
| Tasa de adopción | > 90% en 3 meses |
| Incidentes de fraude | < 0.1% |
| Disponibilidad del sistema | > 99.9% |
| Satisfacción del usuario | > 4.5/5 ⭐ |
| Tiempo de onboarding | < 5 minutos |

## 🚀 Características Principales

- ✅ **Credencial Digital Segura**: Código QR dinámico con renovación automática
- ✅ **Verificación Biométrica**: Face ID, Touch ID o huella dactilar
- ✅ **Modo Offline**: Funciona sin conexión a internet
- ✅ **Verificación Instantánea**: Para personal de seguridad
- ✅ **Actualizaciones Automáticas**: Sincronización de datos en tiempo real
- ✅ **Multi-plataforma**: iOS y Android
- ✅ **Dashboard Administrativo**: Gestión centralizada de credenciales

## 🛠️ Tecnologías

- **Framework**: Flutter 3.x
- **Lenguaje**: Dart
- **Autenticación**: Firebase Authentication / Auth0
- **Base de datos**: Firebase Firestore / PostgreSQL
- **Almacenamiento local**: Hive / SQLite
- **Generación QR**: qr_flutter
- **Biometría**: local_auth
- **Estado**: Riverpod / Bloc

## 📦 Requisitos Previos

- Flutter SDK >= 3.0.0
- Dart SDK >= 3.0.0
- Android Studio / Xcode
- Cuenta de Firebase (opcional)

## 🏃 Inicio Rápido

```bash
# Clonar el repositorio
git clone https://github.com/tu-usuario/tec-creds.git

# Navegar al directorio
cd tec-creds

# Instalar dependencias
flutter pub get

# Ejecutar la aplicación
flutter run
```

## 📱 Plataformas Soportadas

- ✅ Android (API 21+)
- ✅ iOS (iOS 12+)
- 🔄 Web (en desarrollo)

## 🧪 Testing

```bash
# Ejecutar tests unitarios
flutter test

# Ejecutar tests de integración
flutter test integration_test

# Verificar cobertura de código
flutter test --coverage
```

## 📝 Estructura del Proyecto

```
lib/
├── core/           # Configuración y utilidades base
├── features/       # Funcionalidades por módulo
│   ├── auth/       # Autenticación
│   ├── credential/ # Gestión de credenciales
│   ├── scanner/    # Escaneo y verificación
│   └── profile/    # Perfil de usuario
├── shared/         # Componentes compartidos
└── main.dart       # Punto de entrada
```

## 🤝 Contribución

Las contribuciones son bienvenidas. Por favor:

1. Fork el proyecto
2. Crea una rama para tu feature (`git checkout -b feature/AmazingFeature`)
3. Commit tus cambios (`git commit -m 'Add some AmazingFeature'`)
4. Push a la rama (`git push origin feature/AmazingFeature`)
5. Abre un Pull Request

## 📄 Licencia

Este proyecto está bajo la Licencia MIT - ver el archivo [LICENSE](LICENSE) para más detalles.

## 👨‍💻 Autores

- **Tu Equipo** - *Desarrollo inicial*

## 🙏 Agradecimientos

- Comunidad Flutter
- Equipo de seguridad universitaria
- Estudiantes testers

---

**Nota**: Esta aplicación maneja datos sensibles. Asegúrate de seguir las mejores prácticas de seguridad y cumplir con las regulaciones de protección de datos aplicables.
