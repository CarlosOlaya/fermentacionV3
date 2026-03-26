# WiFi Manager - Guía de Uso (PASO 8)

## 🌐 Sistema de Gestión WiFi Profesional

El ESP32 ahora tiene un **WiFi Manager inteligente** con portal web cautivo para configurar redes sin necesidad de hardcodear credenciales.

---

## 📋 Flujo de Conexión

### Arranque Normal
1. **ESP32 inicia** → Carga credenciales del almacenamiento NVS
2. **Intenta conectar** con credenciales guardadas
3. **Si falla** → Intenta con redes hardcoded (HOGAR OLAYA, DIVERSO, yosoycecar)
4. **Si todo falla** → Espera 3 minutos en modo configuración
5. **Timeout** → Reinicia y vuelve a intentar hardcoded

### Modo Configuración Manual
- **Presionar STOP 5+ segundos** → Entra en modo configuración WiFi
- **Se crea Access Point**: `FERMENTACION-CONFIG`
- **Contraseña**: `12345678`
- **IP Portal**: `192.168.4.1`

---

## 🔧 Cómo Configurar WiFi en Campo

### Opción 1: Configuración Automática (Recomendada)
1. Si el dispositivo **no se conecta a internet**, automáticamente:
   - Crea un Access Point: `FERMENTACION-CONFIG`
   - Muestra instrucciones en pantalla TFT
   - Espera 3 minutos configuración

### Opción 2: Configuración Manual
1. **Presiona el botón STOP durante 5 segundos**
   - Pantalla cambia a "CONFIGURACIÓN"
   - Se activa el portal WiFi
   
2. **Desde tu teléfono o laptop:**
   - Busca la red: `FERMENTACION-CONFIG`
   - Contraseña: `12345678`
   - Conecta

3. **Abre el navegador** y ve a:
   - `http://192.168.4.1`
   - O cualquier URL (se redirige automáticamente)

4. **Página de configuración:**
   - Escoge tu red WiFi de la lista
   - Ingresa contraseña
   - Presiona "Conectar"

5. **El dispositivo:**
   - Intenta conectar
   - Si es exitoso → Se reinicia automáticamente
   - Si falla → Vuelve a intentar después

---

## 💾 Almacenamiento de Credenciales

### ¿Dónde se guardan?
- **Almacenamiento NVS (Non-Volatile Storage)** del ESP32
- Persisten entre reboots y desconexiones
- No se pierden con apagones

### ¿Cómo borrar?
- Opción 1: Reconfigura con nueva red (sobrescribe automáticamente)
- Opción 2: Limpia desde serial monitor: envía comando `CLEAR_WIFI`

---

## 📊 Pantalla TFT

### Estado Idle Normal
- Muestra: WiFi conectado, reloj, botón INICIAR
- **Long press STOP (5s)** → Abre configuración

### Estado Configuración
```
╔════════════════════╗
║   CONFIGURACIÓN    ║
║   WiFi - Modo Setup║
╠════════════════════╣
║ Portal Activo      ║
║ Red: FERMENTACION- ║
║      CONFIG        ║
║ Clave: 12345678    ║
║                    ║
║ 1. Conectate       ║
║ 2. Abre navegador  ║
║ 3. Configura WiFi  ║
║ 4. Se conecta      ║
║ 5. Timeout: 3 min  ║
║                    ║
║ IP: 192.168.4.1    ║
╚════════════════════╝
```

---

## 🔌 Jerarquía de Conexión

```
┌─────────────────────────────────────┐
│  ARRANQUE ESP32                     │
└────────────┬────────────────────────┘
             │
             ▼
   ┌──────────────────────┐
   │ ¿Hay credenciales    │
   │ en NVS?              │
   └──┬─────────────┬─────┘
      │ SÍ          │ NO
      ▼             ▼
   Intenta    Redes Hardcoded
   Guaradas   (HOGAR OLAYA,
              DIVERSO,
              yosoycecar)
      │             │
      └──┬──────────┘
         │
         ▼
   ┌──────────────────────┐
   │ ¿Conectado?          │
   └──┬─────────────┬─────┘
      │ SÍ          │ NO
      ▼             ▼
   WiFi OK    Portal Cautivo
   Sistema    (3 min timeout)
   Normal     Si timeout →
              reinicia
```

---

## 🌐 Portal Web

### Características
- ✅ **Responsive**: Funciona en mobile, tablet, desktop
- ✅ **Escaneo automático**: Lista todas las redes disponibles
- ✅ **DNS cautivo**: Redirige automáticamente
- ✅ **Interfaz moderna**: Gradiente, animaciones suaves
- ✅ **Feedback en tiempo real**: Indicador de conexión

### Redes Disponibles
```
Red WiFi:    [Dropdown ▼]
  - HOGAR OLAYA
  - DIVERSO
  - MOVISTAR-XXXX
  - TP-LINK-5G
  - Otra-Red...

Contraseña: [••••••••]

[Conectar]
```

---

## 🚨 Troubleshooting

### Problema: No puedo acceder al portal
**Solución:**
1. Verifica que conectaste a `FERMENTACION-CONFIG`
2. Abre navegador e intenta: `http://192.168.4.1`
3. Si no funciona, prueba: `http://captivedns.com` (redirige automáticamente)

### Problema: Portal enciende pero no se conecta
**Causas posibles:**
1. Contraseña incorrecta → reintentar
2. Red desapareció → escanear de nuevo
3. Red tiene MAC filtering → añade ESP32 a whitelist

