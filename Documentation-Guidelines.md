## Common Code
All code should always be written in a way, that the purpose of the code is revealed on the first sight.
This means that for example the purpose of a defined function should be entirely clear after just reading its name.
The same is true for variables.
If, in some cases, this is not possible, the function should be commented with a block comment like this:
<br>
```dart
/// Adds to integers [a] and [b] and returns their sum
int add(int a, int b) {
 return a + b;
}
```
For best practices, visit here [Documentation of Dart Code](https://dart.dev/guides/language/effective-dart/documentation).

Sometimes it is not intuitively clear why you are doing something the way you have done it.
In such cases, please add a short comment to explain your solution.

## Tools
Sometimes you will have to write additional libraries and tools, which just provide a few public functions to use and configure the tool.
In such cases, please document your tool on a new page in this wiki, to explain how your tool should be used and configured.
Otherwise, developers that are new to the project might not even know that your tool exist and could end up writing their own.
