不难建出费用流模型：

- 对于树上的边 $(u,v)$，连容量为 $\infty$、费用为 $1$ 的双向边。
- 每个点 $u$ 向汇点连容量为 $c_i$、费用为 $0$ 的边。
- 对于新醒来的一只在 $u$ 点鼹鼠，连一条从原点到 $u$ 容量为 $1$、费用为 $0$ 的边。

每次新加入一只田鼠加边后跑费用流即可。

考虑模拟费用流。每次增广，相当于找到一条到有食物的节点的路径，并且改变一些边权。

记 $fa_u=\lfloor\frac u2\rfloor$，$ls_u = 2u$，$rs_u=2u+1$。设 $cnt_u$ 表示 $u$ 到 $fa_u$ 的边从上往下走的次数减从下往上走的次数，则：

$$
\operatorname{cost}(fa_u,u)=
\begin{cases}
1 & cnt_u\ge0\\
-1 & cnt_u<0
\end{cases}
$$
$$
\operatorname{cost}(u,fa_u)=
\begin{cases}
1 & cnt_u\le0\\
-1 & cnt_u<0
\end{cases}
$$

设 $f_u$ 表示 $u$ 到子树中最近的有食物的点的距离，则它的值可以通过左右儿子和自己是否有食物计算到，即 $f_u=\min\{f_{ls_u}+\operatorname{cost}(u,ls_u),f_{rs_u}+\operatorname{cost}(u,rs_u),[c_u=0]\infty\}$。同时维护取到最小值的节点。

对于新加入节点 $u$ 的鼹鼠，在 $u$ 的祖先中暴力枚举 $LCA$，同时维护 $u$ 到 $LCA$ 的距离 $du$。然后查询 $LCA$ 子树中，$LCA$ 到它最近的有食物的节点 $v$，则 $u$ 到 $LCA$ 再到 $v$ 是一条合法的路径，距离为 $d_u+f_{LCA}$。由于是完全二叉树，$LCA$ 的数量是 $O(\log n)$。

由于是完全二叉树，路径的长度是 $O(\log n)$，暴力修改路径上 $\operatorname{cost}(u,fa_u),\operatorname{cost}(fa_u,u)$ 的值，然后更新 $u,v$ 祖先的 $f$ 值。

时间复杂度 $O((n+m)\log n)$。

```cpp
#include <bits/stdc++.h>

using namespace std;

namespace fast_read{
    char buf[1000005], *s = buf, *t = buf, ch, f;
    #define gc() s == t && (t = (s = buf) + fread(buf, 1, 1000000, stdin), s == t) ? EOF : *s ++ 
    template <typename T>
    inline void read(T &x)
    {
        x = f = 0, ch = gc();
        while(ch < '0' || ch > '9')
        {
            if(ch == '-') f = 1;
            ch = gc();
        }
        while('0' <= ch && ch <= '9') x = x * 10 + ch - 48, ch = gc();
        f && (x = -x);
    }
};
using fast_read::read;

const int N = 2e5 + 5;

int n, m, c[N], up[N], down[N], cnt[N];
int mindep[N], mint[N];

inline void pushup(int u)
{
	int ls = u << 1, rs = ls | 1;
	int dl = mindep[ls] + down[ls], dr = mindep[rs] + down[rs];
	if(c[u] && dl > 0 && dr > 0) mindep[u] = 0, mint[u] = u;
	else if(dl < dr) mindep[u] = dl, mint[u] = mint[ls];
	else mindep[u] = dr, mint[u] = mint[rs];
}

int main()
{
	read(n), read(m);
	for(int i = 1; i <= n; i ++ ) read(c[i]);
	memset(mindep, 0x3f, sizeof mindep);
	for(int u = n; u >= 1; u -- )
	{
		up[u] = down[u] = 1;
		pushup(u);
	}
	
	long long ans = 0;
	while(m -- )
	{
		int u, v = 0, w, d = 2e9, du = 0;
		read(u);
		for(int pw = u; pw; du += up[pw], pw >>= 1)
		{
			if(mindep[pw] + du < d)
			{
				d = mindep[pw] + du;
				v = mint[pw], w = pw;
			}
		}
		ans += d;
		printf("%lld ", ans);
		
		c[v] -- ;
		for(int i = u; i != w; i >>= 1)
		{
			cnt[i] ++ ;
			if(cnt[i] == 0) up[i] = 1;
			if(cnt[i] == 1) down[i] = -1;
			pushup(i);
		}
		for(int i = v; i != w; i >>= 1)
		{
			cnt[i] -- ;
			if(cnt[i] == -1) up[i] = -1;
			if(cnt[i] == 0) down[i] = 1;
			pushup(i);
		}
		for(int i = w; i; i >>= 1) pushup(i);
	}
	return 0;
}
```
