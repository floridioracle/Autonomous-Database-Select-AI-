# README – Demos 6-1 a 6-5: ADB Select AI, APEX y Oracle AI Vector Search (RAG)

## Resumen

Este repositorio documenta, paso a paso, la puesta en marcha y uso de:

- **6-1**: Despliegue del entorno (ADB + datos + app APEX Select AI) con Resource Manager
- **6-2**: Habilitar Resource Principal para MOVIESTREAM y crear perfiles Select AI
- **6-3**: Usar OML Notebooks para preguntas en lenguaje natural (chat y SQL)
- **6-4**: Usar la aplicación APEX Select AI con el usuario MOVIESTREAM
- **6-5**: RAG con Oracle AI Vector Search para Select AI

## Prerrequisitos generales

- Acceso a OCI y permisos para:
  - Crear compartimentos, políticas y Resource Manager Stacks
  - Crear/usar Autonomous Database 23ai
- Conocer la región/compartimento de trabajo
- Contraseñas seguras para el usuario ADMIN y MOVIESTREAM


## Demos

### 6-1. Desplegar ADB y la app APEX Select AI con Resource Manager

#### Crear compartimento (si no existe):
- Identity & Security > Compartments > Create Compartment

#### Crear política para Generative AI en el mismo compartimento del ADB:
- Identity & Security > Policies > Create Policy
- Ejemplo de sentencia (ajusta nombres con mínimo privilegio):
  ```
  allow any-user to manage generative-ai-family in compartment <TU_COMPARTMENT>
  ```
- Recomendado en producción:
  ```
  allow group <TU_GRUPO> to use generative-ai-family in compartment <TU_COMPARTMENT>
  ```

#### Crear Stack desde ZIP:
- **URL**: https://github.com/oracle-devrel/terraform-oci-oracle-cloud-foundation/releases/download/v1.0.0/Deploy-ChatDB-Autonomous-Database-oci-genai-demonstration-RM.zip
- Developer Services > Resource Manager > Stacks > Create Stack > From URL (Template zip)

#### Parámetros clave:
- Región correcta (p. ej., us-chicago-1)
- Compartment correcto
- Database name único (ej.: chatdb-bd)
- Always Free: true/false según tu caso (en la demo se usó false)
- Admin password: guarda de forma segura
- Database version: 23ai
- Workshop Settings: dataset = gen-ai; run procedures after load = true

#### Ejecutar el Job y esperar 5–10 min

#### Outputs a guardar:
- adb-user-name
- adb-user-password
- select-ai-demo-url

### 6-2. Habilitar Resource Principal y crear perfiles Select AI

#### Abrir Database Actions > SQL como ADMIN

#### (Re)habilitar Resource Principal para MOVIESTREAM:
```sql
BEGIN
  DBMS_CLOUD_ADMIN.DISABLE_RESOURCE_PRINCIPAL('MOVIESTREAM');
END;
/

BEGIN
  DBMS_CLOUD_ADMIN.ENABLE_RESOURCE_PRINCIPAL('MOVIESTREAM');
END;
/
```

#### Cerrar sesión e iniciar como MOVIESTREAM

#### Crear perfiles (ajusta IDs de modelo a tu región):

**Llama 3 para SQL y chat:**
```sql
BEGIN
  DBMS_CLOUD_AI_ADMIN.DROP_PROFILE('llama_profile');
EXCEPTION WHEN OTHERS THEN NULL; END; 
/

BEGIN
  DBMS_CLOUD_AI_ADMIN.CREATE_PROFILE(
    profile_name      => 'llama_profile',
    provider          => 'ocigenai',
    model             => 'meta.llama-3-70b-instruct',
    is_sql_generation => TRUE
  );
END;
/
```

**Cohere para contenido creativo (no SQL):**
```sql
BEGIN
  DBMS_CLOUD_AI_ADMIN.DROP_PROFILE('cohere_profile');
EXCEPTION WHEN OTHERS THEN NULL; END; 
/

BEGIN
  DBMS_CLOUD_AI_ADMIN.CREATE_PROFILE(
    profile_name      => 'cohere_profile',
    provider          => 'ocigenai',
    model             => 'cohere.command',
    is_sql_generation => FALSE
  );
END;
/
```

#### Prueba rápida:
```sql
DECLARE c CLOB; BEGIN
  c := DBMS_CLOUD_AI.GENERATE('cohere_profile','Dame 3 ideas de campaña de MovieStream.','chat');
  DBMS_OUTPUT.PUT_LINE(DBMS_LOB.SUBSTR(c,32000,1));
END; 
/
```

### 6-3. OML Notebooks: preguntas en lenguaje natural (chat y SQL)

#### Abrir OML:
- Database Actions > View All > Oracle Machine Learning > Notebooks

