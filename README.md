# Rastrexando

Web en gallego que reúne rastrexos, andainas y otros eventos deportivos de Galicia, construida con Eleventy.

**Web:** [rastrexando.eu](https://rastrexando.eu/)

## Desarrollo local

Requiere Node.js 24.x y npm.

```bash
npm ci
npx @11ty/eleventy --serve
```

Para generar la web en `_site/` y ejecutar las comprobaciones:

```bash
npm test
```

Para generar la web sin ejecutar las comprobaciones: `npm run build`.

## Documentación técnica

Consulta [AGENTS.md](AGENTS.md) para conocer la estructura del proyecto, las convenciones y los procedimientos de mantenimiento.
