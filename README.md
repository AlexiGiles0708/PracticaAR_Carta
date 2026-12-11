# Práctica AR: carta con Vuforia

Proyecto de realidad aumentada con **Unity 6000.3.10f1** y **Vuforia Engine 11.4.4**.
Al apuntar la cámara a la carta, aparece un objeto 3D encima.

## Abrir el proyecto después de clonarlo

El paquete de Vuforia (131 MB) **no está en el repositorio** porque supera el límite de GitHub.
Antes de abrir el proyecto:

1. Descarga **Vuforia Engine for Unity 11.4.4** desde [developer.vuforia.com](https://developer.vuforia.com/downloads/sdk)
   (archivo `add-vuforia-package-11-4-4.unitypackage`).
2. Abre el proyecto en Unity 6000.3.10f1 (aparecerá un error de paquete faltante; es normal).
3. Arrastra `add-vuforia-package-11-4-4.unitypackage` a la ventana **Project**, importa todo y acepta
   cuando pregunte si quieres agregar el paquete de Vuforia.
4. En **Window → Vuforia Configuration**, pega tu **App License Key**. Debe ser de la **misma cuenta**
   de Vuforia donde se creó la base de datos `CartaPractica`.
5. Abre `Assets/Scenes/CartaAR` y presiona **Play**.

## Cámara en macOS

Si la imagen se ve negra o Unity no aparece en *Ajustes del Sistema → Privacidad y seguridad → Cámara*,
abre Unity **directamente** (sin Unity Hub) la primera vez: macOS niega la cámara en silencio cuando
Unity se abre desde el Hub.
