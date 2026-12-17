# AppUTEQ_avance

Aplicación Android de la UTEQ con navegación lateral (Navigation Drawer) y una pantalla por sección. Está hecha en Kotlin con Material 3 y el componente Navigation de Jetpack.

## Capturas

| Inicio | Menú lateral | Clientes |
|:------:|:------------:|:--------:|
| <img src="capturas/01_inicio.png" width="220"> | <img src="capturas/02_menu_lateral.png" width="220"> | <img src="capturas/03_clientes.png" width="220"> |

| Detalle del cliente | Productos | Noticias UTEQ |
|:-------------------:|:---------:|:-------------:|
| <img src="capturas/04_detalle_cliente.png" width="220"> | <img src="capturas/05_productos.png" width="220"> | <img src="capturas/06_noticias_uteq.png" width="220"> |

| Revistas UTEQ | Videos UTEQ | TikTok UTEQ |
|:-------------:|:-----------:|:-----------:|
| <img src="capturas/07_revistas_uteq.png" width="220"> | <img src="capturas/08_videos_uteq.png" width="220"> | <img src="capturas/09_tiktok_uteq.png" width="220"> |

## Funcionalidades

- Barra superior verde (`MaterialToolbar`) que muestra el título de la pantalla actual.
- Menú lateral (`DrawerLayout` + `NavigationView`) con encabezado que muestra el banner de la UTEQ, la foto de perfil circular y el nombre.
- Siete secciones en el menú: **Inicio, Clientes, Productos, Noticias UTEQ, Revistas UTEQ, Videos UTEQ** y **TikTok UTEQ**.
- Desde **Clientes**, el botón "Ver Detalles" abre la pantalla de **Detalle del cliente**, con flecha para volver.
- Menú de la barra superior con la opción "Información", que muestra un mensaje (Toast).
- Soporte de modo claro y oscuro (`Theme.Material3.DayNight`) y diseño de borde a borde (edge-to-edge).

## Estructura

Cada sección es un `Fragment` y todas se conectan en un único grafo de navegación (`res/navigation/nav_graph.xml`).

```
app/src/main/
├── java/com/example/apputeq_avance/
│   ├── MainActivity.kt          # Toolbar, drawer y NavController
│   ├── HomeFragment.kt
│   ├── ClientesFragment.kt      # Botón que navega al detalle
│   ├── DetalleFragment.kt
│   ├── ProductosFragment.kt
│   ├── NoticiasFragment.kt
│   ├── RevistasFragment.kt
│   ├── VideosFragment.kt
│   └── TikTokFragment.kt
└── res/
    ├── layout/                  # activity_main, nav_header y un layout por fragment
    ├── menu/                    # drawer_menu y toolbar_menu
    ├── navigation/nav_graph.xml
    └── drawable/                # íconos del menú, banner header_uteq y foto de perfil
```

## Tecnologías y dependencias

- Kotlin, Material Components (Material 3), ConstraintLayout
- `androidx.navigation:navigation-fragment-ktx` y `navigation-ui-ktx` 2.8.8
- `androidx.drawerlayout:drawerlayout` 1.2.0
- `de.hdodenhof:circleimageview` 3.1.0

## Requisitos

- Android Studio con Android Gradle Plugin 9.5.3
- `compileSdk` 37, `targetSdk` 37, `minSdk` 34
- JDK 11 como compatibilidad de Java

## Cómo ejecutarla

1. Abre la carpeta del proyecto en Android Studio.
2. Espera a que termine la sincronización de Gradle.
3. Selecciona un emulador o dispositivo con Android 14 (API 34) o superior.
4. Pulsa **Run ▶**.

## Autor

William Guaranda — Ingeniería en Telemática, Universidad Técnica Estatal de Quevedo (UTEQ).
