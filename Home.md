# 📄 Guía para Despliegue de Emergencia (Hotfix)

Este artículo detalla el procedimiento de emergencia a seguir para desplegar una corrección crítica directamente a producción, minimizando el tiempo de inactividad ante un incidente de alta prioridad.

---

## 🎯 Sección 1 (Diagnóstico): Métrica clave para identificar el problema.

**Métrica Clave:** Tasa de Error 500 (Server Error Rate) en el servicio `API-CORE-TRANSACCIONES`.

**Umbral de Alerta:** Si la Tasa de Error 500 supera el **5%** durante 5 minutos.

**Acción Inmediata:** Confirmar la excepción en los logs y, si persiste, iniciar este procedimiento de Hotfix.

---

## 🛠️ Sección 2 (Pasos de Ejecución): Implementación y Despliegue

### 1. Preparación del Código

1.  Ir al repositorio `core-transacciones`.
2.  Sincronizar y crear la rama de hotfix:
    ```bash
    git checkout main && git pull
    git checkout -b hotfix/CRITICO-2025-XX
    ```
3.  Implementar el código de corrección (SOLO la solución al error).
4.  Ejecutar Pruebas Unitarias Locales: `npm run test`

### 2. Despliegue Automatizado

5.  Commit con prefijo: `git commit -m "[HOTFIX] Corregido error 500 en procesamiento de pago"`
6.  **Crear Etiqueta de Versión Crítica:** `git tag -a vX.Y.Z-HOTFIX -m "Despliegue de emergencia"`
7.  Empujar la rama y la etiqueta: 
    ```bash
    git push origin hotfix/CRITICO-2025-XX
    git push origin vX.Y.Z-HOTFIX
    ```

> ⚠️ **Advertencia:** La etiqueta `-HOTFIX` activa el pipeline CI/CD de emergencia que despliega directamente a producción.

---

## ✅ Sección 3 (Verificación): Confirmación en Producción

### 1. Verificación de Despliegue Exitoso (DevOps)

* Verificar el estado del pipeline en GitHub Actions. Debe mostrar **"Success"**.
* Comprobar la versión de la imagen desplegada en Kubernetes:
    ```bash
    kubectl get deployment api-core-transacciones -o jsonpath='{.spec.template.spec.containers[0].image}'
    ```

### 2. Verificación Funcional (QA)

* Acceder a la URL de la funcionalidad crítica.
* Ejecutar una transacción de prueba de extremo a extremo para asegurar que el pago se completa **sin errores 500**.

### 3. Verificación de Monitoreo

* Revisar el tablero de Grafana/Prometheus para la métrica Tasa de Error 500.
* **Criterio de Éxito:** La tasa debe haber regresado a **0%** y permanecer así durante 15 minutos.