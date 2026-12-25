大家都在用 AI 爆标，作为一个人类，我选择反向爆标。 

观测到数据范围为 $1\le n\le 3\times10^4$，$1\le q\le2\times 10^5$，我有一个邪恶的想法。

介于我不会写线段树（实则是不想写），我使用了极为优美的树上带修莫队。

值域是 $-3\times10^4\le w\le 3\times10^4$，我们可以加上一个偏移量使权值大于 $0$。

修改时，区间求和无疑是极好拿莫队维护的，区间最大值可以对值域分块每组询问 $O(\sqrt{V})$ 求出（$V=6\times10^4$ 是值域）。

维护一个树剖求 LCA。

树上莫队：

> 对树进行 dfs，每个点 $x$ 进入和离开时向序列加入 $x$，把树压成括号序列，定义数组 $f_x$ 为 $x$ 进入的位置，$g_x$ 为 $x$ 离开的位置。
> 
> 下面考虑一条路径 $(u,v)$ 如何映射在序列上（以下令 $f_u\le f_v$）。
> 
> - 当 $\text{lca}(u,v)=u$ 时，序列上从 $f_u$ 到 $f_v$ 的区间内，$(u,v)$ 路径上的节点恰好出现 $1$ 次，其他不在路径上的节点出现 $0$ 或 $2$ 次。
> 
> - 当 $\text{lca}(u,v)\ne u$ 时，序列上从 $g_u$ 到 $f_v$ 的区间内，$(u,v)$ 路径上的节点除 $\text{lca}(u,v)$ 外恰好出现 $1$ 次，其他节点出现 $0$ 或 $2$ 次，此时把 $\text{lca}(u,v)$ 特判一下加入就可以了。
> 
> 因为无用节点出现 $0$ 或 $2$ 次，维护 $vis_x$ 代表 $x$ 节点出现次数的奇偶性，遇到新数时 $vis_x$ 为 $1$ 则删除，为 $0$ 则加入。

但是我们遇到了一个问题：本题对于莫队略微卡常。

一般来说带修莫队的块长取 $B=n^\frac{2}{3}$。

介于本题 $n,q$ 并不是很同阶，我们按带修莫队最优块长 $B=\dfrac{n^\frac{2}{3}t^\frac{1}{3}}{m^\frac{1}{3}}$ 排序（$t$ 是修改数，$m$ 是询问数，$n$ 是原序列欧拉序长度即 $2n$）。

