# Club Deportivo Ricardo Méndez V36

Corrección Supabase:
- Ahora la Project URL se corrige automáticamente.
- Acepta:
  - xzcbdyabzgwfoylipgco
  - https://xzcbdyabzgwfoylipgco.supabase.co
  - https://xzcbdyabzgwfoylipgco.supabase.co/rest/v1/
- El sistema normaliza todo a:
  https://xzcbdyabzgwfoylipgco.supabase.co
- Mensajes de error más claros.
- Antes de subir datos, vuelve a inicializar la conexión Supabase.
- Mantiene admin con clave oculta.

Uso correcto:
1. Project URL: https://xzcbdyabzgwfoylipgco.supabase.co
2. Publishable Key: copiar con el botón Copy de Supabase, no escribir manualmente.
3. Presionar GUARDAR CONEXIÓN SUPABASE.
4. Recién después presionar SUBIR DATOS ACTUALES A SUPABASE.