#### Importar notebook (archivo .dsnb):
- **URL de referencia**: https://oracle-livelabs.github.io/adb/shared/adb-speaks-human/notebook/adb-speaks-human-notebook.dsnb
- Import > seleccionar el archivo descargado

#### Abrir el notebook y ejecutar párrafos:
- Omitir bloques marcados como ejecutados por el setup
- Establecer perfil de sesión si aplica:
  ```sql
  BEGIN DBMS_CLOUD_AI.SET_PROFILE('llama_profile'); END; 
  /
  ```
- Chat (action='chat') y NL2SQL (action='sql'):
  ```sql
  v := DBMS_CLOUD_AI.GENERATE('llama_profile','Top 10 streamed movies','sql');
  -- Revisar y ejecutar el SQL devuelto
  ```
- Si la sesión se atasca: usar Invalidate Session y reintentar

### 6-4. App APEX Select AI (usuario MOVIESTREAM)

#### Navegar a select-ai-demo-url (de Outputs)

#### Iniciar sesión:
- Usuario: `moviestream`
- Contraseña: la guardada

#### Probar:
- Pregunta general: "Give me a recipe for French toast."
- Pregunta sobre datos: "What are our top 10 streamed movies?"

#### Botones:
- **Explore**: reporte/tablas del resultado
- **Explain**: ver el SQL generado por Select AI

#### Ajusta prompts para ser más específicos (filtros, periodos, métricas)

### 6-5. RAG con Oracle AI Vector Search para Select AI

#### Crear perfil con RAG (ejemplo):
```sql
BEGIN
  DBMS_CLOUD_AI.DROP_PROFILE('GENAI_VECTOR', TRUE);
EXCEPTION WHEN OTHERS THEN NULL; END; 
/

BEGIN
  DBMS_CLOUD_AI.CREATE_PROFILE(
    profile_name => 'GENAI_VECTOR',
    attributes   => '{
      "provider":"ocigenai",
      "credential_name":"OCI$RESOURCE_PRINCIPAL",
      "model":"meta.llama-3-70b-instruct",
      "rag":{"store_name":"SUPPORT","top_k":5,"similarity_metric":"cosine"}
    }'
  );
END;
/
```

#### Crear tabla/índice vectorial y poblar embeddings (ejemplo mínimo):
```sql
CREATE TABLE moviestream.support_docs (
  doc_id NUMBER GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
  title  VARCHAR2(200),
  content CLOB,
  embedding VECTOR(3072)
);

CREATE VECTOR INDEX support_vi ON moviestream.support_docs(embedding)
ORGANIZATION AUTO DISTANCE METRIC COSINE;

-- Poblar documentos y generar embeddings con tu pipeline o función de embeddings disponible.
```

#### Activar perfil en sesión:
```sql
BEGIN DBMS_CLOUD_AI.SET_PROFILE('GENAI_VECTOR'); END; 
/
```

#### Consultar con RAG:
```sql
DECLARE r CLOB; BEGIN
  r := DBMS_CLOUD_AI.GENERATE('GENAI_VECTOR',
       'My Roku is stuck on the opening scene of my movie. How can I fix it?',
       'chat');
  DBMS_OUTPUT.PUT_LINE(DBMS_LOB.SUBSTR(r,32000,1));
END; 
/
```

#### Verificar estado:
```sql
SELECT COUNT(embedding) FROM moviestream.support_docs;
SELECT index_name, status FROM user_indexes WHERE index_name='SUPPORT_VI';
```

## Solución de problemas

### Permisos/políticas:
- ADB y Resource Principal habilitados para generative-ai-family en el mismo compartimento
- Grants para MOVIESTREAM sobre DBMS_CLOUD_AI/ADMIN y objetos de datos/vector

### Modelos no disponibles:
- Usa IDs de modelos/embeddings válidos en tu región

### Perfiles:
```sql
SELECT profile_name FROM USER_CLOUD_AI_PROFILES;
```
- Asegúrate de activar el perfil de sesión cuando corresponda

### App APEX sin resultados:
- Revisa Explain para validar el SQL
- Verifica que las tablas del esquema MOVIESTREAM existen y tienen datos

### Vector Search:
- Asegura embeddings no nulos y el índice vectorial en estado válido
- Ajusta top_k y métrica de similitud para calidad/latencia

## Limpieza (opcional)

- Detener/eliminar el Stack de Resource Manager para evitar costos
- Borrar ADB, políticas y recursos creados si ya no se necesitan

## Notas y cumplimiento

- Verifica la integridad de artefactos externos (ZIPs/notebooks) y su uso conforme a las pautas internas de Oracle
- Evita prompts con datos sensibles o secretos
- Usa mínimo privilegio en políticas y grants

## Contacto/ayuda

- Para dudas sobre Generative Chat interno, consulta AI for Employees y el canal de Slack #help-oracle-genai-chat
- Si necesitas que se inspeccionen URLs en línea, considera usar el modelo openai.gpt-4o-search-preview
