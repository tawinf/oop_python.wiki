# พื้นฐาน OOP ใน Python (Object-Oriented Programming)

> สื่อการสอนนี้ออกแบบให้ **copy โค้ดแต่ละบล็อกไปวางใน Google Colab แล้วกด Run ได้ทันที**
> แต่ละบล็อก (cell) ทำงานได้โดยไม่ต้องพึ่งบล็อกอื่น ยกเว้นที่ระบุไว้

---

## สารบัญ

1. OOP คืออะไร
2. การสร้าง Class และ Object
3. Constructor `__init__` และ Attribute
4. การสร้าง Method ใน Class
5. Instance Attribute vs Class Attribute
6. Method พิเศษ `__str__`
7. Encapsulation (การซ่อนข้อมูล)
8. Inheritance (การสืบทอด)
9. ประยุกต์: เขียน Linked List ด้วย OOP
10. แบบฝึกหัด

---

## 1. OOP คืออะไร

**OOP (Object-Oriented Programming)** คือแนวคิดการเขียนโปรแกรมโดยมองสิ่งต่าง ๆ เป็น **วัตถุ (Object)** ซึ่งแต่ละวัตถุประกอบด้วย

| ส่วนประกอบ | ความหมาย | ตัวอย่าง (รถยนต์) |
|---|---|---|
| **Attribute** | ข้อมูล/คุณสมบัติของวัตถุ | สี, ยี่ห้อ, ความเร็ว |
| **Method** | พฤติกรรม/สิ่งที่วัตถุทำได้ | เร่งเครื่อง, เบรก, บีบแตร |

**Class** คือ "แม่แบบ" ส่วน **Object** คือ "ของจริงที่สร้างจากแม่แบบ"

```
Class  = แบบพิมพ์เขียวของบ้าน
Object = บ้านแต่ละหลังที่สร้างจากแบบพิมพ์เขียวนั้น
```

**ข้อดีของ OOP**
- จัดระเบียบโค้ดเป็นกลุ่ม อ่านและดูแลง่าย
- นำโค้ดกลับมาใช้ซ้ำได้ (Reuse)
- ขยายต่อยอดโปรแกรมใหญ่ ๆ ได้ง่าย

---

## 2. การสร้าง Class และ Object

ใช้คำสั่ง `class` ตามด้วยชื่อ Class (ตามธรรมเนียมขึ้นต้นด้วยตัวพิมพ์ใหญ่)

```python
# สร้าง Class แบบง่ายที่สุด
class Dog:
    pass   # pass = ยังไม่ใส่อะไรใน class

# สร้าง Object (เรียกว่า Instance) จาก Class
dog1 = Dog()
dog2 = Dog()

print(type(dog1))      # ดูว่า dog1 เป็นชนิดอะไร
print(dog1 is dog2)    # False เพราะเป็นคนละ object กัน
```

**ผลลัพธ์**
```
<class '__main__.Dog'>
False
```

---

## 3. Constructor `__init__` และ Attribute

`__init__` เป็น method พิเศษที่ **ถูกเรียกอัตโนมัติ** ตอนสร้าง object ใช้กำหนดค่าเริ่มต้นให้ attribute

- `self` คือตัวแทนของ object ตัวนั้น ๆ (ต้องเป็นพารามิเตอร์แรกเสมอ)
- `self.name = name` คือการสร้าง attribute ชื่อ `name` ให้ object

```python
class Dog:
    def __init__(self, name, age):
        self.name = name   # attribute ชื่อ
        self.age = age     # attribute อายุ

# สร้าง object พร้อมส่งค่าเข้า __init__
dog1 = Dog("ถั่วแระ", 3)
dog2 = Dog("มะลิ", 5)

# เข้าถึง attribute ด้วย  object.attribute
print(dog1.name, dog1.age)
print(dog2.name, dog2.age)

# แก้ไขค่า attribute
dog1.age = 4
print(f"{dog1.name} อายุ {dog1.age} ปี")
```

