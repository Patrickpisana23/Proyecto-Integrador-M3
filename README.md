# Proyecto Integrador M3 - Opción C (Agente de Soporte)

## 1. Nombre del proyecto y opción elegida
**Proyecto**: Agente de Soporte Automatizado con LangGraph  
**Opción Elegida**: Opción C - Agente de soporte

## 2. Descripción breve del caso de negocio
Este proyecto implementa un sistema automatizado para clasificar, contextualizar y responder a las consultas de soporte de los usuarios. Cuando un usuario envía un reclamo, el agente de soporte determina la intención (ej. reclamo, facturación, garantía), recupera información de la base de conocimientos, y propone una respuesta. Adicionalmente, el flujo cuenta con un mecanismo de evaluación de riesgo que exige **revisión humana (Human-in-the-Loop)** antes de enviar respuestas en casos sensibles (por ejemplo, si se mencionan palabras como "fraude" o "indecopi").

## 3. Descripción del flujo del grafo
El flujo utiliza LangGraph para estructurar el proceso a través de un `StateGraph`:
1. El proceso inicia en **START** y se dirige a recibir la consulta.
2. A continuación, el mensaje es procesado secuencialmente por nodos para detectar la intención, extraer contexto de la base de datos y redactar la respuesta.
3. Al finalizar la generación de la respuesta, un enrutamiento condicional (conditional edge) evalúa si la consulta es sensible.
   - Si es **normal**, avanza directamente a enviar la respuesta.
   - Si es **sensible**, el flujo se dirige a un nodo de interrupción (`interrupt`) que pausa la ejecución, solicitando aprobación humana.
4. Al recibir la aprobación, se envía la respuesta y el grafo llega a su nodo **END**.

## 4. Explicación del estado y campos principales
El estado del grafo está estructurado mediante `TypedDict` (`SupportState` en `state.py`):
- `ticket_id`: Identificador único de la consulta.
- `usuario`: Nombre del usuario que consulta.
- `consulta`: El mensaje original del cliente.
- `intencion`: La categoría detectada del reclamo.
- `contexto_recuperado`: La información extraída de la base de conocimientos asociada a la intención.
- `respuesta_propuesta`: El texto preliminar elaborado por el sistema.
- `requiere_aprobacion`: Variable booleana que dicta si el caso es sensible.
- `decision_humana`: Almacena la resolución introducida por el supervisor (aprobar o modificar respuesta).
- `eventos`: Lista en la que se guarda la trazabilidad (logs) por cada paso ejecutado.

## 5. Lista de nodos y responsabilidad de cada uno
Los nodos están modularizados en `nodes.py`:
- `recibir_consulta`: Registra la llegada de una nueva solicitud y añade el evento al log.
- `clasificar_intencion`: Analiza la consulta y asigna una etiqueta categórica (ej. "reclamo").
- `recuperar_contexto`: Realiza una búsqueda en la base de datos simulada y devuelve el procedimiento a seguir de acuerdo a la etiqueta asignada.
- `generar_respuesta`: Redacta una respuesta amigable, e identifica si el lenguaje incluye términos sensibles (como "denuncia").
- `evaluar_riesgo` (Función de Enrutamiento): Verifica si `requiere_aprobacion` es verdadera para dirigir el flujo a la aprobación humana o al envío directo.
- `aprobacion_humana`: Utiliza la función `interrupt()` de LangGraph para pausar la ejecución del grafo hasta que un usuario intervenga.
- `enviar_respuesta`: Finaliza el flujo emitiendo la respuesta aprobada o editada y actualizando los eventos finales.

## 6. Explicación de checkpoints y thread_id
El proyecto usa `MemorySaver` de LangGraph para implementar **checkpoints**. Los checkpoints permiten guardar el estado del grafo en cada superstep. Esto es necesario para la pausa de `interrupt`. 
- **thread_id**: Identifica la sesión o hilo de ejecución (`ticket_001` en el código de demostración). Gracias a este ID único, el sistema puede recordar en qué estado se quedó pausado el grafo y continuar la misma ejecución cuando el humano inyecta su corrección.

