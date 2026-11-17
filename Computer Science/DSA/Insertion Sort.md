Insertion sort works by placing in the correct spot the unsorted elements in an already sorted array.

## Algorithm
For a single dimensional array, to sort the elements without the use of an external array, insertion sort works as follows:

**Step 1.**
Split the array into two different parts. The first being the sorted part and the rest being the unsorted part.

Treat the first element of the array as the first part so that by definition it becomes the sorted array (as it only has one element).

**Step 2.**
The element right after the end of the sorted array (and the beginning of the unsorted array) is now taken as the key element.

This key element is now compared with the elements of the sorted array to insert into the proper place. This comparison is done right to left.

**Step 3.**
If the key element is less than (for non descending sorting) the element in the sorted array before it, the element is moved to the right and the key element is saved in the new position and  compared to the element to the left of the previous element.

This step is repeated so long as there are elements to the left of key and the element being compared to key is greater than key.

**Step 4.**
If the condition that there are no more elements to the left in the sorted array is reached, or the element to the left of key is lesser than key, the iteration stops and key is put into the new position making the array sorted again and one element longer.

```c
void sort(int data[], int size) {
    int i, j, key;
    for(j = 1; j < size; j++) {
        key = data[j];
        i = j - 1;
        while(i >= 0 && data[i] > key) {
            data[i + 1] = data[i];
            i--;
        }
        data[i + 1] = key;
    }
}