**ผลลัพธ์**
```
ถั่วแระ 3
มะลิ 5
ถั่วแระ อายุ 4 ปี
```

---

## 4. การสร้าง Method ใน Class

**Method** คือฟังก์ชันที่อยู่ภายใน Class พารามิเตอร์แรกต้องเป็น `self` เสมอ เพื่อให้เข้าถึง attribute ของ object ได้

### 4.1 Method แบบไม่มีพารามิเตอร์เพิ่ม

```python
class Dog:
    def __init__(self, name, age):
        self.name = name
        self.age = age

    # Method: ให้สุนัขเห่า
    def bark(self):
        print(f"{self.name}: โฮ่ง! โฮ่ง!")

    # Method: แนะนำตัว
    def introduce(self):
        print(f"ฉันชื่อ {self.name} อายุ {self.age} ปี")

dog1 = Dog("ถั่วแระ", 3)
dog1.bark()        # เรียก method ด้วย  object.method()
dog1.introduce()
```

**ผลลัพธ์**
```
ถั่วแระ: โฮ่ง! โฮ่ง!
ฉันชื่อ ถั่วแระ อายุ 3 ปี
```

### 4.2 Method ที่รับพารามิเตอร์และเปลี่ยนค่า attribute

ตัวอย่าง: บัญชีธนาคาร (`BankAccount`) ที่ฝาก/ถอนเงินได้

```python
class BankAccount:
    def __init__(self, owner, balance=0):
        self.owner = owner
        self.balance = balance   # ค่า default = 0

    def deposit(self, amount):
        """ฝากเงิน"""
        self.balance += amount
        print(f"ฝาก {amount} บาท | ยอดคงเหลือ: {self.balance} บาท")

    def withdraw(self, amount):
        """ถอนเงิน (ตรวจสอบว่าเงินพอหรือไม่)"""
        if amount > self.balance:
            print("ยอดเงินไม่เพียงพอ!")
        else:
            self.balance -= amount
            print(f"ถอน {amount} บาท | ยอดคงเหลือ: {self.balance} บาท")

    def show_balance(self):
        print(f"บัญชีของ {self.owner}: {self.balance} บาท")

# ทดสอบ
acc = BankAccount("สมชาย", 1000)
acc.show_balance()
acc.deposit(500)
acc.withdraw(300)
acc.withdraw(5000)   # เงินไม่พอ
acc.show_balance()
```

**ผลลัพธ์**
```
บัญชีของ สมชาย: 1000 บาท
ฝาก 500 บาท | ยอดคงเหลือ: 1500 บาท
ถอน 300 บาท | ยอดคงเหลือ: 1200 บาท
ยอดเงินไม่เพียงพอ!
บัญชีของ สมชาย: 1200 บาท
```

### 4.3 Method ที่ return ค่า

```python
class Rectangle:
    def __init__(self, width, height):
        self.width = width
        self.height = height

    def area(self):
        return self.width * self.height

    def perimeter(self):
        return 2 * (self.width + self.height)

rect = Rectangle(5, 3)
print("พื้นที่ =", rect.area())
print("เส้นรอบรูป =", rect.perimeter())
```

**ผลลัพธ์**
```
พื้นที่ = 15
เส้นรอบรูป = 16
```

---

## 5. Instance Attribute vs Class Attribute

| ชนิด | ประกาศที่ไหน | ใช้ร่วมกันไหม |
|---|---|---|
| **Instance Attribute** | ใน `__init__` ด้วย `self.xxx` | ไม่ร่วม แต่ละ object มีของตัวเอง |
| **Class Attribute** | ใน class โดยตรง (นอก method) | ใช้ร่วมกันทุก object |

