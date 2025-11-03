<html>
<body>
<!--StartFragment--><h2 data-start="390" data-end="411">1. Общие положения</h2>
<p data-start="412" data-end="571">1.1. <strong data-start="417" data-end="427">Модуль</strong> — изолированный компонент движка, реализующий конкретный функциональный домен<br data-start="505" data-end="508">
(например, Render, Audio, Resource, ECS, Physics, UI и т.д.).</p>
<p data-start="573" data-end="642">1.2. Каждый модуль обязан реализовывать интерфейс <code data-start="623" data-end="632">IModule</code> и методы:</p>
<pre class="overflow-visible!" data-start="643" data-end="704"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-cpp"><span><span><span class="hljs-function"><span class="hljs-type">void</span></span></span><span> </span><span><span class="hljs-title">startup</span></span><span><span class="hljs-params">()</span></span><span> </span><span><span class="hljs-keyword">override</span></span><span>;
</span><span><span class="hljs-function"><span class="hljs-type">void</span></span></span><span> </span><span><span class="hljs-title">shutdown</span></span><span><span class="hljs-params">()</span></span><span> </span><span><span class="hljs-keyword">override</span></span><span>;
</span></span></code></div></div></pre>
<p data-start="706" data-end="764">1.3. Модули функционируют в рамках двух уровней локаторов:</p>
<ul data-start="765" data-end="937">
<li data-start="765" data-end="854">
<p data-start="767" data-end="854"><strong data-start="767" data-end="782">CoreLocator</strong> — ядро движка (Log, Assert, Profiler, Filesystem, JobSystem, EventBus);</p>
</li>
<li data-start="855" data-end="937">
<p data-start="857" data-end="937"><strong data-start="857" data-end="875">ContextLocator</strong> — runtime-уровень (Editor, Game, ECS, Render, Physics и др.).</p>
</li>
</ul>
<p data-start="939" data-end="990">1.4. Доступ к модулю осуществляется через локаторы:</p>
<pre class="overflow-visible!" data-start="991" data-end="1085"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-cpp"><span><span><span class="hljs-keyword">auto</span></span><span>&amp; render = Core::</span><span><span class="hljs-built_in">Get</span></span><span>&lt;RenderModule&gt;();
</span><span><span class="hljs-keyword">auto</span></span><span>&amp; ecs    = Context::</span><span><span class="hljs-built_in">Get</span></span><span>&lt;ECSModule&gt;();
</span></span></code></div></div></pre>
<hr data-start="1087" data-end="1090">
<h2 data-start="1092" data-end="1127">2. Взаимодействие между модулями</h2>
<p data-start="1129" data-end="1198">2.1. Прямое взаимодействие между модулями разрешено <strong data-start="1181" data-end="1198">только через:</strong></p>
<ul data-start="1199" data-end="1284">
<li data-start="1199" data-end="1237">
<p data-start="1201" data-end="1237">глобальные локаторы (<code data-start="1222" data-end="1227">GCM</code>, <code data-start="1229" data-end="1235">GCXM</code>);</p>
</li>
<li data-start="1238" data-end="1284">
<p data-start="1240" data-end="1284">систему событий на базе <code data-start="1264" data-end="1283">ModuleEventBinder</code>.</p>
</li>
</ul>
<p data-start="1286" data-end="1317">2.2. Разрешённые способы связи:</p>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="group _tableWrapper_1rjym_13 flex w-fit flex-col-reverse">
Способ | Макрос | Назначение
-- | -- | --
Через ядро | GCM(T) | доступ к core-модулю
Через контекст | GCXM(T) | доступ к runtime-модулю
Через события | ModuleEventBinder | безопасные подписки на события

