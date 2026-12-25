考虑一个贪心策略，现在能走到的利润非负的点显然全都走完，但利润为负的点的价值有些复杂，以不同的初始价值进入会获得不同的收益，不过可以贪心地记录其收益非负的最小初始价值 $f$，达到后就走进去不劣。

考虑求 $f(u)$，维护当前余额 $x$，初始令做 $v_u$，开一个堆维护当前可达的 $f(v)$，重复执行直到 $x\ge f(u)$ 或所有 $v$ 价值均为负，找一个最小的 $f(v)$，若余额不够就提 $f(u)$，然后走进去。求答案是类似的。

瓶颈在于求 $f(u)$ 的过程，对每个 $u$ 都要跑一遍，复杂度 $O(n^2\log n)$。考虑优化，首先每个 $u$ 拓展到 $f(u)$ 的过程是一定的，后续选 $u$ 后可以直接跳过这些过程，维护该过程的利润以及剩下可以拓展的集合，某个祖先扫到的时候直接将拓展集合合并过去，同时你注意到该点本身在合并后就用不到了，故写一个可并堆即可，每个点的集合至多和他的一个祖先合并一次，故复杂度为 $O(n\log n)$。

```cpp
const int N=3e5+5;

int n;ll s;
ll x[N];int fa[N];vec<int> g[N];

int rt[N],tot,ls[N],rs[N],dis[N],id[N];
ll f[N],val[N];
int merge(int x,int y){
	if(!x||!y)return x+y;
	if(f[id[y]]<f[id[x]])swap(x,y);
	rs[x]=merge(rs[x],y);
	if(dis[rs[x]]>dis[ls[x]])swap(ls[x],rs[x]);
	dis[x]=dis[rs[x]]+1;
	return x;
}
void pop(int &x){x=merge(ls[x],rs[x]);}

void INIT(){}
void MAIN(){
	read(n,s);
	rep(i,1,n)read(x[i],fa[i]),g[fa[i]].pub(i);
	per(i,n,0){
		f[i]=max(0ll,-x[i]),val[i]=x[i];
		for(auto y:g[i])if(f[y]<INF){
			id[++tot]=y;
			rt[i]=merge(rt[i],tot);
		}
		ll t=f[i]+val[i];
		while(rt[i]&&val[i]<0){
			int y=id[rt[i]];pop(rt[i]);
			if(t<f[y])f[i]+=f[y]-t,t=f[y];
			val[i]+=val[y],t+=val[y];
			rt[i]=merge(rt[i],rt[y]);
		}
		if(val[i]<0)f[i]=INF;
	}
	ll t=s,ans=0;
	while(rt[0]){
		int y=id[rt[0]];pop(rt[0]);
		if(t<f[y])break;
		ans+=val[y],t+=val[y];
		rt[0]=merge(rt[0],rt[y]);
	}
	put(ans);
}
```
