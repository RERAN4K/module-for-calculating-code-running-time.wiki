Welcome to the module-for-calculating-code-running-time wiki!

***
# English:

The codeworktime module will help you to calculate the code running time. Note: when importing, I recommend shortening the name of the module (codeworktime) to cwt so that the commands do not look large.

### Changes:

* Changed name of work**it**mebeg() function to wor**ti**mebeg()
* Changed worktimeend() function behavior in **Russian** version: 5 мину**ты** and 5 секун**ды** Changed to 5 мину**т**  and 5 секун**д**

So, in this module there are only 3 commands:
* language('en', 'ru')
* worktimebeg()
* worktimeend()

## function **language('ru', 'en')**:

This function is required for the code to work, otherwise the worktimeend() function will not work. There are 2 parameters for this function: 'ru ' and 'en' . If you select the 'en' parameter, then the worktimeend() function will output in English, if you select the 'ru' parameter, then the output will be in Russian. Explame:

![](https://i.postimg.cc/HxsHmZjk/2022-02-20-232211.png)

## functions worktimebeg() and worktimeend():

with these functions you will surround your main code, or part of the code. It will look something like this:

![](https://i.postimg.cc/vBqv2BpZ/2022-02-20-232706.png)

And the output will look like this:

**English:** ![](https://i.postimg.cc/zXVqccRz/2022-02-20-233014.png) **Russian:** ![](https://i.postimg.cc/Nf7Zb8ds/2022-02-20-233237.png)


# Русский:

Модуль codeworktime поможет вам в определении времени работы кода. Примечание: При импортировании я рекомендую сокращать название модуля (codeworktime) до cwt чтобы команды выглядели меньше.

### Изменения:

* Изменено имя функции work**it**mebeg() на work**ti**mebeg()
* Изменено поведение функции worktimeend() в **Русской** версии: 5 мину**ты** и 5 секун**ды** изменены на 5 мину**т** и 5 секун**д**

Итак,  в данном модуле присутствуют 3 функции:
* language('en', 'ru')
* worktimebeg()
* worktimeend()

## функция **language('ru', 'en')**:

Эта функция обязательна для работы кода. В противном случае функция worktimeend() не сможет работать. Есть 2 параметра для данной функции :'ru' и 'en'. Если вы выбрали параметр 'en', то функция worktimeend() будет выведена на английском, если вы выбрали параметр 'ru', то функция worktimeend() будет выведена на русском. Пример:

![](https://i.postimg.cc/HxsHmZjk/2022-02-20-232211.png)

## функции worktimebeg() и worktimeend():

Эти функции окружают основной код, или его часть. Это будет выглядеть примерно вот так:

![](https://i.postimg.cc/vBqv2BpZ/2022-02-20-232706.png)

А вот вывод будет выглядеть вот так:

**Английский:** ![](https://i.postimg.cc/zXVqccRz/2022-02-20-233014.png) **Русский:** ![](https://i.postimg.cc/Nf7Zb8ds/2022-02-20-233237.png)