# Club Deportivo Ricardo Méndez V35

Corrección crítica:
- Se corrigieron errores de consola:
  - renderStandings is not defined
  - renderAdminLists is not defined
  - renderRequests is not defined
- El panel admin ya no debe bloquearse al cargar.
- Ahora podrás guardar conexión Supabase.
- Mantiene admin con clave oculta, sin mostrar la clave visualmente.
- Mantiene rutas:
  - /admin.html
  - /admin/

Después de subir a GitHub:
1. Redeploy en Vercel.
2. Abrir /admin.html.
3. En Project URL usar:
   https://xzcbdyabzgwfoylipgco.supabase.co
4. En Publishable Key usar la clave que comienza con sb_publishable_.
