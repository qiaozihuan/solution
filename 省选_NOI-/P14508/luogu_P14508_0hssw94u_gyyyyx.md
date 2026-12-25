考虑怎么样才是最优策略。

根据贪心，如果我们询问到某个区间包含目标位置，那么会立刻调头探测这个区间，否则会继续探测后面的位置。

同时我们发现向前跳河向后跳是相互对称的，那么考虑设 $f_i$ 表示区间长度为 $i$ 时的答案。

则枚举移动方式，则 $f_i$ 可以由 $f_{a_j}$ 和 $f_{i-a_j}$ 转移。

但是我们会发现一个问题，就是这个方法没法处理先跳出区间再跳回来。

那么我们考虑将跳出去再跳回来看成一步操作。

具体的，对于任意两个移动方式 $(a_1,b_1)$ 和 $(a_2,b_2)$ 可以合并成 $(\lvert a_1-a_2\rvert,b_1+b_2)$。

若我们设 $cst_u$ 表示移动 $u$ 格的最小花费，那么 $cst_u+cst_i$ 可以转移到 $cst_{\lvert u-i\rvert}$。

这可以看作是 $u$ 向 $\lvert u-i\rvert$ 连了一条权值为 $cst_i$ 的有向边。

这样我们就可以通过 Dijkstra 来求出所有的 $cst_u$，然后用 $cst_u$ 转移 $f_i$。

时间复杂度 $O(nV+V^2)$，若用堆优化则为 $O(nV+V^2\log V)$（但实测是堆优化快一点，大雾）。

可以先用 $\gcd$ 判断可行性，会稍快一点。

```cpp
#include<bits/stdc++.h>
#define LL long long
#define INF 0x3f3f3f3f3f3f3f3f
#define N 1005
#define M 10005
using namespace std;
int c,T,n,m,g,a[N],b[N];
int mx;LL cst[N],f[M];
bool vis[N];
int main(){
	scanf("%d%d",&c,&T);
	while(T--){
		scanf("%d%d",&n,&m);
		for(int i(1);i<=m;++i) scanf("%d",&a[i]);
		for(int i(1);i<=m;++i) scanf("%d",&b[i]);
		g=a[1];for(int i(2);i<=m;++i) g=__gcd(g,a[i]);
		if(g^1){puts("-1");continue;}
		mx=0;for(int i(1);i<=m;++i) mx=max(mx,a[i]);
		for(int i(1);i<=mx;++i) cst[i]=INF,vis[i]=0;
		for(int i(1);i<=m;++i)
			cst[a[i]]=min(cst[a[i]],(LL)b[i]);
		for(int p(1);p<mx;++p){
			int u;LL mn(INF);
			for(int i(1);i<=mx;++i)
				if(!vis[i]&&cst[i]<mn)
					u=i,mn=cst[i];
			vis[u]=1;
			for(int i(1);i<=mx;++i)
				if(u!=i&&cst[i]<INF&&cst[u]+cst[i]<cst[abs(u-i)])
					cst[abs(u-i)]=cst[u]+cst[i];
		}
		for(int i(2);i<=n;++i){
			f[i]=INF;
			for(int j(1);j<=min(i-1,mx);++j)
				f[i]=min(f[i],max(f[j],f[i-j])+cst[j]);
		}
		printf("%lld\n",f[n]);
	}
	return 0;
}
```
