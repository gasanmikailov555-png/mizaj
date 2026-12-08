<html style="margin:0;padding:0;">
<link href="https://fonts.googleapis.com/css2?family=Baloo+2:wght@500;600;700;800&family=Karla:wght@400;500;700&display=swap" rel="stylesheet">
<script src="https://cdn.tailwindcss.com"></script>
<script>
(function(){
  var s=document.createElement('style');
  s.textContent=':root{--bg:#faf9f4;--card:#ffffff;--text:#0f172a;--muted:#64748b;--accent:#297a2e;--accent-soft:rgba(41,122,46,.14);--accent2:#d97706;--accent2-soft:rgba(217,119,6,.14);--border:rgba(15,23,42,.08);--bS:#297a2e;--bF:#3d7ea6;--bC:#d97706;--bM:#8a73b8;}'+
  'body{font-family:"Karla",system-ui,sans-serif;background:var(--bg);color:var(--text);margin:0;padding:0;}'+
  '.font-disp{font-family:"Baloo 2",cursive;}'+
  '.hidden{display:none!important;}'+
  '.panel{max-width:760px;margin:0 auto;padding:28px 20px 60px;}'+
  '.card{background:var(--card);border:1px solid var(--border);border-radius:16px;box-shadow:0 1px 3px rgba(0,0,0,.06);}'+
  '.eyebrow{font-size:11px;letter-spacing:.18em;text-transform:uppercase;color:var(--muted);font-weight:700;}'+
  '.opt{display:block;width:100%;text-align:left;padding:13px 15px;border-radius:12px;border:1px solid var(--border);background:var(--card);color:var(--text);font-size:15px;line-height:1.55;cursor:pointer;min-height:46px;margin-bottom:10px;transition:border-color .18s,background .18s,transform .18s;}'+
  '.opt:hover{border-color:var(--accent);transform:translateY(-1px);}'+
  '.opt.sel{background:var(--accent-soft);border-color:var(--accent);font-weight:600;}'+
  '.btn-p{padding:12px 24px;border-radius:12px;font-weight:700;font-size:16px;background:var(--accent-soft);color:var(--text);border:1px solid var(--accent);cursor:pointer;}'+
  '.btn-s{padding:11px 20px;border-radius:12px;font-weight:600;font-size:15px;background:var(--card);color:var(--muted);border:1px solid var(--border);cursor:pointer;}'+
  '.btn-s:disabled{opacity:.4;cursor:default;}'+
  '.track{height:10px;border-radius:8px;background:rgba(15,23,42,.07);overflow:hidden;}'+
  '.fill{height:100%;border-radius:8px;}'+
  '.barrow{margin-bottom:14px;}'+
  '.pill{display:inline-block;padding:3px 11px;border-radius:20px;background:var(--accent-soft);color:var(--text);font-size:12px;font-weight:600;border:1px solid var(--accent);}'+
  '.tagline{color:var(--muted);font-size:13px;line-height:1.55;}'+
  'select{padding:10px 12px;border-radius:10px;border:1px solid var(--border);background:var(--card);color:var(--text);font-size:14px;font-family:"Karla",sans-serif;width:100%;}';
  document.head.appendChild(s);
})();
</script>
<div style="background:radial-gradient(800px 380px at 15% -8%,var(--accent-soft),transparent 70%),var(--bg);box-sizing:border-box;">

  <!-- INTRO -->
  <div id="introPanel" class="panel">
    <div class="card" style="padding:26px 22px;border-top:3px solid var(--accent);">
      <div class="eyebrow" style="margin-bottom:8px;">Опросник мизадажа (темперамента) · по проформе «Адджнас-аль-Ашра»</div>
      <h1 class="font-disp" style="font-size:30px;font-weight:800;line-height:1.15;margin:0 0 12px;">Тест типа темперамента и текущего состояния</h1>
      <p style="font-size:15px;line-height:1.7;color:var(--text);margin:0 0 14px;">
        В традиционной медицине мизадаж (характерная смесь тепла, холода, влажности и сухости) описывается четырьмя профилями:
        <strong>сангвиник</strong> — горячий и влажный, <strong>флегматик</strong> — холодный и влажный,
        <strong>холерик</strong> — горячий и сухой, <strong>меланхолик</strong> — холодный и сухой.
        Тест опрашивает внешность, сон, вкус и аппетит, движения, эмоции и выделения — по структуре исходной проформы CRIUM.
      </p>
      <div style="display:grid;grid-template-columns:1fr 1fr;gap:12px;margin:16px 0 18px;">
        <div>
          <label class="tagline" style="display:block;margin-bottom:6px;font-weight:600;">Пол (для подписи результата)</label>
          <select id="metaSex"><option value="не указано">Не указано</option><option value="мужской">Мужской</option><option value="женский">Женский</option></select>
        </div>
        <div>
          <label class="tagline" style="display:block;margin-bottom:6px;font-weight:600;">Возрастная группа</label>
          <select id="metaAge"><option value="не указано">Не указано</option><option value="до 18 лет">До 18 лет</option><option value="18–35 лет">18–35 лет</option><option value="36–55 лет">36–55 лет</option><option value="старше 55 лет">Старше 55 лет</option></select>
        </div>
      </div>
      <p class="tagline" style="margin:0 0 18px;">
        Как проходить: 32 вопроса, в каждом выберите один вариант, который точнее описывает вас <em>сейчас</em>, в последние 1–2 недели.
        Принадлежность варианта к типу не показывается, чтобы результат был честным. По завершении подсчитывается профиль с наибольшим числом совпадений, как в пунктах 19–20 исходной формы.
      </p>
      <button id="startBtn" class="btn-p" style="width:100%;">Начать тест</button>
      <p class="tagline" style="margin-top:14px;">
        Это самонаблюдение по традиционной модели, а не медицинский диагноз. При стойкой бессоннице, тревоге, болях или потере веса обратитесь к врачу.
      </p>
    </div>
  </div>

  <!-- QUIZ -->
  <div id="quizPanel" class="panel hidden">
    <div style="display:flex;justify-content:space-between;align-items:baseline;margin-bottom:8px;flex-wrap:wrap;gap:8px;">
      <div id="secName" class="pill">Раздел</div>
      <div id="progText" class="tagline" style="font-weight:600;">Вопрос 1 из 32</div>
    </div>
    <div class="track" style="margin-bottom:22px;"><div id="progFill" class="fill" style="width:3%;background:var(--accent);"></div></div>

    <div class="card" style="padding:22px 20px;">
      <div id="qNum" class="eyebrow" style="margin-bottom:8px;">Признак</div>
      <h2 id="qText" class="font-disp" style="font-size:21px;font-weight:700;line-height:1.35;margin:0 0 18px;"></h2>
      <div id="opts"></div>
      <div style="display:flex;gap:12px;margin-top:8px;">
        <button id="prevBtn" class="btn-s">← Назад</button>
        <button id="finishBtn" class="btn-s hidden" style="margin-left:auto;">Показать результат</button>
      </div>
    </div>
    <p class="tagline" style="margin-top:14px;">Выбор варианта сразу переносит к следующему вопросу; вернуться можно кнопкой «Назад».</p>
  </div>

  <!-- RESULT -->
  <div id="resultPanel" class="panel hidden">
    <div class="card" style="padding:24px 22px;margin-bottom:18px;border-top:3px solid var(--accent2);">
      <div class="eyebrow" style="margin-bottom:6px;">Итоговый профиль · текущий срез</div>
      <h2 class="font-disp" style="font-size:26px;font-weight:800;margin:0 0 6px;" id="domName">—</h2>
      <p id="domSub" class="tagline" style="margin:0 0 14px;"></p>
      <p id="domDesc" style="font-size:15px;line-height:1.7;margin:0 0 16px;"></p>
      <div id="bars"></div>
    </div>

    <div class="card" style="padding:20px 22px;margin-bottom:18px;">
      <h3 class="font-disp" style="font-size:18px;font-weight:700;margin:0 0 12px;">Признаки текущего состояния и мягкие ориентиры самонаблюдения</h3>
      <div id="flags" style="font-size:14px;line-height:1.7;"></div>
    </div>

    <div class="card" style="padding:20px 22px;margin-bottom:18px;">
      <h3 class="font-disp" style="font-size:18px;font-weight:700;margin:0 0 12px;">Черты второго профиля</h3>
      <p id="secondDesc" style="font-size:14px;line-height:1.7;margin:0;color:var(--muted);"></p>
    </div>

    <div style="display:flex;gap:12px;flex-wrap:wrap;margin-bottom:18px;">
      <button id="restartBtn" class="btn-p">Пройти заново</button>
    </div>

    <p class="tagline" style="border-left:3px solid var(--accent2);padding-left:12px;">
      Дисклеймер: тест адаптирован из опросника «Адджнас-аль-Ашра» (CRIUM) и отражает распределение признаков по четырём традиционным мизаджам.
      Он не заменяет осмотр врача или фитотерапевта, не ставит диагноз и не содержит дозировок. Профиль может меняться со временем, сезоном и состоянием здоровья — при стойком дискомфорте проконсультируйтесь со специалистом.
    </p>
  </div>
