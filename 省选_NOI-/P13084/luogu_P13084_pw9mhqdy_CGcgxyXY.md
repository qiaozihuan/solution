# [P13084 [NOISG 2017] I want to be the very best too! / 宝可梦大师](https://www.luogu.com.cn/problem/P13084)
## Description
给定一个 $n \times m$ 的网格图，每个点 $(i,j)$ 有一个权值 $w_{i,j}$ 和一个颜色 $c_{i,j}$。  

$q$ 次操作，分为修改和查询。  
修改操作为修改一个点的颜色。  
查询操作为询问从 $(x,y)$（题面内为 $(y,x)$）开始，只经过 $w_{i,j} \leq z$ 的点，最多可以经过多少种颜色。
## Solution
由于 $n \times m$ 网格图的边数是 $O(nm)$ 的，并且询问限制是只经过权值 $\leq z$ 的点，可以想到构建 Kruskal 重构树。  

这样询问就变成了子树内的叶子颜色数。  

用 dfs 序转到序列上，变成单点修改区间数颜色。

直接上 cdq / 树套树在 dfs 序上维护同色前驱位置 $pre$，查询做二维数点。  
或者三维莫队，变成 dfs 序上 $(l,r,t)$ 三个维度移动。  

记 $S=nm$，修改次数为 $C$，查询次数为 $Q$。  
cdq 时空复杂度分别 $O((S+C+Q)\log (S+C+Q)\log S)$ 和 $O(S+C+Q)$。  
树套树 时空复杂度分别 $O((S+C+Q)\log (S+C)\log S)$ 和 $O((S+C)\log (S+C)\log S)$。   
三维莫队时空复杂度分别 $O(S \log S+Q \log Q+(QS)^{\frac{2}{3}}(C+S)^{\frac{1}{3}})$ 和 $O(S+C+Q)$。

还有一些实现上的细节：

由于需要 $z \geq \max(w_u,w_v)$ 才连通，所以 $(u,v)$ 边权应为 $\max(w_u,w_v)$。  

询问找祖先可以不用倍增，把询问挂到重构树上，在 dfs 的时候用栈存下来到根路径，在栈上面做二分就行。  
注意如果 $w_{x,y}>z$，答案为 $0$，可以直接特判。

如果使用 cdq 分治或者树套树，需要注意修改的常数。  
每次修改最多会改变三个点的 $pre$ 值，最多有六次操作。  
查询可以不用 $\sum_{x \le r}[pre_x<l]-\sum_{x <l}[pre_x<l]$，右边式子显然成立可以直接减掉 $(l-1)$。  
或者也可以用区间长度减去重复颜色数，统计 $len-\sum_{x \leq r}[pre_x \geq l]$。

如果使用三维莫队，注意块长选取，$B=(\frac{S^2C}{Q})^{\frac{1}{3}}$ 时得到最优复杂度，实际上考虑常数可以小一点。  
以及注意向下取整可能得到块长为 $0$，可以直接给块长再加上 $1$。  
也有可能有效查询数量为 $0$，也可以直接加 $1$。  