</div></div>
<p data-start="1659" data-end="1853">2.3. События являются <strong data-start="1681" data-end="1727">основным механизмом слабосвязанного обмена</strong> между подсистемами.<br data-start="1747" data-end="1750">
Каждый модуль публикует события через <code data-start="1788" data-end="1806">GCEB().publish()</code> и <strong data-start="1809" data-end="1852">подписывается через <code data-start="1831" data-end="1850">ModuleEventBinder</code></strong>.</p>
<p data-start="1855" data-end="1943">2.4. Прямой доступ разрешён только к интерфейсам и публичным API-классам других модулей.</p>
<hr data-start="1945" data-end="1948">
<h2 data-start="1950" data-end="2014">3. Принцип зависимости только от интерфейсов и публичного API</h2>
<p data-start="2016" data-end="2103">3.1. Модуль может зависеть только от интерфейсов или доменных классов других модулей.</p>
<p data-start="2105" data-end="2132">3.2. Разрешены зависимости:</p>
<pre class="overflow-visible!" data-start="2133" data-end="2248"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>IShader, ITexture, IAudioSource, IPhysicsWorld, IScriptRuntime,
RenderModule, AudioModule, ECSModule, и др.
</span></span></code></div></div></pre>
<p data-start="2250" data-end="2310">3.3. Запрещено подключение внутренних реализаций backend-ов:</p>
<pre class="overflow-visible!" data-start="2311" data-end="2403"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-cpp"><span><span><span class="hljs-comment">// запрещено</span></span><span>
</span><span><span class="hljs-meta">#<span class="hljs-keyword">include</span></span></span><span> </span><span><span class="hljs-string">"OpenGL/OpenGLShader.h"</span></span><span>
</span><span><span class="hljs-meta">#<span class="hljs-keyword">include</span></span></span><span> </span><span><span class="hljs-string">"Bullet/BulletRigidBody.h"</span></span><span>
</span></span></code></div></div></pre>
<p data-start="2405" data-end="2420">3.4. Разрешено:</p>
<pre class="overflow-visible!" data-start="2421" data-end="2506"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-cpp"><span><span><span class="hljs-meta">#<span class="hljs-keyword">include</span></span></span><span> </span><span><span class="hljs-string">&lt;RenderModule/IShader.h&gt;</span></span><span>
</span><span><span class="hljs-meta">#<span class="hljs-keyword">include</span></span></span><span> </span><span><span class="hljs-string">&lt;PhysicsModule/IPhysicsWorld.h&gt;</span></span><span>
</span></span></code></div></div></pre>
<p data-start="2508" data-end="2617">3.5. Все реализации backend-ов (OpenGL*, Bullet*, OpenAL*) должны быть <strong data-start="2579" data-end="2600">строго приватными</strong> внутри модуля.</p>
<p data-start="2619" data-end="2691">3.6. Каждый модуль обязан предоставлять единый заголовок публичного API:</p>
<pre class="overflow-visible!" data-start="2692" data-end="2724"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="language-xml"><span class="hljs-tag">&lt;<span class="hljs-name">ModuleName</span></span></span></span><span>&gt;/ModuleAPI.h
</span></span></code></div></div></pre>
<p data-start="2725" data-end="2750">с агрегированными типами:</p>
<pre class="overflow-visible!" data-start="2751" data-end="2843"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-cpp"><span><span><span class="hljs-meta">#<span class="hljs-keyword">pragma</span></span></span><span> once
</span><span><span class="hljs-meta">#<span class="hljs-keyword">include</span></span></span><span> </span><span><span class="hljs-string">"RenderModule.h"</span></span><span>
</span><span><span class="hljs-meta">#<span class="hljs-keyword">include</span></span></span><span> </span><span><span class="hljs-string">"IShader.h"</span></span><span>
</span><span><span class="hljs-meta">#<span class="hljs-keyword">include</span></span></span><span> </span><span><span class="hljs-string">"ITexture.h"</span></span><span>
</span></span></code></div></div></pre>
<p data-start="2845" data-end="2914">3.7. Подключение модуля извне допускается <strong data-start="2887" data-end="2897">только</strong> через этот файл:</p>
<pre class="overflow-visible!" data-start="2915" data-end="2961"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-cpp"><span><span><span class="hljs-meta">#<span class="hljs-keyword">include</span></span></span><span> </span><span><span class="hljs-string">&lt;RenderModule/ModuleAPI.h&gt;</span></span><span>
</span></span></code></div></div></pre>
<hr data-start="2963" data-end="2966">
<h2 data-start="2968" data-end="3003">4. События и <code data-start="2984" data-end="3003">ModuleEventBinder</code></h2>
<h3 data-start="3005" data-end="3031">4.1. Основные принципы</h3>
<p data-start="3033" data-end="3204"><code data-start="3033" data-end="3052">ModuleEventBinder</code> — стандартный способ работы с событиями в LampyEngine.<br data-start="3107" data-end="3110">
Он инкапсулирует подписки на глобальную шину (<code data-start="3156" data-end="3162">GCEB</code>) и гарантирует их автоматическую очистку.</p>
<p data-start="3206" data-end="3303">Использование <code data-start="3220" data-end="3239">ModuleEventBinder</code> <strong data-start="3240" data-end="3259">предпочтительно</strong> и должно применяться во всех новых модулях.</p>
<hr data-start="3305" data-end="3308">
<h3 data-start="3310" data-end="3344">4.2. Обязательный файл событий</h3>
<p data-start="3346" data-end="3407">Каждый модуль, работающий с событиями, обязан содержать файл:</p>
<pre class="overflow-visible!" data-start="3408" data-end="3442"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-type">Modules</span></span><span><span class="hljs-regexp">/ModuleName/</span></span><span><span class="hljs-type">Event</span></span><span>.h
</span></span></code></div></div></pre>
<p data-start="3444" data-end="3487">В нём объявляются только структуры событий:</p>
<pre class="overflow-visible!" data-start="3488" data-end="3701"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-cpp"><span><span><span class="hljs-meta">#<span class="hljs-keyword">pragma</span></span></span><span> once
</span><span><span class="hljs-meta">#<span class="hljs-keyword">include</span></span></span><span> </span><span><span class="hljs-string">&lt;EngineMinimal.h&gt;</span></span><span>

