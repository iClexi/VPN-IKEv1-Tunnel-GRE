[English](README.md) &nbsp; / &nbsp; **Español**

<h1 align="center">GRE sobre IPsec con IKEv1</h1>

<p align="center"><a href="https://youtu.be/opI3pn_s4aI">Ver el laboratorio</a> &nbsp; · &nbsp; <a href="docs/Documentacion%20Tecnica%20Profesional.pdf">Informe técnico</a> &nbsp; · &nbsp; <a href="./scripts/">Archivos de configuración</a></p>

Compara la interfaz GRE y la ruta remota con las asociaciones de seguridad que protegen los paquetes encapsulados.

> **Laboratorio histórico.** IKEv1 está obsoleto. Se conserva para comparar y mantener instalaciones anteriores. [RFC 9395](https://www.rfc-editor.org/rfc/rfc9395.html)

![Topología original · GRE sobre IPsec con IKEv1](images/MichaelRobles_2025-0845_01-Topologia-General-VPN-IKEv1-Tunnel-GRE_P3.png)

## Cómo leer las evidencias

| Orden | Captura | Origen |
|---|---|---|
| 1 | [Tunnel0](images/MichaelRobles_2025-0845_03-R2-Show-Interface-Tunnel0_P3.png) | Imagen 03 |
| 2 | [Ruta a LAN B](images/MichaelRobles_2025-0845_04-R1-Ping-Tunnel-y-Route-LAN-B_P3.png) | Imagen 04 |
| 3 | [Estado de IKE](images/MichaelRobles_2025-0845_05-R1-Show-Crypto-ISAKMP-SA_P3.png) | Imagen 05 |
| 4 | [Contadores IPsec](images/MichaelRobles_2025-0845_07-R1-Show-Crypto-IPSec-SA_P3.png) | Imagen 07 |
| 5 | [A a B](images/MichaelRobles_2025-0845_08-PC-A-Ping-PC-B_P3.png) | Imagen 08 |
| 6 | [B a A](images/MichaelRobles_2025-0845_09-PC-B-Ping-PC-A_P3.png) | Imagen 09 |

Los extremos exteriores deben seguir accesibles fuera de GRE. Compara la ruta al par con la ruta al equipo remoto.

[Todas las capturas](./images/) · [Hoja de comprobación](docs/check.es.md)

Las capturas proceden del laboratorio original. Repite las pruebas únicamente en una red aislada con tus propias direcciones y credenciales.

---

[MIT](LICENSE) · [Traducción](docs/LICENSE.es.md) para las aportaciones originales de Michael Robles. Las dependencias, marcas y obras de terceros conservan sus propias condiciones.

[Consultar el documento original](README.md#original)
