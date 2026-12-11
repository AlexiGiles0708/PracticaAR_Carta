# Práctica AR: carta con Vuforia

Al apuntar la cámara a la carta, **Vuforia la reconoce y coloca un objeto 3D encima**, que la sigue al moverla.

**Unity 6000.3.10f1 · Vuforia Engine 11.4.4 (Image Target) · probado con la webcam en macOS**

## Ejecución

<img src="docs/prueba.png" width="700" alt="El cubo aparece sobre la carta mostrada en el celular">

## Imagen objetivo

<img src="docs/CartaMew_vuforia.jpg" width="180" alt="Carta usada como Image Target">

Se subió al **Target Manager** de Vuforia (base de datos `CartaPractica`, ancho real de 0.063 m) y obtuvo
**5 estrellas**, por lo que se detecta rápido y de forma estable.

<img src="docs/t.png" width="180" alt="Target">

## Cómo ejecutarlo

1. Importa `add-vuforia-package-11-4-4.unitypackage` ([developer.vuforia.com](https://developer.vuforia.com/downloads/sdk)); no está en el repo por pesar 131 MB.
2. Pega tu **App License Key** en *Window → Vuforia Configuration* (de la misma cuenta que la base de datos).
3. Abre `Assets/Scenes/CartaAR`, presiona **Play** y muestra la carta a la cámara.

---
Ilustración de la carta © Pokémon / Nintendo / Creatures / GAME FREAK, usada con fines educativos.
