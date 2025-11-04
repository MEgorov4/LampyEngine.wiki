# 📘 LampyEngine Module Specification v1.5
### Универсальные требования к архитектуре, API и взаимодействию модулей

---

## 1. Общие положения
1.1. Модуль — изолированный компонент движка, реализующий конкретный функциональный домен (Render, Audio, Resource, ECS, Physics, UI и т.д.).  
1.2. Каждый модуль обязан реализовывать интерфейс `IModule` и методы:
```cpp
void startup() override;
void shutdown() override;
```
1.3. Модули функционируют в рамках двух уровней локаторов:
- **CoreLocator** — ядро движка (Log, Assert, Profiler, Filesystem, JobSystem, EventBus);  
- **ContextLocator** — runtime (Editor, Game, ECS, Render, Physics и др.).  
1.4. Модуль доступен через:
```cpp
auto& render = Core::Get<RenderModule>();
auto& ecs    = Context::Get<ECSModule>();
```

---

## 2. Взаимодействие между модулями
2.1. Взаимодействие между модулями допускается только через:
- глобальные локаторы (`GCM`, `GCXM`);  
- шину событий (`GCEB`).  

2.2. Разрешённые способы связи:

| Способ | Макрос | Назначение |
|:-------|:--------|:-----------|
| Через ядро | `GCM(Type)` | доступ к core-модулю |
| Через контекст | `GCXM(Type)` | доступ к runtime-модулю |
| Через события | `GCEB()` | глобальная шина событий |

2.3. События используются для слабосвязанного обмена между подсистемами.  
2.4. Прямой доступ разрешён только к интерфейсам и публичным API-классам других модулей.

---

## 3. Принцип зависимости только от интерфейсов и публичного API
3.1. Каждый модуль может зависеть только от **интерфейсов** или **доменных (главных)** классов других модулей.  
3.2. Разрешены зависимости вида:  
`IShader`, `ITexture`, `IAudioSource`, `IPhysicsWorld`, `IScriptRuntime`,  
а также головные классы `RenderModule`, `AudioModule`, `ECSModule` и др.  
3.3. Запрещено подключение внутренних реализаций:
```cpp
// ❌ запрещено
#include "OpenGL/OpenGLShader.h"
#include "Bullet/BulletRigidBody.h"
```
3.4. Разрешено:
```cpp
// ✅ допустимо
#include <RenderModule/IShader.h>
#include <PhysicsModule/IPhysicsWorld.h>
```
3.5. Реализации backend-ов (`OpenGL*`, `Bullet*`, `OpenAL*`) должны быть строго приватными внутри модуля и не экспортироваться наружу.  
3.6. Каждый модуль обязан предоставлять единый заголовок **публичного API** —  
`<ModuleName>/ModuleAPI.h`,  
в котором агрегируются все публичные типы и интерфейсы:
```cpp
#pragma once
#include "RenderModule.h"
#include "IShader.h"
#include "ITexture.h"
```
Подключение модуля извне допускается **только** через этот файл:
```cpp
#include <RenderModule/ModuleAPI.h>
```

---

## 4. Обязательный файл событий
4.1. Каждый модуль, использующий шину событий `GCEB`, обязан содержать файл `Event.h`:
```
Modules/ModuleName/Event.h
```
4.2. Он содержит только объявления структур событий, в связанных пространствах имён.  
Пример:
```cpp
#pragma once
#include <EngineMinimal.h>

namespace Events::ECS
{
    struct SimulationStart {};
    struct SimulationStop {};
}

namespace Events::UI
{
    struct WindowResized { int width, height; };
}
```
4.3. Подписка выполняется через `ModuleEventBinder`, публикация — через `GCEB().publish()`.

---

## 5. Обязательные заголовки
5.1. Каждый модуль обязан включать:
```cpp
#pragma once
#include <EngineMinimal.h>
```
5.2. Заголовок `EngineMinimal.h` объединяет:
- Core, Context, CoreLocator, ContextLocator, IModule, ModuleEventBinder;  
- Foundation: Assert, Log, Event, Profiler, Math, Time, JobSystem, Filesystem;  
- базовый runtime-интерфейс.

---

## 6. Инициализация и завершение
6.1. Core-модули регистрируются через `Core::Register()`.  
6.2. Runtime-модули — через `ContextLocator::registerMajor()` и `registerMinor()`.  
6.3. Последовательность запуска:
```cpp
Core::StartupAll();
context.startupMinor();
context.startupMajor();
```
6.4. Последовательность завершения:
```cpp
context.shutdownAll();
Core::ShutdownAll();
```
6.5. Порядок определяется приоритетом: меньшее значение — раньше запуск, большее — раньше остановка.

---

## 7. Архитектурные ограничения
7.1. Модуль должен быть изолируемым и тестируемым отдельно.  
7.2. Глобальные состояния запрещены — допускается только использование локаторов.  
7.3. Управление ресурсами выполняется через RAII (`unique_ptr`, `shared_ptr`).  
7.4. Исключения в runtime-коде запрещены — используются `LT_ASSERT`, `LT_ASSERT_MSG`, `LT_ENSURE`, `FResult`.

---

## 8. Пример минимального модуля
```cpp
#pragma once
#include <EngineMinimal.h>

namespace ExampleModule
{
class ExampleModule final : public IModule
{
public:
    void startup() override;
    void shutdown() override;

private:
    ModuleEventBinder m_binder;
};
}
```
```cpp
#include "ExampleModule.h"
#include "Event.h"

void ExampleModule::startup()
{
    LT_LOGI("Example", "Startup");
    LT_ASSERT_MSG(true, "ExampleModule startup check");
    m_binder.bind<Events::Example::Ping>([](const auto&) {
        LT_LOGI("Example", "Ping received");
    });
}

void ExampleModule::shutdown()
{
    LT_LOGI("Example", "Shutdown");
    m_binder.clear();
}
```
```cpp
// Event.h
#pragma once
#include <EngineMinimal.h>

namespace Events::Example
{
    struct Ping {};
}
```

---

## 9. Логирование и профайлинг
9.1. Все модули обязаны использовать централизованное логирование через макросы:  
`LT_LOGI(category, message)` — информационные сообщения,  
`LT_LOGW(category, message)` — предупреждения,  
`LT_LOGE(category, message)` — ошибки.  

9.2. Модули **обязаны логировать** основные жизненные пути:
- `startup()` и `shutdown()`;  
- загрузку и выгрузку ресурсов;  
- инициализацию подсистем;  
- критические изменения состояния (инициализация контекстов, создание миров, открытие файлов, подключение устройств).

9.3. Все тяжёлые функции (загрузка ассетов, выполнение крупных ECS-систем, пересчёт физики, компиляция шейдеров, обработка звука и т.п.)  
обязаны быть профилированы через:
- `ZoneScoped` — CPU-профайлинг;  
- `TracyGpuZone` — GPU-профайлинг;  
- `TracyPlot` — ключевые метрики (frame time, entity count и т.д.).

9.4. Вложенные зоны профилирования должны использовать именованные области:
```cpp
void AssetManager::importAll()
{
    ZoneScopedN("AssetManager::importAll");
    LT_LOGI("AssetManager", "Starting import process");

    for (auto& file : files)
    {
        ZoneScopedN("ImportSingleAsset");
        importFile(file);
    }
}
```
