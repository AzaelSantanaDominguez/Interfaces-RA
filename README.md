# Práctica 6: Realidad Aumentada con Vuforia en Unity

Aplicación Android de realidad aumentada con **Vuforia Engine**. Tiene **dos objetivos de seguimiento** (Image Targets) y cada uno muestra un **objeto 3D distinto** cuando la cámara detecta su imagen.

- **Vídeo:**

  

https://github.com/user-attachments/assets/8b7677e5-1fee-401a-bb68-b2e7bf8f0a8e



| Objetivo | Imagen | Objeto 3D |
|---|---|---|
| `sahur` | `sahur_scaled.jpg` | <!-- objeto 1 --> |
| `tral` | `tral_scaled.jpg` | <!-- objeto 2 --> |

---

## Versiones

| Componente | Versión |
|---|---|
| Unity | 6000.6.4f1 (URP) |
| Vuforia Engine | 11.4.4 |
| Plataforma | Android (probado en un Xiaomi) |

El enunciado describe el flujo de Unity 2017 (carpeta `QCAR`, *XR Settings*, licencia en la ARCamera). En las versiones actuales de Vuforia algunos pasos han cambiado. Abajo se indica qué se hizo en cada caso.

## 1. Proyecto y Vuforia

1. Proyecto nuevo de Unity **sin espacios en el nombre**, como recomienda el enunciado.
2. Vuforia se instaló con el paquete *Add Vuforia Engine to a Unity Project* de developer.vuforia.com. El paquete añade Vuforia Engine como un paquete de Unity (`Packages/com.ptc.vuforia.engine-11.4.4.tgz`) y el menú **GameObject → Vuforia Engine**.
3. Se eliminó la **Main Camera** y se añadió la **AR Camera** (*GameObject → Vuforia Engine → AR Camera*), para que no haya dos cámaras ni dos Audio Listener.

## 2. Licencia

Se creó una licencia básica en el **License Manager** de Vuforia (*Develop → License Manager → Generate Basic License*). La clave se introdujo en **Vuforia Configuration → App License Key**. En las versiones actuales la licencia ya no se pone en el componente *Vuforia Behaviour* de la ARCamera.

> La clave de licencia no se incluye en este README.

## 3. Base de datos de objetivos

Se siguió el método del enunciado: crear los objetivos en el **Target Manager**.

1. *Develop → Target Manager → Generate Database*, de tipo **Device**, con el nombre `Raimundo`.
2. *Add Target → Image* para cada imagen, con un **ancho de 0,2 m**. Es aproximadamente el tamaño con el que se muestran las imágenes en la pantalla del ordenador al probar la app.
3. Se comprobó la **valoración con estrellas** de cada imagen, que indica lo fácil que será detectarla. Las imágenes con mucho contraste y detalle, y sin patrones repetitivos, puntúan mejor.
4. *Download Database → Unity Editor*, e importación del `.unitypackage` en el proyecto. Se generan dos carpetas:
   - `Assets/StreamingAssets/Vuforia/Raimundo.xml` y `Raimundo.dat`: la base de datos que usa la app en el móvil para reconocer las imágenes.
   - `Assets/Editor/Vuforia/ImageTargetTextures/Raimundo/`: las imágenes que se muestran en el editor como vista previa.

> **Alternativa actual:** Vuforia también permite crear un Image Target con *Type = From Image*, arrastrando directamente la imagen en Unity, sin base de datos. Aquí se usó la base de datos para seguir el enunciado y aprovechar la valoración de las imágenes.

En la versión actual, la base de datos se carga y activa sola cuando un Image Target la usa. Ya no hace falta el componente *Database Load Behaviour* con *Load* y *Activate* que menciona el enunciado.

## 4. Escena

```
AR Camera
Target_Sahur   (Image Target · From Database · Raimundo / sahur)
   └── Objeto3D_1
Target_Tral    (Image Target · From Database · Raimundo / tral)
   └── Objeto3D_2
```

- Cada **Image Target** usa en su *Image Target Behaviour* el tipo **From Database**, con la base de datos `Raimundo` y su imagen.
- Cada objeto 3D es **hijo** de su Image Target. Cuando Vuforia detecta una imagen, coloca el Image Target sobre ella y muestra sus hijos; cuando la pierde, los oculta.
- Los objetos están escalados en proporción al ancho de la imagen (unos 0,1 m para una imagen de 0,2 m) y elevados la mitad de su altura, para que queden **apoyados sobre la imagen**.

La práctica no necesita scripts propios: todo el comportamiento viene de los componentes de Vuforia.

## 5. Build para Android

| Ajuste (Player Settings) | Valor |
|---|---|
| Minimum API Level | **Android 10.0 (API 29)**: lo exige Vuforia 11 |
| Scripting Backend | IL2CPP |
| Target Architectures | ARM64 |
| Graphics APIs | OpenGLES3 |
| Application Entry Point | Activity |

### Problemas encontrados

- **El build se cancelaba en un segundo, sin error visible en la consola.** El log mostraba:
  ```
  BuildFailedException: Vuforia Engine requires a Minimum Android API level of Android 10.0 (API Level 29).
  ```
  Vuforia comprueba los ajustes antes de compilar y cancela el build si no se cumplen. Se solucionó subiendo *Minimum API Level* a 29. Unity guardaba el log en la carpeta del proyecto (`Logs/Editor.log`), no en el `Editor.log` global, y eso dificultó encontrar el error.
- **Avisos `TextureImporter object at version 1, below the supported minimum`** al importar la base de datos. Vienen de los `.meta` de las texturas de vista previa que genera el Target Manager. Desaparecen al reimportarlas y no afectan a la detección.

## 6. Prueba

1. Instalar el APK en el móvil y conceder el **permiso de cámara**.
2. Abrir las dos imágenes objetivo en la pantalla del ordenador.
3. Apuntar el móvil a cada imagen: aparece su objeto 3D encima. Al apartar la cámara, el objeto desaparece.

Para mejorar la detección conviene bajar un poco el brillo del monitor (menos reflejos) y mantener la imagen entera dentro del encuadre.
