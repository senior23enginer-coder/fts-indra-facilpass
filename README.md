indra_facilpass

<!-- station-x-repository-guide:start -->

## Guía de esta copia

### Contenido
[script migracionv2.sql](./script%20migracionv2.sql) contiene la migración. Los archivos .gdoc de la raíz son referencias bibliográficas a guías alojadas en Drive y requieren acceso a esos documentos para consultar su contenido.
### Preparación y revisión
Identifica la base, el esquema y los permisos en una copia de prueba. El SQL usa separadores de lote GO e incluye operaciones de escritura y truncado. Lee los lotes completos y prepara un respaldo y una comprobación de conteos antes de ejecutar.
### Verificación
Compara el estado previo y posterior de las tablas afectadas. Conserva un registro de los lotes aplicados y de las comprobaciones de integridad para diagnosticar reintentos.

<!-- station-x-repository-guide:end -->
