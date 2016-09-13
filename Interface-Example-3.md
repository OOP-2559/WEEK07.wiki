#ตัวอย่าง IProgrammer

สมมุติว่ามีคนอยู่ 2 ประเภทคือคนธรรมดากับโปรแกรมเมอร์

คนทั้งสองประเภทนี้สามารถเขียนโปรแกรมได้เหมือนกัน แต่จะมีความสามารถในการเขียนโปรแกรมที่แตกต่างกัน<br>
คนหนึ่งเขียนแบบธรรมดาคนหนึ่งเขียนอย่างเทพ<br>
ให้สร้าง interface ที่ชื่อว่า IProgrammable  และอิมพลีเมนท์ที่คลาสลูก 2 คลาส คือคลาส Person และ คลาส Programmer<br>

**ส่วนของ interface**
```csharp
public interface IProgrammable
{
    void Programming();
}
```
**ส่วนของคลาส Person**
```csharp
class Person : IProgrammable
{
    public void Programming()
    {
        MessageBox.Show("เขียนโปรแกรมแบบธรรมดาๆ ");
    }
}
```

**ส่วนของคลาส Programmer**

```csharp
class Programmer : IProgrammable
    {
        public void Programming()
        {
            MessageBox.Show("เขียนโปรแกรมอย่างเทพ");
        }
    }
```


**ส่วนของ Main()**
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
            p.Programming();
        }

        private void button2_Click(object sender, EventArgs e)
        {
            Programmer p = new Programmer();
            p.Programming();
        }
    }
```