最优块长的证明较复杂，可见 [oi-wiki](https://oi-wiki.org/misc/modifiable-mo-algo/)。

以及奇偶性排序优化，预存 LCA。

时间复杂度 $O(n^\frac{2}{3}m^\frac{2}{3}t^\frac{1}{2})$ 喜提最劣解（应该是）。

:::success[AC Code]

```cpp
#include<bits/stdc++.h>
#define ll long long
#define endl '\n'
#define pb push_back
using namespace std;
const int N=2e5+5,M=3e4,B2=256,V=6e4+5;
int n,m,B,a[N],b[N],idx,cnt[N],id[N],f[N],g[N],fa[N],dfn[N],top[N],siz[N],dep[N],son[N],cntq,cntu,last[N],curmax,cursum,ans[N],vb[N];
bool vis[N];
struct qry{
	int l,r,t,x,typ,lca;
}q[N];
struct upd{
	int x,lst,to;
}up[N];
bool cmp(qry a,qry b){
	if(a.l/B!=b.l/B) return a.l<b.l;
	else if(a.r/B!=b.r/B){
        if(a.l/B&1) return a.r<b.r;
        else return a.r>b.r;
    }
	else{
        if(a.r/B&1) return a.t<b.t;
        else return a.t>b.t;
    }
}
vector<int> G[N];
void dfs1(int x,int ft){
	id[f[x]=++idx]=x;
	dep[x]=dep[ft]+1;
	siz[x]=1;
	fa[x]=ft;
	for(auto i:G[x]){
		if(i==ft) continue;
		dfs1(i,x);
		siz[x]+=siz[i];
		if(siz[i]>siz[son[x]]) son[x]=i;
	}
	id[g[x]=++idx]=x;
}
void dfs2(int x,int tp){
	top[x]=tp;
	if(son[x]) dfs2(son[x],tp);
	for(auto i:G[x]) if(i!=fa[x]&&i!=son[x]) dfs2(i,i);
}
int lca(int x,int y){
    while(top[x]!=top[y]){
        if(dep[top[x]]<dep[top[y]]) swap(x,y);
        x=fa[top[x]];
    }
    if(dep[x]>dep[y]) swap(x,y);
    return x;
}
inline void add(int x){
	if(vis[x]){
		cnt[a[x]]--;
		cursum-=a[x]-M;
		if(cnt[a[x]]==0){
			vb[a[x]/B2]--;
			if(curmax==a[x]){
				int b=a[x]/B2;
				while(b>=0&&vb[b]==0) b--;
				if(b<0) curmax=-1;
				else{
					int i=min((b+1)*B2-1,V-1);
					while(i>=0&&cnt[i]==0) i--;
					curmax=i;
				}
			}
		}
	}else{
		if(curmax<a[x]) curmax=a[x];
		if(cnt[a[x]]==0) vb[a[x]/B2]++;
		cnt[a[x]]++;
		cursum+=a[x]-M;
	}
	vis[x]^=1;
}
inline void update(int x,int t){
	if(vis[x]){
		add(x);
		a[x]=t;
		add(x);
	}else a[x]=t;
}
char ibuf[1<<20],*p1=ibuf,*p2=ibuf;
#define gc() (p1==p2&&(p2=(p1=ibuf)+fread(ibuf,1,1<<20,stdin),p1==p2)?EOF:*p1++)
inline int read(){
	int x=0,f=1;char c=gc();
    while(c<'0'||c>'9'){ if(c=='-') f=-1; c=gc(); }
    while(c>='0'&&c<='9') x=(x<<3)+(x<<1)+(c^48), c=gc();
	return x*f;
}
char obuf[1<<20],*pp=obuf;
inline void push(char c){
	if(pp-obuf==(1<<20))fwrite(obuf,1,1<<20,stdout),pp=obuf;
	*pp++=c;
}
inline void write(int x){
    if(x<0){ push('-'); x=-x; }
    static int st[12]; int top=0;
    if(!x) push('0');
    while(x) st[++top]=x%10, x/=10;
    while(top) push(st[top--]^48);
    push('\n');
}
inline void readstr(char *s){
    char c=gc();
    while(c<=' ') c=gc();
    while(c>' ') *s++=c, c=gc();
    *s=0;
}
int main(){
	ios::sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);
	n=read();
	for(int i=1,u,v;i<n;i++){
		u=read();
		v=read();
		G[u].pb(v);
		G[v].pb(u); 
	}
	dfs1(1,0);
	dfs2(1,1);
	for(int i=1;i<=n;i++) a[i]=read(),a[i]+=M,last[i]=a[i];
	m=read();
	for(int i=1,u,v;i<=m;i++){
		char op[10];
		readstr(op);
		u=read();
		v=read();
		if(op[1]=='M'){
			if(f[u]>f[v]) swap(u,v);
			int L=lca(u,v);
			q[++cntq]={L==u?f[u]:g[u],f[v],cntu,cntq,1,L};
		}
		else if(op[1]=='S'){
			if(f[u]>f[v]) swap(u,v);
			int L=lca(u,v);
			q[++cntq]={lca(u,v)==u?f[u]:g[u],f[v],cntu,cntq,2,L};
		}
		else{
			up[++cntu]={u,last[u],v+M};
			last[u]=v+M;
		}
	}
	B=pow(2*n,2.0/3)*pow(cntu,1.0/3)/pow(cntq,1.0/3);
	sort(q+1,q+cntq+1,cmp);
	int l=1,r=0,t=0;
	for(int i=1;i<=cntq;i++){
		while(l>q[i].l) add(id[--l]);
		while(r<q[i].r) add(id[++r]);
		while(l<q[i].l) add(id[l++]);
		while(r>q[i].r) add(id[r--]);
		while(t<q[i].t) t++,update(up[t].x,up[t].to);
		while(t>q[i].t) update(up[t].x,up[t].lst),t--;
		int x=id[l],y=id[r];
		int L=q[i].lca;
		if(L!=x&&L!=y){
			add(L);
			if(q[i].typ==1) ans[q[i].x]=curmax-M;
			else ans[q[i].x]=cursum;
			add(L);
		}else{
			if(q[i].typ==1) ans[q[i].x]=curmax-M;
			else ans[q[i].x]=cursum;
		}
	}
	for(int i=1;i<=cntq;i++) write(ans[i]);
	fwrite(obuf,1,pp-obuf,stdout);
	return 0;
}
```

:::
