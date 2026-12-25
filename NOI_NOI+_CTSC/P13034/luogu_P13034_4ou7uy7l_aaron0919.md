# [P13034 [GCJ 2021 #1C] Double or NOTing の题解](https://www.luogu.com.cn/problem/P13034)

前来开荒。

## 题意

可以取反（去**前导** $\textbf{0}$），加 $\textbf{0}$，问最少几次 $\textbf{S}\to\textbf{E}$。

## 分析

手玩样例可以发现，操作步骤可以拆解为：

1. 取若干次反，使得 $\textbf{S}$ 是 $\textbf{E}$ 的前缀；
2. 在步骤一中间和结束后加若干次 $\textbf{0}$。

考虑把两个操作拆开。

我们先预处理所有 $\textbf{S}$ 经过若干次取反后得到的字符串，容易证明这样的字符串数量是 $O(|\textbf{S}|)$ 的。

更准确的，记 $f(|\textbf{S}|)$ 为 $\textbf{S}$ 需要操作取反变为 $\textbf{0}$ 的次数，因为每次取反一定会删掉前导 $\textbf{1}$，长度会减小，所以 $f(|\textbf{S}|)\le|\textbf{S}|$，也就是 $\textbf{S}+\textbf{0}$ 的极长相同子串的个数。

把这些串拎出来后，设操作了 $cnt$ 次使得操作后的 $\textbf{S}$ 是 $\textbf{E}$ 的前缀，匹配成功的话我们计算未匹配的后缀 $\textbf{E'}$ 的 $f(|\textbf{E'}|)$，然后判断是否 $cnt\ge f(|\textbf{E'}|)$，如果是的话，就可行。

为什么这样是对的，因为观察发现如果已经匹配一段前缀后就不能取反了，否则就会破坏当前前缀匹配，如果未匹配后缀需要的取反次数大于 $cnt$，那么就无法在匹配前缀时取够反。

> 请原谅我语文不好。

## 实现

注意到长度很小，模拟即可。

特判一下 $\textbf{E}$ 可以由单个 $\textbf{0}$ 拼出来。

## Code

:::info[需要自取]

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;
#define int ll

const int N = 1e6 + 10;
const int INF = 1e18;
const int MOD = 998244353;
using it2 = array<int, 2>;

string s, e;

string noti(string x)
{
    string res;
    for (char ch : x)
    {
        res += (ch == '0' ? '1' : '0');
    }
    int pos = res.find('1');
    if (pos == string::npos)
    {
        return "0";
    }
    return res.substr(pos);
}

int neednot(string x)
{
    int res = 0;
    x += '0';
    for (int i = x.size() - 2; i >= 0; --i)
    {
        res += x[i] != x[i + 1];
    }
    return res;
}

it2 match(string x, string y)
{
    it2 res{INF, 0};
    while (x != "0")
    {
        if (x == y.substr(0, x.size()) && res[1] >= neednot(y.substr(x.size())))
        {
            res[0] = res[1] + y.size() - x.size();
            return res;
        }
        x = noti(x);
        ++res[1];
    }
    return res;
}

signed main()
{
    cin.tie(0)->sync_with_stdio(false), cout.setf(ios::fixed), cout.precision(10);

    int T;
    cin >> T;
    for (int _ = 1; _ <= T; ++_)
    {
        cin >> s >> e;
        auto [res, cnt] = match(s, e);
        if (res < INF)
        {
            cout << "Case #" << _ << ": " << res << '\n';
            continue;
        }
        if (cnt >= neednot(e))
        {
            cout << "Case #" << _ << ": " << cnt + e.size() - (e.front() == '0') << '\n';
            continue;
        }
        int need = neednot(e.substr(1, e.size()));
        if (need == 0)
        {
            cout << "Case #" << _ << ": " << cnt + e.size() << '\n';
        }
        else if (need == 1)
        {
            cout << "Case #" << _ << ": " << cnt + e.size() + 2 << '\n';
        }
        else
        {
            cout << "Case #" << _ << ": " << "IMPOSSIBLE" << '\n';
        }
    }

    return 0;
}

```
:::

## Bonus

可以用 KMP 做到 $O(|\textbf{S}|+|\textbf{E}|)$，我的做法是 $O(|\textbf{S}|^2+|\textbf{E}|^2)$，对于如此小的数据范围可过。
