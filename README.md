<p align="center"><img src="logo.png" alt="Integraciones de DIAZGZA for Home Assistant" width="640"></p>

# 🧩 Integraciones y tarjetas de DIAZGZA para Home Assistant

Catálogo de **integraciones y tarjetas** propias para **Home Assistant**, listas para su **Marketplace** integrado. Pulsa **«Añadir al Marketplace»** en cualquiera y se **da de alta** con un clic; luego solo la descargas.

## ✅ Requisitos

- **Home Assistant 2026.11 o posterior**, con el **Marketplace** integrado (sustituye a **HACS**, descontinuado). En HA ya viene activado.
- Pulsa el botón **«Añadir al Marketplace»** de la integración → se abre tu Marketplace y la **añade como repositorio personalizado** (alta) con un clic. También a mano en *Ajustes → Marketplace → ⋮ → Repositorios personalizados* pegando `https://github.com/DIAZGZA/<repo>` y eligiendo la categoría.
- **Descarga** la integración/tarjeta, **reinicia** Home Assistant y añádela (*Ajustes → Dispositivos y servicios*, o la tarjeta en tu panel).
- Categoría: **integración** (la mayoría) o **tarjeta Lovelace** (plugin), indicada en cada fila.
- Todas llevan **logo e icono** y la firma **DIAZGZA** · *for Home Assistant*. Muchas con documentación en **varios idiomas** (ES/EN/FR/IT/DE/PT).

