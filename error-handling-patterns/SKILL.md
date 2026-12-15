---
name: error-handling-patterns
description: Dominar patrones de manejo de errores entre lenguajes, incluyendo excepciones, tipos Result, propagación de errores y degradación gradual para construir aplicaciones resilientes. Usar al implementar manejo de errores, diseñar APIs o mejorar la fiabilidad.
whenToUse: Activar cuando se implemente manejo de errores, se diseñen APIs resilientes, se depuren problemas de producción, se mejore la fiabilidad de la aplicación, se implementen reintentos/circuit breaker o se manejen errores async/concurrentes.
---

# Objetivo

Construir aplicaciones resilientes con estrategias robustas de manejo de errores que manejen fallos con gracia y ofrezcan excelentes experiencias de depuración.

# Reglas

- **Filosofías:** excepciones para errores inesperados y condiciones excepcionales; tipos Result para errores esperados y fallos de validación; panics/crashes para errores irrecuperables y bugs de programación.
- **Categorías:** errores recuperables (timeouts de red, archivos faltantes, entrada inválida, rate limits de API) frente a irrecuperables (sin memoria, stack overflow, bugs).
- **Fallar rápido:** validar la entrada temprano.
- **Preservar contexto:** incluir stack traces, metadatos y timestamps.
- **Mensajes significativos:** explicar qué pasó y cómo arreglarlo.
- **Loguear apropiadamente:** error = log; fallo esperado = no llenar los logs.
- **Manejar en el nivel correcto:** capturar donde se puede manejar con sentido.
- **Limpiar recursos:** try-finally, gestores de contexto, defer.
- **No tragar errores:** loguear o relanzar, nunca ignorar en silencio.
- **Errores tipados** cuando sea posible.

# Paso a paso

1. **Identificar la categoría del error** y elegir el mecanismo (excepción o Result).
2. **Aplicar patrones por lenguaje:** jerarquía de excepciones de Python y gestores de contexto; clases de error + Result en TypeScript; Result/Option y `?` en Rust; retorno explícito de error y `%w` en Go.
3. **Aplicar patrones universales:** circuit breaker, agregación de errores, degradación gradual con fallback.
4. **Revisar trampas comunes:** capturar demasiado amplio, bloques catch vacíos, loguear y relanzar, no limpiar recursos, mensajes pobres, ignorar errores async.

# Plantillas/Código

```python
class ApplicationError(Exception):
    def __init__(self, message, code=None, details=None):
        super().__init__(message)
        self.code = code
        self.details = details or {}

@contextmanager
def database_transaction(session):
    try:
        yield session
        session.commit()
    except Exception:
        session.rollback()
        raise
    finally:
        session.close()
```

```typescript
type Result<T, E = Error> = { ok: true; value: T } | { ok: false; error: E };
```

Patrones: circuit breaker (CLOSED/OPEN/HALF_OPEN), ErrorCollector con AggregateError, `with_fallback(primary, fallback)`.
