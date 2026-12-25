### [Luogu P10665 [AMPPZ2013] Bytehattan](https://www.luogu.com.cn/problem/P10665)

对偶图板子题。

定义**平面图**为不存在两边相交的图，这个图将平面分割为了很多部分，每个部分称为这个平面图的一个面。
现在就可以定义**对偶图**：平面图的每个面作为节点，彼此相连构成的图。

回到原题，容易看出网格图就是平面图。考虑 $n\times n$ 的网格图其对偶图初始为 $(n-1)(n-1)+1$ 个孤立的点，维护原图的对偶图，割边操作等价于在对偶图上对应两点连边。
一个重要的观察是原图两点**不连通**当且仅当两点被对偶图分隔开，也就是在连边之前这两点对应面在对偶图上**已经连通**，连边就会使对偶图形成一个环隔开原图的点。

所以原题就变成了一个在线连边，查询连通性的问题，用并查集可以简单维护。

```cpp
#include<bits/stdc++.h>
using namespace std;

const int maxn = 1.5e2 + 10, maxm = 2.25e6 + 10;
int n, k, u, v, out; bool lst = true;
char op1, op2;

int fa[maxm];
inline int find(int i) {return (i == fa[i]) ? i : fa[i] = find(fa[i]);}
inline bool merge() {if((u = find(u)) == (v = find(v))) return false; fa[u] = v; return true;}

int main() {
	ios :: sync_with_stdio(false); cin.tie(0); cout.tie(0);
	
	cin >> n >> k; out = (n - 1) * (n - 1) + 1; for(int i = 1; i <= out; i++) fa[i] = i;
	for(int i = 1, a1, b1, a2, b2; i <= k; i++) {
		cin >> a1 >> b1 >> op1 >> a2 >> b2 >> op2;
		if(lst) {
			u = (a1 == n || b1 == n) ? out : (a1 - 1) * (n - 1) + b1;
			v = (op1 == 'N') ? ((a1 == 1) ? out : (a1 - 2) * (n - 1) + b1) : (b1 == 1) ? out : (a1 - 1) * (n - 1) + b1 - 1;
		}
		else {
			u = (a2 == n || b2 == n) ? out : (a2 - 1) * (n - 1) + b2;
			v = (op2 == 'N') ? ((a2 == 1) ? out : (a2 - 2) * (n - 1) + b2) : (b2 == 1) ? out : (a2 - 1) * (n - 1) + b2 - 1;
		}
		cout << ((lst = merge()) ? "TAK\n" : "NIE\n"); 
	}
	
	return 0;
} 
```
