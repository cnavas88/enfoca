> Presupuesto del change: **3 h**. Depende de `add-photo-library-core`.

## 1. Base de datos

- [ ] 1.1 Migración `0003_ai` con `users.ai_consent_granted_at`, `ai_suggestions` y `ai_daily_usage`; regenerar sqlc [0,25 h]

## 2. Backend

- [ ] 2.1 Interfaz `Tagger`, `FakeTagger` y `ClaudeTagger` con el SDK oficial, salida estructurada y prompt de sistema con los límites de privacidad; modelo desde `ANTHROPIC_MODEL` [1 h]
- [ ] 2.2 Consentimiento (`PUT /me/ai-consent`, `aiConsent`/`aiAvailable` en `/me`, borrado de pendientes al revocar) [0,25 h]
- [ ] 2.3 `POST /ai/suggestions`: comprobación de propiedad todo-o-nada, límite diario, concurrencia 4, revalidación de etiquetas y carpeta, resultado `207` por foto [0,5 h]
- [ ] 2.4 Listado, aceptar la sugerencia completa (reutilizando los servicios de `tags` y `folders`) y descartar [0,25 h]

## 3. Frontend

- [ ] 3.1 Ajustes con texto de consentimiento e interruptor; botón "Sugerir con IA" con progreso; vista de revisión con aceptar/descartar [0,5 h]

## 4. Calidad

- [ ] 4.1 Tests con `FakeTagger`: sin consentimiento `403`, foto ajena `404` sin llamar al tagger, límite diario, revalidación de etiquetas y aislamiento de sugerencias entre usuarios [0,25 h]