> ℹ️ Los **add-ons** de DIAZGZA (que necesitan Supervisor) están en su propio catálogo: **[mis-repositorios-ha](https://github.com/DIAZGZA/mis-repositorios-ha)**.
> Las marcadas con **🔁 también add-on** viven en un repo mixto y están además en ese catálogo.

## 📚 Integraciones disponibles

### ⚡ Energía y facturas

| Integración | Tipo | Para qué sirve | Añadir al Marketplace |
|---|---|---|---|
| **Ha-Naturgy** | Integración | Integración no oficial de Naturgy: facturas, consumos, contratos y amortización de placas solares. | [![Añadir al Marketplace](https://my.home-assistant.io/badges/marketplace_repository.svg)](https://my.home-assistant.io/redirect/marketplace_repository/?owner=DIAZGZA&repository=Ha-Naturgy&category=integration) |
| **Ha-Naturgy-Red** | Integración | Comparte los datos de Ha-Naturgy con un segundo Home Assistant sin reconectar con Naturgy. | [![Añadir al Marketplace](https://my.home-assistant.io/badges/marketplace_repository.svg)](https://my.home-assistant.io/redirect/marketplace_repository/?owner=DIAZGZA&repository=Ha-Naturgy-Red&category=integration) |
| **ha-pdf-invoice-parser** | Integración | Extrae datos de facturas PDF como sensores (perfil preconfigurado para Naturgy: luz + batería virtual). | [![Añadir al Marketplace](https://my.home-assistant.io/badges/marketplace_repository.svg)](https://my.home-assistant.io/redirect/marketplace_repository/?owner=DIAZGZA&repository=ha-pdf-invoice-parser&category=integration) |

### 🌐 Red

| Integración | Tipo | Para qué sirve | Añadir al Marketplace |
|---|---|---|---|
| **HA-Red-Mesh** | Tarjeta | Tarjeta con el mapa de tu red AiMesh de ASUS: nodos, aparatos, itinerancia y consejos. | [![Añadir al Marketplace](https://my.home-assistant.io/badges/marketplace_repository.svg)](https://my.home-assistant.io/redirect/marketplace_repository/?owner=DIAZGZA&repository=HA-Red-Mesh&category=plugin) |
| **ha-tplink_wpa8631p** | Integración | Integración para adaptadores PLC TP-Link TL-WPA8631P. | [![Añadir al Marketplace](https://my.home-assistant.io/badges/marketplace_repository.svg)](https://my.home-assistant.io/redirect/marketplace_repository/?owner=DIAZGZA&repository=ha-tplink_wpa8631p&category=integration) |
| **Ha-Powerline** | Integración | Monitoriza y controla adaptadores PLC HomePlug AV/AV2 por Ethernet (capa 2), sin IP ni WiFi (como la app tpPLC). | [![Añadir al Marketplace](https://my.home-assistant.io/badges/marketplace_repository.svg)](https://my.home-assistant.io/redirect/marketplace_repository/?owner=DIAZGZA&repository=Ha-Powerline&category=integration) |

### 🔐 Seguridad y accesos

| Integración | Tipo | Para qué sirve | Añadir al Marketplace |
|---|---|---|---|
| **ha-bentel-absoluta** | Integración · 🔁 también add-on | Integra la central de seguridad Bentel Absoluta (no oficial): armar/desarmar, zonas. | [![Añadir al Marketplace](https://my.home-assistant.io/badges/marketplace_repository.svg)](https://my.home-assistant.io/redirect/marketplace_repository/?owner=DIAZGZA&repository=ha-bentel-absoluta&category=integration) |
| **visonic** | Integración | Integración para alarmas Visonic. | [![Añadir al Marketplace](https://my.home-assistant.io/badges/marketplace_repository.svg)](https://my.home-assistant.io/redirect/marketplace_repository/?owner=DIAZGZA&repository=visonic&category=integration) |
| **home-assistant-hikvision-intercom** | Integración | Control de accesos smplwise (WisKey): portero, puerta, identidad y eventos con vídeo y audio. | [![Añadir al Marketplace](https://my.home-assistant.io/badges/marketplace_repository.svg)](https://my.home-assistant.io/redirect/marketplace_repository/?owner=DIAZGZA&repository=home-assistant-hikvision-intercom&category=integration) |

### 🔒 Certificados

| Integración | Tipo | Para qué sirve | Añadir al Marketplace |
|---|---|---|---|
| **ha-local-cert-manager** | Integración | Crea, instala y renueva un certificado TLS local con openssl. | [![Añadir al Marketplace](https://my.home-assistant.io/badges/marketplace_repository.svg)](https://my.home-assistant.io/redirect/marketplace_repository/?owner=DIAZGZA&repository=ha-local-cert-manager&category=integration) |

### 🎬 Multimedia

| Integración | Tipo | Para qué sirve | Añadir al Marketplace |
|---|---|---|---|
| **HA-Stream_dashboard-SmartTv** | Integración · 🔁 también add-on | Emite paneles/dashboards de Home Assistant a tu Smart TV (DLNA). | [![Añadir al Marketplace](https://my.home-assistant.io/badges/marketplace_repository.svg)](https://my.home-assistant.io/redirect/marketplace_repository/?owner=DIAZGZA&repository=HA-Stream_dashboard-SmartTv&category=integration) |
| **sony_projector-old** | Integración | Soporte para proyectores Sony (protocolo SDCP). | [![Añadir al Marketplace](https://my.home-assistant.io/badges/marketplace_repository.svg)](https://my.home-assistant.io/redirect/marketplace_repository/?owner=DIAZGZA&repository=sony_projector-old&category=integration) |
| **ha_netflix_pro** | Integración | Integración Netflix Pro para Home Assistant. | [![Añadir al Marketplace](https://my.home-assistant.io/badges/marketplace_repository.svg)](https://my.home-assistant.io/redirect/marketplace_repository/?owner=DIAZGZA&repository=ha_netflix_pro&category=integration) |
| **ha_amazon_pro** | Integración | Integración Amazon Pro para Home Assistant. | [![Añadir al Marketplace](https://my.home-assistant.io/badges/marketplace_repository.svg)](https://my.home-assistant.io/redirect/marketplace_repository/?owner=DIAZGZA&repository=ha_amazon_pro&category=integration) |

### 🤖 IA y paneles

| Integración | Tipo | Para qué sirve | Añadir al Marketplace |
|---|---|---|---|
| **angel_agent** | Integración | Angel Sudo Agent: controla el add-on Angel Sudo Agent desde Home Assistant (adaptación de @carlostkd). | [![Añadir al Marketplace](https://my.home-assistant.io/badges/marketplace_repository.svg)](https://my.home-assistant.io/redirect/marketplace_repository/?owner=DIAZGZA&repository=angel_agent&category=integration) |
| **ha-tools** | Tarjeta | Panel todo-en-uno con más de 20 herramientas (visor de trazas, salud de dispositivos, energía, etc.). | [![Añadir al Marketplace](https://my.home-assistant.io/badges/marketplace_repository.svg)](https://my.home-assistant.io/redirect/marketplace_repository/?owner=DIAZGZA&repository=ha-tools&category=plugin) |

### 🧹 Hogar

| Integración | Tipo | Para qué sirve | Añadir al Marketplace |
|---|---|---|---|
| **Ha-Roomba-Plus-Posiciones** | Integración | Extras de posiciones para el robot Roomba+ (ha_roomba_plus). | [![Añadir al Marketplace](https://my.home-assistant.io/badges/marketplace_repository.svg)](https://my.home-assistant.io/redirect/marketplace_repository/?owner=DIAZGZA&repository=Ha-Roomba-Plus-Posiciones&category=integration) |

### 🚌 Transporte

| Integración | Tipo | Para qué sirve | Añadir al Marketplace |
|---|---|---|---|
| **mi-repositorio-casetero** | Integración | El Casetero: próximo autobús de la Línea 603 (Zaragoza–Casetas, CTAZ) como sensores. | [![Añadir al Marketplace](https://my.home-assistant.io/badges/marketplace_repository.svg)](https://my.home-assistant.io/redirect/marketplace_repository/?owner=DIAZGZA&repository=mi-repositorio-casetero&category=integration) |

### 📦 Otros

| Integración | Tipo | Para qué sirve | Añadir al Marketplace |
|---|---|---|---|
| **ha-spatial-hub** | Integración | Spatial Hub (preview): genera el plano real de tu vivienda a partir de cómo es de verdad. | [![Añadir al Marketplace](https://my.home-assistant.io/badges/marketplace_repository.svg)](https://my.home-assistant.io/redirect/marketplace_repository/?owner=DIAZGZA&repository=ha-spatial-hub&category=integration) |

---

<sub>Catálogo mantenido por <b>DIAZGZA</b> · <i>for Home Assistant</i>. Los botones «Añadir al Marketplace» usan <a href="https://my.home-assistant.io">my.home-assistant.io</a>.</sub>
