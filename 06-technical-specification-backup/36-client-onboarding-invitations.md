# 06.36. Первоначальное подключение Клиента и приглашения (Z-02)

[← К техническому заданию](README.md)

Источник: [ADR-148](../project-management/06-decision-log/ADR-148-initial-client-administrator-and-invitations.md), [FR-022](../02-functional-requirements/stage-0/03-requirements/FR-022.md), [FR-026](../02-functional-requirements/stage-0/03-requirements/FR-026.md), FR-027/029/030/034.

## Границы и распределение ответственности

Двенадцать сервисов и Б3 сохраняются. Сведения контакта и локальный признак «Администратор на платформе» принадлежат Counterparty в БД Исполнителя. Инициатор авторизуется через существующее permission client_access.grant; это не role.assign в чужой организации. Tenant Lifecycle координирует первоначальную настройку/готовность по единому tenant_id и хранит в своём контуре техническую координацию первоначальной процедуры (идентификаторы, номер принятия, состояние/версия и резервирование); идентифицирующие сведения, секреты приглашений и кадровые записи в глобальную БД не выносятся. Workforce подтверждает личность, Employee/Employment и Account в соответствующей области, выполняет адресное подтверждение email и взаимодействует с существующим Keycloak, не предоставляя защищённый хозяйственный доступ до готовности. Access Management владеет RoleAssignment, единственностью ADMINISTRATOR и ClientGrant. Independent Audit фиксирует обязательные факты. Служебное письмо отправляет механизм подключения с настроенным транспортом; почтовый клиент, отдельный коммуникационный сервис или универсальный каталог настроек не вводятся. Служебные переходы проходят по HTTPS, без прямого чтения чужих БД.

## Процедура и целостность

1. Снятие признака «Клиент» не затрагивает администратора, другие приглашения и действующие связи; для действующей связи отзыв по ADR-131/132.

## Контракты и обязательные проверки до разработки

Существующие API grantClientAccess/revokeClientAccess сохраняют смысл ACTIVE/REVOKING/REVOKED и не подменяют предварительное приглашение или кадровое подтверждение.

**Состояние технических артефактов:** это утверждённая функциональная и техническая граница Z-02. прежние количественные показатели контрактов не подтверждают покрытие Z-02. Не заявляется выполнение функциональных/интеграционных испытаний. Критерии AC-22/26/27/29/30 и TEN-Z02-01–08 обязательны.

## 6.2.4.3.164–170 — Atomic Assignment & Audit ACK (проект)

Основание ADR-132 и ADR-148. В Access Management предлагается единая локальная сериализация по целевой организации для всех путей первого назначения и отмены. PREPARED/PENDING_AUDIT не дают прав. Транзакция T1 сохраняет намерение, immutable operationId, привязку к резерву и обязательный Outbox. Audit принимает event_id идемпотентно. T2 сохраняет подтверждение конкретного event_id; ACK не является назначением. T3 под той же блокировкой проверяет ACK, отсутствие запрета, отсутствие исторического назначения и действительность обязательных условий; атомарно фиксирует RoleAssignment, неизменяемый факт первого назначения, результат COMMITTED и Outbox результата. Это предлагаемая точка необратимости. Содержание событий подготовки и результата необходимо согласовать с FR-030: подготовка не должна аудироваться как завершённое назначение.

![Назначение после ACK](images/z02-assignment-audit.svg)

```mermaid
stateDiagram-v2
 [*] --> PENDING_AUDIT: prepare
 [*] --> CANCELLED_NO_EFFECT: fence before prepare
 PENDING_AUDIT --> ACK_RECORDED: durable ACK
 PENDING_AUDIT --> CANCELLED_NO_EFFECT: authoritative cancel
 ACK_RECORDED --> CANCELLED_NO_EFFECT: authoritative cancel
 ACK_RECORDED --> COMMITTED: final checks and local commit
 COMMITTED --> [*]
 CANCELLED_NO_EFFECT --> [*]
```

Отмена и T3 конкурируют по одной блокировке. При отмене первой сохраняется терминальный запрет даже если prepare не получен; поздний ACK не активирует роль. При T3 первой роль сохраняется, отмена возвращает COMMITTED. Неизвестный результат — статус наблюдателя, не основание для перехода. Аудит отмены/отказа обязателен; безопасный запрет действует сразу, подтверждение завершения отмены учитывает применимую политику ACK. Отказ по утраченным условиям требует долговечного результата без эффекта, а не удаления операции.

