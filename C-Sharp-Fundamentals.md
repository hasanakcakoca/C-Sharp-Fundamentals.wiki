Welcome to the C-Sharp-Fundamentals wiki!




**Casting** ifadesi ne anlama gelir ?
Dönüştürme işlemidir.

`long deger1=100;
İnt deger2=(int)deger1;`


**Is** ve **As** operatörleri ne işe yarar ?


**as** referans tiplerde veriyi dönüştürürse veriyi, dönüştüremesse null değerini verir;

**is** dönüştürme işlemi yapılabilirse true, yapılamazsa false değeri döndürür.

`object obj=null;
string result= obj as string;
Console.WriteLine(result);
`


`
object[] values={"hasan",5,5.5,true,false,"veli"};
foreach(var item in values){
       if(item is string)
       {
       string value=item as string;
             Console.WriteLine("string-> " +value);
       }
 }
`

       `