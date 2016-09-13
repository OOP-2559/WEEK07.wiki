#Interface ของ .NET Framework
นอกจากการที่เราสามารถสร้าง interface เองแล้วได้ .NET framework ยังมี interface ให้ใช้จำนวนมาก<br> 
ในตอนนี้ขอแนะนำ interface 2 ตัวคือ [IComparable](https://msdn.microsoft.com/en-us/library/system.icomparable(v=vs.110).aspx) และ [IComparer](https://msdn.microsoft.com/en-us/library/system.collections.icomparer(v=vs.110).aspx)

**คลาส student ที่สามารถเปรียบเทียบรหัสนักศึกษาได้**
```csharp
class Student : IComparable<Student>
    {
        public int ID { get; set; }
        public string Name { get; set; }
        public int CompareTo(Student other)
        {
            return other.ID.CompareTo(this.ID);
        }
    }
```
**Main()**
```csharp
   public partial class Form1 : Form
    {
        List<Student> engedu;
        public Form1()
        {
            InitializeComponent();
            engedu = new List<Student>();
            dataGridView1.DataSource = engedu;

        }

        private void button1_Click(object sender, EventArgs e)
        {
            engedu.Add(new Student() { Name = textBox1.Text, ID = Convert.ToInt32(textBox2.Text)});
            dataGridView1.DataSource = null;
            dataGridView1.DataSource = engedu;    
        }

        private void button2_Click(object sender, EventArgs e)
        {
            engedu.Sort();
            dataGridView1.DataSource = null;
            dataGridView1.DataSource = engedu;
        }
    }
```