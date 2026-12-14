# Lista de palabras: es

Archivo derivado, publicado para cumplir la licencia de la fuente.

- **Fuente:** RLA-ES · Diccionario para corrección ortográfica en español (es_AR), de Santiago Bosio y colaboradores
- **Versión:** 2.9 (2025-01-02)
- **Sitio:** https://github.com/sbosio/rla-es
- **Licencia:** Mozilla Public License 1.1 (una de las tres licencias que ofrece RLA-ES: GPLv3+, LGPLv3+ o MPL 1.1+). El texto completo está en [`../LICENSE-es.txt`](../LICENSE-es.txt).

## Archivos

- `palabras.txt`: la lista en texto plano, una palabra por línea (forma preferida para leerla o modificarla).
- `palabras.pbq`: la misma lista en formato compacto (letras de 1 byte, palabras ordenadas en bloques que guardan solo la diferencia con la anterior).
- `bloqueadas.txt` / `bloqueadas.pbq`: formas EXCLUIDAS por contenido inadecuado. El juego las usa solo para avisar que esa palabra está prohibida (para evitar la agresión verbal); nunca las acepta ni las muestra.

## Cambios respecto del original

1. Se expandieron las reglas de afijos de Hunspell para obtener todas las formas (plurales, femeninos, conjugaciones).
2. Se descartaron los nombres propios y las siglas (entradas que empiezan con mayúscula).
3. Se normalizó a mayúsculas, sin tildes ni diéresis (la Ñ se conserva).
4. Solo quedan palabras de 3 a 12 letras formadas únicamente por letras.
5. Se excluyeron palabras obscenas, insultos, términos discriminatorios y de doble sentido (237 reglas, con sus familias de palabras).
6. Se quitaron a mano algunas palabras que casi nadie conoce o confunden al jugador, abreviaturas sin punto y palabras en inglés (44 formas).
7. Se quitaron las formas que ninguna fuente independiente confirma (19384 formas): se cruzó la lista con Wiktionary (en inglés y en español, sin nombres propios ni abreviaturas) y con la frecuencia de uso en subtítulos. Así no se aceptan conjugaciones mal generadas ni abreviaturas.
8. Se ordenó alfabéticamente y se generó además el formato compacto.

| Paso | Cantidad |
|---|---|
| Entradas del diccionario | 57437 |
| Nombres propios y siglas descartados | 1172 |
| Formas expandidas | 694318 |
| Descartadas por caracteres | 1 |
| Descartadas por largo | 119218 |
| Excluidas (contenido inadecuado) | 2084 |
| Quitadas a mano | 44 |
| Sin confirmar por otra fuente | 19384 |
| **Palabras finales (únicas)** | **457571** |