</div>

<script>
(function(){
  var SECTIONS={
    A:'Внешность и конституция',
    B:'Сон, пульс и обмен веществ',
    V:'Вкус, аппетит и пищеварение',
    G:'Двигательная активность',
    D:'Эмоции, мышление и память'
  };
  /* t: S сангвиник(горячий-влажный), F флегматик(холодный-влажный), C холерик(горячий-сухой), M меланхолик(холодный-сухой) */
  var Q=[
    {s:'A',q:'Кожа на ощупь (температура и влажность)',o:[
      ['Тёплая, мягкая, заметно влажная и гладкая','S'],
      ['Прохладная, мягкая, увлажнённая','F'],
      ['Горячеватая, плотноватая, почти сухая','C'],
      ['Холодноватая, сухая, грубоватая на ощупь','M']]},
    {s:'A',q:'Телосложение, мускулатура и жировая прослойка',o:[
      ['Крепкое, мускулистое, пропорциональное','S'],
      ['Массивное, мягкое, с рыхлой прослойкой','F'],
      ['Стройное, поджарое, сухощавое','C'],
      ['Худощавое, тонкое, с малым запасом мягких тканей','M']]},
    {s:'A',q:'Волосы: густота, мягкость и структура',o:[
      ['Средние по густоте, мягкие и тонкие','F'],
      ['Плотные, послушные, хорошо увлажнённые','F'],
      ['Густые, жёсткие, упругие, часто волнистые','C'],
      ['Сухие, грубоватые, тусклые, иногда редкие','M']]},
    {s:'A',q:'Окрас волос',o:[
      ['Тёмные, каштановые до чёрных','S'],
      ['Русые, светло-каштановые','F'],
      ['Рыжеватые или золотисто-каштановые','C'],
      ['Пепельные, рано появляется седина','M']]},
    {s:'A',q:'Цвет лица и кожи в целом',o:[
      ['Румяный, живой, красноватый оттенок','S'],
      ['Светлый, бледноватый, ровный','F'],
      ['Смугловатый, желтовато-тёплый оттенок','C'],
      ['Темноватый, землистый, недостаточно свежий','M']]},
    {s:'A',q:'Чувствительность тела к холоду, боли и прикосновениям',o:[
      ['Умеренная: реагирую обыкновенно','S'],
      ['Пониженная: перенослю всё мягче, реже реагирую','F'],
      ['Повышенная: ощущаю всё остро, быстро реагирую','C'],
      ['Ранимая: легко замерзаю, долго воспринимаю раздражение','M']]},
    {s:'B',q:'Как проходит ваш сон',o:[
      ['Крепкий, умеренной продолжительности, легко встаю','S'],
      ['Глубокий, долгий, по утрам тянет полежать','F'],
      ['Чуткий, сплю меньше, просыпаюсь легко и рано','C'],
      ['Поверхностный, тревожный, с обрывами и просыпаниями','M']]},
    {s:'B',q:'Сновидения и утренние впечатления после сна',o:[
      ['Редкие, спокойные, просыпаюсь бодрым','S'],
      ['Неяркие, спокойные, без переживаний','F'],
      ['Частые, яркие, иногда тревожные и быстрые','C'],
      ['Частые тревожные, тревога держится и утром','M']]},
    {s:'B',q:'Пульс и общий тонус по самочувствию (если измеряли — по наблюдению)',o:[
      ['Ровный, умеренно частый, наполненный','S'],
      ['Медленный, мягкий, нечастый','F'],
      ['Частый, напряжённый, ощутимый','C'],
      ['Редковатый, вялый, иногда неровный','M']]},
    {s:'B',q:'Жажда в течение дня',o:[
      ['Умеренная: пью равномерно','S'],
      ['Слабая: вспоминаю о воде редко','F'],
      ['Сильная и частая, особенно днём','C'],
      ['Неровная: тянет пить чаще под вечер или ночью','M']]},
    {s:'B',q:'Аппетит',o:[
      ['Хороший и ровный, ем в установленное время','S'],
      ['Слабый и нерегулярный, легко пропускаю приём пищи','F'],
      ['Очень хороший, быстро чувствую голод, много ем','C'],
      ['Безразличный к еде, насыщаюсь малым','M']]},
    {s:'V',q:'Какие вкусы и продукты предпочитаете',o:[
      ['Сладковатые, свежие, питательные','S'],
      ['Пресноватые, мягкие, сытные','F'],
      ['Кислые, острые, пряные, возбуждающие','C'],
      ['Тёрпкие, горьковатые, вяжущие, суховатые','M']]},
    {s:'V',q:'Пищеварение после еды',o:[
      ['Ровное, тяжести почти не бывает','S'],
      ['Медленное, возникает тяжесть и дремота после еды','F'],
      ['Быстрое, голод возвращается скоро, реакция бурная','C'],
      ['Слабое: вздутие, чувство неусвоенной пищи','M']]},
    {s:'V',q:'Какую температуру пищи и напитков легче переносите',o:[
      ['Умеренно тёплую, без крайностей','S'],
      ['Теплую и сытную, согревающую','F'],
      ['Лёгкую, освежающую, прохладную','C'],
      ['Тёплую, согревающую, но небольшими порциями','M']]},
    {s:'V',q:'От какой еды чаще возникает дискомфорт',o:[
      ['От слишком горячей, острой и обильной','S'],
      ['От холодной, сырой и тяжелой для желудка','F'],
      ['От сухой, пережаренной и согревающей','C'],
      ['От холодной одновременно с сухой, пресной','M']]},
    {s:'G',q:'Общая двигательная активность в быту',o:[
      ['Деловитый и подвижный, без перегрузки','S'],
      ['Медлительный, поднимаюсь с усилием','F'],
      ['Очень активный, трудно усидеть на месте','C'],
      ['Вялый, движения даются через силу','M']]},
    {s:'G',q:'Инициатива и склонность браться за новое дело',o:[
      ['Умеренная: оцениваю и берусь разумно','S'],
      ['Низкая: жду указаний и поддержки','F'],
      ['Высокая: быстро включаюсь, склонен к риску','C'],
      ['Нерешительная: долго обдумываю и откладываю','M']]},
    {s:'G',q:'Смелость и напористость в действиях',o:[
      ['Уверенный, в меру смелый','S'],
      ['Робковатый, осторожный','F'],
      ['Напористый, до дерзости, иду первым','C'],
      ['Застенчивый, избегаю напора','M']]},
    {s:'G',q:'Походка и темп движений',o:[
      ['Ровная, умеренно быстрая','S'],
      ['Медленная, тяжеловатая, экономная','F'],
      ['Быстрая, порывистая, рывками','C'],
      ['Медленная, неуверенная, останавливаюсь чаще','M']]},
    {s:'G',q:'Утомляемость и восстановление после нагрузки',o:[
      ['Устаю умеренно, отдых восстанавливает быстро','S'],
      ['Устаю быстро, восстанавливаюсь долго','F'],
      ['Устаю редко, вспышки энергии сменяются спадом','C'],
      ['Устаю даже от небольшой нагрузки, отдых долгий','M']]},
    {s:'G',q:'Дневная сонливость, зевота и тяжесть в теле днём',o:[
      ['Редкая, только после обеда изредка','S'],
      ['Частая, тянет ко сну в тёплое время','F'],
      ['Почти не бывает, бодрость держится долго','C'],
      ['Периодическая вялость, зевота без видимой причины','M']]},
    {s:'D',q:'Гнев и раздражительность: как вспыхиваю и как остываю',o:[
      ['Вспыхиваю, но быстро отхожу и прощаю','S'],
      ['Гневаюсь редко, реагирую мягко, без вспышек','F'],
      ['Вспыльчивый, гнев сильный, отхожу тоже быстро','C'],
      ['Гнев накапливается и держится долго, помню обиды','M']]},
    {s:'D',q:'Печаль и огорчения',o:[
      ['Переживаю умеренно, отвлекаюсь и отхожу','S'],
      ['Реагирую мягко, переживание краткое','F'],
      ['Реагирую остро, но бурно и быстро отпускаю','C'],
      ['Переживаю глубоко и надолго, застреваю в грусти','M']]},
    {s:'D',q:'Раздражительность по мелочам',o:[
      ['Умеренная, быстро прохожу','S'],
      ['Реагирую с задержкой, в целом спокоен','F'],
      ['Быстрая и сильная вспышка по любому поводу','C'],
      ['Длительная, накапливается по мелочам','M']]},
    {s:'D',q:'Фон настроения и оптимизм',o:[
      ['Ровно позитивный, верю в хороший исход','S'],
      ['Спокойно благожелательный, без подъёмов','F'],
      ['Переменчивый: то подъём, то резкий спад','C'],
      ['Склонен к тревоге, ожиданию неприятностей','M']]},
    {s:'D',q:'Сочувствие и отношение к другим людям',o:[
      ['Умеренное участие, помогаю делом','S'],
      ['Глубокое мягкое сопереживание, жалею людей','F'],
      ['Сдержанное, ценю пользу и результат','C'],
      ['Замкнутый, переживаю сам, вслух не проявляю','M']]},
    {s:'D',q:'Принятие решений',o:[
      ['Обдумываю, но решаю достаточно быстро','S'],
      ['Решаю с запозданием, взвешиваю долго','F'],
      ['Решаю сразу, импульсивно, по first впечатлению','C'],
      ['Нерешительно, сомневаюсь, перепроверяю','M']]},
    {s:'D',q:'Память и сообразительность в обычных делах',o:[
      ['Память хорошая, мыслю образно и живо','S'],
      ['Память устойчивая, но медлительная в воспроизведении','F'],
      ['Память цепкая на важном, мысль быстрая, перескакивает','C'],
      ['Забывчивый, мысль вязкая, отвлекаюсь','M']]},
    {s:'D',q:'Осторожность и привычка заранее всё продумывать',o:[
      ['В меру осторожен, доверяюсь ситуации','S'],
      ['Очень осторожен, избегаю риска','F'],
      ['Рискую легко, осторожность тормозит','C'],
      ['Мнителен, просчитываю неприятные исходы','M']]},
    {s:'A',q:'Какое время года вы переносите комфортнее всего',o:[
      ['Зиму и прохладу: меньше устаю от жары','S'],
      ['Лето и тепло: в холоде вяну и мёрзну','F'],
      ['Осень и переменчивую погоду, при хорошей активности','C'],
      ['Любое, но легко мёрзну и быстро утомляюсь','M']]},
    {s:'B',q:'Темп восстановления после простуды или нагрузки',o:[
      ['Восстанавливаюсь ровно и в средние сроки','S'],
      ['Долго, слабость тянется, но без резких скачков','F'],
      ['Быстрый подъем, но возможны новые вспышки','C'],
      ['Вяло и медленно, остаточная слабость надолго','M']]},
    {s:'G',q:'Выделения: пот при обычной активности',o:[
      ['Умеренный, тело остаётся мягким','S'],
      ['Пот обильный вязкий, кожа влажная','F'],
      ['Пот редкий, кожа сухая и горячая','C'],
      ['Пот скудный, холодный и липкий при усталости','M']]}
  ];

  var PROFILE={
    S:{name:'Сангвиник — горячий и влажный',short:'Живой, уравновешенный',
      desc:'Живой и общительный профиль: ровный аппетит, крепкий сон, подвижность и быстрое восстановление. Эмоции выражаются легко и так же быстро отпускаются, адаптация к новому высокая. Уязвимые места — переедание, эмоциональные перегрузки и склонность бросать начатое.',
      flags:'Признаки горячего-влажного профиля: умеренная потливость, румянец, хороший аппетит. Ориентиры самонаблюдения: поддерживайте ровный режим питания и сна, не компенсируйте усталость едой; следите за переутомлением, когда энергия идёт ровным потоком.'},
    F:{name:'Флегматик — холодный и влажный',short:'Спокойный, медлительный, надёжный',
      desc:'Спокойный и основательный профиль: выносливость, устойчивость настроения, надёжность в делах. Движения и решения медлительны, сон глубокий, аппетит может быть слабым или нерегулярным. Уязвимые места — вялость, застои, лишний вес и ощущение тяжести после еды.',
      flags:'Признаки холодного-влажного профиля: медлительность, частая тяга ко сну, мягкие ткани. Ориентиры самонаблюдения: регулярная лёгкая активность и прогулки, разборчивая тёплая пища небольшими порциями, контроль за отёками и чувством тяжести; при долгой вялости проверьте самочувствие у врача.'},
    C:{name:'Холерик — горячий и сухой',short:'Энергичный, вспыльчивый, деятельный',
      desc:'Энергичный и напористый профиль: быстрые движения, решения и реакции, лидерские черты, цепкая память. Слабые места — вспыльчивость, жажда, сухость кожи и языка, чуткий сон и быстрый спад после всплесков энергии.',
      flags:'Признаки горячего-сухого профиля: жажда, быстрый пульс, вспышки раздражения, чуткий сон. Ориентиры самонаблюдения: питьё в течение дня, спокойный отход ко сну, паузы между нагрузками, меньше острой и пережаренной пищи; если вспышки гнева или бессонница становятся частыми, обсудите это со специалистом.'},
    M:{name:'Меланхолик — холодный и сухой',short:'Чуткий, осторожный, глубокий',
      desc:'Чувствительный и глубокий профиль: высокая восприимчивость, осторожность, вдумчивость, богатая внутренняя жизнь. Слабые места — тревожность, поверхностный сон, слабый аппетит, утомляемость и холодность конечностей.',
      flags:'Признаки холодного-сухого профиля: тревожные сны, забывчивость, малая потребность в объёме еды, долгое восстановление. Ориентиры самонаблюдения: тепло и уютный режим дня, регулярное тёплое питание, дневной свет и умеренная привычная активность; при длительной тревоге, потере сна или веса обратитесь к врачу — это вне зоны самооценки.'}
  };

  var TNAME={S:'Сангвиник',F:'Флегматик',C:'Холерик',M:'Меланхолик'};
  var TCOLOR={S:'var(--bS)',F:'var(--bF)',C:'var(--bC)',M:'var(--bM)'};
  var state={a:{},i:0};

  var el=function(id){return document.getElementById(id);};

  function renderQuestion(){
    var q=Q[state.i];
    el('secName').textContent=SECTIONS[q.s];
    el('qNum').textContent='Признак '+(state.i+1)+' из '+Q.length+' · '+SECTIONS[q.s];
    el('qText').textContent=q.q;
    el('progText').textContent='Вопрос '+(state.i+1)+' из '+Q.length+' · отвечено '+Object.keys(state.a).length;
    var pct=Math.round((state.i+1)/Q.length*100);
    el('progFill').style.width=pct+'%';
    el('prevBtn').disabled=(state.i===0);
    el('finishBtn').classList.toggle('hidden',state.i!==Q.length-1);
    var box=el('opts');
    box.innerHTML='';
    q.o.forEach(function(pair){
      var b=document.createElement('button');
      b.className='opt'+(state.a[state.i]===pair[1]?' sel':'');
      b.textContent=pair[0];
      b.addEventListener('click',function(){
        state.a[state.i]=pair[1];
        if(state.i<Q.length-1){state.i++;renderQuestion();}
        else{showResult();}
      });
      box.appendChild(b);
    });
  }

  el('startBtn').addEventListener('click',function(){
    el('introPanel').classList.add('hidden');
    el('quizPanel').classList.remove('hidden');
    renderQuestion();
  });
  el('prevBtn').addEventListener('click',function(){
    if(state.i>0){state.i--;renderQuestion();}
  });
  el('finishBtn').addEventListener('click',function(){
    if(Object.keys(state.a).length<Q.length){alert('Отвечено не на все вопросы: '+Object.keys(state.a).length+' из '+Q.length+'. Вернитесь к пропущенным.');return;}
    showResult();
  });
  el('restartBtn').addEventListener('click',function(){
    state={a:{},i:0};
    el('resultPanel').classList.add('hidden');
    el('quizPanel').classList.add('hidden');
    el('introPanel').classList.remove('hidden');
  });

  function showResult(){
    var counts={S:0,F:0,C:0,M:0};
    Object.keys(state.a).forEach(function(k){counts[state.a[k]]++;});
    var total=Q.length;
    var order=['S','F','C','M'].sort(function(a,b){return counts[b]-counts[a];});
    var top=order[0],second=order[1];
    var mixed=(counts[top]-counts[second]<=3);

    el('quizPanel').classList.add('hidden');
    el('resultPanel').classList.remove('hidden');

    var prof=PROFILE[top];
    el('domName').textContent=prof.name+(mixed?' · смешанный профиль':'');
    el('domSub').textContent=prof.short+' · отмечено признаков: '+counts[top]+' из '+total;
    var sex=el('metaSex').value,age=el('metaAge').value;
    el('domSub').textContent+=' · '+sex+', '+age;
    el('domDesc').textContent=prof.desc;

    var bars=el('bars');
    bars.innerHTML='';
    order.forEach(function(t){
      var pct=Math.round(counts[t]/total*100);
      var row=document.createElement('div');
      row.className='barrow';
      row.innerHTML='<div style="display:flex;justify-content:space-between;font-size:13px;font-weight:600;margin-bottom:5px;">'+
        '<span>'+TNAME[t]+(t===top?' · ведущий':(mixed&&t===second?' · усиленный':''))+'</span>'+
        '<span style="color:var(--muted);font-variant-numeric:tabular-nums;">'+counts[t]+' / '+total+' · '+pct+'%</span></div>'+
        '<div class="track"><div class="fill" style="width:'+pct+'%;background:'+TCOLOR[t]+';"></div></div>';
      bars.appendChild(row);
    });

    el('flags').innerHTML='<div style="background:var(--accent-soft);border:1px solid var(--border);border-radius:12px;padding:12px 14px;">'+PROFILE[top].flags+'</div>'+
      (mixed?'<p style="margin:12px 0 0;">Второй профиль ('+TNAME[second]+', '+counts[second]+' признак.) близок к ведущему: присутствуют его черты — ориентиры объединяйте с описанием второго профиля ниже.</p>':'');

    el('secondDesc').textContent=PROFILE[second].short+': '+PROFILE[second].desc;

    el('progFill').style.width='100%';
  }
})();
</script>
</html>
