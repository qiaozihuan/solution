这个题怎么能没有纯分块算法的题解呢！

首先，我们在树上选择若干个关键点，满足这些点的深度在模 $B$ 意义下同余与 $k$。鸽巢原理给出，一定有一个 $k$ 使得选出的关键点个数小于等于 $\frac{n}{B}$。

容易发现此时任何一个点暴力向上跳最多 $B$ 步就可以到达一个关键点。

然后，我们考虑对每个关键点维护一个 vector，表示这个关键点到下一个关键点的路径上所有黑色的点。按深度排好序。

对于一个查询操作，我们暴力向上跳到离它最近的关键点，顺便更新答案；再在当前节点到根节点的所有 vector 的第一个元素里选一个深度最小的即可。

我们发现单点修改要修改一个子树中所有关键点的 vector，时间复杂度还是不对。所以考虑操作序列分块。

把修改操作暂存起来。假设现在存了 $P$ 个操作。对于一次查询操作，遍历 vector 时取第一个没有被暂存的操作更新成白色的节点。因为最多有 $P$ 个节点颜色被更新，所以最多会跳过 $P$ 个节点。还需要额外考虑白色变成黑色的点，只需要判断当前询问的点在不在它的子树内即可。

暴力重构是简单的，取 $B=P=\sqrt n$，时间复杂度 $O(n\sqrt n+q\sqrt n)$。

:::success[代码]
```cpp
#include<bits/stdc++.h>
#define ll int
using namespace std;
const ll N=1e5+10,B=325;

namespace IO{
	const static int _M=1e6+5,_K=2e6+5;
	char ibuf[_K],obuf[_K],_st[_K],*p1(0),*p2(0);
	static int _cnt=0,_top=0;
	inline void flush(){return fwrite(obuf,1,_cnt,stdout),_cnt=0,void();}
	struct AutoFlush{~AutoFlush(){flush();}}flusher;
	inline char gc(){return (p1==p2&&(p2=(p1=ibuf)+fread(ibuf,1,_K,stdin),p1==p2)?EOF:*p1++);}
	template<typename T>inline void read(T&x){
		x=0;char c;bool f=0;
		do{c=gc();if(c=='-') f=1;}while(c<48);do{x=(x<<3)+(x<<1)+(c^48);c=gc();}while(c>=48);
		return(f?x=~x+1,void():void()),void();
	}
	template<typename T>inline void readmod(T&x,ll mod){
		x=0;char c;
		do{c=gc();}while(c<48);do{x=((x<<3)+(x<<1)+(c^48))%mod;c=gc();}while(c>=48);
		return;
	}
	inline void pc(char c){obuf[_cnt++]=c;if(_cnt>=_M)flush();return;}
	inline void ps(string s){for(auto c:s)obuf[_cnt++]=c;if(_cnt>=_M)flush();return;}
	template<typename T>inline void write(T x,char c='\0'){
		if(x<0) pc('-'),x=-x;
		do{_st[++_top]=(x%10)|48;}while(x/=10);while(_top)pc(_st[_top--]);
		return(c?pc(c):void()),void();
	}
}using namespace IO;

ll n,q,op,x,u,v,fa[N],id[N],dep[N],tung[N],near[N],cs,tot,dfn[N],sz[N],T;
vector<pair<ll,ll> > Dep;
vector<ll> e[N],S[N/B+10],cg;
bool col[N];

inline void dfs1(ll u,ll f){
	
	dep[u]=dep[f]+1,tung[dep[u]%B]++,dfn[u]=++T,sz[u]=1,fa[u]=f;
	for(auto v:e[u]) if(v!=f) dfs1(v,u),sz[u]+=sz[v];
	
	return;
}

inline void dfs2(ll u){
	
	if(dep[u]%B==cs) id[u]=++tot;
	near[u]=id[u]?u:near[fa[u]];
	
	for(auto v:e[u]) if(v!=fa[u]) dfs2(v);
	
	return;
}

inline ll query(ll u){
	
	ll Ans=-1,v=near[u];
	for(int i=u;i!=v;i=fa[i]) if(col[i]) Ans=i;
	
	for(int i=v;i;i=near[fa[i]]) for(auto x:S[id[i]]) if(col[x]){Ans=x;break;}
	
	for(auto x:cg) if(col[x]&&dfn[x]<=dfn[u]&&dfn[x]+sz[x]>dfn[u]&&(Ans==-1||dep[x]<dep[Ans])) Ans=x;
	
	return Ans;
}

inline void rebuild(){
	
	cg.clear();
	
	for(int i=1;i<=n;i++) if(id[i]){
		
		ll op=near[fa[i]];
		S[id[i]].clear();
		
		for(int j=i;j!=op;j=fa[j]) if(col[j]) S[id[i]].push_back(j);
		reverse(S[id[i]].begin(),S[id[i]].end());
	}
	
	return;
}

int main(){
	
	read(n),read(q);
	for(int i=1;i<n;i++) read(u),read(v),e[u].push_back(v),e[v].push_back(u);
	
	dfs1(1,0),cs=min_element(tung,tung+B)-tung,dfs2(1);
	
	while(q--){
		
		read(op),read(x);
		if(op==0) col[x]^=1,cg.push_back(x);
		else write(query(x),'\n');
		
		if(cg.size()>=B) rebuild();
	}
	
	return 0;
}
```
:::
