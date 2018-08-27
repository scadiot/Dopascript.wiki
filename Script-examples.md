### This script resolve the famous fibonacci sequence
```javascript
function fibonacci(n) 
{
    var i, k, temp = 0
    var k = 1;

    while(k < n) {
        temp = i + j;
        i = j;
        j = temp;
        k = k + 1;
    }
    return i;
}

var f;
f = fibonacci(7);
print(f);
```