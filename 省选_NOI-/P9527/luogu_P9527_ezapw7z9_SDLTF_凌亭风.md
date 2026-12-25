这个题，建议入典。

题目要求我们支持如下操作：

- 对树上距离点 $X_k$ 所有距离不超过 $D_k$ 点乘上 $x$ 并取模；
- 单点查询某点的值。

很恶心的点在与模数不是质数，然而 $D$ 很小，于是直接考虑如何对 $D$ 操作。

要支持的操作很容易让我们想到打标记。设 $f_{i, d}$ 表示以 $i$ 为子树中与 $i$ 距离为 $d$ 的点所需要乘上的标记，问题变成了如何不重不漏的覆盖所有点。

一个很优美的做法是：记 $i$ 的 $d$ 级祖先为 $p$，树上两点 $(u,v)$ 之间距离为 $\operatorname{dis}(u,v)$。那么我们只需要对 $f_{p, d-\operatorname{dis}(p,i)}$ 和 $f_{p, d-\operatorname{dis}(p,i)-1}$ 打标记即可。

相当于是，你把每次修改拆成了最多 $40$ 个祖先的修改，查询的时候就最多把 $40$ 个祖先的标记乘起来。

时间复杂度是 $O(Nd)$ 的，相当优美。

部分代码如下：

```cpp
for(int op, x, y, z; T; -- T) {
	cin >> op >> x;
	if(op == 1) {
		cin >> y >> w;
        while (x && y >= 0) {
            if(fa[x] && y > 1) 					f[x][y] = f[x][y] * w % L, f[x][y - 1] = f[x][y - 1] * w % L;
            else for(int i = 0; i <= y; ++ i) 	f[x][i] = f[x][i] * w % L;
            x = fa[x], -- y;
        }
    }
	else {
        ll d = 40, res = 1;
        while (x && d >= 0) {
            res = res * tg[x][40 - d] % L;
            x = fa[x], -- d; 
        }
        cout << w[x] * res % L << endl;
    }
}
```
