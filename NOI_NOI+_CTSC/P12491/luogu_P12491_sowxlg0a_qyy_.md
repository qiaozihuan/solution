### [P12491 [集训队互测 2024] 串联](https://www.luogu.com.cn/problem/P12491)

~~前置：[P3806 【模板】点分治](https://www.luogu.com.cn/problem/P3806)。~~

#### solution

尝试点分治。考虑对于每个点分治中心如何统计答案。

要求 $\min a \times \sum b\ge V$，套路的遍历一次求出根到每个点路径上的 $\min a$ 和 $\sum b$（不算根节点本身），分别设为 $A,B$。

统计的时候两条路径的 $A$ 还要取 $\min$，不好处理，所以考虑排序后按照 $A$ 从大到小插入每条路径，插入前统计，这样统计时的 $\min a$ 一定是当前处理到的路径的 $A$。

统计当前路径的答案时，把根节点的贡献拼上（$A=\min(A,a_{rt}),B\gets B+b_{rt}$）。假设之前插入的某条路径的 $\sum b=B'$。那么这两条路径拼起来合法的条件即为：

- 两条路径在根节点的不同子树内。
- $A\times (B'+B)\ge V$。

答案即为 $(B'+B)$，所以需要在合法条件下找到最小 $B'$。

第二条式子化一化变成 $B'\ge \lceil \frac{V}{A} \rceil -B$。差不多是一个单点更新，查询后缀最小值状物，还有一个额外的不同子树条件。

考虑用根的每个儿子给它的子树“染色”。两个点处于不同子树当且仅当它们颜色不同。

反转一下变成查询前缀，然后树状数组。BIT 上每个节点维护一个最小值，最小值的颜色，与最小值颜色不同的次小值。查询的时候只用颜色不同的值更新即可。

复杂度 $O(n\log^2 n)$，常数很小。

#### code

除了板子似乎没什么细节，谔谔。

```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
bool LIZ_;
typedef pair<int,int> pii;
typedef pair<pii,pii> PII;
inline void chkx(int &x,int y){x=max(x,y);}
inline void chkn(int &x,int y){x=min(x,y);}
const int maxn=200004,inf=1e9+58623;
const ll lnf=1e18+58623;
int n;ll V;
int a[maxn],b[maxn];
struct Edge{int to,nxt;}edg[maxn<<1];
int hd[maxn],tt;
inline void add(int u,int v){edg[++tt]={v,hd[u]},hd[u]=tt;}
bool kcs[maxn];
int tot,rt;
int siz[maxn],mx[maxn];
void rsi(int u,int fa){
	siz[u]=1;
	for(int e=hd[u],v;e;e=edg[e].nxt){
		v=edg[e].to;if(kcs[v]||v==fa) continue;
		rsi(v,u),siz[u]+=siz[v]; 
	}
}
void get(int u,int fa){
	mx[u]=tot-siz[u];
	for(int e=hd[u],v;e;e=edg[e].nxt){
		v=edg[e].to;if(kcs[v]||v==fa) continue;
		get(v,u),chkx(mx[u],siz[v]);
	}(mx[u]<mx[rt])&&(rt=u);
}
int mky;
struct Node{
	ll B;int A,col;
	inline void fu(const int &AA,const ll &BB,const int &C){A=AA,B=BB,col=C;}
	bool operator <(const Node &qyy)const{return A>qyy.A;}
}yys[maxn];
ll o[maxn],len;
namespace BIT{
	ll fx[maxn],sx[maxn];
	int cl[maxn];
	inline void updq(int i,const ll &val,const int &col){
		for(;i<=len;i+=i&-i){
			if(val<fx[i]){
				if(cl[i]!=col) sx[i]=fx[i];
				fx[i]=val,cl[i]=col;
			}
			else if(val<sx[i]&&col!=cl[i]) sx[i]=val;
		}
	}
	inline void upd(int i,const ll &val,const int &col){updq(len-i+1,val,col);}
	inline ll qry(int i,int col){
		ll res=lnf;
		for(;i;i&=i-1){res=min(res,(cl[i]==col)?sx[i]:fx[i]);}
		return res;
	}
}using namespace BIT;
void dfs(int u,int fa,int A,ll B,const int &C){
	chkn(A,a[u]),B+=b[u];
	yys[++mky].fu(A,B,C);
	for(int e=hd[u],v;e;e=edg[e].nxt){
		v=edg[e].to;if(kcs[v]||v==fa) continue;
		dfs(v,u,A,B,C);
	}
}
ll ans;
void solv(int u){
	mky=0;
	yys[++mky].fu(inf,0,0);
	for(int e=hd[u],v;e;e=edg[e].nxt){
		v=edg[e].to;if(kcs[v]) continue;
		dfs(v,u,inf,0,v);
	}
	for(int i=1;i<=mky;i++) o[i]=yys[i].B;
	sort(o+1,o+1+mky),len=unique(o+1,o+1+mky)-(o+1);
	sort(yys+1,yys+1+mky);
	for(int i=1;i<=len;i++) fx[i]=sx[i]=lnf,cl[i]=-1;
	for(int i=1;i<=mky;i++){
		const int A=min(yys[i].A,a[u]);
		const ll B=yys[i].B+b[u],S=(V+A-1)/A-B;
		if(S<=o[len]){
			const ll res=qry(len-(lower_bound(o+1,o+1+len,S)-o)+1,yys[i].col);
			ans=min(ans,res+B);
		}
		upd(lower_bound(o+1,o+1+len,yys[i].B)-o,yys[i].B,yys[i].col);
	}
}
void dvd(int u){
	kcs[u]=1;
	solv(u);
	for(int e=hd[u],v;e;e=edg[e].nxt){
		v=edg[e].to;if(kcs[v]) continue;
		rsi(v,u),tot=siz[v],rt=0,get(v,u),rsi(rt,0);
		dvd(rt);
	}
}
void Solve(){
	cin>>n>>V;
	for(int i=1;i<=n;i++) cin>>a[i]>>b[i];
	for(int i=1,u,v;i<n;i++) cin>>u>>v,add(u,v),add(v,u);
	mx[0]=n+58623;
	rsi(1,0),tot=n,rt=0,get(1,0),rsi(rt,0);
	ans=lnf;
	dvd(rt);
	for(int i=1;i<=n;i++) if((ll)a[i]*b[i]>=V) ans=min(ans,(ll)b[i]);
	cout<<ans<<'\n';
}
bool JUUN_;
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	Solve();
	#ifdef Jiuun_Sheh
		cerr<<"\n\nLIMIT\n"<<(clock()*1000./CLOCKS_PER_SEC)<<"ms\n"<<fixed<<setprecision(3)<<((&LIZ_-&JUUN_)/1024./1024)<<"MB\n";
	#endif
	return 0;
}
```
