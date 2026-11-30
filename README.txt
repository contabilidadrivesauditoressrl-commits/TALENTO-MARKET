TALENTO MARKET S.R.L. - PORTAL DE RECLUTAMIENTO Y SELECCION
VERSION 8 - EVALUACIONES POR CARGO

CONTENIDO
- index.html: portal publico, formulario, bancos de pruebas y panel de RR. HH.
- netlify/functions/applications.mjs: API segura para postulaciones y evaluaciones.
- netlify.toml: configuracion de Netlify Functions.
- package.json: dependencia Netlify Blobs.

CAMBIOS DE ESTA VERSION
- Se conservan los 8 cargos y el flujo de postulacion existente.
- Cada cargo cuenta con 5 preguntas tecnicas, 5 preguntas de aptitudes, 5 afirmaciones de personalidad laboral y 5 competencias definidas para su perfil.
- Las preguntas tecnicas y de aptitudes son de seleccion multiple y se califican automaticamente.
- La personalidad usa escala de 1 a 5, convertida a 0-100. Es una escala exploratoria de autopercepcion, no un test psicologico clinico ni un instrumento psicometrico validado.
- Se muestran resultados por prueba y por competencia.
- Se conserva la entrevista STAR (2 respuestas) y el caso practico; RR. HH. los califica con escala de 1 a 5.
- El postulante puede generar su informe individual una vez enviada la nueva evaluacion, aun cuando el resultado global siga provisional.
- RR. HH. puede generar un informe confidencial con respuestas, resultados y observaciones.
- Los informes se imprimen o guardan como PDF desde el navegador.
- Los expedientes antiguos conservan sus respuestas; al consultar el portal se ofrece completar la nueva version de pruebas. La evaluacion anterior queda preservada como antecedente.

REGLAS DE CALCULO
1. Conocimientos tecnicos: 20 puntos (5 preguntas, 4 puntos por respuesta correcta).
2. Aptitudes especificas del puesto: 30 puntos (5 preguntas, 6 puntos por respuesta correcta).
3. Personalidad laboral: 20 puntos (promedio de cinco respuestas 1-5, convertido a porcentaje y ponderado a 20 puntos).
4. Entrevista STAR y caso practico: 30 puntos. Se califican tres respuestas en escala 1-5; cada una aporta hasta 10 puntos.
5. Resultado global: suma de los cuatro componentes, escala 0-100. Antes de la rubrica humana solo se muestra el subtotal objetivo sobre 70 puntos.
6. Resultado por competencia: promedio simple de los indicadores tecnico, aptitudinal y de personalidad asociados a cada competencia, escala 0-100.
7. El resultado global no selecciona ni rechaza automaticamente. La decision final corresponde a Recursos Humanos, luego de revisar requisitos, referencias y evidencias.

PUBLICACION / ACTUALIZACION
1. Descomprimir el ZIP.
2. En GitHub abrir el repositorio conectado al sitio Netlify.
3. Subir el CONTENIDO de la carpeta talento-market-netlify a la raiz del repositorio, reemplazando los archivos anteriores.
4. Confirmar que netlify/functions/applications.mjs quede exactamente en esa ruta.
5. Hacer Commit y esperar que Netlify termine el deploy.
6. En Netlify > Site configuration > Environment variables, conservar TM_ADMIN_KEY con la clave privada existente. No colocarla en index.html ni compartirla con postulantes.
7. Verificar que Netlify Blobs siga habilitado para el sitio y esperar a que termine el deploy.

ALMACENAMIENTO
Las postulaciones y evaluaciones se guardan en Netlify Blobs. No se guardan en localStorage. La API conserva los expedientes existentes y almacena los resultados nuevos en el mismo registro central.

FLUJO DEL POSTULANTE
1. Entra a Vacantes y selecciona uno de los 8 cargos.
2. Completa el formulario de postulacion y envia sus datos. El sistema registra la postulacion y muestra un codigo unico de seguimiento.
3. La evaluacion se abre automaticamente para el cargo elegido.
4. Responde las 5 preguntas tecnicas, las 5 preguntas de aptitudes, las 5 afirmaciones de personalidad, las 2 preguntas STAR y el caso practico.
5. Pulsa Guardar respuestas y calcular resultados. El sistema guarda las respuestas y calcula automaticamente las pruebas objetivas.
6. Puede consultar el estado mediante codigo de seguimiento y CI. Una postulacion antigua puede completar la nueva version de pruebas; las respuestas anteriores quedan preservadas.
7. Puede generar el informe individual y guardarlo como PDF.

FLUJO DE RECURSOS HUMANOS
1. Ingresar al panel con TM_ADMIN_KEY.
2. Actualizar registros y revisar expedientes.
3. Abrir Calificar para revisar resultados objetivos, competencias y respuestas narrativas.
4. Asignar notas de 1 a 5 a STAR 1, STAR 2 y caso practico.
5. Guardar calificacion. El sistema calcula el resultado global sobre 100 y actualiza el ranking por cargo.
6. Generar el informe confidencial del empleador o exportar CSV.
7. Realizar entrevista final y cambiar manualmente la etapa a Seleccionado o No seleccionado, segun la decision documentada.

INFORMES
Los informes se abren en una ventana imprimible. Elegir Imprimir > Guardar como PDF en el navegador. Permitir ventanas emergentes para el dominio del sitio.

SEGURIDAD Y CRITERIO DE SELECCION
- El panel de RR. HH. requiere TM_ADMIN_KEY.
- La consulta individual exige codigo de seguimiento y CI.
- El buscador del panel de RR. HH. filtra exclusivamente por nombre y apellido.
- El ranking es una ayuda de decision, no una contratacion automatica.
- No se incluyen postulantes de demostracion.
- Los bancos de preguntas son instrumentos internos de evaluacion para fines academicos y operativos. Antes de utilizarlos en contrataciones reales, RR. HH. debe revisar su pertinencia, accesibilidad, sesgos y consistencia; la escala de personalidad no sustituye una evaluacion psicologica profesional validada.

PRUEBA DE FUNCIONAMIENTO
Despues del deploy, realizar una postulacion de prueba controlada con datos ficticios, completar las 20 respuestas objetivas y las respuestas STAR/caso, verificar el registro en RR. HH., calificar las tres respuestas narrativas y descargar ambos informes. No utilizar datos personales reales de terceros.
