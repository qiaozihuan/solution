很牛的题，因为数据纯随，所以认为任意两数的和是不一样的。

限制有 $3$ 个，分别是：

1. $2$ 次询问，每次不超过 $n-1$
2. 不能重复询问一个二元组多次
3. 二元组两个元素不能相同

我们要可扩展的做法，看起来先搞定第三条和 $2$ 次询问都是容易且可扩展性高的。

考虑问个菊花，问个环，容易得到所有数的和和 $a_0$.

然后在菊花中枚举 $a_0+a_1$，判定的依据为在环中出现，得到 $a_1$，然后枚举 $a_0+a_2$, 检查 $a_1+a_2$ 在不在……

所以是 $\mathcal O(n^2)$ 的。

发现违反了第一条限制一次，第二条限制两次，我们先把环中的 $a_0+a_{n-1}$ 吃掉。这个值可以在菊花中枚举。

枚举后还是能求出所有数的和，而且 $a_0+a_{n-1}$ 并没有在上述判定中用到，删了无妨，故 $\mathcal O(n^3)$。

但还是违反了第二条限制，发现可以把菊花的 $a_0+a_1$ 删掉（同时省了菊花中第一次枚举求 $a_1$），因此在环枚举即可。

直接做是 $\mathcal O(n^4)$ 的，但其实跑不满，不多赘述。

注意要 `__int128`，还有神人 `accumulate(a,b,c)` 返回结果是 `c` 的类型。

```cpp
vector<ll> game(int n)
{
    vector<ll> a, b;
    {
        vector<int> x(n - 2), y(n - 2);
        iota(y.begin(), y.end(), 2);
        a = ask(x, y);
    }
    {
        vector<int> x(n - 1), y(n - 1);
        iota(x.begin(), x.end(), 0);
        iota(y.begin(), y.end(), 1);
        b = ask(x, y);
    }
    __int128 suma = accumulate(a.begin(), a.end(), __int128(0));
    __int128 sumb = accumulate(b.begin(), b.end(), __int128(0));
    set<ll> st(b.begin(), b.end());
    for (ll a0_a1 : b)
    {
        for (ll a0_an_1 : a)
        {
            __int128 all = sumb + a0_an_1;
            if (all & 1)
            {
                continue;
            }
            all /= 2;
            __int128 a0_ = suma + a0_a1 - all;
            if (a0_ % (n - 2))
            {
                continue;
            }
            ll a0 = a0_ / (n - 2);
            auto s = st;
            s.erase(a0_a1 - a0);
            vector<ll> res{a0, a0_a1 - a0};
            for (int i = 2; i < n; ++i)
            {
                for (ll x : a)
                {
                    if (s.count(x - a0 + res.back()))
                    {
                        s.erase(x - a0 + res.back());
                        res.push_back(x - a0);
                        break;
                    }
                }
                if ((int)res.size() <= i)
                {
                    break;
                }
            }
            if (res.size() == n)
            {
                return res;
            }
        }
    }
    return {};
}
```