</span><span><span class="hljs-keyword">namespace</span></span><span> Events::ECS
{
    </span><span><span class="hljs-keyword">struct</span></span><span> </span><span><span class="hljs-title class_">SimulationStart</span></span><span> {};
    </span><span><span class="hljs-keyword">struct</span></span><span> </span><span><span class="hljs-title class_">SimulationStop</span></span><span> {};
}

</span><span><span class="hljs-keyword">namespace</span></span><span> Events::UI
{
    </span><span><span class="hljs-keyword">struct</span></span><span> </span><span><span class="hljs-title class_">WindowResized</span></span><span> { </span><span><span class="hljs-type">int</span></span><span> width, height; };
}
</span></span></code></div></div></pre>
<hr data-start="3703" data-end="3706">
<h3 data-start="3708" data-end="3751">4.3. Подписка через <code data-start="3732" data-end="3751">ModuleEventBinder</code></h3>
<p data-start="3753" data-end="3760">Пример:</p>
<pre class="overflow-visible!" data-start="3761" data-end="3851"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-cpp"><span><span>m_binder.</span><span><span class="hljs-built_in">bind</span></span><span>&lt;Events::UI::WindowResized&gt;(</span><span><span class="hljs-keyword">this</span></span><span>, &amp;WindowModule::onWindowResized);
</span></span></code></div></div></pre>
<p data-start="3853" data-end="3865">или лямбдой:</p>
<pre class="overflow-visible!" data-start="3866" data-end="3984"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-cpp"><span><span>m_binder.</span><span><span class="hljs-built_in">bind</span></span><span>&lt;Events::ECS::SimulationStart&gt;([](</span><span><span class="hljs-type">const</span></span><span> </span><span><span class="hljs-keyword">auto</span></span><span>&amp;) {
    </span><span><span class="hljs-built_in">LT_LOGI</span></span><span>(</span><span><span class="hljs-string">"ECS"</span></span><span>, </span><span><span class="hljs-string">"Simulation started"</span></span><span>);
});
</span></span></code></div></div></pre>
<p data-start="3986" data-end="4007">Одноразовая подписка:</p>
<pre class="overflow-visible!" data-start="4008" data-end="4137"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-cpp"><span><span>m_binder.</span><span><span class="hljs-built_in">bindOnce</span></span><span>&lt;Events::Audio::DeviceConnected&gt;([](</span><span><span class="hljs-type">const</span></span><span> </span><span><span class="hljs-keyword">auto</span></span><span>&amp;) {
    </span><span><span class="hljs-built_in">LT_LOGI</span></span><span>(</span><span><span class="hljs-string">"Audio"</span></span><span>, </span><span><span class="hljs-string">"Device connected once"</span></span><span>);
});
</span></span></code></div></div></pre>
<hr data-start="4139" data-end="4142">
<h3 data-start="4144" data-end="4171">4.4. Публикация событий</h3>
<pre class="overflow-visible!" data-start="4172" data-end="4230"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-cpp"><span><span><span class="hljs-built_in">GCEB</span></span><span>().</span><span><span class="hljs-built_in">publish</span></span><span>(Events::ECS::SimulationStart{});
</span></span></code></div></div></pre>
<hr data-start="4232" data-end="4235">
<h3 data-start="4237" data-end="4253">4.5. Очистка</h3>
<p data-start="4254" data-end="4357">Подписки автоматически уничтожаются при уничтожении <code data-start="4306" data-end="4325">ModuleEventBinder</code>.<br data-start="4326" data-end="4329">
Дополнительно можно вызвать:</p>
<pre class="overflow-visible!" data-start="4358" data-end="4386"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-cpp"><span><span>m_binder.</span><span><span class="hljs-built_in">clear</span></span><span>();
</span></span></code></div></div></pre>
<hr data-start="4388" data-end="4391">
<h3 data-start="4393" data-end="4414">4.6. Рекомендации</h3>
<ul data-start="4416" data-end="4737">
<li data-start="4416" data-end="4464">
<p data-start="4418" data-end="4464">Хранить <code data-start="4426" data-end="4445">ModuleEventBinder</code> как член модуля.</p>
</li>
<li data-start="4465" data-end="4579">
<p data-start="4467" data-end="4579">Использовать <strong data-start="4480" data-end="4490">только</strong> <code data-start="4491" data-end="4510">ModuleEventBinder</code> для подписки; прямое использование <code data-start="4546" data-end="4566">GCEB().subscribe()</code> запрещено.</p>
</li>
<li data-start="4580" data-end="4651">
<p data-start="4582" data-end="4651">Допускается несколько биндеров в одном модуле для разных подсистем.</p>
</li>
<li data-start="4652" data-end="4737">
<p data-start="4654" data-end="4737">RAII-модель обеспечивает безопасную очистку при перезагрузке или завершении движка.</p>
</li>
</ul>
<hr data-start="4739" data-end="4742">
<h2 data-start="4744" data-end="4772">5. Обязательные заголовки</h2>
<p data-start="4773" data-end="4808">5.1. Каждый модуль обязан включать:</p>
<pre class="overflow-visible!" data-start="4809" data-end="4859"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-cpp"><span><span><span class="hljs-meta">#<span class="hljs-keyword">pragma</span></span></span><span> once
</span><span><span class="hljs-meta">#<span class="hljs-keyword">include</span></span></span><span> </span><span><span class="hljs-string">&lt;EngineMinimal.h&gt;</span></span><span>
</span></span></code></div></div></pre>
<p data-start="4861" data-end="4905">5.2. Заголовок <code data-start="4876" data-end="4893">EngineMinimal.h</code> объединяет:</p>
<ul data-start="4906" data-end="5092">
<li data-start="4906" data-end="4981">
<p data-start="4908" data-end="4981">Core, Context, CoreLocator, ContextLocator, IModule, ModuleEventBinder;</p>
</li>
<li data-start="4982" data-end="5062">
<p data-start="4984" data-end="5062">Foundation: Assert, Log, Event, Profiler, Math, Time, JobSystem, Filesystem;</p>
</li>
<li data-start="5063" data-end="5092">
<p data-start="5065" data-end="5092">базовые интерфейсы runtime.</p>
</li>
</ul>
<hr data-start="5094" data-end="5097">
<h2 data-start="5099" data-end="5131">6. Инициализация и завершение</h2>
<p data-start="5132" data-end="5309">6.1. Core-модули регистрируются через <code data-start="5170" data-end="5188">Core::Register()</code>.<br data-start="5189" data-end="5192">
6.2. Runtime-модули — через <code data-start="5220" data-end="5253">ContextLocator::registerMajor()</code> и <code data-start="5256" data-end="5273">registerMinor()</code>.<br data-start="5274" data-end="5277">
6.3. Последовательность запуска:</p>
<pre class="overflow-visible!" data-start="5310" data-end="5385"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>Core::</span><span><span class="hljs-built_in">StartupAll</span></span><span>();
context</span><span><span class="hljs-selector-class">.startupMinor</span></span><span>();
context</span><span><span class="hljs-selector-class">.startupMajor</span></span><span>();
</span></span></code></div></div></pre>
<p data-start="5386" data-end="5421">6.4. Последовательность завершения:</p>
<pre class="overflow-visible!" data-start="5422" data-end="5473"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>context</span><span><span class="hljs-selector-class">.shutdownAll</span></span><span>();
Core::</span><span><span class="hljs-built_in">ShutdownAll</span></span><span>();
</span></span></code></div></div></pre>
<p data-start="5474" data-end="5575">6.5. Порядок определяется приоритетом (меньшее значение — раньше запуск, большее — раньше остановка).</p>
<hr data-start="5577" data-end="5580">
<h2 data-start="5582" data-end="5613">7. Архитектурные ограничения</h2>
<p data-start="5614" data-end="5903">7.1. Модуль должен быть изолируемым и тестируемым.<br data-start="5664" data-end="5667">
7.2. Глобальные состояния запрещены (кроме локаторов).<br data-start="5721" data-end="5724">
7.3. Управление ресурсами — через RAII (<code data-start="5764" data-end="5776">unique_ptr</code>, <code data-start="5778" data-end="5790">shared_ptr</code>).<br data-start="5792" data-end="5795">
7.4. Исключения в runtime-коде запрещены: использовать <code data-start="5850" data-end="5861">LT_ASSERT</code>, <code data-start="5863" data-end="5878">LT_ASSERT_MSG</code>, <code data-start="5880" data-end="5891">LT_ENSURE</code>, <code data-start="5893" data-end="5902">FResult</code>.</p>
<hr data-start="5905" data-end="5908">
<h2 data-start="5910" data-end="5942">8. Пример минимального модуля</h2>
<pre class="overflow-visible!" data-start="5944" data-end="6606"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-cpp"><span><span><span class="hljs-meta">#<span class="hljs-keyword">pragma</span></span></span><span> once
</span><span><span class="hljs-meta">#<span class="hljs-keyword">include</span></span></span><span> </span><span><span class="hljs-string">&lt;EngineMinimal.h&gt;</span></span><span>

