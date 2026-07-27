# cloud_archive

`cloud_archive` proporciona reglas de repositorio de Bazel para descargar archivos y archives privados desde almacenamiento en la nube utilizando la CLI del proveedor, verificándolos mediante SHA-256 y exponiéndolos como repositorios externos normales.

Proveedores soportados:

- AWS S3
- Google Cloud Storage
- MinIO
- Backblaze B2

Las reglas de archivo pueden extraer contenido, aplicar `strip_prefix` y `add_prefix`, y ejecutar parches antes de que el repositorio esté disponible para la compilación. El proyecto es compatible tanto con Bzlmod como con el uso heredado de `WORKSPACE`.

## Requisitos

- Bazel. Este repositorio está anclado a la versión `8.5.1` en `.bazelversion`.
- Linux o macOS.
- Una CLI del proveedor disponible de alguna de estas formas:
  - en `$PATH`
  - configurada una sola vez mediante `cloud_archive.configure()` en Bzlmod
  - pasada por regla mediante `tool_target`
- La CLI debe estar ya autenticada para que su comando de descarga nativo funcione:
  - S3: `aws s3api get-object`
  - GCS: `gsutil cp`
  - MinIO: `mc cp`
  - B2: `b2 download-file-by-name`

## Uso con Bzlmod

Bzlmod es la configuración recomendada para Bazel 8+.

### 1. Agregar la dependencia

```starlark
# MODULE.bazel
bazel_dep(name = "cloud_archive", version = "<released version>")
```

### 2. Opcional: configurar las herramientas de CLI una vez

Si las CLIs del proveedor ya están en `$PATH`, puede omitir esto. Si las gestiona como dependencias de Bazel, configúrelas una vez con la extensión del módulo y cada regla `cloud_archive` en el repositorio las utilizará automáticamente.

```starlark
# MODULE.bazel
cloud_archive = use_extension("@cloud_archive//:extensions.bzl", "cloud_archive")

cloud_archive.configure(
    s3 = "@my_awscli//:aws",
    gs = "@my_gsutil//:gsutil",
    # minio = "@my_mc//:mc",
    # b2 = "@my_b2//:b2",
)

use_repo(cloud_archive, "cloud_archive_tools")
```

Todos los campos son opcionales. Los proveedores omitidos recurren a `$PATH`. Cuando múltiples módulos configuran herramientas, prevalece el módulo raíz.

### 3. Declarar reglas de repositorio

Use `use_repo_rule()` para instanciar las reglas que necesite:

```starlark
# MODULE.bazel
s3_archive = use_repo_rule("@cloud_archive//:cloud_archive.bzl", "s3_archive")
gs_file = use_repo_rule("@cloud_archive//:cloud_archive.bzl", "gs_file")

s3_archive(
    name = "model_weights",
    bucket = "my-ml-artifacts",
    file_path = "models/v3/weights.tar.gz",
    sha256 = "abc123...",
    strip_prefix = "weights",
    build_file = "//third_party:model_weights.BUILD",
)

gs_file(
    name = "deploy_tool",
    bucket = "my-tools",
    file_path = "bin/tool-linux-amd64",
    sha256 = "def456...",
    executable = True,
)
```

### 4. Usar los repositorios en archivos BUILD

Las reglas de archivo exponen cualquier objetivo definido por `build_file` o `build_file_contents`. Las reglas de archivo simple exponen un único `filegroup` en `@name//file:file`.

```starlark
# BUILD.bazel
cc_binary(
    name = "train",
    srcs = ["train.cc"],
    data = ["@model_weights//:files"],
)

sh_binary(
    name = "run_tool",
    srcs = ["wrapper.sh"],
    data = ["@deploy_tool//file:file"],
)
```

## Uso con WORKSPACE

Use esto solo para proyectos que aún dependan del registro de dependencias externas heredado.

### 1. Agregar `cloud_archive`

```starlark
# WORKSPACE
load("@bazel_tools//tools/build_defs/repo:http.bzl", "http_archive")

http_archive(
    name = "cloud_archive",
    sha256 = "<release archive sha256>",
    strip_prefix = "cloud_archive-<version>",
    urls = ["https://github.com/1e100/cloud_archive/archive/refs/tags/<version>.tar.gz"],
)
```

### 2. Registrar el repositorio auxiliar y declarar reglas

En el modo `WORKSPACE` no hay extensión de módulo, por lo que debe llamar a `cloud_archive_setup()` una vez antes de declarar cualquier regla `cloud_archive`.

