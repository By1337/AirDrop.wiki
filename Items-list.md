[RU]

**Как создать лут в аирдропе?**

Для этого необходимо набрать в свой инвентарь предметы которые должны появляется в аирдропе

и выполнить команду /air create <шанс> '<шанс>' заменить на число от 0 до 100, это то с какой вероятностью случайный предмет из списка появится в 
аирдропе

Я рекомендую создавать предметы с шансом например 10, 50, 100

Рандом в плагине работает так

Плагин берёт первый слот в сундуке далее берёт список предметов с самым маленьким шансом появления и если ставка не сыграла то переходит к следующему списку и так по нарастающей
пока плагин не дойдёт до списка с шансом 100% если такого не будет то слот останется пустым.

Чтобы сундук не был всегда полон в конфиге есть 'empty-slot-chance' это шанс того что слот будет пустым, по умолчанию 25%

На этом скрине можно увидеть примерное соотношение шансов и предметов в сундуке
если создать предмет с шансом появления 30% то в сундуке его будет в среднем 7 штук

![Screenshot_10](https://user-images.githubusercontent.com/115788253/203699797-f32cdb08-0624-49a7-8456-fb4fd631fd63.png)

После можно подредактировать предметы с помощью - /air gui <шанс>

![Screenshot_4](https://user-images.githubusercontent.com/115788253/203701367-09a6b2cd-a8be-4118-a132-92e71ce0ec4e.png)

И создать тестовый сундук с лутом /air chest

[EN]

**How ​​to create loot in an airdrop?**

To do this, you need to collect in your inventory the items that should appear in the airdrop

and execute the command /air create <chance> '<chance>' replaced by a number from 0 to 100, this is the probability with which a random item from the list will appear in
airdrop

I recommend creating items with a chance like 10, 50, 100

Random in the plugin works like this

The plugin takes the first slot in the chest, then takes a list of items with the smallest chance of appearing, and if the bet has not played, then it goes to the next list and so on increasing
until the plugin reaches the list with a 100% chance, otherwise the slot will remain empty.

To prevent the chest from being always full, there is 'empty-slot-chance' in the config, this is the chance that the slot will be empty, by default 25%

On this screen you can see the approximate ratio of chances and items in the chest
if you create an item with a 30% chance of appearing, then in the chest there will be an average of 7 pieces

![Screenshot_10](https://user-images.githubusercontent.com/115788253/203699797-f32cdb08-0624-49a7-8456-fb4fd631fd63.png)

You can then edit items with - /air gui <chance>

![Screenshot_6](https://user-images.githubusercontent.com/115788253/203703108-5845b038-4480-4859-b5db-317122adf1fe.png)


And create a test chest with loot /air chest