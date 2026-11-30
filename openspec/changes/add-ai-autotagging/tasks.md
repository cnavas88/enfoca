> Presupuesto del change: **2,5 h**. Depende de `add-photo-library-core`.

## 1. Base de datos

- [ ] 1.1 Migración `0003_ai` con `users.ai_consent_granted_at` y `ai_daily_usage`; regenerar sqlc [0,25 h]

## 2. Backend

- [ ] 2.1 Interfaz `Tagger`, `FakeTagger` y `ClaudeTagger` con el SDK oficial, salida estructurada y prompt de sistema con los límites de privacidad; modelo desde `ANTHROPIC_MODEL` [1 h]
- [ ] 2.2 Consentimiento (`PUT /me/ai-consent`, `aiConsent`/`aiAvailable` en `/me`) [0,25 h]
- [ ] 2.3 `POST /ai/suggestions`: comprobación de propiedad todo-o-nada, límite diario, concurrencia 4, revalidación de etiquetas y carpeta, resultado `207` por foto [0,5 h]

## 3. Frontend

- [ ] 3.1 Ajustes con texto de consentimiento e interruptor; botón "Sugerir con IA" con progreso; vista de revisión donde aceptar llama a crear carpeta, mover y etiquetar, y descartar quita la sugerencia de la vista [0,5 h]

Con TDD, los tests de cada tarea se escriben dentro de ella con `FakeTagger` (nunca contra la API real) y cada endpoint nuevo se añade a la suite de aislamiento A/B en su propia tarea.
