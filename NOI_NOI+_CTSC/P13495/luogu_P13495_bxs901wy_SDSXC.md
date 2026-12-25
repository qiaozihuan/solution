做过 [CF901D](https://www.luogu.com.cn/problem/CF901D) 还不会这个题那我不是完蛋了。

题意概述：一张 $n\times m$ 的网格图，每个格子填 0/1，一部分格子已经填好了，求每一行每一列的 xor 和均为 1 的方案数。

首先先把所有已经填了数的格子删掉，然后修改一下他所在行和列要求的 xor 和。

我们首先将每一个行和列视作点，没被删掉格子视作边这样就得到了一个二分图，点有点权。我们现在要给每条边赋上 0/1 边权，使得对每个点满足边权的 xor 和为点权。

首先每个连通块之间独立，我们只需要对每个连通块分别计数再乘起来即可。然后我们就照抄前面提到的那个题的做法，先找一个生成树出来。树上由于叶子的度数只有 1，所以连向叶子的边的边权可以简单的确定，然后进而可以推出上一层节点，重复此操作，最后检查一下根节点的权值对不对就行。然后考虑加上非树边，与原题不同的是，由于这里是 xor，所以不管加的边形成的环是奇环还是偶环都无法影响根节点权值(当然，因为这题性质非常好，图是二分图所以其实也不会有奇环)，所以一个 $x$ 个点 $y$ 条边连通块的方案数要么是 $0$，要么是 $2^{y-(x-1)}=2^{y-x+1}$。而且由于是 xor，所以我们其实也没必要真的将生成树建出来，只要看所有节点的 xor 和是否为 0 就行。

综上所述总方案数就是 $0$，或者 $2^{nm-n-m-k+c}$，$c$ 表示连通块数。

所以我们只要维护出连通块个数和每个连通块的 xor 和即可。

然后我们考虑怎么维护出来这个东西。我们注意到虽然边数巨大是 $O(nm)$ 的，我们枚举每个行点，看看他要与哪些列点连边，我们发现这不超过这一行给定的格子数 +1。这样总的区间数就是 $O(n+k)$。到此时其实写一个线段树优化建图实现优秀一点应该也能冲过去。当然作为一篇题解，还是要讲一下标算给的更为优秀的做法。我们只是要连通块而已，不必连出所有边。把 $x$ 向 $[l,r]$ 连边改成 $x\to l\to l+1\dots\to r$。这样对于形如 $x\to l$ 的边我们暴力连边，形如 $i\to i+1$ 的边我们简单差分一下看看每一条边要不要连即可。

代码，写的比较丑。
```cpp
#include<bits/stdc++.h>
#define N 200009
#define ll long long
#define p 998244353ll
using namespace std;
int n,m,k;
int d[N],a[N<<1];
basic_string<int> g[N];
int fa[N<<1],s[N<<1];
int find(int u){
	if(!fa[u])return u;
	else return fa[u]=find(fa[u]);
}
void merge(int u,int v){
	u=find(u),v=find(v);
	if(u!=v)fa[v]=u;
}
ll qpow(ll x,ll y){
	if(!y)return 1ll;
	ll tmp=qpow(x,y>>1);
	if(y&1)return tmp*tmp%p*x%p;
	else return tmp*tmp%p;
}
int main(){
	ios::sync_with_stdio(false);cin.tie(0);cout.tie(0);
	cin>>n>>m>>k;
	for(int i=1;i<=n+m;i++)a[i]=1;
	for(int i=1,x,y,z;i<=k;i++)cin>>x>>y>>z,g[x]+=y,a[x]^=z,a[n+y]^=z;
	for(int i=1;i<=n;i++){
		g[i]+=m+1;
		sort(g[i].begin(),g[i].end());
		int lst=0;
		for(int j:g[i]){
			if(lst<j-1)merge(i,n+lst+1),d[lst+1]++,d[j-1]--;
			lst=j;
		}
	}
	for(int i=1;i<m;i++){
		d[i]+=d[i-1];
		if(d[i])merge(n+i,n+i+1);
	}
	for(int i=1;i<=n+m;i++)s[find(i)]^=a[i];
	ll ans=1,cnt=0;
	for(int i=1;i<=n+m;i++)if(find(i)==i)++cnt,ans&=(s[i]^1);
	cout<<ans*qpow(2,max(1ll*n*m-k-n-m+cnt,0ll))<<"\n";
	return 0;
}
```
