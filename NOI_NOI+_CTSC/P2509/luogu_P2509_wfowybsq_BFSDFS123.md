大模拟题。考虑到鸭棋已经降蓝，虽然这题细节较多，但是代码难度不大（大虚），也可以考虑降蓝。

大模拟题直接按照题面模拟即可。

注意以下细节：

- 若 IF 语句后与 ELSE 语句后同时对某变量进行了赋值，**且在 IF 与 ELSE 内均没有 RETURN**，则在这个 IF 与 ELSE 的 END IF 后，这个变量也是被视为赋值了的。

举例：

```
PARAM A
IF A = 3 THEN
B = 2
ELSE
B = 3
END IF
RETURN B
```

此时 ``RETURN B`` 视为合法。

- 若 IF 语句后与 ELSE 语句后同时执行了 RETURN，那么在 IF 与 ELSE 的 END IF 后的所有语句将不会被执行。

举例：
```
PARAM A
IF A = 3 THEN
RETURN 3
ELSE
RETURN 4
END IF
RETURN C
```
此时 ``RETURN C`` 不会被执行，应当输出 ``unreachable code``。

- 如果在 IF 与 ELSE 中，有一个 RETURN 而另一个没有 RETURN。则未 RETURN 的模块后的所有赋值会延续到 END IF 后。

举例：
```
PARAM A 
IF A = 3 THEN
RETURN 4
ELSE
C = 3
END IF
RETURN C
```

此时 ``RETURN C`` 视为合法。

- 一行内出现多个未赋值变量，只输出一个。
- ELSE 和 END IF 即使不能执行，也不能输出。

[代码](https://www.luogu.com.cn/paste/i6zaimrw)。

感觉不是很难调试？为了让调试更加方便，给出几组样例。

**Input #1**

```
PARAM A B C D
A = B + C
C = B + D
IF C = 3 THEN
D = 5
RETURN E
ELSE
E = D
END IF
RETURN E
```

**Output #1**

```
Line 6: variable E might not have been initialized
```

**Input #2**

```
PARAM A B C
A = B + D
A = D + D
IF C = 3 THEN
D = 4
E = D + 5
RETURN D
ELSE
K = 8
V = K + C
END IF
RETURN K
RETURN V
```

**Output #2**
```
Line 2: variable D might not have been initialized
Line 3: variable D might not have been initialized
Line 13: unreachable code
```
