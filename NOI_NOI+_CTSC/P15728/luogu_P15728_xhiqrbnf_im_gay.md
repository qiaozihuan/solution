考虑我们已经有了一条**覆盖所有结点**的路径 $p_1 \to p_2 \to \dots \to p_{k+1}$，其中 $p_1=x,p_{k+1}=y$。假设现在有且仅有 $p_i,p_j(i < j)$ 两个结点出现次数为偶数次。我们可以微调：

+ 定义“$i$ 处 shuffle”为 $p_i \to p_{i+1}$ 变成 $p_i \to p_{i+1} \to p_i \to p_{i+1}$；
+ 使得 $p_i,p_{i+1}$ 的出现次数奇偶性都改变；
+ 只需要从“$i$ 处 shuffle”到“$j-1$ 处 shuffle”即可。

综上我们发现，如果一条路径中**出现偶数次的结点个数为偶数个**，我们可以通过调整使其合法。

那么图 $\mathcal G$ 是联通的，考虑它的一棵生成树 $\mathcal T$。我们在树 $\mathcal T$ 上，以 $x$ 开始 dfs，并以 $y$ 结束。

+ 不在 $x$ 到 $y$ 路径上的树边，会被正反各走一次（经过 $2$ 次）；
+ 在 $x$ 到 $y$ 路径上的树边，只会被走一次（经过 $1$ 次）。

设 $x,y$ 在树 $\mathcal T$ 上的距离是 $d$，我们的步数为

$$k=2(n-1-d)+d=2n-2-d$$

整理得到

$$k \equiv d \pmod 2$$

我们设 $\mathcal S$ 为“经过偶数次”的顶点集合，有

$$k+1 \equiv n-|\mathcal S| \pmod 2$$

整理得到

$$|\mathcal S| \equiv n-1-k \pmod 2$$

分类讨论。

+ 图是二分图

这个时候 $\text{dist}(x,y)$ 不取决于具体树的形态，是唯一的。我们希望 $|\mathcal S| \equiv n-1-k \equiv 0\pmod 2$，所以 $k \equiv n-1 \pmod 2$，进而 $\text{dist}(x,y) \equiv n-1 \pmod 2$ 等价于存在题目要求路径。

+ 图不是二分图

如果 $\text{dist}(x,y) \equiv n=1 \pmod 2$，直接套用上面的结论。但如果不是呢？

考虑非二分图**必定至少存在一个奇环**。

所以我们可以从 $x$ 开始，走到这个奇环，走回 $x$，重新走原路径。设奇环长度为 $C$ 有

$$k' \equiv k+C+2p \equiv k+1 \pmod 2$$

（其中 $p$ 是 $x$ 走到奇环的长度）

我们发现调整后 $|\mathcal S'| \not\equiv |\mathcal S| \pmod 2$，进而新的序列是成立的。

---

综上，我们需要快速判断：

+ 图是否连通；
+ 图是否为二分图（是否有奇环）。

我们考虑**线段树分治**的同时，用带权并查集维护路径长度奇偶性。由于是可撤销并查集，不能使用路径压缩。

时间复杂度是 $\mathcal O((m+q) \log q \log n)$ 的。

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef pair<int,int> PII;

const int N=100005;
int n,m,q,typ[N],X[N],Y[N];
map<PII,int>mp;

struct DSU{
	int fa[N],sz[N],dis[N],odd[N];
	struct node{int u,v,szv,oddv,disu;};
	vector<node>vec;
	DSU(int n){for(int i=1;i<=n;i++)fa[i]=i,sz[i]=1;}
	PII find(int x){
		int d=0;
		while(x!=fa[x]){
			d^=dis[x];
			x=fa[x];
		}
		return{x,d};
	}
	void U(int u,int v){
		auto[rtu,disu]=find(u);
		auto[rtv,disv]=find(v);
		if(rtu==rtv){
			vec.push_back({0,rtv,sz[rtv],odd[rtv],0});
			if(disu==disv)odd[rtv]++;
			return;
		}
		if(sz[rtu]>sz[rtv]){
			swap(rtu,rtv);
			swap(disu,disv);
		}
		vec.push_back({rtu,rtv,sz[rtv],odd[rtv],dis[rtu]});
		fa[rtu]=rtv;
		sz[rtv]+=sz[rtu];
		odd[rtv]+=odd[rtu];
		dis[rtu]=disu^disv^1;
	}
	void cancel(){
		if(vec.empty())return;
		node op=vec.back();vec.pop_back();
		if(!op.u)odd[op.v]=op.oddv;
		else{
			fa[op.u]=op.u;
			sz[op.v]=op.szv;
			odd[op.v]=op.oddv;
			dis[op.u]=op.disu;
		}
	}
};

struct SegTree{
	vector<PII>v;
	#define v(x) tree[x].v
}tree[N<<2];

void add(int x,int l,int r,int askl,int askr,PII e){
	if(askl>r||askr<l)return;
	if(askl<=l&&r<=askr){
		v(x).push_back(e);
		return;
	}
	int mid=l+r>>1;
	add(x<<1,l,mid,askl,askr,e);
	add(x<<1|1,mid+1,r,askl,askr,e);
}

void solve(int x,int l,int r,DSU&dsu){
	int cnt=0;
	for(const auto&e:v(x)){
		dsu.U(e.first,e.second);
		cnt++;
	}
	if(l==r){
		if(typ[l]==2){
			auto[rtx,disx]=dsu.find(X[l]);
			auto[rty,disy]=dsu.find(Y[l]);
			if(rtx==rty&&dsu.sz[rtx]==n){
				if(dsu.odd[rtx]>0||(disx^disy)==(n-1)%2)cout<<"Yes\n";
				else cout<<"No\n";
			}else cout<<"No\n";
		}
		
	}else{
		int mid=l+r>>1;
		solve(x<<1,l,mid,dsu);
		solve(x<<1|1,mid+1,r,dsu);
	}
	while(cnt--)dsu.cancel();
}

int main(){
    cin.tie(0)->sync_with_stdio(false);
    cin>>n>>m>>q;
    for(int i=1,u,v;i<=m;i++){
    	cin>>u>>v;
    	if(u>v)swap(u,v);
    	mp[{u,v}]=1;
	}
	for(int i=1;i<=q;i++){
		cin>>typ[i]>>X[i]>>Y[i];
		if(X[i]>Y[i])swap(X[i],Y[i]);
		if(typ[i]==2)continue;
		PII e={X[i],Y[i]};
		if(mp.count(e)){
			add(1,1,q,mp[e],i-1,e);
			mp.erase(e);
		}else mp[e]=i;
	}
	for(const auto&[e,t]:mp)
		add(1,1,q,t,q,e);
	DSU dsu(n);
	solve(1,1,q,dsu);
}
```
