# Test Environments Demo

Este repo es una demo minima para entender:

- Deploy automatico a `stg` al hacer push/merge a `main`
- Promocion manual a `prd` usando GitHub Environments
- Uso del mismo SHA entre ambientes

No despliega a ningun servicio real. Solo imprime mensajes con `echo`.

## Flujo esperado

1. Haces push a `main`.
2. GitHub Actions corre el workflow:
   - `build` (simulado)
   - `deploy_stg` (automatico)
3. Cuando QA aprueba, ejecutas manualmente el workflow con:
   - `target_env=prd`
   - `artifact_sha=<sha validado en stg>`
4. El job `deploy_prd` se detiene hasta aprobacion del entorno `prd`.

## Configuracion en GitHub (importante)

En este repo, configura:

1. `Settings` -> `Environments` -> crear `stg`
2. `Settings` -> `Environments` -> crear `prd`
3. En `prd`, habilita `Required reviewers` (tu usuario o equipo)

Con eso, veras el boton de aprobacion para produccion.

## Como probar rapido

1. Crea un commit en `main` (por ejemplo cambiar este README).
2. Revisa en `Actions` que corra `Release Demo`.
3. Copia el SHA mostrado por `deploy_stg`.
4. Ve a `Actions` -> `Release Demo` -> `Run workflow`.
5. Ejecuta con:
   - `target_env`: `prd`
   - `artifact_sha`: el SHA de stg
6. Aprueba el deployment de `prd` cuando GitHub lo pida.

Listo: probaste el flujo completo sin deploy real.
