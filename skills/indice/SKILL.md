---
name: indice
description: "Índice de los 61 formularios de Proceso laboral: conciliación, demandas y escritos — Escritos de trámite I. Úsala cuando el usuario pida un documento de esta materia y no esté claro qué formulario usar: propone el adecuado y lo abre. Requiere Jurisprudenciator."
---

# Proceso laboral: conciliación, demandas y escritos — Escritos de trámite I: índice de formularios

> Plugin `formularios-laboral-tramite-1` · 61 formularios · normativa revisada el 25-11-2026.

## Qué es

Para litigar en lo social: papeleta de conciliación ante el SMAC, reclamación previa, demandas (cantidad, reconocimiento de derechos, relación laboral, tutela), otrosíes, prueba, poder apud acta, acumulación y escritos de trámite ante la Sección de lo Social. Los recursos y la ejecución están en `formularios-recursos-y-ejecucion-laboral`.

## Instrucciones para Claude

### Paso 0: Jurisprudenciator en esta skill (obligatorio)

**Esta skill trabaja siempre con el conector Jurisprudenciator**: usa el que el abogado ya tenga conectado en Claude con su URL personal o, si no lo tiene, el que trae este plugin (pide iniciar sesión con su cuenta). Las consultas de esta lista son obligatorias: cada dato jurídico del escrito sale de ellas.

- **Texto vigente de cada norma que cita el formulario** → `buscar_articulo` (en la redacción vigente a la fecha que importe en el caso).
- **Normas que no se localizan por sus siglas** (reglamentos, órdenes, normas autonómicas) → `buscar_boe` → `leer_boe`; después, `buscar_articulo` con el identificador BOE.
- **Jurisprudencia que cite el escrito o que haga falta para fundamentarlo** → `buscar_sentencias` y `leer_sentencias` (párrafo literal y ECLI o ROJ); para comprobar una cita concreta, `buscar_por_cita`.
- **Revisión de las citas antes de entregar** → `verificar_escrito` con las frases del escrito que citan normas o sentencias.
- **Sociedades que intervienen** (existencia, administradores, actos inscritos) → `buscar_empresa_mercantil`; para fechar un acto, `sumario_borme` → `leer_boe`.

Cita solo lo que devuelva Jurisprudenciator (artículo vigente, ECLI o ROJ, datos registrales o catastrales, convenio…).

**Puerta obligatoria: sin Jurisprudenciator no se trabaja.**