```python
class Student:
    school = "โรงเรียนตัวอย่าง"   # Class attribute (ทุกคนใช้ร่วมกัน)
    count = 0                      # นับจำนวน student ที่ถูกสร้าง

    def __init__(self, name):
        self.name = name           # Instance attribute (แยกกันแต่ละคน)
        Student.count += 1         # เพิ่มตัวนับที่ class

s1 = Student("แอน")
s2 = Student("บอย")
s3 = Student("ชมพู่")

print(s1.name, "-", s1.school)
print(s2.name, "-", s2.school)
print("จำนวนนักเรียนทั้งหมด:", Student.count)
```

**ผลลัพธ์**
```
แอน - โรงเรียนตัวอย่าง
บอย - โรงเรียนตัวอย่าง
จำนวนนักเรียนทั้งหมด: 3
```

---

## 6. Method พิเศษ `__str__`

โดยปกติถ้า `print(object)` จะได้ข้อความที่อ่านไม่รู้เรื่อง เราสามารถกำหนดรูปแบบการแสดงผลเองได้ด้วย `__str__`

```python
class Dog:
    def __init__(self, name, age):
        self.name = name
        self.age = age

class Cat:
    def __init__(self, name, age):
        self.name = name
        self.age = age

    def __str__(self):
        return f"แมวชื่อ {self.name} อายุ {self.age} ปี"

dog = Dog("ถั่วแระ", 3)
cat = Cat("เหมียว", 2)

print(dog)   # ไม่มี __str__  -> อ่านไม่รู้เรื่อง
print(cat)   # มี __str__     -> อ่านง่าย
```

**ผลลัพธ์** (ที่อยู่หน่วยความจำของ Dog อาจต่างกันในแต่ละเครื่อง)
```
<__main__.Dog object at 0x7f...>
แมวชื่อ เหมียว อายุ 2 ปี
```

---

## 7. Encapsulation (การซ่อนข้อมูล)

Encapsulation คือการ **ปกป้องข้อมูลภายใน object** ไม่ให้ถูกแก้ไขโดยตรงจากภายนอกแบบผิด ๆ

ธรรมเนียมของ Python:
- `name`   → public (เข้าถึงได้ปกติ)
- `_name`  → protected (บอกว่า "อย่าแก้จากภายนอก")
- `__name` → private (Python เปลี่ยนชื่อภายใน ทำให้เข้าถึงตรง ๆ ไม่ได้)

```python
class SafeAccount:
    def __init__(self, owner, balance):
        self.owner = owner
        self.__balance = balance      # private attribute

    # Getter: อ่านค่า
    def get_balance(self):
        return self.__balance

    # Setter ที่มีการตรวจสอบเงื่อนไข
    def deposit(self, amount):
        if amount > 0:
            self.__balance += amount
        else:
            print("จำนวนเงินต้องมากกว่า 0")

acc = SafeAccount("สมหญิง", 1000)
acc.deposit(500)
print("ยอดเงิน:", acc.get_balance())
acc.deposit(-100)

# ลองเข้าถึง private ตรง ๆ จะเกิด error
try:
    print(acc.__balance)
except AttributeError as e:
    print("Error:", e)
```

**ผลลัพธ์**
```
ยอดเงิน: 1500
จำนวนเงินต้องมากกว่า 0
Error: 'SafeAccount' object has no attribute '__balance'
```

### การใช้ `@property` (วิธีแบบ Pythonic)

```python
class Circle:
    def __init__(self, radius):
        self._radius = radius

    @property
    def radius(self):          # อ่านค่าเหมือน attribute ปกติ
        return self._radius

    @radius.setter
    def radius(self, value):   # ตั้งค่าพร้อมตรวจสอบ
        if value <= 0:
            raise ValueError("รัศมีต้องมากกว่า 0")
        self._radius = value

    @property
    def area(self):
        return 3.14159 * self._radius ** 2

c = Circle(5)
print("รัศมี:", c.radius)
print("พื้นที่:", round(c.area, 2))

c.radius = 10
print("พื้นที่ใหม่:", round(c.area, 2))

try:
    c.radius = -3
except ValueError as e:
    print("Error:", e)
```

