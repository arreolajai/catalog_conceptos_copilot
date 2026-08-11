# Ingenieria 360

PWA responsive y offline para catalogos tecnicos, proyectos, activos, captura fotografica y reportes.

## Funciones incluidas
- Catalogo maestro sembrado con conceptos electricos del documento de referencia.
- Alta, modificacion, consulta y borrado de conceptos.
- Proyectos y activos/equipos.
- Captura rapida con fotografia desde camara o galeria.
- Reportes con conceptos, fotografias y vista preparada para Imprimir/Guardar como PDF.
- Respaldo e importacion JSON.
- IndexedDB, Service Worker, manifest instalable y diseno responsive.
- Aviso inicial de confidencialidad y configuracion del nombre de la aplicacion.

## Ejecutar localmente
La PWA requiere HTTP/HTTPS para Service Worker y camara. No abras index.html directamente.

Con Python instalado:

```bash
python -m http.server 8080
```

Abre `http://localhost:8080`.

## Publicar en GitHub Pages
1. Sube todos los archivos conservando la carpeta `icons`.
2. En Settings > Pages, selecciona Deploy from a branch.
3. Selecciona la rama y la carpeta raiz.
4. Abre la URL HTTPS publicada e instala la PWA.

## PDF
Abre un reporte, selecciona Vista PDF y pulsa Imprimir / PDF. En el dialogo del dispositivo selecciona Guardar como PDF.

## Datos
Los datos se guardan localmente por navegador y dispositivo. Usa Respaldo para moverlos o recuperarlos.

## Limitaciones de esta primera version
- No sincroniza automaticamente entre dispositivos.
- La firma digital, anotacion de fotos, APU avanzado, roles y backend quedan preparados para fases posteriores.
- El PDF usa el motor de impresion del navegador para asegurar operacion offline sin bibliotecas externas.
