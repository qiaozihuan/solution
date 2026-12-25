## 题意
给定一个简单无向图，进行一些操作，每一次操作增加或减少一条边，使得图中任意一条边，存在一个端点与除该边之外的每一个点有边相连，输出操作数的最小值。  

## 思路
题目给定的图的性质和完全图（任意两点都有边相连）很像，但不完全一样。考虑其补图是不是完全图，我们发现若其补图存在一条边 $(u,v)$ 使得其中有端点 $v$ 不与点 $c$ 相连（两个端点都不相连是一样的），那么补图的补图即原图就有边 $(u, c)$ 但 $u$ 和 $c$ 都不与 $v$ 相连，与题目要求性质相悖，所以一定补图一定有 $(u, v)$、$(u,c)$、$(v,c)$ 的边，即补图是一个完全图。

问题转化成了怎么增删边使得补图是一个完全图。定义 $f_i$ 表示点集为 $i$ 的满足条件的最小操作数，作为状压 dp 的转移方程应为 $f_S = \min(f_S, f_T + calc(S - T))$，其中 $S - T$ 表示差集运算，即包含于 $S$ 但不包含于 $T$ 的部分，计算函数 $calc$ 表示使得当前点集变成完全图的操作数。  

对于 $calc$ 的运算，我们可以用数组 $s$ 预处理，十分暴力地枚举每一个点集中每两个点需不需要操作即可，如果点 $j$ 在点集里，但同在点集里的点 $k$ 与 $j$ 没有边相连，那么就加边；如果点 $j$ 在点集里，但不在点集里的点 $k$ 却与 $j$ 相连了，那么就删边。把这两种情况的操作数加上就行。

在计算 $s$ 时，因为无向图，如果双层循环都从 $1$ 到 $n$ 遍历会导致重复，你可以选择改变循环端点值使得不重复（代码所示），也可以选择在最后除以二。

时间复杂度 $\mathcal{O}(n^2 2^n + 3^n)$。
## 代码
这里用了快读，略显冗长。
```cpp
#include<bits/stdc++.h>
using namespace std;
#define endl '\n'
inline int read(){
	int s = 0, st = 1;
	char c = getchar();
	while(c < '0' || c > '9'){
		(c == '-') && (st = -1);
		c = getchar();
	}
	while(c >= '0' && c <= '9'){
		s = (s << 1) + (s << 3) + (c ^ 48);
		c = getchar();
	}
	return s * st;
}
inline void write(int x){
	if(x < 0){
		 x = -x;
		 putchar('-');
	}
	if(x > 9) write(x / 10);
	putchar(x % 10 + 48);
}
const int N = 16, M = 120;
bool e[M + 5][M + 5];
int f[(1 << N) + 5], s[(1 << N) + 5];
/*
s[i]: 点集为i变成团的增加边数
f[i]: 点集为i满足条件的操作次数 
*/
signed main(){
	int n = read(), m = read(), S;
	S = (1 << n) - 1;
	memset(e, 1, sizeof(e));
	for(int i = 1; i <= m; ++i){
		int u = read(), v = read();
		e[u][v] = e[v][u] = 0;
	}
	for(int i = 1; i <= S; ++i){
		for(int j = 1; j <= n; ++j){
			if(((1 << j - 1) & i) == 0) continue;
			for(int k = j + 1; k <= n; ++k){
				if(j == k) continue;
				if(((1 << k - 1) & i) == 0) s[i] += e[j][k];//有边删 
				else s[i] += !e[j][k];//没边添 
			}
		}
	}
	
	for(int i = 0; i <= S; ++i){
		f[i] = s[i];
		for(int j = i; j > 0; j = (j - 1) & i){
			f[i] = min(f[i], f[i ^ j] + s[j]);
		}
	}
	write(f[S]);
	return 0;
}

```
