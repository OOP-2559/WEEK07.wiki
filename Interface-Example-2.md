#สิ่งที่เคลื่อนที่ได้ (Movable things)

วัตถุ | วิธีการเคลื่อนไหว 
---- | -----|--- |
 คน - human | เดิน - walk() <br>วิ่ง - run() <br> ว่ายน้ำ - swim()   
 แมว - cat | เดิน - walk()<br> วิ่ง - run() 
 ปลา - fish | เดิน - walk() <br> ว่ายน้ำ - swim() 

ในการเขียนโปรแกรมเชิงวัตถุนั้น จะมีข้อดีอยู่อย่างหนึ่งก็คือ เราสามารถเพิ่มเติมความสามารถของวัตถุ โดยการสืบทอดความสามารถของ class ที่มีอยู่เดิม แล้วเพิ่มเติมความสามารถใหม่ๆเข้าไป  
 ส่วนในกรณีของกลุ่มวัตถุที่มีความสามารถที่คล้ายคลึงกัน เราก็จะนำความสามารถที่คล้ายกันนั้นไปไว้ที่คลาสแม่ เพื่อลดความซ้ำซ้อนในการเขียนโปรแกรม
แต่ในบางกรณี เราพบว่ากลุ่มของวัตถุมีพฤติกรรมคล้ายคลึงกันก็จริง แต่จะมีความแตกต่างกันในรายละเอียด

จากตารางข้างบนเราจะพบว่า "คน" สามารถเคลื่อนที่ไปบนบกโดยการเดินหรือวิ่งคล้าย "แมว" และสามารถเคลื่อนที่ไปในน้ำได้คล้ายคล้ายกับ "ปลา"

ดังนั้นก็จะเกิดคำถามที่ว่าเราควรจะรวมหรือแยกรายละเอียดเอาไว้ที่ class แม่หรือคลาสลูกกันแน่

## การออกแบบ Interface
เมื่อเราพิจารณา คน แมว และ ปลา จะพบว่ามีการเคลื่อนที่ได้ 3 รูปแบบคือเดินวิ่งและว่ายน้ำ
เราก็จะเขียนเมธอดที่เกี่ยวกับการเดินวิ่งและว่ายน้ำไว้ในส่วน interface
จากนั้นจึงเขียนรายละเอียดในการกระทำเหล่านั้นไว้ในคลาสลูกที่เหมาะสม

**Interface IMovable**
```csharp
    public interface IMovable
    {
        void Walk();
        void Run();
        void Swim();
    }
```

**Interface IMovable**
```csharp
    public interface IMovable
    {
        void Walk();
        void Run();
        void Swim();
    }
```

**คลาส Person**
```csharp
    public class Person : IMovable
    {
        public void Walk()
        {
            MessageBox.Show("คนเดิน 2 ขา");
        }
        public void Run()
        {
            MessageBox.Show("คนวิ่ง 2 ขา");
        }
        public void Swim()
        {
            MessageBox.Show("คนว่ายน้ำ");
        }
    }
```
**คลาส Cat**
```csharp
    public class Cat : IMovable
    {
        public void Walk()
        {
            MessageBox.Show("แมวเดิน 4 ขา");
        }
        public void Run()
        {
            MessageBox.Show("แมววิ่ง 4 ขา");
        }
        public void Swim()
        {
            MessageBox.Show("แมวไม่ชอบน้ำ");
        }
    }
```
**คลาส Fish**
```csharp
public class Fish : IMovable
    {
        public void Walk()
        {
            MessageBox.Show("ปลาเดินไม่ได้ ยกเว้นปลาตีน");
        }
        public void Run()
        {
            MessageBox.Show("ปลาวิ่งไม่ได้");
        }
        public void Swim()
        {
            MessageBox.Show("ปลาว่ายน้ำ");
        }
    }
```

**โปรแกรมหลัก**
```csharp
   public partial class Form1 : Form
    {
        public Form1()
        {
            InitializeComponent();
        }

        private void button1_Click(object sender, EventArgs e)
        {
            Person p = new Person();
            p.Walk();
        }

        private void button2_Click(object sender, EventArgs e)
        {
            Person p = new Person();
            p.Run();
        }

        private void button3_Click(object sender, EventArgs e)
        {
            Person p = new Person();
            p.Swim();
        }

        private void button4_Click(object sender, EventArgs e)
        {
            Cat c = new Cat();
            c.Walk();
        }

        private void button5_Click(object sender, EventArgs e)
        {
            Cat c = new Cat();
            c.Run();
        }

        private void button6_Click(object sender, EventArgs e)
        {
            Cat c = new Cat();
            c.Swim();
        }

        private void button7_Click(object sender, EventArgs e)
        {
            Fish f = new Fish();
            f.Walk();
        }

        private void button8_Click(object sender, EventArgs e)
        {
            Fish f = new Fish();
            f.Run();
        }

        private void button9_Click(object sender, EventArgs e)
        {
            Fish f = new Fish();
            f.Swim();
        }
    }
```

ในการเขียน interface นั้นคลาสลูกจะต้องรับผิดชอบในการ implement ส่วนของ code เอง 
ซึ่งต่างจากการสืบทอดคลาสแบบทั่วไป ที่ส่วนของ implement อยู่ในคลาสแม่
 
ในการใช้งาน Interface นี้คลาสลูกต่างๆ จึงมีความสามารถของตนเอง 
โดยไม่ต้องทำการ override เมธอดในคลาสแม่ (ซึ่งในที่นี้ก็หมายถึงอินเตอร์เฟสนั้นเอง)
