# Gestor B2B (TELCO, 2013–2014)

Plataforma de **autogestión para clientes empresa**: compra de bolsas corporativas (voz/datos/SMS), **asignación por línea** y **trazabilidad** de solicitudes. Integra CRM/BSCS/OSB/PCRF y habilita control de **SLA** y accountability inter-área.

---

## 🎯 Objetivo
Unificar y simplificar la gestión B2B (altas, migraciones, bajas, asignaciones) desde un **portal interno** (perfiles comercial/operaciones/soporte), con reglas por producto y **visibilidad centralizada** por cliente (RUT/cuenta).

## ⚙️ Alcance
- Flujos por tipo de solicitud: **alta**, **cambio**, **migración**, **baja**, **asignación de bolsas**.
- Reglas de elegibilidad/consumo y vigencias por producto.
- Integración con **Siebel (CRM)**, **BSCS (billing/provisioning)**, **OSB (bus)**, **UPCC/PCRF** y mediación.
- Trazabilidad y reportería (estado, responsable, hitos, SLA).

## 🧭 Enfoque y arquitectura
- **MVP**: flujos críticos primero (altas/asignación), evolución a migraciones y bajas.
- **Portal** con perfiles; workflows y validaciones.
- **Integración no intrusiva** vía OSB.  
- Diagramas: ver `/diagrams`.

## 📈 Resultados (TTGL/TTV)
- **TTGL** dentro del trimestre planificado (placeholder).
- **TTV** temprano: adopción en canales B2B y reducción de errores (placeholder).
- Menos retrabajo por reglas contractuales y mayor visibilidad de gestiones.

> Definiciones y notas en [`docs/kpis.md`](./docs/kpis.md).

## 📚 Artefactos incluidos

📁 `/diagrams`  
- [`arquitectura-gb2b.mmd`](./diagrams/arquitectura-gb2b.mmd): contexto y componentes.  
- [`flujo-gb2b.mmd`](./diagrams/flujo-gb2b.mmd): flujo de compra y asignación de bolsas.

📁 `/docs`  
- [`kpis.md`](./docs/kpis.md): TTGL/TTV y métricas sugeridas (placeholders).  
- [`reglas-producto.md`](./docs/reglas-producto.md): elegibilidad y validaciones por solicitud.  
- [`guia-express.md`](./docs/guia-express.md): versión ejecutiva del caso.

📁 `/uat`  
- [`plan-uat.md`](./uat/plan-uat.md): escenarios y participantes.  
- [`checklist-go-no-go.md`](./uat/checklist-go-no-go.md): criterios mínimos de liberación.

---

## 🔐 Nota de confidencialidad
Este caso está **anonimizado**. Se omiten nombres comerciales/cifras internas; se preserva el enfoque funcional y las decisiones clave.

## 🤝 Créditos
B2B Comercial, Postventa Empresas, TI, Operaciones, Ingeniería. PO/PM funcional (procesos, UAT, adopción).
