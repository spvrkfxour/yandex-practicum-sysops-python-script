## Задание
Обработать [лог-файл](https://sysadmin.education-services.ru/downloads/nginx.log.tar.gz) с помощью Python-скрипта и предоставить статистику в отдельном TXT-файле. Статистика при этом должна содержать IP-адрес, операционную систему и количество обращений к IP-адресу
## Cкрипт для обработки лога веб-сервера
[Скрипт:](https://disk.yandex.ru/d/0Olw9ikAefI9Hw)
```python
#!/usr/bin/env python3


from collections import Counter


#Функция определения ОС из строки с User-Agent. Принимает строку и возвращает строку
def detect_os(user_agent: str) -> str:
    if "Windows" in user_agent:
        return "Windows"
    elif "Mac OS" in user_agent or "Macintosh" in user_agent:
        return "Macintosh"
    elif "Linux" in user_agent:
        return "Linux"
    else:
        return "Other"


def read_ip_os(filename):
    #Открываем переданный файл
    with open(filename, "r", encoding="utf-8") as file:
        for line in file:
            #Делим каждую строку в файле на элементы массива parts с разделителем в виде "
            #У каждой строчки лога будет 7 элементов массива, так как 5 разделителей
            parts = line.split('"')
            #Учитываем только строки по одному паттерну
            #Проверка на паттерн закомментирована чтобы не увеличивать время выполнения
            if len(parts) < 3:
                continue
            #try:
            #Первый элемент массива part также нужно разбить и взять уже его первый элемент с IP
            #Элемент массива с User-Agent предпоследний
            ip = parts[0].split()[0]
            user_agent = parts[-2].strip()
            os = detect_os(user_agent)
            #Возвращаем кортеж из IP и ОС после каждой итерации
            yield (ip, os)
            #except Exception:
                #print(f"Пропущена строка из-за ошибки: {e}")
                #continue


if __name__ == '__main__':
    log_file = 'nginx.log'
    output_file = 'request_stats.txt'

    #Подсчитываем количество повторяющихся элементов при помощи Counter
    #На выходе получаем словарь с ключом (IP и ОС) и значением (количество повторов)
    counter = Counter(read_ip_os(log_file))

    #Записываем в файл результат
    with open(output_file, "w", encoding="utf-8") as fileout:
        for (ip, os), count in counter.items():
            fileout.write(f"{ip}: {os}: {count}\n")

    print("Готово! Статистика сохранена в " + output_file)
```
[Результат:](https://disk.yandex.ru/d/edhGCJcnY1-Hbw)

<img width="392" height="726" alt="image" src="https://github.com/user-attachments/assets/eea00257-fff8-4198-a24e-10738ac62c42" />