**ผลลัพธ์**
```
รัศมี: 5
พื้นที่: 78.54
พื้นที่ใหม่: 314.16
Error: รัศมีต้องมากกว่า 0
```

---

## 8. Inheritance (การสืบทอด)

Class ลูก (Child) **สืบทอด** attribute และ method จาก Class แม่ (Parent) ได้ ช่วยลดการเขียนโค้ดซ้ำ

```python
# Class แม่
class Animal:
    def __init__(self, name):
        self.name = name

    def eat(self):
        print(f"{self.name} กำลังกินอาหาร")

    def speak(self):
        print(f"{self.name} ส่งเสียงร้อง")

# Class ลูก สืบทอดจาก Animal
class Dog(Animal):
    def speak(self):                 # Override: เขียนทับ method ของแม่
        print(f"{self.name}: โฮ่ง! โฮ่ง!")

class Cat(Animal):
    def __init__(self, name, color):
        super().__init__(name)       # เรียก __init__ ของแม่
        self.color = color

    def speak(self):
        print(f"{self.name} ({self.color}): เหมียว~")

dog = Dog("ถั่วแระ")
cat = Cat("มะลิ", "สีขาว")

dog.eat()      # ใช้ method ที่สืบทอดมา
dog.speak()    # ใช้ method ที่ override
cat.eat()
cat.speak()

# Polymorphism: เรียก speak() เหมือนกัน แต่ผลต่างกันตามชนิด object
print("--- Polymorphism ---")
for animal in [dog, cat, Animal("สัตว์ปริศนา")]:
    animal.speak()
```

**ผลลัพธ์**
```
ถั่วแระ กำลังกินอาหาร
ถั่วแระ: โฮ่ง! โฮ่ง!
มะลิ กำลังกินอาหาร
มะลิ (สีขาว): เหมียว~
--- Polymorphism ---
ถั่วแระ: โฮ่ง! โฮ่ง!
มะลิ (สีขาว): เหมียว~
สัตว์ปริศนา ส่งเสียงร้อง
```

---

## 9. ประยุกต์: เขียน Linked List ด้วย OOP

ในตัวอย่าง Linked List แบบฟังก์ชัน เรามี `Node` เป็น class แต่ `insert_after` และ `print_list` ยังเป็นฟังก์ชันแยก ซึ่งต้องส่ง `head` เข้าไปทุกครั้ง

เมื่อใช้ OOP เราสามารถรวมทุกอย่างไว้ใน class **`LinkedList`** ได้ ทำให้โค้ดเป็นระเบียบกว่า

### 9.1 โค้ดแบบฟังก์ชัน (ตัวอย่างเดิม)

```python
# สร้าง Node
class Node:
    def __init__(self, data):
        self.data = data
        self.next = None

# ฟังก์ชันแทรกข้อมูลระหว่าง Node
def insert_after(head, target_value, new_data):
    current = head
    while current is not None:
        if current.data == target_value:
            new_node = Node(new_data)
            new_node.next = current.next
            current.next = new_node
            print(f"แทรก {new_data} ต่อจาก {target_value} สำเร็จ!")
            return
        current = current.next

# ฟังก์ชัน Print Linked Lists
def print_list(head):
    current = head
    while current is not None:
        print(current.data, end=" -> ")
        current = current.next
    print("None")

# ==========================================
# ทดสอบการใช้งาน
# ==========================================
head = Node(10)
node2 = Node(20)
node3 = Node(30)

head.next = node2
node2.next = node3

print_list(head)
insert_after(head, 20, 25)
print_list(head)
```

**ผลลัพธ์**
```
10 -> 20 -> 30 -> None
แทรก 25 ต่อจาก 20 สำเร็จ!
10 -> 20 -> 25 -> 30 -> None
```

