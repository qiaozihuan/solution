这里提供一种不需要线段树的做法。

和其他解法的思路类似，首先考虑暴力。买票相当于从地点 $c_i$ 到票 $i$ 连权为 $p_i$ 的边，然后从票 $i$ 到 $[a_i,b_i]$ 中所有点连边权为 $0$ 的边。建反图跑最短路，然后对初始值 $d_i=d_{n\rightarrow i}+d_{1\rightarrow i}$ 再跑一遍最短路即可。

考虑优化。假如我们对线段 $[a,b]$ 建了一条点 $v_{a,b}$，那么将线段 $[a,b]$ 中的每一个点向点 $u$ 连边，相当于将线段 $[a,b]$ 中的每一个点与 $v_{a,b}$ 连边，然后再将 $v_{a,b}$ 与 $u$ 连边。所以，我们只要能把将每张票对应的 $[a_i,b_i]$ 拆分成 $\mathcal O(\log n)$ 个线段，就可以解决这个问题了。

我们从 $b_i$ 开始，考虑下一个数 $b'_i\leftarrow b_i-\operatorname{lowbit}(b_i)$，我们令 $l_i$ 代表线段 $[i-\operatorname{lowbit}(i)+1,i]$，则如果线段 $l_{b'_i}\in[a_i,b_i]$，那么我们可以直接从线段连边；否则，我们从 $b_i$ 连边，然后令下一个数 $b'_i\leftarrow b_i-1$。然后我们把 $b_i$ 往前跳到 $b'_i$，继续以上操作直到 $b_i$ 跳出区间外。我们在预处理的时候将 $l_i$ 区间内所有的点向 $l_i$ 连边即可。

复杂度 $\mathcal O(n\log^2n)$，常数比线段树小。

```cpp
#include<bits/stdc++.h>
using namespace std;
vector<pair<int,int>>g[319810];
void add(int u,int v,int w,int op){
	g[u].push_back({v,w});
	if(!op)g[v].push_back({u,w});
}
using ll=long long;
ll n,K,i,j,c,p,a,b,dis[366666],d2[366666],inf=1e16;
priority_queue<pair<ll,int>>Q;
void dijkstra(ll*D){
	while(Q.size()){
		int u=Q.top().second;Q.pop();
		for(auto _:g[u])if(D[_.first]>D[u]+_.second)D[_.first]=D[u]+_.second,Q.push({-D[_.first],_.first});
	}
}int main(){
	cin>>n>>K;
	for(i=1;i<=n;i++)for(j=i-(i&-i)+1;j<=i;j++)add(j,i+2*n,0,1);
	for(i=1;i<=K;i++)
		for(cin>>c>>p>>a>>b,add(i+n,c,p,1),j=b;j>=a;)(j-(j&-j)+1>=a)?(add(j+2*n,i+n,0,1),j-=j&-j):(add(j,i+n,0,1),j--);
	memset(dis,0x3f,sizeof dis);memset(d2,0x3f,sizeof d2);
	d2[1]=0;Q.push({0,1});dijkstra(d2);
	dis[n]=0;Q.push({0,n});dijkstra(dis);
	for(i=1;i<=3*n;i++)dis[i]+=d2[i],Q.push({-dis[i],i});
	dijkstra(dis);
	for(i=1;i<=n;i++)cout<<((dis[i]>inf)?-1:dis[i])<<endl;
}
```