### Незакрытая межсервисная гонка

Локальная сериализация решает гонку fence/commit, но не доказывает актуальность SIGNED, Account/Employment и иных удалённых условий в момент T3. Не считать сетевую проверку непосредственно перед T3 атомарной. Необходимо согласовать семантику авторитетных permit/резервов и отзывов с владельцами условий; при неопределённости не активировать. FR-026 повторно проверяется отдельно перед ACTIVE Grant. Не добавлять новый сервис или общий ACID. Восстановление из старой копии требует сверки истории назначения и запретов с независимым аудитом и другими владельцами; неполный аудит не доказывает отсутствие эффекта.

### Проверки (проект, не выполнены)

| Сценарий | Ожидание |
|---|---|
| ACK задержан | Нет активной роли |
| Отмена до prepare | Долговечный запрет |
| Отмена после ACK до T3 | Нет назначения |
| T3 раньше отмены | COMMITTED, роль сохраняется |
| Повтор ACK или prepare | Нет второго эффекта |
| ACK чужого event_id | Отказ |
| Утрата Employment/основания | Не активировать при неподтверждённых условиях |
| Потеря ответа T3 | Сверка operationId |
| Восстановление старой БД | Lockdown до сверки |

## 6.2.4.3.179–186 — Workforce Integration

[Проект в спецификации Workforce](14-workforce-identity-link-service.md), [SVG](images/z02-workforce-integration.svg). Сохранены Person, Employee, Employment, User, AccountReference, ExternalIdentityLink и Keycloak. Не связывать по email автоматически; ACTIVE/BLOCKED занимают единственную текущую Account по FR-009, FR-014 ограничивает действующую системную принадлежность. Не создавать вторую Account при неизвестном результате Keycloak; сверять устойчивую операцию. Подтверждённый результат Workforce не является ролью или безотзывным permit. Открыты глобальная уникальность в Б3, сопоставление идентичности, обязательные кадровые поля, идемпотентность Keycloak и отзыв основания перед назначением. Отмена не уничтожает независимые права. Тесты не выполнены.

Прогресс: 8/12 (66,7%) блоков с предварительной детализацией. Остались Tenant Readiness, OpenAPI/DDL Synchronization, Integration/Recovery Tests, Final Architecture Audit. Z-02 открыт; машинные контракты не изменены.


## 6.2.4.3.187–194 — Tenant Readiness & Client Access Activation

