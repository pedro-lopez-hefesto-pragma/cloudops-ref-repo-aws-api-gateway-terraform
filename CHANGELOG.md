# Changelog

Todos los cambios notables en este módulo serán documentados en este archivo.

El formato está basado en [Keep a Changelog](https://keepachangelog.com/es-ES/1.0.0/),
y este proyecto adhiere a [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added
- `authorization_scopes` por ruta (aplicado a `aws_api_gateway_method`; solo efectivo con `COGNITO_USER_POOLS`).
- `security_policy` y `endpoint_access_mode` por API (REST API).
- `method_settings` por API: `aws_api_gateway_method_settings` por `method_path` (incluye `*/*`).
- `manage_account_cloudwatch_role` (default `true`): con `false` no se crean el rol de CloudWatch ni `aws_api_gateway_account`.
- `name_override` para fijar el nombre exacto del REST API (adopción de APIs existentes sin recrear).

### Changed
- El trigger de redeploy ahora incluye atributos de métodos, integraciones (incl. CORS) y authorizers, no solo sus IDs. Primera aplicación tras actualizar: un redeploy único del stage.
- `required_providers.aws` sube de `>= 5.0.0` a `>= 6.53.0` (requerido por `security_policy` / `endpoint_access_mode`).

### Notes
- `endpoint_type` ya era configurable (`REGIONAL`, `EDGE`, `PRIVATE`); sin cambios.
- Compatible hacia atrás: todos los inputs nuevos son opcionales con el comportamiento previo como default.

## [1.0.0] - 2025-05-19

### Added
- Versión inicial del módulo API Gateway con Terraform nativo (sin OpenAPI)
- Soporte para combinar `api_key_required = true` con `authorization = COGNITO_USER_POOLS` en el mismo endpoint
- Recursos nativos de Terraform: `aws_api_gateway_resource`, `aws_api_gateway_method`, `aws_api_gateway_integration`
- Authorizers configurables por API (Cognito y Lambda)
- API Keys y Usage Plans con throttling y quotas
- CORS configurable global y por ruta
- Integraciones soportadas: LAMBDA, VPC_LINK, MOCK, HTTP
- Custom Domain con certificados ACM
- VPC Link (crear nuevo o usar existente)
- Cumplimiento completo de reglas PC-IAC (001-026)

### Características principales
- **Autenticación mixta por ruta**: Cada ruta puede tener configuración independiente de `authorization` y `api_key_required`
- **for_each obligatorio**: Uso de `map(object)` para todas las colecciones (PC-IAC-010)
- **Nomenclatura estándar**: `{client}-{project}-{environment}-{type}-{key}` (PC-IAC-003)
- **Provider alias**: Todos los recursos usan `aws.project` (PC-IAC-005)