### 9.2 โค้ดแบบ OOP (รวมเป็น Class LinkedList)

```python
# Class Node: เก็บข้อมูล 1 ช่อง และตัวชี้ไปช่องถัดไป
class Node:
    def __init__(self, data):
        self.data = data
        self.next = None

# Class LinkedList: จัดการ Node ทั้งหมดในที่เดียว
class LinkedList:
    def __init__(self):
        self.head = None          # เริ่มต้นเป็น list ว่าง

    # เพิ่มข้อมูลท้ายสุด
    def append(self, data):
        new_node = Node(data)
        if self.head is None:     # ถ้า list ว่าง ให้ node ใหม่เป็น head
            self.head = new_node
            return
        current = self.head
        while current.next is not None:
            current = current.next
        current.next = new_node

    # แทรกข้อมูลต่อจากค่าที่กำหนด
    def insert_after(self, target_value, new_data):
        current = self.head
        while current is not None:
            if current.data == target_value:
                new_node = Node(new_data)
                new_node.next = current.next
                current.next = new_node
                print(f"แทรก {new_data} ต่อจาก {target_value} สำเร็จ!")
                return
            current = current.next
        print(f"ไม่พบค่า {target_value} ใน list")

    # ค้นหาข้อมูล
    def search(self, value):
        current = self.head
        while current is not None:
            if current.data == value:
                return True
            current = current.next
        return False

    # นับจำนวน Node
    def size(self):
        count = 0
        current = self.head
        while current is not None:
            count += 1
            current = current.next
        return count

    # แสดงผล (ใช้ __str__ เพื่อให้ print(my_list) ได้เลย)
    def __str__(self):
        result = ""
        current = self.head
        while current is not None:
            result += f"{current.data} -> "
            current = current.next
        return result + "None"

# ==========================================
# ทดสอบการใช้งาน
# ==========================================
my_list = LinkedList()
my_list.append(10)
my_list.append(20)
my_list.append(30)

print("ก่อนแทรก :", my_list)

my_list.insert_after(20, 25)
print("หลังแทรก :", my_list)

my_list.insert_after(99, 1)       # ไม่พบค่า 99

print("มี 25 ไหม?  ", my_list.search(25))
print("มี 100 ไหม? ", my_list.search(100))
print("จำนวน Node  :", my_list.size())
```

**ผลลัพธ์**
```
ก่อนแทรก : 10 -> 20 -> 30 -> None
แทรก 25 ต่อจาก 20 สำเร็จ!
หลังแทรก : 10 -> 20 -> 25 -> 30 -> None
ไม่พบค่า 99 ใน list
มี 25 ไหม?   True
มี 100 ไหม?  False
จำนวน Node  : 4
```

**เปรียบเทียบสองแบบ**

| หัวข้อ | แบบฟังก์ชัน | แบบ OOP |
|---|---|---|
| การเก็บ `head` | ต้องส่ง `head` ทุกครั้ง | เก็บใน `self.head` ของ object |
| การต่อ Node | ต่อมือทีละตัว (`head.next = node2`) | เรียก `append()` |
| การแสดงผล | `print_list(head)` | `print(my_list)` |
| การจัดระเบียบ | ฟังก์ชันกระจัดกระจาย | รวมอยู่ใน class เดียว |

---

## 10. แบบฝึกหัด

### ข้อ 1: Class `Student`
สร้าง class `Student` ที่มี attribute `name`, `scores` (list ของคะแนน) และ method
- `add_score(score)` เพิ่มคะแนน
- `average()` คืนค่าเฉลี่ย
- `__str__()` แสดงชื่อและคะแนนเฉลี่ย

### ข้อ 2: Class `Counter`
สร้าง class `Counter` ที่มี method `increase()`, `decrease()`, `reset()` และ `show()`

### ข้อ 3: Inheritance
สร้าง class แม่ `Shape` ที่มี method `area()` แล้วสร้าง class ลูก `Square` และ `Circle` ที่ override `area()`

