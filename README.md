# Saboteur
Scam Line: ! NEW ROLE - SABOTEUR !

<img width="256" height="256" alt="saboteur_icon" src="https://github.com/user-attachments/assets/a12a6d9c-f33e-439f-89b6-968ee65194f8" />


!!! ADAPTED FOR RUSSIAN AND ENGLISH !!!

**RU:**

Saboteur — Диверсант связи
Кастомная роль для Scam Line (BepInEx 5 / Harmony), добавляющая в игру роль Диверсант связи.

Диверсант выбирает одного игрока и на 30 секунд блокирует его телефон: цель не может звонить, принимать звонки, поднимать трубку и слышать входящий вызов. Если цель в этом раунде проигрывает (например, остаётся с «картошкой»), диверсант получает +1 очко за успешную диверсию.

Механика
Выбор цели: у диверсанта в комнате появляется консоль (модель ретро-радио) и горячая клавиша (по умолчанию F7) для открытия меню выбора цели.

Ограничения: нельзя выбрать себя (если не включён тестовый режим) и нельзя выбрать одного и того же игрока дважды за матч.

Блокировка: выбранной цели на 30 секунд (с учётом TimerScale раунда) блокируется телефон. Трубка принудительно сбрасывается, входящие звонки не проходят, взаимодействие с телефоном отключено.

Таймер: в левом верхнем углу показывается оставшееся время блокировки.

Начисление очков: если цель проигрывает раунд, диверсант получает +N (где N — число успешных диверсий) отдельным начислением за роль в блоке RevealRoles. Итоговая математика сходится: -1 за раунд + +N за роль.

Синхронизация: выбор цели, уведомление о блокировке и сброс трубки работают по сети через CustomMessagingManager (Named Messages).

Установка
Установите BepInEx 5 для Scam Line.

Поместите Saboteur.dll в:

text
<Папка игры>/BepInEx/plugins/Saboteur.dll

ЭТО МОЙ ПЕРВЫЙ МОД ДЛЯ ИГРЫ, ПРОВЕРЕН НЕ ДО КОНЦА, ЕСЛИ НАЙДЁТЁ ОШИБКИ/БАГИ - СООБЩИТЕ, БУДУ ФИКСИТЬ.

EN:

Saboteur — Communications Saboteur
Custom role for Scam Line (BepInEx 5 / Harmony) that adds the Communications Saboteur role to the game.

The Saboteur selects one player and locks their phone for 30 seconds: the target cannot make calls, receive calls, pick up the phone, or hear incoming calls. If the target loses in this round (for example, they end up with “potatoes”), the Saboteur receives +1 point for a successful sabotage.

Mechanics
Target selection: the saboteur in the room gains access to a console (a model of a retro radio) and a hotkey (default F7) to open the target selection menu.

Limitations: you cannot select yourself (unless test mode is enabled) and you cannot select the same player twice per match.

Blocking: the selected target is blocked from using the phone for 30 seconds (taking into account the round’s TimerScale). The handset is forcibly reset, incoming calls are not received, and interaction with the phone is disabled.

Timer: the remaining blocking time is displayed in the top left corner.

Point accrual: if the target loses the round, the saboteur receives +N (where N is the number of successful sabotages) as a separate reward for the role in the RevealRoles block. The final math adds up: -1 per round + +N per role.

Synchronization: target selection, blocking notification, and dropping the phone work over the network via CustomMessagingManager (Named Messages).

Installation
Install BepInEx 5 for Scam Line.

Place Saboteur.dll in:

text
<Game folder>/BepInEx/plugins/Saboteur.dll

THIS IS MY FIRST MOD FOR THE GAME, NOT FULLY TESTED; IF YOU FIND ERRORS/BUGS — LET ME KNOW, I’LL FIX THEM.
