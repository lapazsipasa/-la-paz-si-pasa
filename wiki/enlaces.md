# Enlaces

Recursos externos del proyecto: repos, despliegues, Figma, gestión.

- **Repo público (origen, remoto `origin`):** https://github.com/kashipu/la-paz-si-pasa (rama por defecto `frontend`)
- **Repo de trabajo (remoto `lapazsipasa`):** https://github.com/lapazsipasa/-la-paz-si-pasa (rama `main`, para producción; tag `v2.0.0`: salida del sitio FSE). Es el origen del servicio de Dokploy nuevo.
- **Sitio:** https://lapazsipasa.com/
- **Administrador de WordPress:** https://lapazsipasa.com/wp-admin/
- **Dev:** https://dev.lapazsipasa.com/ · **Staging:** `st.lapazsipasa.com` tiene DNS, pero aún no está asociado al servicio (404 el 2026-12-23)
- **Manuales del editor (PDF):** [`apps/wp-fse/manuales/`](../apps/wp-fse/manuales/)
- **CMS anterior:** `cms.lapazsipasa.com`, sin uso (404 el 2026-12-23; DNS que hay que borrar, ver [despliegue-fse.md](despliegue-fse.md#producción-desde-2026-11-09))
- **Dokploy nuevo (producción FSE desde 2026-11-09, y staging):** `<PANEL_DOKPLOY>`. Dirección y claves en el registro privado de operación, no en el repo. Guía: [despliegue-fse.md](despliegue-fse.md).
- **Dokploy anterior (respaldo, sin tráfico):** `<PANEL_DOKPLOY_RESPALDO>` (servidor `<IP_RESPALDO>`, datos en el registro privado). Corre el headless + Astro desde `kashipu/la-paz-si-pasa` `main`. Se retira en la limpieza final.
- **Figma:** TODO: confirmar si existe.
- **Gestión / tareas:** TODO: confirmar dónde se llevan.
