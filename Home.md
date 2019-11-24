# Что такое ArrayList?

**ArrayList** - массив, который может менять свой размер во время исполнения программы. Поэтому размер указывать необязательно. Элементы ArrayList могут быть любыми, даже null.

# Что такое Java collections?

**Java collections(коллекции)** - это классы, основная роль которых - хранить набор других элементов. Java collection может хранить ссылочные типы данных (массивы,классы).

**В коллекциях, в отличие от массивов, больше возможностей.**

# Что такое iterator?

**Итератор** - это интерфейс, которвй позволяет обойти все элементы массива. Основная цель итераторов - предоставление доступа обращаться любому элементу контейнера.

## Методы, которые должен выполнять Iterator

_boolean hasNext()_ - возвращает **true**, если в объекте остались еще значения, вернет **false**, если значения кончились

_E next()_ - возвращает следующий элемент коллекции

_void remove()_ - удаляет элемент который был получен  в последний раз методом **next()**

# Цикл for-each

**for-each** -  это аналог цикла _for_. Она используется для обработки всех элементов массива или коллекции.

Синтаксис:

**for (type name: array) {**

**Блок операторов;**

**}**

P.S type - тип переменной, name - ее имя, array - массив

# Методы, которые предоставляет ArrayList

## Метод add()

**add()** - добавляет элемент.

_Пример когда метод add() добавляет элемент в конец:_

`public static void main(String[] args) {`

`ArrayList list = new ArrayList();`

`list.add("privet");`

`}`

_Пример когда метод add() добавляет элемент в позицию index:_

`public static void main(String[] args) {`

`ArrayList list = new ArrayList();`

`list.add(0, "privet");`

`}`

## Метод get()

Метод **get()** - предназначен для поиска элемента по индексу

_Пример:_

`public static void main(String[] args) {`

`ArrayList students = new ArrayList();`

`Student name1 = new Student("Петя");`

`Student name2 = new Student("Маша");`

`Student name3 = new Student("Ваня");`

`students.add(name1);`

`students.add(name2);`

`students.add(name3);`

`System.out.println(students.get (2));`

`}`

**Вывод:**

Ваня

## Метод **set()**

**Метод set() - предназначен для замены элемента**

_Пример:_

`public static void main(String[] args) {`

`ArrayList list = new ArrayList();`

`list.add("Яблоко");`

`list.add("Груша");`

`list.add("Слива");`

`list.set(1, "Персик");`

`System.out.println (list.get(1));`

`}`

## Метод **remove()**

**Метод remove() - используется для удаления элемента**

_Пример:_

`public static void main(String[] args) {`

`ArrayList list = new ArrayList();`

`list.add("Яблоко");`

`list.add("Груша");`

`list.add("Слива");`

`list.remove(1);` **//удаление по индексу**

`list.remove("Слива");` **//удаление по объекту**

`System.out.println (list.get(1));`

`}`

## Метод **indexOf**

**Метод indexOf - ищет элемент и возвращает его индекс**

_Пример:_

`public static void main(String[] args) {`

`ArrayList list = new ArrayList();`

`list.add("Яблоко");`

`list.add("Груша");`

`list.add("Слива");`

`int index = list.indexOf("Груша");`

`System.out.println (index);`

`}`

## Метод **contains()**

**Метод contains() - используется для проверки наличия элемента. Возвращает **true** если есть и **false** если отсутствует**

_Пример:_

`public static void main(String[] args) {`

`ArrayList list = new ArrayList();`

`list.add("Яблоко");`

`list.add("Груша");`

`list.add("Слива");`

`System.out.println (list.contains("Картошка"));` //в массиве не картошки, поэтому выводится false

`}`

## Метод **toArray**

**МЕтод toArray - используется для изменения набора элементов в обычный массив**

_Пример:_

`public static void main(String[] args) {`

`ArrayList<String> myArrayList = new ArrayList<String>();`

`myArrayList.add("Яблоко");`

`myArrayList.add("Груша");`

`myArrayList.add("Слива");`

`String[] array = {};` //изменяем ArrayList в обычный массив

`array = myArrayList.toArray(new String[myArrayList.size()]);`

`}`

