注意到是不存在括号相嵌的，考虑直接一个一个模拟。

显然，为了找到最大值，可以使用一个大根堆来维护。\
当该字符为 `(` 时，直接将 $c$ 值加入堆即可。\
否则，如果该 $c$ 加上堆顶 $\gt 0$ 时，肯定**在当前**是不劣的，直接加上答案即可。

可是，上面的贪心显然是错误的，如下面这个样例：
```
4
()()
1 1 -1919810 114514
```
按照那个贪心答案是 $c_1 + c_2 = 2$，可显然正确结果应该是 $c_1 + c_4 = 114515$，所以我们要给一个反悔的机会。\
那该如何反悔呢？我们注意到反悔时当且仅当前面没有合适的 `(` 匹配且这个 $c$ 比前面的一个 `)` 的 $c$ 要更大，考虑在计算后将 $-c$ 也加入堆中，如果这个 $-c$ 之后在堆顶，就说明没有合适的 `(` 了，再判断 $-c$ 加上现在的 $c$ 是否 $\gt 0$ 也就是判断现在的 $c$ 是否比以前的大，正是我们需要的。

于是代码就出来了。

:::success[Code]
```cpp line-numbers
#include <iostream>
#include <queue>
using namespace std;
using ll = long long;

constexpr int MAXN = 3e5 + 10;

priority_queue<ll> qwq;
int n;
ll c[MAXN], res = 0;
char ch[MAXN];

int main() {
    ios :: sync_with_stdio(0);
    cin.tie(0), cout.tie(0);
    cin >> n;
    for (register int i = 1; i <= n; ++i) cin >> ch[i];
    for (register int i = 1; i <= n; ++i) cin >> c[i];

    for (register int i = 1; i <= n; ++i) 
        if (ch[i] == '(') qwq.push(c[i]);
        else {
            if (qwq.empty()) continue; // 防止 RE
            if (c[i] + qwq.top() > 0) 
                res += c[i] + qwq.top(), qwq.pop(), qwq.push(-c[i]);
        }

    cout << res;
    return 0;
}
```
:::
