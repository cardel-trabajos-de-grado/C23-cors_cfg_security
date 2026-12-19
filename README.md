# cors_cfg_security

Generador de mutantes para la configuración de seguridad de una aplicación Flask: CORS y clave de API.

| | |
|---|---|
| Trabajo de grado | Detección de vulnerabilidades de la configuración de seguridad en aplicaciones Flask mediante el uso de pruebas de mutación |
| Autores | Harold Andrés Montaño Hurtado y Juan Steban Veloza Guevara |
| Director | Carlos Andrés Delgado Saavedra |
| Universidad y programa | Universidad del Valle, sede Tuluá. Ingeniería de Sistemas |
| Año | 2025 |
| Repositorios del trabajo | [cors_cfg_security](https://github.com/cardel-trabajos-de-grado/C23-cors_cfg_security) (generador de mutantes), [Prueba2](https://github.com/cardel-trabajos-de-grado/C23-Prueba2) (caso de estudio que cita el documento), [DemoTG](https://github.com/cardel-trabajos-de-grado/C23-DemoTG) (aplicación Flask con base de datos), [EJ_FlaskAPP](https://github.com/cardel-trabajos-de-grado/C23-EJ_FlaskAPP) (ejemplo de Flask), [MutPy_ej](https://github.com/cardel-trabajos-de-grado/C23-MutPy_ej) y [MutPy_SimpleTests](https://github.com/cardel-trabajos-de-grado/C23-MutPy_SimpleTests) (ejemplos con MutPy), [Pdf_TG](https://github.com/cardel-trabajos-de-grado/C23-Pdf_TG) (comparación de metodologías) |
| Repositorio original | [HaroldMontanoHurtado/cors_cfg_security](https://github.com/HaroldMontanoHurtado/cors_cfg_security) |
| Versión en línea | https://cardel-trabajos-de-grado.github.io/C23-configuracion-web/ |

## De qué trata

Una aplicación Flask con la configuración de seguridad mal puesta queda expuesta a accesos no autorizados, y las pruebas corrientes no siempre lo notan. El objetivo del trabajo fue implementar pruebas de mutación para evaluar la calidad y la seguridad de un software web hecho con Flask. Los autores siguieron la metodología XP: escogieron malas prácticas de configuración, describieron y programaron operadores de mutación, y los validaron con un caso de estudio.

La prueba de mutación introduce cambios pequeños en un programa y revisa si sus pruebas los detectan. Aquí cada mutante es una configuración que se volvió insegura; una prueba que siga pasando con ella no está vigilando ese valor.

## Cómo funciona

`main.py` contiene el texto de dos clases, `CORSConfig` y `AppConfig`. Con `ast.NodeTransformer` cambia el valor de un atributo y escribe la clase modificada en `mutants/`.

| Atributo | Valor original | Valor del mutante |
|---|---|---|
| `ORIGINS` | dos dominios de ejemplo | `['*']` |
| `METHODS` | `GET`, `POST`, `PUT`, `DELETE` | `['*']` |
| `ALLOW_HEADERS` | `Authorization`, `Content-Type` | `['*']` |
| `SUPPORTS_CREDENTIALS` | `False` | `True` |
| `MAX_AGE` | `3600` | `86400` |
| `SEND_WILDCARD` | `False` | `True` |
| `AUTOMATIC_OPTIONS` | `False` | `True` |
| `VARY_HEADER` | `True` | `False` |
| `API_KEY` (`AppConfig`) | una clave de ejemplo | cadena vacía |

Los ocho atributos de CORS corresponden a los ocho operadores de la tabla 5.1 del documento. El de la clave de API solo está en el código.

El programa genera primero los nueve mutantes individuales. Luego combina los cambios de CORS en grupos de dos a ocho, lo que suma 247 archivos más. En total son 256, según el conteo de los ciclos del código.

Las mismas dos clases aparecen en DemoTG y en Prueba2. Los valores originales de CORS coinciden con los de Prueba2, que trae una prueba por atributo.

## Tecnologías

Python, con los módulos estándar `ast` e `itertools` y la biblioteca `astor`, que convierte el árbol sintáctico de nuevo en código. Los autores compararon `ast` con MutPy, Cosmic Ray e Hypothesis. Descartaron MutPy porque era incompatible con muchas dependencias de Python y Flask.

## Estructura del repositorio

| Archivo | Contenido |
|---|---|
| `main.py` | Generador de mutantes |
| `VulnerabilidadesEstadoVulnerable[1].txt` | Las dos clases con todos los valores inseguros y un comentario que explica cada riesgo |

## Cómo ejecutarlo

Los pasos salen del código y no se volvieron a probar.

```bash
pip install astor
python main.py
```

El programa crea la carpeta `mutants/` si no existe.

## Resultados

El capítulo 6 del documento del trabajo reporta como aprobados todos los casos de validación: nueve de aceptación, repartidos en cuatro historias de usuario, y ocho pruebas unitarias, una por cada atributo de CORS. Los de aceptación comprueban, entre otras cosas, que un origen no autorizado reciba `Unauthorized` y que un método no permitido devuelva el código 405.

Los autores concluyen que los operadores detectan errores en la configuración de seguridad. El documento define la tasa de mutación como mutantes muertos sobre el total, pero no informa cuántos mutantes se evaluaron ni la tasa obtenida.

## Limitaciones

- El documento describe módulos que ejecutan las pruebas contra cada mutante y generan informes. Este programa solo genera los mutantes.
- El repositorio no trae los mutantes ya generados ni declara `astor` en un archivo de dependencias.
- Los autores proponen como trabajo futuro una interfaz gráfica, reportes detallados y el soporte de otros marcos, como Django.

## Licencia

El repositorio no declara licencia.
