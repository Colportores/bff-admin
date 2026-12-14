# bff-admin

> **Implementación futura:** la implementación de este BFF está **diferida por tiempo y no se descarta** (decisión de Cristian del 02/10, [ADR-013](https://github.com/Colportores/docs-organizacion/blob/main/docs/decisiones/ADR-013-clientes-directo-a-rpc-de-supabase.md)). En la Fase 1 los clientes hablan directo con Supabase: la RLS y las RPC ya hacen cumplir las reglas de negocio ([docs-organizacion#22](https://github.com/Colportores/docs-organizacion/pull/22)).

BFF de el panel de administración ([front-admin-web](https://github.com/Colportores/front-admin-web)), como Worker de Cloudflare.

**Estado: en construcción** — repo creado según la nomenclatura de [ADR-016](https://github.com/Colportores/docs-organizacion/blob/main/docs/decisiones/ADR-016-multi-repo-capa-usuario-plataforma.md); todavía sin código.

## Contexto

Parte del sistema [Colportaje App](https://github.com/Colportores). La arquitectura, los flujos y las decisiones viven en la [documentación de la organización](https://github.com/Colportores/docs-organizacion).

- Es un **adaptador sin estado** ([ADR-013](https://github.com/Colportores/docs-organizacion/blob/main/docs/decisiones/ADR-013-clientes-directo-a-rpc-de-supabase.md)): valida el JWT de Supabase Auth, lo reenvía a RPCs o vistas de Postgres y da forma a la respuesta. No tiene base propia y no contiene lógica de dominio.
- **La autoridad de permisos es la RLS**, no este Worker.
- Stack previsto: Cloudflare Workers + TypeScript.
- Backend: [backend-supabase](https://github.com/Colportores/backend-supabase) ([ADR-012](https://github.com/Colportores/docs-organizacion/blob/main/docs/decisiones/ADR-012-backend-supabase-sa-east-1.md)).

### Alcance

Catálogo de productos, gestión de usuarios y roles, estructura territorial (unión / asociación / distrito) y reportes globales.

## Privacidad

Los datos personales de clientes (`persona.nombre`, `persona.apellido`, `persona.telefono`, `nota.texto`) son **local-only**: viven solo en el dispositivo del colportor y nunca llegan al cloud, por la Ley 18.331 de Uruguay. Ver [`02-restricciones.md`](https://github.com/Colportores/docs-organizacion/blob/main/docs/02-restricciones.md). Este repositorio no puede almacenarlos, transportarlos ni loguearlos.

## Licencia

© 2026 Cristian Leonel Osorio. Todos los derechos reservados. Ver [LICENSE](./LICENSE).
