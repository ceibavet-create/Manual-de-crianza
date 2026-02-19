docs/01_PRINCIPIOS_EDITORIALES.md

Principios editoriales — Crianza ética del perro

1. Propósito y público

Producir un texto riguroso y trazable que integre etología, medicina veterinaria y bioética para definir prácticas de crianza ética.

Público: tutores responsables, veterinarios, especialistas en comportamiento y responsables de políticas públicas.

2. Criterios de inclusión/exclusión

Inclusión:
Literatura revisada por pares 2016–2026 [EXP][RS][MA].
Consensos clínicos [CC].
Literatura filosófica académica [FA].
Literatura anterior solo como [HIST] contextual.

Exclusión:
Blogs, opinión popular, prensa no especializada.

3. Sistema de fichas EVID-####

Cada afirmación sustantiva debe vincularse a ficha en research/fichas_evidencia/.

Formato obligatorio de ficha:

id
citation
doi/pmid
categoria
resumen_30w
relevancia_para
notas_uso

En manuscrito: (EVID-0001 [RS])

4. Nivel mínimo de soporte

Las tesis estructurales del libro deberán tener:

Dos estudios primarios independientes, o

Una revisión sistemática/metaanálisis y un consenso clínico.

Afirmaciones operativas: mínimo una fuente directa.

4.1 Identificación de tesis estructurales

Antes de cerrar Parte I del manuscrito completo, el equipo editorial deberá declarar entre cinco y siete tesis nucleares que sostienen el argumento global.

Cada tesis deberá:

Formularse en una oración verificable.

Cumplir el estándar de soporte definido.

Registrarse en docs/tesis_estructurales.md.

5. Manejo de conflicto entre estudios

Cuando existan resultados contradictorios:

Declarar explícitamente el conflicto.

Señalar posibles causas metodológicas.

Evitar conclusiones categóricas si la evidencia es inconsistente.

Indicar carácter provisional cuando corresponda.

6. Estructura y estilo

Longitud objetivo: 120–180 páginas.
Evitar prosa moralizante.
Separar claramente datos descriptivos y juicios normativos.

7. Secciones prácticas y casos

Cada recomendación práctica deberá incluir ficha EVID-#### en notas internas.

Cada caso clínico deberá incluir:

Al menos tres fichas relevantes.

Declaración explícita de límites de generalización.

Distinción entre hechos clínicos y decisiones normativas.

8. Control de cambios (git)

Ramas:

main — versión estable
develop — integración
feature/<capitulo>-v<xx>

Cada PR debe incluir checklist de fichas citadas.