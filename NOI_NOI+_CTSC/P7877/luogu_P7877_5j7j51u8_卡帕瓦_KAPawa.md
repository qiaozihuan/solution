来个[代码短的](https://www.luogu.com.cn/record/277581032)喵~（$1.29\text{KB}$）

首先我们不难发现移动纸牌需要有一定的顺序。我们略微观察一下，发现有以下几个性质：

1. 因为每次都只能移动牌堆最右边的「龙」，所以在某个「龙」移动之前，它 **右边的「龙」** 必须 **已经移动** 过。
2. 因为一组连续的牌只能移动到一个非空牌堆的最右边，且必须满足可以与该非空牌堆最右边的「龙」构成一条更大的「龙」，所以 **头元素为 $x$** 的龙在移动之前，**尾元素为 $x+1$** 的「龙」**右边的「龙」** 必须 **已经移动** 过。
3. 已经形成的「龙」一定 **不会被拆散**。

那么不难想到，我们可以构建一个有向图来表示移动顺序的关系。若要求 $x$ 比 $y$ 先移动，可以连接一条 $x\to y$ 的有向边。根据刚才的结论，可以先将所有初始已经形成的「龙」用并查集缩成一个点，再连接所有「龙」和它右边的「龙」，以及比它正好大 $1$ 的「龙」的右边的「龙」。

很明显连边时只连接后面的第一个即可，可以做到后缀和建边，边数大概是 $O(n)$ 量级的，可以通过。

再看如何求答案，题目让求出获胜所需的最小步数和对于每张牌 $i$，如果要移动 $i$ 至少需要多少步。假设我们初始有 $s$ 个「龙」，根据结论 $3$，每次移动会少一个，且不会拆散，所以明显需要 $s-1$ 步。而对于每个 $i$，答案即是 **至少有几个点需要在它之前移动**，也就是在建出来的图上，**有几个点能到达 $i$**。开 $n$ 个 bitset 再跑一遍拓扑即可，时间复杂度 $O(\frac{n^2}{w})$，可以通过。

:::success[代码]
```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
const ll N=5e4+10;
ll t,n,m,c,x,tot,lst[N],in[N],ans;
vector<ll> v[N],e[N];
queue<ll> q;
bitset<N> B[N];
struct bcj{
	ll fa[N];
	inline void init(){for(int i=1;i<=n;i++) fa[i]=i;return;}
	inline ll find(ll x){return fa[x]==x?x:fa[x]=find(fa[x]);}
}T;
inline bool topo(){
	for(int i=1;i<n;i++) if(T.find(i)==i&&!in[i]) q.push(i);
	while(!q.empty()){
		ll u=q.front();q.pop();
		B[u][u]=true;
		for(auto v:e[u]){
			in[v]--;B[v]|=B[u];
			if(!in[v]&&v!=n) q.push(v);
		}
	}
	for(int i=1;i<=n;i++) if(T.find(i)==i&&in[i]) return false;
	return true;
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin>>t>>n>>m;T.init();
	for(int i=1;i<=m;i++){
		cin>>c;
		while(c--) cin>>x,v[i].push_back(x);
		for(int j=1;j<(int)v[i].size();j++){
			if(v[i][j-1]-v[i][j]==1) T.fa[v[i][j]]=v[i][j]+1;
			else{
				ll op=T.find(v[i][j-1]);
				lst[op]=v[i][j];
				e[v[i][j]].push_back(op),in[op]++;
			}
		}
	}
	for(int i=1;i<=n;i++) if(T.find(i)==i&&lst[T.find(i+1)]) e[lst[T.find(i+1)]].push_back(i),in[i]++;
	for(int i=1;i<=n;i++) ans+=(T.find(i)==i);
	if(topo()) cout<<"YES\n"<<ans-1<<'\n';
	else cout<<"NO\n";
	for(int i=1;i<=n;i++){
		ll op=T.find(i);
		if(!B[op].count()||op==n||in[op]) cout<<"-1\n";
		else cout<<B[op].count()<<'\n';
	}
	return 0;
}
```
:::
