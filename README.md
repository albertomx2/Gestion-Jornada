# Gestión de Jornada

MVP de calendario personal para planificar turnos, fines de semana trabajados, compensaciones, vacaciones, permisos y horas extra. Incluye ajustes, contadores y exportación a PDF.

## Qué es y qué no es

Una aplicación estática en un único `index.html`, con reglas de calendario configurables y estado guardado en `localStorage`. No incluye cuentas, servidor de datos ni sincronización entre dispositivos. No es un sistema oficial de fichaje ni una calculadora laboral legalmente validada.

## Ejecutar

Necesitas Python 3 para servir archivos; no hay dependencias npm ni backend.

```bash
git clone https://github.com/albertomx2/Gestion-Jornada.git
cd Gestion-Jornada
python3 -m http.server 8000 --bind 127.0.0.1
```

Abre http://localhost:8000. Detén con Ctrl+C. También puede servirse mediante cualquier servidor estático. La página carga Tailwind y html2pdf desde CDN, por lo que necesita Internet para esos recursos.

## Uso

1. Revisa los ajustes de jornada y el patrón de fines de semana.
2. Selecciona el mes y abre un día para introducir incidencias u horas.
3. Consulta los contadores y revisa compensaciones.
4. Usa la exportación PDF cuando necesites una copia visual.

Los datos pertenecen a ese navegador y origen: cambiar de puerto, usar incógnito o borrar almacenamiento puede hacer que no aparezcan. Un PDF es un informe, no una copia restaurable del estado.

## Verificación y límites

No hay suite automatizada. Verifica con ejemplos conocidos que la suma de horas y las compensaciones son las esperadas antes de confiar en los contadores. Las reglas reflejan este prototipo, no todos los convenios o calendarios.

No publiques datos de empleados ni lo uses como registro empresarial sin validar reglas, privacidad, exportación restaurable y copias de seguridad. Las modificaciones de este README no cambian el comportamiento de la aplicación.