</span><span><span class="hljs-keyword">namespace</span></span><span> ExampleModule
{
</span><span><span class="hljs-keyword">class</span></span><span> </span><span><span class="hljs-title class_">ExampleModule</span></span><span> </span><span><span class="hljs-keyword">final</span></span><span> : </span><span><span class="hljs-keyword">public</span></span><span> IModule
{
</span><span><span class="hljs-keyword">public</span></span><span>:
    </span><span><span class="hljs-function"><span class="hljs-type">void</span></span></span><span> </span><span><span class="hljs-title">startup</span></span><span><span class="hljs-params">()</span></span><span> </span><span><span class="hljs-keyword">override</span></span><span>;
    </span><span><span class="hljs-function"><span class="hljs-type">void</span></span></span><span> </span><span><span class="hljs-title">shutdown</span></span><span><span class="hljs-params">()</span></span><span> </span><span><span class="hljs-keyword">override</span></span><span>;

</span><span><span class="hljs-keyword">private</span></span><span>:
    ModuleEventBinder m_binder;
};
}

</span><span><span class="hljs-meta">#<span class="hljs-keyword">include</span></span></span><span> </span><span><span class="hljs-string">"ExampleModule.h"</span></span><span>
</span><span><span class="hljs-meta">#<span class="hljs-keyword">include</span></span></span><span> </span><span><span class="hljs-string">"Event.h"</span></span><span>

