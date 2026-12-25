### 思路

首先对于一个询问我们可以知道对应的 $x$ 是多少，把询问挂 $x$ 上，现在我们需要知道 $y$ 和 $\operatorname{LCA}(x,y)$。

先考虑 $\operatorname{LCA}(x,y)$，我们对于点 $x$ 记录其到根链上每个点 $p$ 作为 $\operatorname{LCA(x,y)}$ 时合法的 $y$ 数量，就只要找到第一个前缀和大于等于 $k$ 的 $p$ 即可，显然可以主席树维护。

现在考虑找 $y$，容易发现 $y$ 是一个区间或者是一个区间扣掉一个区间的第 $k$ 大，还是可以主席树维护，然后做完了。

### 代码

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
#define getchar() (p1==p2&&(p2=(p1=buf)+fread(buf,1,1<<21,stdin),p1==p2)?EOF:*p1++)
char buf[1<<23],*p1=buf,*p2=buf;
int read(){int p=0,flg=1;char c=getchar();while(c<'0'||c>'9'){if(c=='-') flg=-1;c=getchar();}while(c>='0'&&c<='9'){p=p*10+c-'0';c=getchar();}return p*flg;}
int n,m,R,ans[100010],f[100010][21],dep[200010],rt[100010],dfn[100010],id[100010],tim,siz[100010],lca[100010],cnt;vector<int>e[100010];vector<array<int,2>>Q[100010];struct seg{int ls,rs,sum;}t[5000010];
void modify(int &now,int l,int r,int x,int v){
	int tmp=now;t[now=++cnt]=t[tmp];t[now].sum+=v;if(l==r) return ;
	int mid=(l+r)>>1;if(x<=mid) modify(t[now].ls,l,mid,x,v);else modify(t[now].rs,mid+1,r,x,v);
}
int query(int now,int l,int r,int &k){
	if(l==r) return l;
	int mid=(l+r)>>1;if(t[t[now].ls].sum>=k) return query(t[now].ls,l,mid,k);else{k-=t[t[now].ls].sum;return query(t[now].rs,mid+1,r,k);}
}
int kth(int A,int B,int l,int r,int k){
	if(l==r) return l;
	int mid=(l+r)>>1,res=t[t[A].ls].sum-t[t[B].ls].sum;if(k<=res) return kth(t[A].ls,t[B].ls,l,mid,k);else return kth(t[A].rs,t[B].rs,mid+1,r,k-res);
}
int Kth(int A,int B,int C,int D,int l,int r,int k){
	if(l==r) return l;
	int mid=(l+r)>>1,res=t[t[A].ls].sum-t[t[B].ls].sum+t[t[C].ls].sum-t[t[D].ls].sum;if(k<=res) return Kth(t[A].ls,t[B].ls,t[C].ls,t[D].ls,l,mid,k);else return Kth(t[A].rs,t[B].rs,t[C].rs,t[D].rs,mid+1,r,k-res);
}
signed main(){
	n=read();m=read();for(int i=1;i<=n;i++){int u=read();if(!u) R=i;else e[u].push_back(i);}for(int i=1;i<=m;i++){int k=read()-1;Q[k/n+1].push_back({k%n+1,i});}
	function<void(int)>dfs=[&](int u){
		id[dfn[u]=++tim]=u;siz[u]=1;for(int i=1;i<=20;i++) f[u][i]=f[f[u][i-1]][i-1];
		for(auto v:e[u]){dep[v]=dep[u]+1;f[v][0]=u;dfs(v);siz[u]+=siz[v];}
	};dfs(R);
	auto find=[&](int u,int l){for(int i=20;~i;i--) if(dep[u]-(1<<i)>dep[l]) u=f[u][i];return u;};
	function<void(int,int)>getlca=[&](int u,int fa){
		rt[u]=rt[fa];modify(rt[u],1,n,u,siz[u]);if(fa) modify(rt[u],1,n,fa,-siz[u]);
		for(auto &i:Q[u]) lca[i[1]]=query(rt[u],1,n,i[0]);for(auto v:e[u]) getlca(v,u);
	};getlca(R,0);for(int i=1;i<=cnt;i++) t[i].ls=t[i].rs=t[i].sum=0;cnt=0;
	for(int i=1;i<=n;i++) rt[i]=rt[i-1],modify(rt[i],1,n,id[i],1);
	for(int i=1;i<=n;i++) for(auto j:Q[i]){
		if(i==lca[j[1]]) ans[j[1]]=(i-1)*n*n+(lca[j[1]]-1)*n+kth(rt[dfn[i]+siz[i]-1],rt[dfn[i]-1],1,n,j[0])-1;
		else{int u=find(i,lca[j[1]]);ans[j[1]]=(i-1)*n*n+(lca[j[1]]-1)*n+Kth(rt[dfn[lca[j[1]]]+siz[lca[j[1]]]-1],rt[dfn[u]+siz[u]-1],rt[dfn[u]-1],rt[dfn[lca[j[1]]]-1],1,n,j[0])-1;}
	}for(int i=1;i<=m;i++) cout<<ans[i]<<'\n';
	return 0;
}
```