## 7. Instrucciones de instalación
1. Asegúrate de tener Python 3.9 o superior.
2. Clona el repositorio.
3. Instala las dependencias ejecutando:
   ```bash
   pip install -r requirements.txt
   ```

## 8. Instrucciones de ejecución
Para ejecutar la demostración completa del sistema:
```bash
python demo.py
```

## 9. Cómo reproducir la aprobación humana (Human-in-the-Loop)
El script `demo.py` está programado para demostrar esto automáticamente:
1. El script inicializa el grafo con una consulta que contiene palabras clave ("fraude", "indecopi", "doble cobro").
2. El sistema avanza automáticamente, detectando el riesgo, y se detiene (se ve el mensaje `[ESTADO DEL CHECKPOINT]`).
3. Para reanudar (lo cual en el script se simula mandando un comando directo al sistema), se utiliza `Command(resume=...)` pasando la decisión humana (por ejemplo, corregir la respuesta).
4. El grafo retoma la ejecución desde el nodo `aprobacion_humana` con el `thread_id` original e imprime la respuesta corregida.

## 10. Capturas o resultado esperado de la demo
Al ejecutar `demo.py`, verás una salida similar en terminal:

```
========================================
 INICIANDO DEMO: AGENTE DE SOPORTE
========================================

[EJECUCIÓN NORMAL] Enviando la consulta inicial...
--- NODO: Recibir Consulta ---
Estado actualizado por nodo: recibir_consulta
--- NODO: Clasificar Intención ---
Intención detectada: reclamo
...
Respuesta generada. ¿Requiere aprobación? Sí
Estado actualizado por nodo: generar_respuesta
--- CONDICIÓN: Evaluar Riesgo ---
Caso sensible detectado. Redirigiendo a aprobación humana.
--- NODO: Aprobación Humana ---

[PAUSA] Esperando revisión humana...

[ESTADO DEL CHECKPOINT]
Próximo nodo a ejecutar: ('aprobacion_humana',)
El grafo se ha pausado exitosamente esperando intervención humana.

[HUMAN IN THE LOOP] Reanudando el grafo con la decisión del supervisor...
--- NODO: Enviar Respuesta ---
Aplicando corrección sugerida por el supervisor.

>>> RESPUESTA FINAL ENVIADA AL CLIENTE <<<
Estimado Carlos, lamentamos profundamente el inconveniente con el cobro. Hemos escalado su caso...
>>> ----------------------------------- <<<

Estado actualizado por nodo: aprobacion_humana
Estado actualizado por nodo: enviar_respuesta

========================================
 EVENTOS REGISTRADOS EN EL ESTADO FINAL
========================================
1. consulta_recibida
2. intencion:reclamo
3. contexto_recuperado
4. respuesta_propuesta
5. revision_humana
6. respuesta_enviada
```

## 11. Viaje en el Tiempo (Time Travel) con Fork
El archivo `Proyecto_integrador_m3.ipynb` y el script adicional `demo_replay_fork.py` incluyen una demostración de las capacidades avanzadas de Replay y **Fork** de LangGraph. 
Esta funcionalidad permite a un supervisor corregir errores cometidos por la IA en pasos anteriores. 

- **Escenario**: La IA clasificó la intención del cliente como "reclamo", pero el supervisor al revisar se da cuenta de que debió ser "facturacion".
- **Implementación**: Usando `graph.get_state_history()`, se busca el checkpoint exacto del pasado donde se hizo esa clasificación. Mediante `graph.update_state()` se modifica el estado (intención a "facturacion"). Al reanudar el grafo, se crea un "fork" y la ejecución sigue por la nueva rama como si la clasificación hubiera sido correcta desde ese punto.
# Proyecto-Integrador-M3