</span><span><span class="hljs-function"><span class="hljs-type">void</span></span></span><span> </span><span><span class="hljs-title">ExampleModule::startup</span></span><span><span class="hljs-params">()</span></span><span>
{
    </span><span><span class="hljs-built_in">LT_LOGI</span></span><span>(</span><span><span class="hljs-string">"Example"</span></span><span>, </span><span><span class="hljs-string">"Startup"</span></span><span>);
    m_binder.</span><span><span class="hljs-built_in">bind</span></span><span>&lt;Events::Example::Ping&gt;([](</span><span><span class="hljs-type">const</span></span><span> </span><span><span class="hljs-keyword">auto</span></span><span>&amp;) {
        </span><span><span class="hljs-built_in">LT_LOGI</span></span><span>(</span><span><span class="hljs-string">"Example"</span></span><span>, </span><span><span class="hljs-string">"Ping received"</span></span><span>);
    });
}

</span><span><span class="hljs-function"><span class="hljs-type">void</span></span></span><span> </span><span><span class="hljs-title">ExampleModule::shutdown</span></span><span><span class="hljs-params">()</span></span><span>
{
    </span><span><span class="hljs-built_in">LT_LOGI</span></span><span>(</span><span><span class="hljs-string">"Example"</span></span><span>, </span><span><span class="hljs-string">"Shutdown"</span></span><span>);
    m_binder.</span><span><span class="hljs-built_in">clear</span></span><span>();
}