## Code
:::info[cdq]
```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define rep(a,b,c) for(int a=(b);a<=(c);++a)
#define per(a,b,c) for(int a=(b);a>=(c);--a)
const int S=5e4+5,N=1e5+5,M=6.5e5+5;
int n,m,q;
vector <int> a[S],c[S],idx[S];
int cnt;
int ope[N],nod[N],opx[N],anc[N],ans[N];
vector <int> qry[N];
struct edge{
	int u,v,w;
}e[N];
int ct;
int fa[N];
int find(int x){
	return x==fa[x]?x:fa[x]=find(fa[x]);
}
int b[N],co[S],col[S];
int in[N],out[N],dfn;
int ls[N],rs[N];
int stk[N],top;
int pre[S];
struct op{
	int p,x,typ,id;
}o[M];
int tot;
set <int> s[S];
void upd(int p){
	int x=col[p];
	o[++tot]={p,pre[p],-1,0};
	auto it=s[x].lower_bound(p);
	if(it==s[x].begin()) pre[p]=0;
	else pre[p]=*--it;
	o[++tot]={p,pre[p],1,0};
}
void dfs(int u){
	stk[++top]=u;
	in[u]=dfn+1;
	if(!ls[u]&&!rs[u]){
		++dfn;
		int x=co[u];
		col[dfn]=x;
		pre[dfn]=s[x].empty()?0:*prev(s[x].end());
		s[x].insert(dfn);
		o[++tot]={dfn,pre[dfn],1,0};
		for(int i:qry[u]){
			int l=1,r=top+1;
			while(l<r){
				int mid=(l+r)>>1;
				if(b[stk[mid]]<=opx[i]) r=mid;
				else l=mid+1;
			}
			anc[i]=stk[l];
		}
	}
	else dfs(ls[u]),dfs(rs[u]);
	stk[top--]=0;
	out[u]=dfn;
}
int t[S];
void add(int p,int x){
	++p;
	while(p) t[p]+=x,p&=p-1;
}
int sum(int p){
	++p;
	int res=0;
	while(p<=dfn) res+=t[p],p+=p&-p;
	return res;
}
void cdq(int l,int r){
	if(l==r) return;
	int mid=(l+r)>>1;
	cdq(l,mid);
	cdq(mid+1,r);
	int j=l;
	rep(i,mid+1,r){
		while(j<=mid&&o[j].p<=o[i].p){
			if(o[j].typ) add(o[j].x,o[j].typ);
			++j;
		}
		if(o[i].id) ans[o[i].id]-=sum(o[i].x);
	}
	rep(i,l,j-1) if(o[i].typ) add(o[i].x,-o[i].typ);
	inplace_merge(o+l,o+mid+1,o+r+1,[](const op &x,const op &y){return x.p<y.p;});
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	cin>>n>>m>>q;
	rep(i,1,n) a[i].resize(m+1),c[i].resize(m+1),idx[i].resize(m+1);
	rep(i,1,n) rep(j,1,m) cin>>a[i][j];
	rep(i,1,n) rep(j,1,m) cin>>c[i][j];
	rep(i,1,n) rep(j,1,m) idx[i][j]=++cnt;
	rep(i,1,q){
		cin>>ope[i];
		int x,y;
		cin>>y>>x;
		nod[i]=idx[x][y];
		cin>>opx[i];
		if(ope[i]==2) qry[nod[i]].push_back(i);
	}
	rep(i,1,n) rep(j,1,m-1) e[++ct]={idx[i][j],idx[i][j+1],max(a[i][j],a[i][j+1])};
	rep(i,1,n-1) rep(j,1,m) e[++ct]={idx[i][j],idx[i+1][j],max(a[i][j],a[i+1][j])};
	sort(e+1,e+ct+1,[](const edge &x,const edge &y){return x.w<y.w;});
	rep(i,1,n) rep(j,1,m) b[idx[i][j]]=a[i][j],co[idx[i][j]]=c[i][j];
	rep(i,1,cnt*2) fa[i]=i;
	rep(i,1,ct){
		int u=find(e[i].u),v=find(e[i].v);
		if(u==v) continue;
		fa[u]=fa[v]=++cnt;
		ls[cnt]=u,rs[cnt]=v;
		b[cnt]=e[i].w;
	}
	dfs(cnt);
	rep(i,1,q){
		if(ope[i]==1){
			int u=nod[i];
			int p=in[u],x=col[p];
			s[x].erase(p);
			auto it=s[x].upper_bound(p);
			if(it!=s[x].end()) upd(*it);
			x=col[p]=opx[i];
			s[x].insert(p);
			upd(p);
			it=s[x].upper_bound(p);
			if(it!=s[x].end()) upd(*it);
		}
		else{
			int u=anc[i];
			if(u) o[++tot]={out[u],in[u],0,i},ans[i]=out[u]-in[u]+1;
		}
	}
	cdq(1,tot);
	rep(i,1,q) if(ope[i]==2) cout<<ans[i]<<'\n';
	return 0;
}
```
:::
:::info[莫队]
```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define rep(a,b,c) for(int a=(b);a<=(c);++a)
#define per(a,b,c) for(int a=(b);a>=(c);--a)
const int S=5e4+5,N=1e5+5;
int n,m,q;
vector <int> a[S],c[S],idx[S];
int cnt;
int ope[N],nod[N],opx[N],anc[N],ans[N];
vector <int> qry[N];
struct edge{
	int u,v,w;
}e[N];
int ct;
int fa[N];
int find(int x){
	return x==fa[x]?x:fa[x]=find(fa[x]);
}
int b[N],co[S],col[S];
int in[N],out[N],dfn;
int ls[N],rs[N];
int stk[N],top;
void dfs(int u){
	stk[++top]=u;
	in[u]=dfn+1;
	if(!ls[u]&&!rs[u]){
		++dfn;
		int x=co[u];
		col[dfn]=x;
		for(int i:qry[u]){
			int l=1,r=top+1;
			while(l<r){
				int mid=(l+r)>>1;
				if(b[stk[mid]]<=opx[i]) r=mid;
				else l=mid+1;
			}
			anc[i]=stk[l];
		}
	}
	else dfs(ls[u]),dfs(rs[u]);
	stk[top--]=0;
	out[u]=dfn;
}
int pos[N],val[N],tim;
struct qy{
	int l,r,t,id;
}qu[N];
int cq;
int len,blk[N];
int buc[S],res;
int l=1,r=0,t=0;
inline void add(int x){
	res+=!buc[x]++;
}
inline void del(int x){
	res-=!--buc[x];
}
inline void upd(int t){
	int p=pos[t];
	if(l<=p&&p<=r) del(col[p]),add(val[t]);
	swap(col[p],val[t]);
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	cin>>n>>m>>q;
	rep(i,1,n) a[i].resize(m+1),c[i].resize(m+1),idx[i].resize(m+1);
	rep(i,1,n) rep(j,1,m) cin>>a[i][j];
	rep(i,1,n) rep(j,1,m) cin>>c[i][j];
	rep(i,1,n) rep(j,1,m) idx[i][j]=++cnt;
	rep(i,1,q){
		cin>>ope[i];
		int x,y;
		cin>>y>>x;
		nod[i]=idx[x][y];
		cin>>opx[i];
		if(ope[i]==2) qry[nod[i]].push_back(i);
	}
	rep(i,1,n) rep(j,1,m-1) e[++ct]={idx[i][j],idx[i][j+1],max(a[i][j],a[i][j+1])};
	rep(i,1,n-1) rep(j,1,m) e[++ct]={idx[i][j],idx[i+1][j],max(a[i][j],a[i+1][j])};
	sort(e+1,e+ct+1,[](const edge &x,const edge &y){return x.w<y.w;});
	rep(i,1,n) rep(j,1,m) b[idx[i][j]]=a[i][j],co[idx[i][j]]=c[i][j];
	rep(i,1,cnt*2) fa[i]=i;
	rep(i,1,ct){
		int u=find(e[i].u),v=find(e[i].v);
		if(u==v) continue;
		fa[u]=fa[v]=++cnt;
		ls[cnt]=u,rs[cnt]=v;
		b[cnt]=e[i].w;
	}
	dfs(cnt);
	rep(i,1,q){
		if(ope[i]==1){
			++tim;
			pos[tim]=in[nod[i]];
			val[tim]=opx[i];
		}
		else{
			int u=anc[i];
			if(u) qu[++cq]={in[u],out[u],tim,i};
		}
	}
	len=pow(1LL*dfn*dfn*tim/(cq+1),0.333)+1;
	rep(i,1,dfn) blk[i]=(i-1)/len+1;
	sort(qu+1,qu+cq+1,[](const qy &x,const qy &y){return blk[x.l]==blk[y.l]?blk[x.r]==blk[y.r]?blk[x.r]&1?x.t<y.t:x.t>y.t:blk[x.l]&1?x.r<y.r:x.r>y.r:x.l<y.l;});
	rep(i,1,cq){
		int ql=qu[i].l,qr=qu[i].r,qt=qu[i].t;
		while(ql<l) add(col[--l]);
		while(r<qr) add(col[++r]);
		while(l<ql) del(col[l++]);
		while(qr<r) del(col[r--]);
		while(t<qt) upd(++t);
		while(qt<t) upd(t--);
		ans[qu[i].id]=res;
	}
	rep(i,1,q) if(ope[i]==2) cout<<ans[i]<<'\n';
	return 0;
}
```
:::
由于修改的常数，这题里面 cdq 基本跑不过莫队，树套树更慢。

目前这个莫队是[最优解 rk1](https://www.luogu.com.cn/record/list?pid=P13084&orderBy=1)。
