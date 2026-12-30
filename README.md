# Aliado - Torres Coeh · Portal de seguimiento de conductores

Portal de **Torres Coeh (Aliado Autorizado de DiDi)**, operado por ITIA. **Liga:** https://d1f6qhkfztkvle.cloudfront.net

Es el mismo sistema que usan los demás aliados, con su propia base de datos, servidor, archivos y liga en AWS
(cuenta 164285338518, us-east-1). Nada se comparte. Todos sus recursos llevan la etiqueta `Aliado = Aliado - Torres Coeh`.

| Recurso | Nombre |
|---|---|
| Tablas (DynamoDB, con respaldo continuo) | `Aliado-Torres-Coeh_Usuarios`, `_Choferes`, `_Semanas`, `_Seguimiento`, `_Plantillas`, `_Config`, `_Mensajes`, `_Finanzas` |
| Servidor (Lambda) | `Aliado-Torres-Coeh_API` |
| Archivos (S3 privado) | `aliado-torres-coeh-portal-164285338518` |
| Liga (CloudFront) | `EC2IKYL2JWXU6` |
| Revisión diaria, 9:00 (EventBridge) | `Aliado-Torres-Coeh_Revision_Diaria` |

## Qué se cambia aquí y qué no

* Lo propio de este aliado está en `cliente/` (nombre, contactos, plantillas iniciales, QR) y en `infra/outputs.env`.
* El resto (`backend/`, `web/`, `demo/`, `infra/`, `pruebas/`) llega con `infra/homologar.sh` desde el repositorio principal;
  no se edita aquí, porque la siguiente homologación lo reemplaza.

## Operación

```bash
bash infra/setup.sh                      # infraestructura y servidor (se puede repetir)
bash infra/deploy.sh [api]               # publica el portal (y el servidor con "api")
bash infra/activacion.sh admin "Nombre"  # liga de un solo uso (7 días) para crear un acceso; o "dev"
node pruebas/api.mjs                     # pruebas del servidor con datos ficticios
node demo/server.mjs                     # portal local con datos ficticios
```