</span><span><span class="hljs-comment">// Event.h</span></span><span>
</span><span><span class="hljs-meta">#<span class="hljs-keyword">pragma</span></span></span><span> once
</span><span><span class="hljs-meta">#<span class="hljs-keyword">include</span></span></span><span> </span><span><span class="hljs-string">&lt;EngineMinimal.h&gt;</span></span><span>

</span><span><span class="hljs-keyword">namespace</span></span><span> Events::Example
{
    </span><span><span class="hljs-keyword">struct</span></span><span> </span><span><span class="hljs-title class_">Ping</span></span><span> {};
}
</span></span></code></div></div></pre>
<hr data-start="6608" data-end="6611">
<h2 data-start="6613" data-end="6643">9. Логирование и профайлинг</h2>
<p data-start="6644" data-end="6710">9.1. Все модули обязаны использовать централизованное логирование:</p>
<pre class="overflow-visible!" data-start="6711" data-end="6805"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-cpp"><span><span><span class="hljs-built_in">LT_LOGI</span></span><span>(category, message);
</span><span><span class="hljs-built_in">LT_LOGW</span></span><span>(category, message);
</span><span><span class="hljs-built_in">LT_LOGE</span></span><span>(category, message);
</span></span></code></div></div></pre>
<p data-start="6807" data-end="6843">9.2. Обязательные точки логирования:</p>
<ul data-start="6844" data-end="6988">
<li data-start="6844" data-end="6869">
<p data-start="6846" data-end="6869">startup() и shutdown();</p>
</li>
<li data-start="6870" data-end="6901">
<p data-start="6872" data-end="6901">загрузка и выгрузка ресурсов;</p>
</li>
<li data-start="6902" data-end="6928">
<p data-start="6904" data-end="6928">инициализация подсистем;</p>
</li>
<li data-start="6929" data-end="6988">
<p data-start="6931" data-end="6988">критические изменения состояния (миры, окна, устройства).</p>
</li>
</ul>
<p data-start="6990" data-end="7006">9.3. Профайлинг:</p>
<ul data-start="7007" data-end="7138">
<li data-start="7007" data-end="7039">
<p data-start="7009" data-end="7039"><code data-start="7009" data-end="7021">ZoneScoped</code> — CPU-профайлинг;</p>
</li>
<li data-start="7040" data-end="7074">
<p data-start="7042" data-end="7074"><code data-start="7042" data-end="7056">TracyGpuZone</code> — GPU-профайлинг;</p>
</li>
<li data-start="7075" data-end="7138">
<p data-start="7077" data-end="7138"><code data-start="7077" data-end="7088">TracyPlot</code> — метрики (<code data-start="7100" data-end="7112">frame time</code>, <code data-start="7114" data-end="7128">entity count</code>, и т.д.).</p>
</li>
</ul>
<p data-start="7140" data-end="7166">9.4. Пример вложенных зон:</p>
<pre class="overflow-visible!" data-start="7167" data-end="7422"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-cpp"><span><span><span class="hljs-function"><span class="hljs-type">void</span></span></span><span> </span><span><span class="hljs-title">AssetManager::importAll</span></span><span><span class="hljs-params">()</span></span><span>
{
    </span><span><span class="hljs-built_in">ZoneScopedN</span></span><span>(</span><span><span class="hljs-string">"AssetManager::importAll"</span></span><span>);
    </span><span><span class="hljs-built_in">LT_LOGI</span></span><span>(</span><span><span class="hljs-string">"AssetManager"</span></span><span>, </span><span><span class="hljs-string">"Starting import process"</span></span><span>);

    </span><span><span class="hljs-keyword">for</span></span><span> (</span><span><span class="hljs-keyword">auto</span></span><span>&amp; file : files)
    {
        </span><span><span class="hljs-built_in">ZoneScopedN</span></span><span>(</span><span><span class="hljs-string">"ImportSingleAsset"</span></span><span>);
        </span><span><span class="hljs-built_in">importFile</span></span><span>(file);
    }
}</span></span></code></div></div></pre><!--EndFragment-->
</body>
</html>