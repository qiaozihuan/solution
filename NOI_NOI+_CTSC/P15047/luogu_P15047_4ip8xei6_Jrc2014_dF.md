## P15047 铁路 题解

### 思路

我们充分发扬一下人类智慧就可以发现，$k=1$ 时显然无解，而 $k=2$ 时设两种颜色分别有 $a$ 和 $b$（$a\ge b$）种，考虑继续分类。

1. $a=b$。此时显然无解。因为上下的两颜色差一定都是奇数，加起来是偶数，而去掉中间那个后，两边的差是 $1$，显然无解。
2. $a=b+1$。考虑让 $b$ 做中心，两边的 $a$ 和 $b$ 交替排列即可。注意 $n=5$ 时因为两边都要至少两个故无法分配。
3. $a>b+1$。显然无解，因为怎么排都一定会有两个 $a$ 在一起。由此，我们还有一个更强的结论：如果最多的颜色有超过 $\lceil n/2\rceil$ 个，则无解。

下面分析 $k \ge 3$ 时的情况。首先把无解特判掉，然后考虑贪心，先取最少的做中心，然后每次取数量最小的和数量最大的一起压到答案里，直到剩 $0$ 或 $1$ 个元素，这时分类讨论。

1. 剩 $0$ 个。直接把压进上部分答案里的最后四个一起放到下面即可。
2. 剩 $1$ 个。可以证明其数量一定是 $1$ 或 $2$，可以从上面吐一个分隔符过来分隔一下。

具体可以维护一个 set，每次把首位弹出来压进去然后判断数量，如果 $>0$ 就压回去。

### 正确性证明

1. 设中心颜色为 $X$。选取时 $X$ 一定是全局最少。进入循环后，它始终是最少的颜色，因此每轮必作为最小值被消耗，直至完全耗尽。故它不会作为最后剩的 $1\sim2$ 个，也不会和它们冲突。
2. 最后的时候如果剩一个，则它是上一轮压进栈的元素中的最大值，而弹出来作为分隔符的元素是那一轮的最小值，故不会冲突。
3. 把元素轮流压栈的过程中，最小值一定不断被其他元素消耗直至耗完，而这个过程中其他元素会轮流被消耗然后逐渐对齐，并且因为最多的元素的数量 $\le\lceil n/2\rceil$，故最后的两个元素最多差 $2$，于是最多剩 $2$ 个。

### 代码

本人语言能力可能比较差，看不懂的直接看代码吧。

```cpp
#include <bits/stdc++.h>
#define ll long long
#define endl "\n"
using namespace std;
int n, k, g, cnt[200005], rt;
struct cmp
{
    bool operator()(int x, int y)const {return (cnt[x] == cnt[y] ? x < y : cnt[x] < cnt[y]);}
};
set<int, cmp> s;
stack<int> ans, ans2;
int main()
{
    // freopen(".in", "r", stdin);
    // freopen(".out", "w", stdout);
    ios::sync_with_stdio(false);
    cin.tie(0), cout.tie(0);
    cin >> n >> k >> g;
    for (int i = 1; i <= n; i++)
    {
        int x;
        cin >> x;
        cnt[x]++;
    }
    if (k == 1)
    {
        cout << -1;
        return 0;
    }
    if (k == 2)
    {
        if (abs(cnt[1] - cnt[2]) != 1 || n == 5)
        {
            cout << -1;
            return 0;
        }
        cout << n - 4 << " " << 3 << endl;
        for (int i = 1; i <= n - 4; i++)
        {
            if (i % 2 == 1) cout << (cnt[1] > cnt[2] ? 1 : 2) << " ";
            else cout << (cnt[1] > cnt[2] ? 2 : 1) << " ";
        }
        cout << endl;
        cout << (cnt[1] > cnt[2] ? 2 : 1) << endl;
        cout << (cnt[1] > cnt[2] ? 1 : 2) << " ";
        cout << (cnt[1] > cnt[2] ? 2 : 1) << " ";
        cout << (cnt[1] > cnt[2] ? 1 : 2) << endl;
        return 0;
    }
    for (int i = 1; i <= k; i++) s.insert(i);
    if (cnt[*(--s.end())] > (n + 1) / 2)
    {
        cout << -1;
        return 0;
    }
    rt = *s.begin();
    if (--cnt[rt] == 0) s.erase(rt);
    while (s.size() >= 2)
    {
        int a = *s.begin(), b = *(--s.end());
        s.erase(a);
        s.erase(b);
        // cout << a << " " << b << endl;
        cnt[a]--;
        cnt[b]--;
        ans.push(b);
        ans.push(a);
        if (cnt[a] > 0) s.insert(a);
        if (cnt[b] > 0) s.insert(b);
    }
    if (s.size() == 1)
    {
        // cout << "A\n";
        int a = *s.begin(), x = cnt[a];
        if (x == 1)
        {
            ans2.push(a);
            ans2.push(ans.top());
            ans.pop();
        }
        else
        {
            ans2.push(a);
            ans2.push(ans.top());
            ans.pop();
            ans2.push(a);
        }
        // ans.push(ans.top());
    }
    else
    {
        // cout << "B\n";
        ans2.push(ans.top());
        ans.pop();
        ans2.push(ans.top());
        ans.pop();
    }
    cout << ans.size() << " " << ans2.size() << endl;
    while (!ans.empty())
    {
        cout << ans.top() << " ";
        ans.pop();
    }
    cout << endl;
    cout << rt << endl;
    while (!ans2.empty())
    {
        cout << ans2.top() << " ";
        ans2.pop();
    }
    cout << endl;
    return 0;
}
```