```starlark
# WORKSPACE
load(
    "@cloud_archive//:cloud_archive.bzl",
    "cloud_archive_setup",
    "gs_archive",
    "s3_archive",
)

cloud_archive_setup()

s3_archive(
    name = "model_weights",
    bucket = "my-ml-artifacts",
    file_path = "models/v3/weights.tar.gz",
    sha256 = "abc123...",
    strip_prefix = "weights",
    build_file = "//third_party:model_weights.BUILD",
)

gs_archive(
    name = "training_data",
    bucket = "my-datasets",
    file_path = "train/train.tar.zst",
    sha256 = "789fed...",
    strip_prefix = "train",
    build_file_contents = """
package(default_visibility = ["//visibility:public"])
filegroup(name = "files", srcs = glob(["**"]))
""",
)
```

Si necesita utilizar un binario CLI gestionado por Bazel en el modo `WORKSPACE`, establezca `tool_target` directamente en esa regla:

```starlark
s3_archive(
    name = "private_dep",
    bucket = "my-bucket",
    file_path = "deps/private_dep.tar.gz",
    sha256 = "012345...",
    tool_target = "@my_awscli//:aws",
    build_file = "//third_party:private_dep.BUILD",
)
```

El uso del archivo BUILD es idéntico al caso de Bzlmod.

## Reglas Disponibles

| Regla | Proveedor | Tipo |
| --- | --- | --- |
| `s3_archive` | AWS S3 | archive |
| `s3_file` | AWS S3 | file |
| `gs_archive` | Google Cloud Storage | archive |
| `gs_file` | Google Cloud Storage | file |
| `minio_archive` | MinIO | archive |
| `minio_file` | MinIO | file |
| `b2_archive` | Backblaze B2 | archive |
| `b2_file` | Backblaze B2 | file |

Para las reglas de MinIO, `file_path` debe ser la ruta de origen completa de `mc`, por ejemplo `"local/mybucket/path/to/archive.tar.zst"`. Los otros proveedores utilizan atributos separados para `bucket` y `file_path`.

## Atributos de las Reglas

### Atributos comunes

| Atributo | Requerido | Descripción |
| --- | --- | --- |
| `name` | sí | Nombre del repositorio |
| `file_path` | sí | Ruta del objeto dentro del bucket, o la ruta de origen completa de MinIO |
| `sha256` | sí | Checksum SHA-256 esperado |
| `tool_target` | no | Label de un binario CLI; anula la configuración de la extensión y `$PATH` |
| `download_max_attempts` | no | Máximo de intentos de descarga antes de fallar. Predeterminado: `3`. Establezca en `1` para desactivar reintentos. |
| `download_backoff_base` | no | Retraso base en segundos entre intentos de reintento; se duplica en cada intento (retroceso exponencial). Predeterminado: `5`. |

### Atributos solo para Archive

| Atributo | Descripción |
| --- | --- |
| `build_file` | Label de un archivo BUILD para el archive extraído |
| `build_file_contents` | Contenido de BUILD en línea; tiene prioridad sobre `build_file` |
| `strip_prefix` | Prefijo de directorio a eliminar durante la extracción |
| `add_prefix` | Prefijo de directorio a añadir después de la extracción |
| `type` | Tipo de archive explícito para archivos sin extensión como `tar.gz` o `tar.zst` |
| `patches` | Archivos de parche a aplicar después de la extracción |
| `patch_args` | Argumentos para la herramienta de parche, por ejemplo `["-p1"]` |
| `patch_cmds` | Comandos de shell a ejecutar después del parcheo |

### Atributos solo para File

| Atributo | Descripción |
| --- | --- |
| `downloaded_file_path` | Ruta asignada al archivo descargado dentro del repositorio |
| `executable` | Si se debe marcar el archivo descargado como ejecutable |

### Atributos específicos del proveedor

| Atributo | Proveedores | Descripción |
| --- | --- | --- |
| `bucket` | S3, GCS, B2 | Nombre del bucket |
| `profile` | S3 | Perfil de AWS CLI a utilizar |
| `file_version` | S3 | ID de versión para objetos versionados |

## Orden de Resolución de Herramientas

Cuando una regla necesita una CLI de proveedor, la resuelve en este orden:

1. `tool_target` por regla
2. Configuración de la extensión del módulo desde `cloud_archive.configure()`
3. `$PATH`

Esto permite establecer un valor predeterminado una vez para todo el repositorio y luego anular una regla específica si es necesario.

## Pruebas

Ejecute las pruebas locales del repositorio con:

```sh
bazel test //...
```

Esto ejercita las reglas de prueba `local_file` y `local_archive` sin necesidad de credenciales reales de la nube.

La cobertura de extremo a extremo (e2e) de MinIO se encuentra en [`e2e/README.md`](e2e/README.md) y puede ejecutarse con:

```sh
cd e2e
./run_tests.sh
```

Esta suite levanta un servidor MinIO local, configura `mc` a través de `MC_CONFIG_DIR`, sube objetos de prueba y ejercita el flujo de ruta de MinIO `local/bucket/key`.

## Licencia

Apache 2.0. Vea [`LICENSE`](LICENSE).
