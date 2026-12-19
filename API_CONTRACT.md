# Frontend'in beklediği REST API (varsayım – backend ile eşleştirilmeli)

JSON alanları camelCase. Auth: `Authorization: Bearer <JWT>`. Hata: `{ "message": "..." }`.
user = `{ userId, username, email, roles[], organizationId }`

| Metot | Yol | Gövde / parametre |
|---|---|---|
| POST | /api/auth/login, /api/auth/register | {username, password, email?} → {token, user} |
| GET | /api/places | name, city, tag, builtFrom, builtTo, abandonedFrom, abandonedTo, severity, legalCategory, projectStatus, lat, lng, radiusKm |
| GET | /api/places/{id} | yer + history, legal, hazards, assessments, media, explorations, projects |
| POST | /api/places | name, country, city, district, latitude, longitude, constructionYear, abandonmentYear, tags (virgüllü metin), description |
| PATCH | /api/places/{id}/deactivate | T10 |
| POST | /api/places/{id}/hazards | hazardType, severity, description |
| POST | /api/places/{id}/history | eventTitle, eventDate, details, sourceType, sourceTitle, publisher, sourceUrl |
| POST | /api/places/{id}/legal-statuses | legalCategory, authority, validFrom, validUntil + source alanları |
| POST | /api/places/{id}/assessments | assessmentDate, structuralCondition, damageLevel, notes |
| POST | /api/places/{id}/media | mediaType, fileUrl, captureDate, caption |
| POST | /api/places/{id}/explorations | explorationDate, purpose, participants (virgüllü kullanıcı adları), notes |
| GET | /api/hazards | status |
| PATCH | /api/hazards/{id}/review | reportStatus |
| GET, POST | /api/restoration-projects | GET: activities dahil |
| PATCH | /api/restoration-projects/{id} | projectStatus, endDate |
| POST | /api/restoration-projects/{id}/activities | activityDate, activityType, description |
| GET | /api/reports/summary | {totals, byCity, byLegal, bySeverity, byProjectStatus, summary[]} (şekil: src/api/mock.js → stats) |
| GET | /api/tags, /api/users, /api/organizations | |
| PUT | /api/users/{id}/roles | {roles[]} |
| GET | /api/admin/query-log | [{executedAt, sqlQuery}] |

Boş bırakılan opsiyonel alanlar "" gelebilir; backend null saymalı.
