## v2.3.4 — Уменьшено копьё Гладиатора
- Укорочена визуальная длина копья в стойке и во время выпада.
- Скорректирована дальность выпада, чтобы наконечник соответствовал анимации.
- Проверены 17 встроенных JavaScript-блоков: синтаксических ошибок нет.

## v2.3.3 — Детализация Гладиатора
- Добавлены бронзовая кираса, сегментированные наплечники, наручи, поножи и шлем с гребнем.
- Добавлено детализированное копьё с древком, металлическими втулками и листовидным наконечником.
- J: анимированный выпад копьём с подготовкой, резким выносом оружия, точечным уроном и эффектом попадания.
- K: тяжёлый удар щитом с выдвижением корпуса, отбрасыванием и кратким оглушением врага.
- Проверены 17 встроенных JavaScript-блоков: синтаксических ошибок нет.

## v2.3.2 — Детализация приёмов Карателя
- J: вместо одиночного попадания Каратель выполняет визуально анимированную цепную серию из четырёх ударов с отдельными окнами попадания и усиленным завершающим хлёстом.
- K: вместо обычного снаряда выпускается наземная ударная волна с анимированным гребнем, кольцами давления и трещинами; волна движется по направлению взгляда, наносит урон и отбрасывает врагов.

## v2.0.8 — Защита Стража удержанием
- Страж поднимает щит, пока игрок удерживает кнопку «Щит» или клавишу K.
- При отпускании кнопки/клавиши защита и изображение щита сразу отключаются.

## v2.0.8 — Защита удержанием щита
- Страж блокирует урон только пока удерживается кнопка щита или клавиша K.
- При отпускании кнопки/клавиши защита сразу отключается, а щит исчезает.

## v2.0.7 — Страж со щитом
- У тяжёлого рыцаря-стража в замке меч заменён на металлический щит с эмблемой.
- Сохранены его броня, характеристики и поведение в бою.

# Shadow Fighter — changelog

## v2.0.6 — flying ice dragon

- Made the ice dragon hover above the ground with smooth vertical bobbing.
- Added animated wings and a subtle icy shadow beneath the dragon.
- Preserved the dragon's existing movement toward the player and its ice projectile attack.
- Verified all 9 inline JavaScript blocks parse successfully.

## v2.0.5 — melee enemies attack in both directions

- Made the visual melee swing arc render on both the left and right sides of an enemy.
- Kept the enemy melee hit check symmetric using absolute horizontal and vertical distance, so the player can be hit on either side.
- Preserved enemy targeting: enemies still turn toward the player.
- Verified all 9 inline JavaScript blocks parse successfully.

## v2.0.4 — player melee attacks in both directions

- Removed the one-direction-only hit restriction from the player's base sword attack.