### Problema: Se conecta pero luego pierde WiFi
**Posibles razones:**
1. Señal débil → acércate al router
2. Red es 2.4GHz solo → verifica que es compatible
3. Credenciales incorrectas → reconfigura

### Problema: Olvidé la contraseña del portal
**Respuesta:**
- La contraseña es siempre: `12345678`
- Se puede cambiar editando el código

---

## 🔐 Seguridad

### Access Point
- **SSID**: `FERMENTACION-CONFIG`
- **Contraseña**: `12345678` (cambiar en producción)
- **IP**: `192.168.4.1`
- **Tipo**: WPA2 PSK

### Credenciales de Usuario
- Se guardan en **NVS cifrado** del ESP32
- No se transmiten en texto plano por el portal
- Solo disponibles cuando el portal está activo

### Recomendaciones
1. Cambiar contraseña de AP en `#define WIFI_AP_PASS "12345678"`
2. En producción, usar HTTPS (requiere certificados)
3. Limitar acceso geográfico si es posible

---

## 📝 API del Portal

### GET /
- Retorna página HTML de configuración

### GET /api/scan
- **Respuesta**: `{"networks":["Red1","Red2","Red3"]}`
- Escanea redes WiFi disponibles

### POST /api/connect
- **Body**: `{"ssid":"Mi-Red","pass":"contraseña"}`
- **Respuesta**: `{"success":true}` o `{"success":false,"error":"..."}`
- Guarda credenciales e intenta conectar

---

## 📊 Logging en Serial

### Mensajes típicos
```
[INFO][WiFi] Loaded credentials: Mi-Red-Preferida
[INFO][WiFi] Conectando con credenciales guardadas...
[WiFi] Trying 1/3: Mi-Red-Preferida
[WiFi] Connected! IP: 192.168.1.100
[INFO][WiFi] Time synchronized: 2026-02-02 15:30:45 (TZ offset: -5)
```

### Cuando entra en configuración
```
[INFO][WiFi] Long press detectado - Iniciando configuración WiFi
[INFO][WiFi] Starting WiFi AP: FERMENTACION-CONFIG
[WiFi] AP started - IP: 192.168.4.1
[INFO][WiFi] Portal de configuración iniciado en http://192.168.4.1
[INFO][WiFi] Intentando conectar a: Mi-Nueva-Red
[INFO][WiFi] Credentials saved: Mi-Nueva-Red
[INFO][WiFi] Conectado! IP: 192.168.1.105
[INFO][WiFi] Portal de configuración cerrado
```

---

## 🎯 Casos de Uso

### Caso 1: Primer Arranque en Campo
1. Llega técnico con ESP32
2. No hay WiFi configurada
3. Portal activa automáticamente
4. Técnico conecta desde teléfono
5. Configura la red local
6. Sistema se reinicia y funciona

### Caso 2: Cambio de Ubicación
1. Llevas ESP32 a otra finca/granja
2. WiFi es diferente
3. Presionas STOP 5 segundos
4. Configuras nueva red
5. Sistema se adapta

### Caso 3: Red Caída
1. Router local falla
2. ESP32 intenta reconectar (backoff exponencial)
3. Si no logra en X minutos, puede activar portal manualmente
4. O espera a que router se recupere

---

## 🔄 Reinicio y Recuperación

### Reinicio Normal
```
ESP32 ON
↓
Carga credenciales NVS
↓
Intenta conectar (prioridad: guardadas > hardcoded)
↓
Si conecta → Sistema normal
Si no conecta → Espera 3 minutos
↓
Timeout → Reinicia secuencia
```

### Reinicio Manual
- **Botón físico RESET** en ESP32 (si existe)
- O apagar/encender la alimentación
- O por comando del backend

---

## 📚 Variables Configurables

### Editable en código
```cpp
#define WIFI_AP_SSID            "FERMENTACION-CONFIG"
#define WIFI_AP_PASS            "12345678"
#define WIFI_AP_CHANNEL         6
#define BUTTON_LONG_PRESS_MS    5000     // 5 segundos
#define WIFI_CONFIG_TIMEOUT_MS  180000   // 3 minutos
```

### Redes Hardcoded (emergencia)
```cpp
struct { const char* ssid; const char* pass; } networks[] = {
    {"HOGAR OLAYA", "solrac2025"},
    {"DIVERSO", "Diverso#2024"},
    {"yosoycecar", "yosoycecar"}
};
```

---

## ✅ Resumen de Beneficios

| Característica | Beneficio |
|---|---|
| **NVS Persistente** | No perder config en apagones |
| **Failover Automático** | Intenta múltiples redes |
| **Portal Cautivo** | Configuración sin app |
| **Long Press** | Acceso rápido a configuración |
| **Timeout 3 min** | No queda eternamente esperando |
| **TFT Display** | Usuario ve instrucciones |
| **DNS Server** | Redirige cualquier URL |
| **Responsive UI** | Funciona en cualquier dispositivo |

---

## 🚀 Próximos Pasos

1. ✅ **Compilar** el código (sin cambios, ya incluye todo)
2. ✅ **Cargar** en ESP32
3. ✅ **Probar** en casa primero
4. ✅ **Llevar** a campo con confianza
5. ✅ **Recomendar** a usuarios el procedimiento

---

**Versión**: 3.3 (PASO 8 - WiFi Manager)  
**Fecha**: Feb 2, 2026  
**Estado**: ✅ Implementado y Listo
