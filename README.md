# AIF local: descargas

Aquí se publican las versiones firmadas de **AIF local**, para quien quiera descargarlo. Este repositorio es, además, el **canal de versiones** que mira cada AIF local instalado: cuando hay una versión nueva, la página **Sistema** de la consola lo dice, con sus novedades, y quien administra decide si la aplica.

**AIF on-premise / autogestionado** y **AIF nube** no se descargan desde aquí: se solicitan con un formulario, con su licencia.

## Versión 0.1.0

| Sistema | Descarga | SHA-256 |
|---|---|---|
| Windows (x64) | [aif-windows-amd64.exe](https://github.com/BuildSoft-Develoment/aif-versiones/releases/download/v0.1.0/aif-windows-amd64.exe) | `f63f30ec2dd87300a3ea7d30d2351cf9149b71f93cd636b8c3a54c705df83b76` |
| Linux (x64) | [aif-linux-amd64](https://github.com/BuildSoft-Develoment/aif-versiones/releases/download/v0.1.0/aif-linux-amd64) | `5664df7394197a639b0c751e193d47008a65f3d5264fdbf8fb7dff4a0af3f619` |

Todas las versiones, con sus ficheros, están en la [página de versiones](https://github.com/BuildSoft-Develoment/aif-versiones/releases). Las novedades de cada una van en su manifiesto, [`version-0.1.0/bundle.json`](version-0.1.0/bundle.json).

### Primera vez

1. Descarga el binario de tu sistema y comprueba su SHA-256 con el de la tabla.
   - Windows: `certutil -hashfile aif-windows-amd64.exe SHA256`
   - Linux: `sha256sum aif-linux-amd64`
2. Prepara la instalación con `aif init` y levanta la consola con `aif ui`. Con `aif help` ves el resto.

## Cómo se comprueba una versión

- **El manifiesto está firmado.** Cada versión trae su manifiesto (`bundle.json`) firmado con ed25519 (`bundle.json.sig`), y el manifiesto lleva el SHA-256 de cada binario.
- **La clave viaja con lo instalado, no con lo descargado.** AIF confía en la clave `aif-2026`, que va dentro de su binario. No enseña ni aplica una versión cuya firma no cuadre con esa clave, ni un binario cuyo SHA-256 no sea el del manifiesto. La clave pública está también en [`claves/aif-2026.pub`](claves/aif-2026.pub), por si quieres comprobarlo a mano:

```sh
openssl pkeyutl -verify -pubin -inkey claves/aif-2026.pub -rawin -in version-0.1.0/bundle.json -sigfile version-0.1.0/bundle.json.sig
```

## Cómo está organizado

- `bundle.json` es el manifiesto de la última versión.
- `version-<V>/` contiene cada versión publicada: su manifiesto, su firma y sus binarios.
