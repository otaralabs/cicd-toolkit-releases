# cicd-toolkit-releases

`verified.json` es la última versión **verificada** de cicd-toolkit: la versión, el commit que la cortó, cuándo se
verificó y el digest de cada imagen.

- **Quién lo escribe:** sólo el job `release-manifest` de la release del toolkit, después de que `release-verify`
  confirmó que todas las imágenes están publicadas. Nunca reemplaza una versión por otra más vieja.
- **Quién lo lee:** el gate `toolkit-al-dia` del job `security` de cada repo que usa el toolkit. Falla si el repo no
  está en esta versión. Este repo es público para que el gate no necesite ningún secreto.

No se edita a mano.
