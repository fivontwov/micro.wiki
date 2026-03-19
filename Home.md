Nếu bạn in trực tiếp một mảng bằng System.out.println(arr); → sẽ ra địa chỉ kiểu [I@xxxx (không đẹp).

Muốn in nội dung mảng, ta dùng Arrays.toString(arr) → kết quả sẽ có dấu ngoặc vuông [].
```
int[] arr = {1,2,3};
System.out.println(Arrays.toString(arr)); // [1, 2, 3]
```
[] → Array, List, Set (các cấu trúc tuyến tính).

{} → Map (các cặp key-value).
```
List<Integer> list = Arrays.asList(1,2,3);
System.out.println(list); // [1, 2, 3]

Set<String> set = new HashSet<>(Arrays.asList("a","b"));
System.out.println(set); // [a, b]
Map<String,Integer> map = new HashMap<>();
map.put("apple",3);
map.put("banana",5);
System.out.println(map); // {apple=3, banana=5}

```
# Non-Primitive

## Collection interface

### List interface

#### `ArrayList` Implementation

<details>
<summary>ArrayList Code</summary>

```
package org.example;
import java.util.*;

public class Main {
    public static void main(String[] args) {
        List<Integer> arrList = new ArrayList<>();
        arrList.add(10);
        arrList.add(20);
        arrList.add(1, 15); // chèn vào index 1
        System.out.println("List: " + arrList);

        int removed = arrList.remove(0);
        System.out.println("Removed: " + removed);

        arrList.set(0, 99);
        System.out.println("Updated: " + arrList);

        System.out.println("Contains 20? " + arrList.contains(20));
        System.out.println("vị trí thứ 0 " + arrList.get(0));
        System.out.println("Index of 99: " + arrList.indexOf(99));
        System.out.println("size: " + arrList.size());
        System.out.println("IsEmpty: " + arrList.isEmpty());
        Integer[] primArr = arrList.toArray(new Integer[0]);
        for (Integer ar:primArr){
            System.out.println(ar);
        }

        Collections.sort(arrList, (a, b) -> a-b);
        System.out.println("Sorted desc: " + arrList);
    }
}

```
</details>


### Set interface

#### `HashSet` implementation
<details>
<summary>HashSet Code</summary>

```
package org.example;
import java.util.*;

public class Main {
    public static void main(String[] args) {
        Set<Integer> set = new HashSet<>();
        set.add(5);
        boolean setDoesNotContainNum = set.add(10);
        System.out.println("Set: " + set);
        System.out.println("chưa contain trước đó đk: " + setDoesNotContainNum);

//Kiểu add, remove được không
        boolean removed = set.remove(5);
        System.out.println("Removed 5? " + removed);

        System.out.println("Contains 10? " + set.contains(10));
        System.out.println("Size: " + set.size());
        System.out.println("isEmpty: " + set.isEmpty());
        set.clear();
        System.out.println("set: " + set);

    }
}

```
</details>


### Map Interface

#### `HashMap` implementation
<details>
<summary>HashMap code</summary>

```
package org.example;
import java.util.*;

public class Main {
    public static void main(String[] args) {
        Map<String, Integer> map = new HashMap<>();
        map.put("apple", 3);
        map.put("banana", 5);
        System.out.println("Map: " + map);

        int val = map.getOrDefault("apple", 0);
        System.out.println("Apple count: " + val);

        int el = map.get("banana");
        System.out.println("Get key banana: " + el);

        boolean contains = map.containsKey("banana");
        System.out.println("Contain key banana: " + contains);


        map.remove("banana");
        System.out.println("After remove: " + map);

        // Counter cho string
        String str = "leetcode";
        Map<Character, Integer> freq = new HashMap<>();
        for (char c : str.toCharArray()) {
            freq.put(c, freq.getOrDefault(c, 0) + 1);
        }
        System.out.println("Freq: " + freq);

        freq.clear();
        System.out.println("Freq after clear: " + freq);

    }
}

```
</details>

<details>
<summary>Output map</summary>

Map: {banana=5, apple=3}
Apple count: 3
Get key banana: 5
Contain key banana: true
After remove: {apple=3}
Freq: {c=1, t=1, d=1, e=3, l=1, o=1}
Freq after clear: {}

</details>

Create a counter for letters in a string
```
Map<Character, Integer> freq = new HashMap<>();
for(char c: str.toCharArray()){
    freq.put(c, freq.getOrDefault(c, 0) + 1);
}
```

Delete an element with key k1 //trả về value của key xóa
```
D deletedEl =  map.remove(k1);
```

Get the size of the map
```
int size = map.size();
```

Check for Empty
```
boolean isEmpty = map.isEmpty();
```



In graph problem, when building adjacecy list from an edge List
```
Map<Integer, List<Integer>> graph = new HashMap<>();
for(int[] edge: edgeList){
    graph.computeIfAbsent(edge[0], val -> new ArrayList<>()).add(edge[1]);
}
```


### Queue Interface

#### `LinkedList` implementation (deque)

Definition
```
Queue<Integers> queue = new LinkedList<>();
```

Insert an element
```
queue.add(num);
```

Delete element (the head), and returns it, it returns `null` if the queue is empty
```
E head = queue.poll();
```

Retrieve but does not remove the head of the queue
```
E head = queue.peek();
```

Get the size of the list
```
int size = queue.size();
```

Check for Empty
```
boolean isEmpty = queue.isEmpty();
```

##### `PriorityQueue` implementation (priority queue / heap)

Definition
```
Queue<Integers> heap = new PiorityQueue<>();
```

Insert an element
```
heap.add(num);
```

Delete element (the head)
```
E head = heap.poll();
```

Retrieve but not remove the head of the priority queue
```
E head = heap.peek();
```

Get the size of the list
```
int size = heap.size();
```

Check for Empty
```
boolean isEmpty = heap.isEmpty();
```

#### Deque Interface

##### `ArrayDeque` implementation (stack)

Definition
```
Deque<Integer> stack = new ArrayDeque<>();
```

Insert an element
```
boolean changed = stack.add(num); // it returns true if this collection is changed
boolean changed = stack.addLast(num); // it returns true if this collections is changed
```

Delete element (the last)
```
E lastElement = stack.pop();
```

Retrieve the last element but does not remove it
```
E lastElement = stack.peekLast();
```

Get the size of the list
```
int size = stack.size();
```

Check for Empty
```
boolean isEmpty = stack.isEmpty();
```

##### `ArrayDeque` implementation (deque)

Definition
```
Deque<Integer> deque = new ArrayDeque<>(); // preferred
```

Insert an element
```
boolean changed = stack.add(num);
boolean changed = stack.addFirst(num);
```

Delete the first element
```
E firstElement = stack.poll();
E firstElement = stack.pollFirst();
```

Retrieve but not remove the first element
```
E firstElement = stack.peekFirst();
E firstElement = stack.peek();
```

Get the size of the list
```
int size = stack.size();
```

Check for Empty
```
boolean isEmpty = stack.isEmpty();
```

# String and Character

## `String`

Definition
```
String str = new String();
```

Check the size
```
int size = str.length();
```

Convert to char array
```
char arrChar[] = str.toCharArray();
```




To lowercase
```
String newString = str.toLowerCase(); // str is invariated
```

To uppercase
```
String newString = str.toUpperCase(); // str is invariated
```

Replace all occurence of 'dog' with 'cat'
```
String newString = str.replaceAll('dog', 'cat'); //str is invariated
```

Concatenation
```
String a = "Hello ";
String b = " world";
a += b; // Hello world;
```

## `StringBuilder`

Definition
```
StringBuilder sb = new StringBuilder();
StringBuilder sb = new StringBuilder(n); // with capacity of int n
```

Add something to the stringbuilder, char, Character, int, Integer etc..., it returns a reference to the stringbuilder itself
```
sb.append("hello"); // "hello"
sb.append(4); // "hello4"
```

Return the string
```
String str = sb.toString();
```

## `Character`

Check if character c is a letter
```
boolean isLetter = Character.isLetter(c);
```

Check if character c is alphabetic
```
boolean isAlphabetic = Character.isAlphabetic(c); // i.e. 'V' as roman number is alphabetic but it is not letter
```

Check if character c is uppercase
```
boolean isUpperCase = Character.isUpperCase(c);
```

Check if character c is lowercase
```
boolean isLowerCase = Character.isLowerCase(c);
```

Check if character c is digit
```
boolean isDigit = Character.isDigit(c);
```

Change case without built-in functions
```
char cLower = (char)(c | ' '); // change the c char to lowercase
char cUpper = (char)(c & '_'); // change the c char to uppercase
```

# Primitive 

## Array

Definition array of int of size n
```
int arr[] = new int[n];
```

Insert or update an element at index i
```
arr[i] = v1
```

Get an element at index i
```
int num = arr[i];
```

Get the size of the array
```
int size = arr.length;
```

Fill the entire array with a value v1
```
Arrays.fill(arr, v1);
```

Cast to a List, i.e. int[] -> ArrayList<Integer>
```
List<T> arrList = Arrays.asList(arr);
```

Sorting
```
Arrays.sort(arr; // Ascending
Arrays.sort(arr, (a, b) -> b-a); // Descending
Arrays.sort(arr2D, (a, b) -> a[0]-b[0]) //sort 2d array by the first element only
Arrays.sort(arr2D, (a, b) -> {
    if(a[0] == b[0]) return b[1]-a[1];
    return a[0]-b[0];
}); //sort 2d array by the first element and by the second reverse element (usefull for intervals)
```