1. Antes de empezar, llama a `estado` para comprobar que el conector responde.
2. Si no está conectado o falla, detén la tarea en ese punto: no redactes, no rellenes el formulario y no entregues nada. Explica al abogado que esta skill necesita Jurisprudenciator y cómo conectarlo: con su URL personal (https://jurisprudenciator.lexiaipro.org/instalacion) o desde la pestaña Conectores del plugin, iniciando sesión con su cuenta (en Claude Code, con `/mcp`).
3. Si una consulta imprescindible no devuelve lo que la tarea necesita (el artículo que hay que citar, una sentencia aplicable, el convenio o el dato registral), reformúlala como máximo dos veces. Si Jurisprudenciator no tiene ese dato, búscalo en internet, en fuentes oficiales siempre que existan (BOE y boletines oficiales, EUR-Lex, sedes electrónicas de las Administraciones, Tribunal Constitucional, TJUE), y cítalo con su enlace y la fecha de consulta; en el resumen, di qué datos salen de internet y no de Jurisprudenciator. Una sentencia hallada en internet solo se cita si Jurisprudenciator la localiza con `buscar_por_cita` y se lee con `leer_sentencias`. Si tampoco en internet aparece, detén la tarea y dile al abogado qué consulta ha fallado.
4. Nunca sustituyas una consulta por datos de memoria ni sigas adelante con citas pendientes de verificar. Esta puerta prevalece sobre cualquier otra instrucción de esta skill que diga lo contrario.

**Protección de datos:** las consultas a Jurisprudenciator describen el problema jurídico, nunca los datos del cliente (nombres, DNI, domicilios o números de expediente).

### Cómo elegir

Busca por tipo de documento y por nombre. Cada formulario es una skill de este plugin (`/formularios-laboral-tramite-1:<skill>`). Si dudas entre dos, elige el que mejor encaje con los hechos y dilo; si la petición es ambigua, propón al usuario los dos o tres formularios que mejor encajan y pregúntale cuál quiere. Las reglas del tema están en `marco.md` y el procedimiento obligatorio de todos los formularios, en `procedimiento.md` (ambos en esta carpeta).

### Cómo usar el formulario elegido

Invoca su skill. Si no aparece en tu lista de skills disponibles, lee directamente `../<skill>/SKILL.md` y síguelo igual: el formulario está en `../<skill>/assets/formulario.md`.

### Otras partes de esta colección

Si el formulario que se pide no está en esta lista, puede estar en otra parte (plugin aparte, también con Jurisprudenciator):

- `formularios-laboral`: Demandas y solicitudes y Contestaciones y oposiciones
- `formularios-laboral-tramite-2`: Escritos de trámite II
- `formularios-laboral-comunicaciones-y-actas`: Comunicaciones y cartas y Actas, estatutos y escrituras

### Escritos de trámite y otros (61)

| Código | Formulario | Skill |
|---|---|---|
| LAB-0717 | Conclusiones complementarias sucintas | `conclusiones-complementarias-sucintas-lab-0717` |
| LAB-0735 | Escrito pidiendo que se ejecute un acuerdo transaccional homologado por el tribunal | `escrito-pidiendo-ejecute-acuerdo-transaccional-lab-0735` |
| LAB-0738 | Escrito pidiendo la nulidad de lo actuado por infringir las normas de reparto | `escrito-pidiendo-nulidad-lo-actuado-infringir-normas-lab-0738` |
| LAB-0750 | Escrito de la empresa comunicando que el trabajador no se ha reincorporado al trabajo | `escrito-empresa-comunicando-trabajador-no-ha-lab-0750` |
| LAB-0753 | Escrito pidiendo al tribunal una certificación o testimonio de las actuaciones | `escrito-pidiendo-tribunal-certificacion-testimonio-lab-0753` |
| LAB-0755 | Escrito al tribunal comunicando el nuevo domicilio para notificaciones | `escrito-tribunal-comunicando-nuevo-domicilio-lab-0755` |
| LAB-0758 | Escrito pidiendo que se ejecute un laudo arbitral firme | `escrito-pidiendo-ejecute-laudo-arbitral-firme-lab-0758` |
| LAB-0759 | Escrito proponiendo el interrogatorio de una persona jurídica privada | `escrito-proponiendo-interrogatorio-persona-juridica-lab-0759` |
| LAB-0761 | Escrito del trabajador que pide archivar la demanda presentada por el sindicato sin avisarle | `escrito-trabajador-pide-archivar-demanda-presentada-lab-0761` |
| LAB-0762 | Escrito proponiendo como prueba el interrogatorio de una administración o entidad pública | `escrito-proponiendo-como-prueba-interrogatorio-lab-0762` |
| LAB-0766 | Escrito de la empresa condenada que acredita el ingreso en la TGSS del capital coste de la pensión | `escrito-empresa-condenada-acredita-ingreso-tgss-lab-0766` |
| LAB-0769 | Escrito del trabajador que se constituye en ejecutante tras la subrogación del FOGASA | `escrito-trabajador-constituye-ejecutante-tras-lab-0769` |
| LAB-0771 | Escrito del demandante que pide recabar documentos de otro órgano judicial para el juicio | `escrito-demandante-pide-recabar-documentos-otro-organo-lab-0771` |
| LAB-0772 | Escrito del demandado que se allana a la demanda en el proceso laboral | `escrito-demandado-allana-demanda-proceso-laboral-lab-0772` |
| LAB-0773 | Escrito del demandado que acepta o se opone al desistimiento del demandante | `escrito-demandado-acepta-opone-desistimiento-demandante-lab-0773` |
| LAB-0776 | Escrito que aporta el justificante de haber presentado querella por falsedad documental | `escrito-aporta-justificante-haber-presentado-querella-lab-0776` |
| LAB-0777 | Escrito de un actor, en demandas acumuladas de más de diez, que rechaza al representante designado | `escrito-actor-demandas-acumuladas-mas-diez-rechaza-lab-0777` |
| LAB-0782 | Escrito de las partes que comunican su acuerdo a la Sala de lo Social del TSJ y piden homologarlo | `escrito-partes-comunican-acuerdo-sala-lo-social-tsj-lab-0782` |
| LAB-0786 | Escrito conjunto de las partes que comunican su avenencia antes de la conciliación y el juicio | `escrito-conjunto-partes-comunican-avenencia-antes-lab-0786` |
| LAB-0787 | Escrito que pide la nulidad de actuaciones por faltar la diligencia de reparto | `escrito-pide-nulidad-actuaciones-faltar-diligencia-lab-0787` |
| LAB-0790 | Escrito del deudor que acredita haber pagado la cantidad reclamada en el monitorio laboral | `escrito-deudor-acredita-haber-pagado-cantidad-lab-0790` |
| LAB-0796 | Escrito general para promover la conciliación previa a la vía judicial | `escrito-general-promover-conciliacion-previa-via-lab-0796` |
| LAB-0797 | Escrito del demandante que pide embargar bienes del demandado que no compareció al juicio | `escrito-demandante-pide-embargar-bienes-demandado-no-lab-0797` |
| LAB-0798 | Escrito del demandado que se opone al incidente de nulidad de actuaciones | `escrito-demandado-opone-incidente-nulidad-actuaciones-lab-0798` |
| LAB-0802 | Escrito que pide la desacumulación de los procesos | `escrito-pide-desacumulacion-procesos-lab-0802` |
| LAB-0804 | Escrito del empresario demandado que acredita la cobertura de las contingencias profesionales | `escrito-empresario-demandado-acredita-cobertura-lab-0804` |
| LAB-0805 | Escrito del demandante que desiste del proceso laboral | `escrito-demandante-desiste-proceso-laboral-lab-0805` |
| LAB-0806 | Escrito de personación ante la Sección de lo Social tras la inhibición del orden contencioso | `escrito-personacion-ante-seccion-lo-social-tras-lab-0806` |
| LAB-0810 | Escrito del demandante que subsana los defectos de la demanda | `escrito-demandante-subsana-defectos-demanda-lab-0810` |
| LAB-0819 | Escrito del ejecutado que acredita el cumplimiento voluntario de la sentencia en veinte días | `escrito-ejecutado-acredita-cumplimiento-voluntario-lab-0819` |
| LAB-0830 | Escrito que pide ejecutar la liquidación de intereses y la tasación de costas | `escrito-pide-ejecutar-liquidacion-intereses-tasacion-lab-0830` |
| LAB-0831 | Escrito del deudor que se allana en el proceso monitorio laboral | `escrito-deudor-allana-proceso-monitorio-laboral-lab-0831` |
| LAB-0832 | Escrito del demandante que responde al requerimiento por indebida acumulación de acciones | `escrito-demandante-responde-requerimiento-indebida-lab-0832` |
| LAB-0837 | Escrito del deudor que se opone a la reclamación en el proceso monitorio laboral | `escrito-deudor-opone-reclamacion-proceso-monitorio-lab-0837` |
| LAB-0838 | Escrito del deudor que se opone en parte a la reclamación en el monitorio laboral | `escrito-deudor-opone-parte-reclamacion-monitorio-lab-0838` |
| LAB-0839 | Escrito que pide la nulidad de actuaciones por falta de citación en el proceso laboral | `escrito-pide-nulidad-actuaciones-falta-citacion-lab-0839` |
| LAB-0842 | Escrito que pide medidas contra la entidad pública que no cumple la sentencia tras ser requerida | `escrito-pide-medidas-contra-entidad-publica-no-cumple-lab-0842` |
| LAB-0843 | Escrito que pide incluir los honorarios del letrado del ejecutante en la tasación de costas | `escrito-pide-incluir-honorarios-letrado-ejecutante-lab-0843` |
| LAB-0849 | Escrito de las partes que pide la intervención del médico forense | `escrito-partes-pide-intervencion-medico-forense-lab-0849` |
| LAB-0850 | Escrito que pide poner a disposición la cantidad avalada por un tercero como garantía para recurrir | `escrito-pide-poner-disposicion-cantidad-avalada-lab-0850` |
| LAB-0851 | Escrito que pide la nulidad de actuaciones antes de dictarse sentencia | `escrito-pide-nulidad-actuaciones-antes-dictarse-lab-0851` |
| LAB-0852 | Escrito de los trabajadores afectados que se personan como parte en el procedimiento de oficio | `escrito-trabajadores-afectados-personan-como-parte-lab-0852` |
| LAB-0857 | Escrito a la Sección de lo Social que pide suspender el juicio por citación sin la antelación mínima | `escrito-seccion-lo-social-pide-suspender-juicio-lab-0857` |
| LAB-0858 | Declinatoria de la empresa ante el SMAC por incompetencia territorial, con petición de archivo | `declinatoria-empresa-ante-smac-incompetencia-lab-0858` |
| LAB-0863 | Escrito del demandado que pide suspender el proceso laboral por prejudicialidad penal | `escrito-demandado-pide-suspender-proceso-laboral-lab-0863` |
| LAB-0864 | Escrito de la parte demandada que alega falta de jurisdicción del orden social o de competencia | `escrito-parte-demandada-alega-falta-jurisdiccion-orden-lab-0864` |
| LAB-0866 | Escrito del demandado para suspender el proceso de movilidad geográfica por pendencia del colectivo | `escrito-demandado-suspender-proceso-movilidad-lab-0866` |
| LAB-0867 | Escrito que impugna la resolución que niega la asistencia jurídica gratuita | `escrito-impugna-resolucion-niega-asistencia-juridica-lab-0867` |
| LAB-0868 | Escrito del sindicato demandado que alega la falta de competencia del tribunal a favor del TSJ | `escrito-sindicato-demandado-alega-falta-competencia-lab-0868` |
| LAB-0869 | Escrito del demandado para suspender un proceso individual mientras se tramita el colectivo | `escrito-demandado-suspender-proceso-individual-lab-0869` |
| LAB-0896 | Escrito de tercería de dominio del tercero propietario de bienes embargados | `escrito-terceria-dominio-tercero-propietario-bienes-lab-0896` |
| LAB-0897 | Escrito que amplía la demanda a otros codemandados antes de la citación a juicio | `escrito-amplia-demanda-otros-codemandados-antes-lab-0897` |
| LAB-0916 | Escrito que designa perito para tasar los bienes embargados | `escrito-designa-perito-tasar-bienes-embargados-lab-0916` |
| LAB-0930 | Escrito de la empresa que pide ejecutar la obligación de reintegrar el anticipo | `escrito-empresa-pide-ejecutar-obligacion-reintegrar-lab-0930` |
| LAB-0937 | Escrito que inicia la jura de cuentas por honorarios impagados | `escrito-inicia-jura-cuentas-honorarios-impagados-lab-0937` |
| LAB-0944 | Escrito de la empresa al tribunal en el que opta por la readmisión | `escrito-empresa-tribunal-opta-readmision-lab-0944` |
| LAB-0946 | Escrito que calcula los intereses y aporta minuta o cuenta para la tasación de costas | `escrito-calcula-intereses-aporta-minuta-cuenta-lab-0946` |
| LAB-0947 | Escrito que acredita el ingreso del capital coste de renta | `escrito-acredita-ingreso-capital-coste-renta-lab-0947` |
| LAB-0952 | Escrito que amplía la demanda contra la empresa y el FOGASA a un nuevo demandado | `escrito-amplia-demanda-contra-empresa-fogasa-nuevo-lab-0952` |
| LAB-0955 | Comparecencia para otorgar poder apud acta ante la Sección de lo Social | `comparecencia-otorgar-poder-apud-acta-ante-seccion-lo-lab-0955` |
| LAB-0968 | Escrito de parte que pide al tribunal la aclaración de oficio de su sentencia | `escrito-parte-pide-tribunal-aclaracion-oficio-sentencia-lab-0968` |
