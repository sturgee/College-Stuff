```java
import java.util.Scanner;
class spiral
{
 static void main(int m, int n, vector<vector<int> >& a)
 {
    Scanner sc = new Scanner(System.in);
    System.out.print("Enter n: ");
    int n = sc.nextInt();
    int a[][] = new int[n][n];
    int top = 0, bottom = n - 1, left = 0, right = n - 1;

    while (top <= bottom && left <= right) {
        
        for (int i = left; i <= right; ++i) {
            cout << a[top][i] << " ";
        }
        top++;

        // Print right column from top to bottom
        for (int i = top; i <= bottom; ++i) {
            cout << a[i][right] << " ";
        }
        right--;

        // Print bottom row from right to left (if exists)
        if (top <= bottom) {
            for (int i = right; i >= left; --i) {
                cout << a[bottom][i] << " ";
            }
            bottom--;
        }

        // Print left column from bottom to top (if exists)
        if (left <= right) {
            for (int i = bottom; i >= top; --i) {
                cout << a[i][left] << " ";
            }
            left++;
        }
    }
}

// Main function
int main()
{
    // Example matrix initialization
    vector<vector<int> > matrix = { { 1, 2, 3, 4 },
                                    { 5, 6, 7, 8 },
                                    { 9, 10, 11, 12 },
                                    { 13, 14, 15, 16 } };

    // Function call to print matrix elements in spiral
    // order
    spiralPrint(matrix.size(), matrix[0].size(), matrix);
    return 0;
}
```