[Проект в Tenant Lifecycle](13-tenant-lifecycle-service.md), [SVG](https://github.com/RomanVBoytsun/B2BPlatform/blob/cfc9fa0c108690ed467a83a818a7180da180c7f6/03-architecture/images/z02-tenant-readiness.svg). Разделены setup READY, Tenant ACTIVE, текущая готовность и Grant ACTIVE. Все обязательные Б3 размещения, Workforce и первоначальное назначение с ACK проверяются до setup READY; FR-026 после отдельного ACK требует повторной проверки всех оснований. Обнаружен риск циклического ожидания первого CLIENT (Tenant ACTIVE / первый Grant ACTIVE); точный порядок требует согласования, PENDING_AUDIT не даёт доступа. Открыты контракт текущей готовности и межсервисная сериализация утраты основания. 14 проектных сценариев, не выполнены.

Прогресс: 9/12 (75%) блоков предварительно описаны. Остались OpenAPI/DDL Synchronization, Integration/Recovery Tests, Final Architecture Audit. Z-02 открыт; машинные контракты не изменены.


## 6.2.4.3.195–202 — OpenAPI / DDL Synchronization (проект)

![Синхронизация](images/z02-contract-synchronization.svg)

| Контур | Действующий контракт | Проект / пробел |
|---|---|---|
| Counterparty | updateLocalCounterparty, ContactPersonInput без ID | [OpenAPI proposal](openapi/counterparty-z02-proposal.yaml), [candidate SQL](sql/counterparty-z02-candidate-proposal.sql); PATCH schema пока не подключена, миграция клиентов открыта |
| Tenant Lifecycle | createOrGetTenant, markTenantReady | [coordination SQL](sql/z02-coordination-proposal.sql); внутренние команды и текущая готовность не синхронизированы |
| Workforce | createOrLinkAccount, getAccountOperation, getAccountState | Подготовка кандидата, адресное приглашение, проверка email и глобальная уникальность требуют контракта |
| Access Management | assignUserRole, grantClientAccess, acquireOperationPermit | [assignment SQL](sql/z02-initial-assignment-proposal.sql); специальная команда bootstrap/cancel и межсервисные основания открыты |
| Independent Audit | ADR-132 / FR-030 | Схемы подготовки, результата и отмены требуют сверки; не публиковать секреты |
| Events | существующий каталог | Не вводить новые нормативные события до согласования payload, владельца, версии и подписчиков |

OpenAPI proposal содержит отдельный PUT выбора кандидата и неподключённый компонент ContactPersonUpdateInput. Это не полная замена базового API; статус 409 при необходимости отмены, 503 при недоступности проверки. Формат ETag, совместимость старых клиентов, чтение выбора и стандартные error DTO требуют согласования. Не выдавать роль или приглашение через PUT.

SQL proposal Access Management моделирует локальный guard, операцию с терминальным запретом до prepare, уникальность незавершённого/завершённого назначения и исторический факт с локальным FK RoleAssignment. Не доказывает соответствие организации/типа роли, неизменяемость факта, идентичность ACK, полноту истории, права, outbox или удалённые условия; требует транзакционного протокола, backfill и DR. Существующий PENDING_AUDIT RoleAssignment необходимо согласовать с отдельной операцией, не создавать две независимые точки назначения. Не исполнять как миграцию.

### Проверки для следующего прохода

Z02-CTR-01 OpenAPI validation/ref resolution; 02 old/new PATCH compatibility; 03 same-card FK and duplicate IDs; 04 cancellation before prepare; 05 concurrent assignment; 06 ACK binding; 07 terminal fact immutability; 08 role/organization consistency; 09 no secrets in events; 10 migration/backfill and DR. Не выполнены.

Прогресс: 10/12 (83,3%) блоков имеют предварительную детализацию, включая частичную синхронизацию машинных контрактов. Полная синхронизация не достигнута. Остаются Integration/Recovery Tests и Final Architecture Audit. Базовые OpenAPI, DDL, ADR не изменены. Проекты не валидированы и не исполнены; SVG визуально не проверен. Z-02 открыт.


## 6.2.4.3.203–210 — Integration, Concurrency & Disaster Recovery Tests

[Проект плана испытаний](z02-integration-recovery-test-plan.md), [SVG](images/z02-integration-recovery.svg). 24 дополнительных сценария с трассировкой TEN-Z02-01–08, детерминированными барьерами конкурентных транзакций, авторитетными критериями результата и восстановлением по ADR-138. Не заменяют AC-22/26/27/29/30. Все NOT RUN; отдельные критерии заблокированы нерешёнными контрактами. Прежняя валидация базовых DDL/OpenAPI в 06.34 не покрывает новые проекты. CI и стенд не созданы, SVG визуально не проверен.

Прогресс: 11/12 (91,7%) блоков предварительно описаны; остаётся Final Architecture Audit. Это не показатель прохождения тестов или готовности реализации. Z-02 открыт.


## 6.2.4.3.211–218 — Final Architecture Audit & Design Freeze Assessment

[Итоговый предварительный аудит](z02-final-architecture-audit.md), [SVG](https://github.com/RomanVBoytsun/B2BPlatform/blob/cfc9fa0c108690ed467a83a818a7180da180c7f6/03-architecture/images/z02-freeze-gates.svg). Сверены положения ADR-148, ADR-131/132, FR-021/026 и индекс 12 проектных блоков. B01–B08 — открытые проектные/контрактные решения, B09 — барьер верификации. ADR-131 регулирует действующий ClientGrant и не является готовым протоколом первоначального назначения. FR-021 допускает подготовку по решению Исполнителя и достоверному факту заключения, но не предоставляет доступ. ACK подтверждает приём события, не окончательный commit роли.

Прогресс: 12/12 (100%) предварительной детализации по рабочей шкале. Design Freeze NOT READY, техническое закрытие Z-02 не заявляется. Следующий проход — разрешение B01–B08 и синхронизация контрактов, затем B09. Полнота переноса всей истории чатов не доказана; тесты и визуальная проверка не выполнены. Раздел 01, принятые ADR и базовые машинные контракты не изменены.


## 6.2.4.3.219–225 — Z02-B01 Eligibility Serialization

[Проект решения B01](z02-b01-eligibility-serialization.md), [SVG](images/z02-b01-eligibility.svg). Предлагается durable hold у Workforce, немедленное закрытие допуска и cancel-or-resolve у владельца назначения. Критическое ограничение: commit роли может победить после закрытия допуска, но до авторитетной отмены; использование роли запрещено, исторический факт может сохраниться. Требуется согласовать допустимость такой семантики и момент прекращения Employment/Account; внешние изменения Keycloak отдельно. Принятие приглашения — отдельный эффект Tenant Lifecycle. Не считать ADR-131 готовым permit для bootstrap. B01 OPEN, проект подготовлен, тесты NOT RUN. Закрыто 0/9; подготовлен проект решения 1/8 проектных блокеров. ADR и базовые контракты неизменны.


## 6.2.4.3.233–239 — Z02-B03 Tenant Activation Ordering
B02 approach agreement recorded 24.12.2026. [B03 proposal](z02-b03-tenant-activation.md), [SVG](images/z02-b03-tenant-activation.svg). First CLIENT: CREATING + READY → Grant ACTIVE → Tenant ACTIVE; no protected access before both. Temporary nonusable grant is customer-agreed; abandonment and concurrent loss remain open. B03 OPEN, tests NOT RUN. Proposals 3/8 (37.5%), approaches agreed 2/8 (25%), technical closure 0/9. ADR and normative machine contracts unchanged.

## 6.2.4.3.247–253 — Z02-B05 Audit & Bootstrap History
B04 approach agreed 24.12.2026. [B05 proposal](z02-b05-audit-bootstrap-history.md), [SVG](images/z02-b05-audit-bootstrap.svg). Separate preparation ACK and final outcome, atomic historical fact, fail-closed backfill/restore. Proposals 5/8 (62.5%), agreed approaches 4/8 (50%), technical closure 0/9. B05 OPEN; tests NOT RUN; normative contracts unchanged.

## 6.2.4.3.254–260 — Z02-B06 Recovery Consistency
B05 approach agreed 24.12.2026. [B06 proposal](z02-b06-recovery-consistency.md), [SVG](images/z02-b06-recovery-consistency.svg). Preserve evidence, isolate restore, reconcile all owners, proposed recovery generation and controlled resume. Irrecoverable ambiguity remains fail-closed. Proposals 6/8 (75%), agreed approaches 5/8 (62.5%), technical closure 0/9. B06 OPEN; tests NOT RUN; normative contracts unchanged.

## 6.2.4.3.268–274 — Z02-B08 Machine Contracts
B07 approach agreed 24.12.2026. [B08 inventory and machine-readable slices](z02-b08-machine-contracts.md), [SVG](images/z02-b08-machine-contracts.svg). Proposals 8/8 (100%), agreed approaches 7/8 (87.5%), technical closure 0/9. B08 OPEN; partial schemas and isolated SQL not validated; baseline contracts unchanged. B09 next; freeze NOT READY.

## 6.2.4.3.275 — Z02-B09 Verification Evidence & Design Freeze Readiness
[Evidence and freeze gate](z02-b09-verification-evidence.md). Baseline CI failure confirmed; proposal YAML 409 description fixed in 6f228a5, retest pending. Baseline/proposal inventory separation proposed; DDL execution skipped. Proposals 8/8, approaches agreed 7/8, technical closure 0/9. Freeze NOT READY. Next: 6.2.4.3.276.

## 6.2.4.3.276 — Z02-B09 CI Contract Inventory Separation & Remediation
B08 approach and B09 verification model agreed by customer 24.12.2026. [Explicit inventory](contract-inventory.json): 70 baseline and 7 proposal files. Commits 48037da and 09344d0 classify and separately statically validate proposals while retaining baseline checks. Prior run 51591262527 failed; new CI result not yet confirmed. Proposal SQL execution and semantic tests remain open. Scope matches existing top-level globs; .psql bundle outside scope. Approaches 8/8 (100%), technical closure 0/9. Freeze NOT READY.

```mermaid
flowchart TD
 A[Explicit inventory] --> B[70 baseline files]
 A --> C[7 proposal files]
 A --> X[Unclassified or missing: FAIL]
 B --> D[Strict baseline validation]
 C --> E[Proposal static validation]
 D --> F[Required CI gate]
 E --> F
 F --> G[Baseline PostgreSQL execution]
```
Next: 6.2.4.3.277 — CI evidence and isolated proposal SQL execution.

**Актуализация AP-01:** для ClientGrant действует EA-01–EA-14 в service-architecture.md; прежние предложения holds и текущего SIGNED заменены. Первоначальное назначение B01 сохраняет собственные правила. Технические контракты и испытания остаются открытыми.

