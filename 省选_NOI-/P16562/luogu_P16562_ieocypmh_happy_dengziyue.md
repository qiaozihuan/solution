### 1 思路

先考虑不带修的做法。显然最优解是：每次选取 $u$ 满足 $u$ 没被清空但 $u$ 的子孙都被清空了，然后进行操作。记仅考虑 $u$ 子树时的答案为 $f_u$，显然有：

$$f_u=\operatorname{max}(a_u,\sum f_v)$$

引入修改，对于此类问题，考虑矩阵乘法优化动态规划，并使用树链剖分维护。记 $g_u$ 为 $u$ 轻儿子 $f_v$ 之和，有：

$$\sum f_v=f_{son_u}+g_u$$

$$f_u=\operatorname{max}(a_u,f_{son_u}+g_u)$$

显然可转化为 $\operatorname{max}+$ 矩阵：

$$\left[\begin{matrix}g_u&a_u\\-\infin&0\end{matrix}\right]\times\left[\begin{matrix}f_{son_u}\\0\end{matrix}\right]=\left[\begin{matrix}f_u\\0\end{matrix}\right]$$

每次更新时更新涉及的链即可。时间复杂度 $\Theta(n\log^2n)$。

### 2 代码与记录

```cpp
#include<bits/stdc++.h>
using namespace std;
#define max_n 200000
#define inf ((long long)1e15)
int tid;
int n;
int q;
int fa[max_n+2];
vector<int>g[max_n+2];
long long a[max_n+2];
int de[max_n+2];
int si[max_n+2];
int son[max_n+2];
int dfn[max_n+2],dfni=0;
int rk[max_n+2];
int top[max_n+2];
int ed[max_n+2];
long long dpf[max_n+2];
long long dpg[max_n+2];
struct M{
	long long a[2][2];
	long long* operator[](int x){return a[x];}
};
struct T{
	int l,r;
	M res;
}tr[max_n<<2];
inline long long read(){
	char c=getchar();
	long long res=0;
	while(c<'0'||c>'9')c=getchar();
	while(c>='0'&&c<='9'){res=res*10+(c^48); c=getchar();}
	return res;
}
M operator*(M a,M b){
	M res; res[0][0]=res[0][1]=res[1][0]=res[1][1]=-inf;
	for(int i=0;i<2;++i){
		for(int j=0;j<2;++j){
			for(int k=0;k<2;++k)res[i][j]=max(res[i][j],a[i][k]+b[k][j]);
		}
	}
	return res;
}
inline void dfs1(int u){
	de[u]=de[fa[u]]+1; si[u]=1; son[u]=0;
	for(auto v:g[u]){
		dfs1(v); si[u]+=si[v];
		if(si[v]>si[son[u]])son[u]=v;
	}
	dpf[u]=dpg[u]=0;
	for(auto v:g[u]){
		dpf[u]+=dpf[v];
		if(v!=son[u])dpg[u]+=dpf[v];
	}
	dpf[u]=max(dpf[u],a[u]);
}
inline void dfs2(int u,int tp){
	rk[dfn[u]=++dfni]=u; top[u]=tp;
	if(!son[u])return;
	dfs2(son[u],tp);
	for(auto v:g[u]){
		if(v!=son[u])dfs2(v,v);
	}
}
inline T pu(T a,T b){T res; res.l=a.l; res.r=b.r; res.res=a.res*b.res; return res;}
inline void build(int o,int l,int r){
	tr[o].l=l; tr[o].r=r;
	if(l>=r){
		tr[o].res[0][0]=dpg[rk[l]]; tr[o].res[0][1]=a[rk[l]];
		tr[o].res[1][0]=-inf; tr[o].res[1][1]=0; return;
	}
	int mid=(l+r)>>1;
	build(o<<1,l,mid); build(o<<1|1,mid+1,r);
	tr[o]=pu(tr[o<<1],tr[o<<1|1]);
}
inline void upd(int o,int x){
	int l=tr[o].l,r=tr[o].r;
	if(l>=r){
		tr[o].res[0][0]=dpg[rk[l]]; tr[o].res[0][1]=a[rk[l]];
		tr[o].res[1][0]=-inf; tr[o].res[1][1]=0; return;
	}
	int mid=(l+r)>>1;
	if(x<=mid)upd(o<<1,x); else upd(o<<1|1,x);
	tr[o]=pu(tr[o<<1],tr[o<<1|1]);
}
inline T query(int o,int ql,int qr){
	int l=tr[o].l,r=tr[o].r;
	if(ql<=l&&r<=qr)return tr[o];
	int mid=(l+r)>>1;
	if(ql<=mid&&qr>mid)return pu(query(o<<1,ql,qr),query(o<<1|1,ql,qr));
	return (ql<=mid)?query(o<<1,ql,qr):query(o<<1|1,ql,qr);
}
inline long long askans(int u){
	int l=dfn[u],r=dfn[ed[u]];
	M res=query(1,l,r).res;
	return max(res[0][0],res[0][1]);
}
int main(){
	#ifdef dzy
	freopen("P16562_1.in","r",stdin);
	freopen("P16562_1.out","w",stdout);
	#endif
	tid=read();
	for(int ca=1;ca<=tid;++ca){
		n=read(); q=read();
		for(int i=1;i<=n;++i)g[i].clear();
		for(int i=2;i<=n;++i)g[fa[i]=read()].push_back(i);
		for(int i=1;i<=n;++i)a[i]=read();
		dfs1(1); dfni=0; dfs2(1,1);
		for(int i=1;i<=n;++i){
			if(son[i])continue;
			for(int u=i;de[u]>=de[top[i]];u=fa[u])ed[u]=i;
		}
		build(1,1,n);
		printf("%lld\n",askans(1));
		for(int caq=1,u;caq<=q;++caq){
			a[u=read()]=read();
			for(;u;u=fa[top[u]]){
				upd(1,dfn[u]);
				long long w=askans(top[u]);
				if(top[u]!=1)dpg[fa[top[u]]]+=w-dpf[top[u]];
				dpf[top[u]]=w;
			}
			printf("%lld\n",askans(1)); 
		}
	}
	return 0;
}
```

[记录传送门](https://www.luogu.com.cn/record/282214440)

By **dengziyue**
