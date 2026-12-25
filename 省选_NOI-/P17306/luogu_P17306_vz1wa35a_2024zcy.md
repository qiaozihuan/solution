[Easy 做法和证明见本文](https://www.luogu.com.cn/article/i5p4tq6m)

## 考场思路

**本体唯一增加的限制是方案数不能超过 $10n$**。

Easy 做法我使用的方案数仅花费 $10n+2$ 步。

### Easy 方案

```cpp
#include <bits/stdc++.h>
using namespace std;
int main() {
    ios::sync_with_stdio(0);
    cin.tie(0);
    int n;
    cin >> n;
    string s;
    for (int i = 0; i < n; i ++ ) s += "RDLD";
    for (int i = 0; i < n; i ++ ) s += "URRD";
    s.append(n, 'L');
    s += "DL";
    s.append(n, 'D');
    cout << s.size() << '\n' << s;
    return 0;
}
```

考场重构实在想不出来，决定冒险偷鸡，于是就把 Easy 做法的最后两步删掉。

![](https://cdn.luogu.com.cn/upload/image_hosting/9i650hkd.png)

如你所见，就 AC 了。

赛后我尝试证明。

### 证明

其余部分和 Easy 一样不多赘述，这里跟偏向于为什么可以删最后两步。

#### step 1：
RDLD 操作 $n$ 次。

如果正下方是障碍，则先向右绕开，再向下，再向左，最后向下。由于同一行只有一个障碍，右侧格子一定可以通行；若仍受阻，则继续下一个块。重复 $n$ 次后，Yuki 不会被任何障碍困在第一行附近，且行号至少推进到第 2 行。

#### step 2：
URRD 操作 $n$ 次。

该阶段用于处理第一阶段可能遇到的“拐角”型障碍。它从右向左绕过一些可能遗留的障碍，进一步向下推进。执行完后，Yuki 的行号至少为 3，并且已经遍历了足够多的列，确保没有障碍能阻挡后续的连续下移。

#### step3：
L 操作 $n$ 次，DL 操作 1 次，D 操作 $n-2$ 次。
 
此时 Yuki 位于某行 $r \geq 3$。

连续向左 $n$ 步，如果遇到当前行的障碍，则停在障碍右侧。

随后执行 DL：先尝试向下，再向左一格。这样可以将当前位置移动到某个列的障碍上方，并越过它。

最后连续向下 $n−2$ 步。由于存在空列，且前面的操作已经保证当前位置所在列要么是空列，要么该列的障碍已经在当前位置上方，因此连续向下不会再次被阻挡，最终一定到达第 $n+1$ 行。

总步数为 $10n$，在题目限制范围内。

若有纰漏望指出，不胜感激。

## code

```cpp
#include <bits/stdc++.h>
using namespace std;
int main() {
    ios::sync_with_stdio(0);
    cin.tie(0);
    int n;
    cin >> n;
    string s;
    for (int i = 0; i < n; i ++ ) s += "RDLD";
    for (int i = 0; i < n; i ++ ) s += "URRD";
    s.append(n, 'L');
    s += "DL";
    s.append(n - 2, 'D');
    cout << s.size() << '\n' << s;
    return 0;
}
```

-Goodbye-
