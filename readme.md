
```markdown
# Pre-requisitos

Cargar en archivo `.env` en `ALLOWED_USERS` los contactos de WhatsApp a los que quieras permitir uso del bot.  
Los contactos se cargan por **nombre de usuario** que tienen en su cuenta de WhatsApp, no por nombre de contacto.  

**Ejemplo:**  
```

ALLOWED_USERS=Juan Carlos, Jose Dominguez, Manuela Manuelita

```

Para activar, debe enviarse en uno de los chats de `ALLOWED_USERS` el mensaje:  

```

activate

```

Luego comenzará a responder mensajes **NO propios**.  

Para desactivar, enviar:  

```

deactivate

````

Por lo demás, revisar `.env_example`.

---

# Inicializar Workflow

1- Ubicarse en la carpeta del proyecto y ejecutar el comando:  

```bash
docker compose up
````
2- En evolution API, (localhost:8080) configurar instancia del bot (scan qr, set webhook url)

3- En N8N (localhost:5678) ingresar datos de email, nombre, apellido, contraseña y abrir un workflow.  
Luego ir a nuevo workflow y arriba a la derecha --> opciones(...) --> import from file --> whatsapp_simple_bot.json


4- Finalmente cargar API keys de Groq y OpenRouter que son el cerebro de los agentes de IA.  
(es necesario crearse una cuenta y luego crear las keys)

- Groq: https://console.groq.com/keys  
- OpenRouter: https://openrouter.ai/settings/keys








"# n8n_workflows" 