### ข้อ 4: Linked List
เพิ่ม method ใน class `LinkedList` ได้แก่
- `prepend(data)` เพิ่มข้อมูลที่หน้าสุด
- `delete(value)` ลบ Node ที่มีค่าตามที่กำหนด

---

### เฉลยแบบฝึกหัด

```python
# ---------- ข้อ 1 ----------
class Student:
    def __init__(self, name):
        self.name = name
        self.scores = []

    def add_score(self, score):
        self.scores.append(score)

    def average(self):
        if len(self.scores) == 0:
            return 0
        return sum(self.scores) / len(self.scores)

    def __str__(self):
        return f"{self.name} คะแนนเฉลี่ย {self.average():.2f}"

s = Student("แอน")
s.add_score(80)
s.add_score(90)
s.add_score(75)
print(s)

# ---------- ข้อ 2 ----------
class Counter:
    def __init__(self):
        self.value = 0

    def increase(self):
        self.value += 1

    def decrease(self):
        self.value -= 1

    def reset(self):
        self.value = 0

    def show(self):
        print("ค่าปัจจุบัน:", self.value)

c = Counter()
c.increase()
c.increase()
c.decrease()
c.show()
c.reset()
c.show()

# ---------- ข้อ 3 ----------
class Shape:
    def area(self):
        return 0

class Square(Shape):
    def __init__(self, side):
        self.side = side

    def area(self):
        return self.side ** 2

class Circle(Shape):
    def __init__(self, radius):
        self.radius = radius

    def area(self):
        return 3.14159 * self.radius ** 2

for shape in [Square(4), Circle(3)]:
    print(type(shape).__name__, "พื้นที่ =", round(shape.area(), 2))

# ---------- ข้อ 4 ----------
class Node:
    def __init__(self, data):
        self.data = data
        self.next = None

class LinkedList:
    def __init__(self):
        self.head = None

    def append(self, data):
        new_node = Node(data)
        if self.head is None:
            self.head = new_node
            return
        current = self.head
        while current.next is not None:
            current = current.next
        current.next = new_node

    def prepend(self, data):
        new_node = Node(data)
        new_node.next = self.head
        self.head = new_node

    def delete(self, value):
        if self.head is None:
            return
        # กรณีลบ head
        if self.head.data == value:
            self.head = self.head.next
            return
        current = self.head
        while current.next is not None:
            if current.next.data == value:
                current.next = current.next.next
                return
            current = current.next
        print(f"ไม่พบค่า {value}")

    def __str__(self):
        result = ""
        current = self.head
        while current is not None:
            result += f"{current.data} -> "
            current = current.next
        return result + "None"

ll = LinkedList()
ll.append(20)
ll.append(30)
ll.prepend(10)
print(ll)       # 10 -> 20 -> 30 -> None
ll.delete(20)
print(ll)       # 10 -> 30 -> None
ll.delete(99)   # ไม่พบค่า 99
```

---

## สรุปแนวคิดสำคัญ

| คำศัพท์ | ความหมายสั้น ๆ |
|---|---|
| **Class** | แม่แบบสำหรับสร้าง object |
| **Object / Instance** | ของจริงที่สร้างจาก class |
| **Attribute** | ข้อมูลที่เก็บใน object |
| **Method** | ฟังก์ชันที่อยู่ใน class |
| **`self`** | ตัวแทน object ที่กำลังเรียกใช้งาน |
| **`__init__`** | Constructor ตั้งค่าเริ่มต้นตอนสร้าง object |
| **`__str__`** | กำหนดข้อความเมื่อ `print(object)` |
| **Encapsulation** | ซ่อน/ปกป้องข้อมูลภายใน object |
| **Inheritance** | class ลูกสืบทอดจาก class แม่ |
| **Polymorphism** | เรียก method ชื่อเดียวกัน แต่ทำงานต่างกันตามชนิด object |
