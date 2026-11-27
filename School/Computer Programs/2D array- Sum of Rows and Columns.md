Question:
![[IMG_20240827_213145~2.jpg]]
Solution:
```java
import java.util.Scanner;
class sumRC
{
    static void main()
    {
        Scanner sc=new Scanner(System.in);
        System.out.print("Enter the values of m & n:");
        int m=sc.nextInt();
        int n=sc.nextInt();
        int arr[][]=new int[m][n];
        for(int r=0;r<m-1;r++)
        {
            for(int c=0; c<n-1; c++)
            {
                System.out.print("Enter the element: ");
                arr[r][c]=sc.nextInt();
            }
        }
        System.out.println("The given array looks like:");
        for(int r=0;r<m;r++)
        {
            for(int c=0; c<n; c++)
                System.out.print(arr[r][c]+"\t");
            System.out.println();
        }
        for(int c=0;c<n-1;c++)
         for(int r=0;r<m-1; r++)
          arr[m-1][c]+=arr[r][c];
        for(int r=0;r<m-1;r++)
         for(int c=0;c<n-1; c++)
          arr[r][n-1]+=arr[r][c];
        System.out.println("The final array looks like:");
        for(int r=0;r<m;r++)
        {
            for(int c=0; c<n; c++)
                System.out.print(arr[r][c]+"\t");
            System.out.println();
        }
    }
}