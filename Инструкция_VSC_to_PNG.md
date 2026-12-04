# Как выгрузить схему в PNG из VS Code (расширение dbdiagram)?

1. Подготовьте вид: В открытой вкладке с диаграммой нажмите кнопку фокусировки внизу (квадратик с уголками), чтобы вся схема вписалась в экран.
2. Откройте консоль разработчика: Нажмите Cmd + Shift + P (на Windows — Ctrl + Shift + P) → введите Developer: Toggle Developer Tools → перейдите во вкладку Console.
3. Выберите контекст диаграммы: В левом верхнем углу панели Console нажмите на выпадающий список top и выберите фрейм расширения (active-frame / dbdiagram).
4. Запустите экспорт: Вставьте код ниже и нажмите Enter:
```js
(() => {
  const stage = window.Konva?.stages?.[0];
  if (!stage) return console.log('Сначала переключите контекст с top на active-frame');
  const a = document.createElement('a');
  a.download = 'ER_diagram.png';
  a.href = stage.toDataURL({ pixelRatio: 4 });
  a.click();
})();
```

Возможно, придется ввести: `allow pasting`

Важной оссобенностью является то, чтобы Canvas занимал как можно больше пикселей на экране: Скрыть терминал снизу, file explorer слева, минимально чтобы занимала developer tools справа.


# Мб другой вариант (не проверял)
Если нужен файл с расширением .svg:
1. Установите в VS Code расширение DBML Entity-Relationship Diagram (автор Matt Meyers).
2. Откройте ваш файл ER4.dbml → нажмите Cmd + Shift + P → DBML: Show Diagram.
3. В этом расширении схема строится на настоящем SVG, и на верхней панели есть кнопка Export → SVG.