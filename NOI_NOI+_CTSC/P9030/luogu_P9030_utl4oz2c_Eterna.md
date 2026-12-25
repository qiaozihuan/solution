容易发现 $a_i,b_i$ 的限制就是 $r_{a_i}+r_{b_i}=\mathrm{dis}(a_i,b_i)$。最小化 $\sum \limits_{i=1}^{n}r_i^2$。

猜测不需要 $\mathrm{dis}$ 的性质，令 $x_i=\mathrm{dis}(a_i,b_i)$，这个问题就和几何没有关系了。

在 $a_i,b_i$ 间连无向边，得到一个图。

考虑当图是一个环的时候如何做，设这个环是 $1 \to 2 \to \cdots \to n \to 1$。

当我们确定 $r_1$ 的时候，其他的所有 $r$ 都可以确定。可以写出 $r_i=x_{i-1}-r_{i-1}$，其中 $2 \le i \le n$。还有一个 $r_1=x_n-r_n$。

展开出来就是 $r_i=\sum_{j=1}^{i-1}(-1)^{i-j}x_j+(-1)^{i+1}r_1$。

代入到最后一个式子：$r_1=x_n-\sum_{j=1}^{n-1}(-1)^{n-j}x_j+(-1)^{n}r_1$

当 $2 \mid n$ 时，两边 $r_1$ 的系数相同，你啥都解不出来，先不管。当 $2 \nmid n$ 时，$r_1=\dfrac{\sum_{j=1}^{n}(-1)^{n-j}x_j}{2}$，那么你整个环都可以算出来。

对于一般情况，考虑对于每个联通块找一个奇环，用上面的方法算出奇环上的 $r$，然后整个连通块都可以算了。

还有一些联通块没有奇环，此时可以任取一个生成树计算。记该块大小为 $m$。选定连通块中的某个 $r_i$，其他的 $r_j$ 均可以用 $t_jr_i+k_j$ 的形式表示，其中 $t_j \in \{-1,1\}$。它们的平方和是一个关于 $r_i$ 的二次函数：

$$\sum_{j=1}^{m}(t_jr_i+k_j)^2=mr^2_i+2\sum_{j=1}^{m}t_jk_jr_i+\sum_{j=1}^{m}k_j^2$$

其在 $r_i=-\dfrac{\sum_{j=1}^{m}t_jk_j}{m}$ 处取到最小值。但是此时构造的 $r$ 不一定合法。具体的，我们需要对于任意 $j$，有 $t_jr_i+k_j \ge 0$，可以解出 $r_i$ 的上界和下界。问题变为求二次函数的区间最小值，如果最值点不在区间中就选距离最值点近的区间端点即可。

时空复杂度均为 $\mathcal{O}\big(n+m\big)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=100005;
int n,m,vis[N],is[N],fa[N],dep[N];
double mn,mx,xi,x2,X[N],Y[N],R[N];
vector<int> v[N],g[N];
inline double dis(int x,int y){
	return sqrt((X[x]-X[y])*(X[x]-X[y])
		+(Y[x]-Y[y])*(Y[x]-Y[y]));
}
inline void dfs(int x){
	vis[x]=1;
	for(int i:v[x])if(!vis[i])
		g[i].push_back(x),g[x].push_back(i),
		fa[i]=x,dep[i]=dep[x]+1,dfs(i);
}
inline void DFS(int x){
	for(int i:g[x])if(!is[i])
		is[i]=1,R[i]=dis(i,x)-R[x],DFS(i);
}
inline void find(int x,int f,double xc,double xa){
	xi+=xc*xa,++x2;
	if(xa>0)mn=max(mn,-xc);else mx=min(mx,xc);
	for(int i:g[x])if(i^f)find(i,x,dis(i,x)-xc,-xa);
}
signed main(){
	cin>>n>>m;for(int i=1;i<=n;++i)cin>>X[i]>>Y[i];
	for(int i=1,x,y;i<=m;++i)cin>>x>>y,v[x].push_back(y),v[y].push_back(x);
	for(int i=1;i<=n;++i)if(!vis[i])dfs(i);
	for(int i=1;i<=n;++i)for(int j:v[i])
		if(i!=fa[j]&&j!=fa[i]&&(dep[i]+dep[j])%2==0){
			int x=i,y=j;vector<int> jl,jr;
			while(x!=y)
				if(dep[x]<dep[y])jr.push_back(y),y=fa[y];
				else jl.push_back(x),x=fa[x];
			jl.push_back(x);
			for(int k=jr.size()-1;~k;--k)jl.push_back(jr[k]);
			jl.push_back(jl[0]);
			double h=0,xi=0.5;
			for(int j=jl.size()-2;~j;--j)
				h+=dis(jl[j],jl[j+1])*xi,xi*=-1;
			R[jl[0]]=h,is[jl[0]]=1,DFS(jl[0]);
		}
	for(int i=1;i<=n;++i)if(!is[i]){
		mn=0,mx=1e12,xi=x2=0,find(i,0,0,1);
		double bst=-xi/x2;
		if(mn<=bst&&bst<=mx)R[i]=bst;
		else if(bst<mn)R[i]=mn;else R[i]=mx;
		is[i]=1,DFS(i);
	}
	for(int i=1;i<=n;++i)if(R[i]<-1e-6)return cout<<"NE\n",0;
	cout<<"DA\n";for(int i=1;i<=n;++i)printf("%.6lf\n",R[i]);return 0;
}
```
