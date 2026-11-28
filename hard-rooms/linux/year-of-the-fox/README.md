# [TryHackMe](https://tryhackme.com): [Year of the Fox](https://tryhackme.com/room/yotf)

*Дата: 28.11.26**

### Сложность: Hard

**Мой IP: 192.168.130.244**

**IP Цели: 10.113.169.21**

### **Лаборатория: TryHackMe, все действия легитимны**

### Цель - получить три флага. Веб флаг, который встретится нам по пути, флаг пользователя и флаг root

**Инструменты: nmap, bash, nano, netcat, mount, john, awk, [MyScript](https://github.com/amniz1ya1-droid/my-first-script/blob/main/README.md)** 

---

Давненько я не проходил машинки на TryHackMe, в жизни были дела. Но вот я здесь, и перед нами **Year of the Fox**. Моя первая Hard машинка на TryHackMe

Начнём со сканирования `nmap`, чтобы узнать какие порты открыты:

```bash
sudo nmap -T4 --min-rate 2000 10.113.169.21 -p-
```

![nmap 1 results](images/nmap-results-1.jpg)

И нам выдало 3 порта, но прежде чем приступать к действиям, давайте сделаем полный скан этих трёх портов:

```bash
sudo nmap -sC -sV 10.113.169.21 -p 80,139,445
```

![nmap 2 results](images/nmap-results-2.jpg)

Второе сканирование выдало нам более подробный результат, поэтому давайте для начала начнём с 80-ого порта, с сайта

![try to connect](images/try-to-connect.jpg)

Но для соединения нужен юзернейм и пароль, поэтому пока что взаимодействовать с сайтом мы не можем, но у нас так-же остались открытые `SMB` порты, и давайте использовать их.

Начнём сканирование с `enum4linux`:

```bash
enum4linux 10.113.169.21
```

![enum4linux results](images/enum4linux-results.jpg)

И мы получили огромный вывод, но главные строки я показал на скриншоте. Они означают, что в системе есть два пользователя, `fox` и `rascal`

Сначала я решил использовать `hydra` для пользователя `fox`, использую огромный словарь `rockyou.txt`, но это не дало результата. Поэтому я перешёл на второго пользователя, на `rascal`:

```bash
hydra -l rascal -P /usr/share/wordlists/rockyou.txt 10.113.169.21 -t 16 -I -V http-head /
```

![hydra results](images/hydra-results.jpg)

И вот мы нашли пароль от пользователя `rascal` -- **summer01**. Сам пароль у вас может быть другим т.к после перезапуска машинки пароль меняется. Теперь давайте зайдём на сайт

![http site](images/sam-site.jpg)

Внутри нас встречает `Rascal's Search System`, в котором видимо можно искать файлы. 

![search results](images/search-button-results.jpg)

Если нажать на кнопку `search` и при этом ничего не ввести, нам выдаст три файла. Но что же нам делать дальше? Давайте попробуем найти в этой строке `OS Command Injection`:
