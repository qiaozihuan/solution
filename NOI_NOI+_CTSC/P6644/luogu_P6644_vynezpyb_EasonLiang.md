**[P6644 [CCO2020] Travelling Salesperson](https://www.luogu.com.cn/problem/P6644)**

分别以每个点为起点维护一条合法路径，维护时记录路径异色边分界点的位置 $p$（若不存在异色边，则为路径的末尾节点）。加入新点 $u$ 时，进行如下分类讨论：

1. $p$ 位于路径末尾

   ![p 位于路径末尾](https://cdn.luogu.com.cn/upload/image_hosting/l1i1e9qr.png)

   直接将新点加入末尾即可。
   
   ![直接将新点加入末尾即可](https://cdn.luogu.com.cn/upload/image_hosting/3gyn7xi4.png)
   
   这里注意：若新加入的边颜色与原路径颜色相同，则应该将 $p$ 更新为 $u$。
   
   ![需要更新 p 的情况](https://cdn.luogu.com.cn/upload/image_hosting/i0w5zo71.png)

2. $p$ 位于路径内部

	此时将 $p$ 前后的两个点分别称为 $l, r$。

   ![p 位于路径内部](https://cdn.luogu.com.cn/upload/image_hosting/4z9k0rsz.png)
   
   我们发现，$\text{up}$ 必然与 $\text{lp}$ 和 $\text{rp}$ 中的一条边颜色相同。
   
   - 若 $\text{up} = \text{lp}$，则将 $\text{rp}$ 删去，加入 $\text{up}$ 和 $\text{ur}$。
   
     ![up = ur](https://cdn.luogu.com.cn/upload/image_hosting/z09gwx3l.png)
   
     当 $\text{up} = \text{ur}$（如上图所示），则将 $p$ 更新为 $r$。
   
     ![up != ur](https://cdn.luogu.com.cn/upload/image_hosting/ola6pako.png)
   
     当 $\text{up} \neq \text{ur}$（如上图所示），则将 $p$ 更新为 $u$。
   
   - $\text{up} = \text{rp}$ 时同理。

维护时手写一个链表即可。

单次插入时间复杂度 $O(1)$，形成一条完整路径时间复杂度 $O(n)$，将每个点分别作为起点构造路径，总时间复杂度 $O(n^2)$。
   

```cpp
#include <bits/stdc++.h>

using namespace std;

const int maxn = 2e3 + 20;
int n, p, t, pre[maxn], nxt[maxn];
bitset<maxn> c[maxn];

template<typename Tp>
inline void write (Tp x) {
	static char wr[5]; int top = 0;
	do wr[top++] = (x % 10) | 48, x /= 10; while (x);
	while (top--) putchar (wr[top]);
}

inline bool check (const char &ch) {
	return ch == 'R' || ch == 'B';
}

inline void ins (const int &u) {
	if (!pre[p]) p = t;
	if (p == t) {
		t = nxt[pre[u] = p] = u;
		if (!pre[p] || c[pre[p]][p] == c[p][t]) p = t;
	} else {
		int l = pre[p], r = nxt[p];
		
		if (c[l][p] == c[p][u]) {
			nxt[u] = r; pre[u] = p;
			pre[r] = nxt[p] = u;
			p = (c[r][u] == c[p][u]) ? r : u;
		} else {
			pre[u] = l; nxt[u] = p;
			nxt[l] = pre[p] = u;
			p = (c[l][u] == c[p][u]) ? l : u;
		}
	}
}

#define NXT_(u) (u % n + 1)

int main () {
	scanf ("%d", &n);
	
	{
		char ch;
		
		for (int i = 1; i < n; ++i) {
			for (int j = 0; j < i; ++j) {
				while (!check (ch = getchar ()));
				c[i + 1][j + 1] = c[j + 1][i + 1] = ch == 'R';
			}
		}
	}
	
	for (int i = 1; i <= n; ++i) {
	    pre[i] = nxt[i] = 0; p = t = i;
		for (int u = NXT_(i); u != i; ins (u), u = NXT_(u));
		
		write (n); putchar (10);
		for (int j = 1, v = i; j <= n; ++j, v = nxt[v])
			write (v), putchar (32);
		putchar (10);
	}

	return 0;
}
```
