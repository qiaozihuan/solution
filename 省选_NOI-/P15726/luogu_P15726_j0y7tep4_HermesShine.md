## 题目思路

1. 对比括号匹配，应用大根堆维护左括号；
2. 基础贪心，当遇到右括号时，检查其与堆顶的左括号的价值和是否为正，是则选择；
3. 基础贪心的漏洞在于当前的右括号不因该匹配，需要反悔；
4.  反悔时，本质是更大收益的右括号替换了之前更小收益的右括号；
5.  当右括号匹配时，虚拟一个价值为相反数的左括号入堆，之后选取的虚拟左括号就是撤销右括号。

## 正确代码

```cpp
#include <iostream>
#include <queue>
using namespace std;
using ll = long long;

const int MAXN = 300005;
char s[MAXN];
ll c[MAXN];

priority_queue<ll> heap;

int main()
{
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    
    int n;
    cin >> n >> (s + 1);
    for (int i = 1; i <= n; ++i)
        cin >> c[i];
    
    ll sum = 0;
    for (int i = 1; i <= n; i++)
    {
        if (s[i] == '(')
        {
            heap.push(c[i]);
        }
        else
        {
            if (heap.empty()) continue;
            ll topv = heap.top();
            if (topv + c[i] > 0)
            {
                sum += topv + c[i];
                heap.pop();
                heap.push(-c[i]);
            }
        }
    }
    cout << sum << '\n';
    return 0;
}
```
