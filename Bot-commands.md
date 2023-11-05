### No arguments commands
|command |result   	
|---	 |---	
|/start	|Отправляет приветственное сообщение пользователю	
|/startFresh|Вернуться к выбору приюта

### Commands with arguments
|command |result   	
|---	 |---	
|/submitReport|Отправить отчет. Аргументы: [general report] * [feeding report] * [behaviour report]. "*" - разделитель

### Callbacks (button actions)
|command |result   	
|---	 |---	
|about_shelter | Выдает меню навигации по разделам информации о приюте
|general_info | Выдает общую информацию о приюте, адрес, часы работы
|contacts | Выдает контакты приюта, телефон, итп.
|drive_permit | Выдает информацию о получении пропуска для проезда на территорию приюта
|rules_on_territory | Выдает информацию о правилах поведения на территориии приюта
|back_to_main | Возврат в главное меню
|leave_contact | Запускает процесс сбора контактных данных пользователя