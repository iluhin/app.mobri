[Русский](README.md) · [English](README.en.md) · **Español** · [简体中文](README.zh-CN.md)

<div align="center">

<img src="cover.jpg" alt="MoBri · Android + Windows · Wi-Fi / USB" width="100%">

# MoBri

**Usa los datos móviles del teléfono en Windows.** MoBri conecta Android y el PC por Wi‑Fi o USB sin necesidad de un router.

[**Versiones**](https://github.com/iluhin/app.mobri/releases) · [**Guía en ruso**](docs/connection.md) · [**Incidencias**](https://github.com/iluhin/app.mobri/issues)

</div>

---

## Primeros pasos

Instala el APK en Android 8 o posterior. En Windows x64, extrae el ZIP completo en una carpeta nueva y ejecuta `Mobri.exe`. Consulta las versiones compatibles en las notas de cada publicación.

1. Activa los datos móviles del teléfono y el Wi‑Fi de ambos dispositivos.
2. Selecciona **Wi‑Fi** en el PC y espera a que el portátil cree la red local.
3. Escanea el QR desde MoBri en Android y acepta la conexión. No hace falta activar la depuración inalámbrica.
4. Prueba **Браузер** (navegador integrado). Para usar otras aplicaciones, activa **Весь ПК** (todo el PC) y permite que se ejecute `MobriNet.exe`.

## Otras formas de conexión

- **Red creada por el teléfono.** Si el portátil no puede crear la red, cambia al modo de red del teléfono en el PC. Escanea el nuevo QR y elige en Windows la red que muestra el teléfono. Si Windows pide un PIN, selecciona la opción de clave de seguridad.
- **USB.** Selecciona USB en ambos dispositivos, activa la depuración USB y conecta un cable de datos. Autoriza solo tu propio PC. Deja desactivada la opción de compartir Internet por USB de Android.

El teléfono proporciona los datos móviles en ambos modos Wi‑Fi. Con los dos interruptores desactivados, solo el navegador y las descargas de MoBri usan la conexión. El proxy de Windows solo afecta a las aplicaciones que respetan la configuración del sistema. Pulsa **Остановить** para terminar.

> **Problema pendiente.** En algunas pruebas por Wi‑Fi con «Весь ПК», la velocidad bajó a 128 kbit/s aunque el navegador integrado funcionaba más rápido.

Para obtener un informe, activa **Подробный отчёт** antes de conectar. Al cerrar MoBri, abre `%LOCALAPPDATA%\Mobri\logs`. Elimina los datos personales antes de compartir fragmentos.

---

© 2026 MoBri • [@iluhin](https://iluh.in/)
