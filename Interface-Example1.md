#ตัวอย่าง Interface : Remote Control

ในชีวิตประจำวัน เราอาจพบเจอว่า มีวัตถุบางอย่าง ที่มีลักษณะการใช้งานร่วมกัน แต่การกระทำภายในอาจแตกต่างกัน
เช่นการใช้รีโมตคอนโทรลกับเครื่องรับโทรทัศน์หรือกับหลอดไฟ


<img src="https://github.com/OOP-2559/WEEK07/blob/master/imgs/Picture2.jpg" >
<img src="https://github.com/OOP-2559/WEEK07/blob/master/imgs/Picture3.jpg" >

<img src="https://github.com/OOP-2559/WEEK07/blob/master/imgs/Picture4.jpg" >

เราสามารถออกแบบแผนผังคลาสเพื่อแสดงการมีคุณสมบัติร่วม โดยการเขียนเป็น Interface ได้ดังรูป
<img src="https://github.com/OOP-2559/WEEK07/blob/master/imgs/Picture1.png" width="500">

และเขียน code ของส่วนต่างๆ ได้ดังนี้
#**Base class และ Interface**
## เครื่องรับโทรทัศน์
```csharp
class Television
{
    public int channel {get; set;}
}
```

## หลอดไฟตั้งโต๊ะ
```csharp
class Lamp
{
    public int status {get; set;}
}
```

## รีโมตคอลโทรล
```csharp
interface IRemoteControl
{
    void TurnOn();
    void TurnOff();
    void ChannelUp();
    void ChannelDown();
}
```
#**Derived classes**
## โทรทัศน์ (ยี่ห้อโซนี่)
```csharp
class SonyTV : Television, IRemoteControl
{
    void TurnOn() 
    { 
        Console.WriteLine("TV Turned On.");
    } 
    void TurnOff()
    { 
        Console.WriteLine("TV Turned Off.");
    }
    void ChannelUp()
    {
        channel++;
        Console.WriteLine("Channel up, current channel is {0}", channel);
    }
    void ChannelDown();
    {
        channel--;
        Console.WriteLine("Channel down, current channel is {0}", channel);
    }
}
```

