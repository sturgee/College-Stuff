The program returns true if i=j and k=l.
```java
import java.util.Scanner;

class objects
{
    int c,d;
    objects(int i,int j)
    {
        c=i;
        d=j;
    }

    boolean equalsTo(objects ab)
    {
        return (ab.c == c && ab.d == d);
    }

    static void main()
    {
        Scanner sc = new Scanner(System.in);
        int i=sc.nextInt();
        int j=sc.nextInt();
        int k=sc.nextInt();
        int l=sc.nextInt();
        objects ob1 = new objects(i,k);
        objects ob2 = new objects(j,l);
        System.out.println("i==j && k==l:"+ ob1.equalsTo(ob2));
    }
}