## Вход

Авторизация пользователя: 
**POST auth**: login\email, password 
- return \gallery: OK - если есть такой пользователь, переадресация в галерею
- return \auth - если нет в базе, повторное заполнение формы

**GET auth**: 
- return авторизован или нет

## Общее для всех страниц

Выход из системы пользователя: 
**POST out_auth**: user_id
- return \auth

Еще переходы по всем главным страницам
- \gallery
- \models
- \download
- \users 

## Пользователи (только для админа)

Вывод всех пользователей для админа: 
**GET users**: user_id (кто запрашивает - админ)
- return json со списком юзеров

Добавление пользователя админом:
**POST user**: first_name, last_name, middle_name, birth_date... (с учетом того, что хранится в БД)
- return \users: если ок - сохранится, нет - не сохранится

Удаление пользователя админом: 
**DELETE user**: user_id
- return \users: если ок - удалится, нет - не удалится

Изменение пользователя админом:
**UPDATE user** - пока откладывается

## Загрузка фото

Подгрузка всех доступных месторождений: 
**GET field**: 
- return json со списком всех уникальных месторождений в БД

Подгрузка всех доступных скважин: 
**GET well**: field_name
- return json со списком всех уникальных скважин для этого месторождения в БД

**Загрузка пачкой фотографий**: хранит в памяти фронта адреса на картинки керна в директории пользователя

Сохранение в БД загруженных фоток с названиями, которые на фронте им определил юзер:
**POST photos**: название картинок (field_name, well_name, depth, type (УФ\ДС) ) + сами картинки.jpg 
- return \download

## Разметка

Отображение фото, которую хочется разметить в данный момент
**GET\POST? photo**: photo_id + file_name
return picture.jpg

Отображение фото и маски, которую хочется поменять
**GET\POST? photo**: photo_id, mask_id
return picture.jpg + mask + file_name

Получение следующего фото по глубине
**GET photo_next**: photo_id, mask_id
- return photo.jpg + mask ?

Получение предыдущего фото по глубине
**GET photo_pred**: photo_id, mask_id
- return photo.jpg + mask ?

Получение следующей разметки для этого фото
**GET mask_next**: photo_id, mask_id
- return photo.jpg + mask ?

Получение предыдущей разметки для этого фото
**GET mask_pred**: photo_id, mask_id
- return photo.jpg + mask ?

Сохранение своей разметки
**POST mask**: user_id, photo_id, mask
- return \markup

Получение списка всех своих моделей
**GET models_list**: user_id
- return [models]

Вызов автосегментации с указанием модели
**GET segmentation**: photo_id, model_id
- return mask?

Вызов автоклассификации с указанием модели:
**GET classification**: mask.jpg, photo_id, model_id
- return mask?

## Галерея

Подгрузка всех доступных месторождений: 
**GET field**: 
- return json со списком всех уникальных месторождений в БД

Подгрузка всех доступных скважин: 
**GET well**: field_name
- return json со списком всех уникальных скважин для этого месторождения в БД

Подгрузка всех фото и их разметок:
**GET photos**: 
- return pictures.jpg + json (?)

Подгрузка всех фото и их разметок по месторождению:
**GET photos**: field_name
- return pictures.jpg + json (?)

Подгрузка всех фото и их разметок по скважине (?либо по скважине и месторождению?):
**GET photos**: well_name
- return pictures.jpg + json (?)

Лайкнуть понравившуюся разметку (может ли автоматически при пост запросе возвращаться число лайков? если нет, тогда следующий запрос):
**POST like**: user_id, mask_id
- return \gallery

Убрать лайк с понравившейся разметки
**DELETE like**: user_id, mask_id
- return \gallery

Получение числа лайков на маске (либо это делать автоматически с подгрузкой всех фото):
**GET likes**: mask_id
- return num_like

Получение списка масок, которые выделены как "к себе" (либо это делать автоматически с подгрузкой всех фото):
**GET to_my**: user_id
- return [to_my masks_id] 

Добавление маски "к себе"
**POST to_my**: user_id, mask_id
- return \gallery

Удаление маски из "к себе"
**DELETE to_my**: user_id, mask_id
- return \gallery

## Модели

Получение всех разметок, добавленных пользователем "к себе":
**GET my_masks**: user_id
- return pictures.jpg? (возвращает картинки и ту их разметку, которую себе отметил юзер)

Удаление разметки из добавленных "к себе":
**DELETE mask**:user_id, mask_id
- return \models

Удаление всех масок, добавленных "к себе" (тут надо сделать предупреждающее окошко):
**DELETE all_mask**: user_id
- return \models

Обучение модели на всех выбранных в данных момент масках, сохранение модели под таким названием:
**POST model**: user_id, model_name, [masks_id]
- return \models

Обучение дефолтной модели от админа на всех выбранных в данный момент масках, а у остальных пользователей дообучение на тех, которые к ним не входили. (?):
**POST defualt_model**: [masks_id]
- return \models
