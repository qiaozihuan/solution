## [P11844 [USACO25FEB] Friendship Editing G](https://www.luogu.com.cn/problem/P11844)

首先特判掉没有边的情况，否则整张图连通。

然后考虑题目要求的限制即任意两个点的最短路小于或等于 $2$。

假设确定一个点 $x$，和与 $x$ 最短路为 $1$ 的点集 $S_1$，与 $x$ 最短路为 $2$ 的点集 $S_2$。

有如下连边规律：

* $S_1$ 中的点与 $x$ 都有边，否则最短路不为 $1$。
* $S_2$ 中的点与 $x$ 都没有边，否则最短路不为 $2$。
* $S_2$ 中的点两两之间都没有边，否则有一条边则 $x$ 与这条边的端点无边，不符合题意。
* $S_2$ 中的点每个点与 $S_1$ 中的每个点都有边，否则对于 $y\in S_1,z\in S_2$，因为 $x,y$ 一定有一条边，如果 $y,z$ 之间无边则不符合题意。
* $S_1$ 中的边成为一个子问题。

如果枚举 $x$，再枚举 $S_2$ 是会算重的，但我们发现 $x$ 与 $S_1$ 的关系、$S_2$ 与 $S_1$ 的关系是相同的，所以可以把 $x$ 并入 $S_2$。

那么就是一个枚举子集的 DP。

现在问题是求边数，求一个点集内部的边 $F_S$ 直接暴力地做即可，复杂度 $O(2^nm)$；求点集 $S$ 与点集 $T$ 之间的边数可以用 $F$ 容斥，即 $F_{S\cup T}-F_S-F_T$。

总复杂度 $O(3^n)$。

代码：

```cpp
int n,m;
const int M=400;
int f[1<<16],s[1<<16];
int edge[1<<16];
int u[M],v[M];
signed main(){
	ios::sync_with_stdio(0); cin.tie(0);
	cin>>n>>m;
	fo(i,1,m) {
		cin>>u[i]>>v[i];
		edge[u[i]]|=1<<v[i]-1;
		edge[v[i]]|=1<<u[i]-1;
	}
	fu(i,1,1<<n) {
		int j=__builtin_ctz(i)+1;
		s[i]=s[i^(1<<j-1)]+popc(edge[j]&i);
	}
	fu(i,0,1<<n) {
		f[i]=s[i];
		for(int j=i;j;j=(j-1)&i) {
			f[i]=min(f[i],f[j]+popc(j)*popc(i^j)-(s[i]-s[j]-s[i^j])+s[i^j]);
		}
	}
	cout<<f[(1<<n)-1];
	return 0;
}
```
