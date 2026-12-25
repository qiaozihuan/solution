这题是问路径上数的质因数的并集大小，所以对于每个质因数分别考虑它有没有出现过。

令 $V$ 表示 $a_i$ 的值域。运用经典套路，把质因数以 $\sqrt V$ 为界分开考虑。

对于大于 $\sqrt V$ 的质因数，每个点上至多有一个，所以用树上莫队数颜色的方法维护就行，不详细讲。

对于小于等于 $\sqrt V$ 的质因数，总的种类数不会很多，也就是 $316$ 以内的质数个数，只有 $65$ 个。所以对于每个点，用 bitset 维护其质因数集合，再用倍增来合并路径信息。

具体的，令 $f_{u,k}$ 表示树上 $u$ 节点到其 $2^k$ 级祖先路径上的数的质因数的并集，转移是容易的。查询路径信息时，因为合并的区间可以有重复，所以可以使用类似 st 表的方式来合并，具体见代码。

时间复杂度 $O(n\sqrt V+n\sqrt q+\frac{n\pi(\sqrt V)\text{log}\ n+q\pi(\sqrt V)}{w})$。其中 $\pi(\sqrt V)$ 指 $\sqrt V$ 以内的质数个数，$w$ 指 $64$。

代码：


```cpp
#include<bits/stdc++.h>
#define pb push_back
using namespace std;
const int V=2e5+5,v=1e5,B=320;
int isp[V],tot,el[V],st[V],ed[V],b[V],cnt,mi[V],pos[V],t[V],a[V],n,m,x,y;
int dep[V],to[V],fa[V][16],rx,ry,dex,dey,kx,ky,lg[V],ans[V],vis[V],res,kc,lca,yx,yy;
bool h[V];
vector<int> g[V];
bitset<128> f[V][16],p;
struct mo{
	int l,r,ex,id;
}q[V];
bool cmb(mo x,mo y){
	if(pos[x.l]!=pos[y.l]) return pos[x.l]<pos[y.l];
	if(pos[x.l]&1) return x.r<y.r;
	return x.r>y.r;
}
void init(){
	for(int i=2;i<=v;i++){
		if(!h[i]){
			isp[++tot]=i;
			if(i<=B) to[i]=tot;
		}
		for(int j=1;j<=tot&&i*isp[j]<=v;j++){
			h[i*isp[j]]=1;
			if(i%isp[j]==0) break;
		}
	}
	tot=0;
}
void dfs(int x,int y){
	el[++tot]=x; st[x]=tot;
	dep[x]=dep[y]+1;
	for(int j:g[x]){
		if(j==y) continue;
		fa[j][0]=x;
		for(int k=1;k<16;k++) fa[j][k]=fa[fa[j][k-1]][k-1],f[j][k]=(f[j][k-1]|f[fa[j][k-1]][k-1]);
		dfs(j,x);
	}
	el[++tot]=x; ed[x]=tot;
}
int kfa(int x,int k){//x 的 k 级祖先 
	for(int i=15;~i;i--) if(k>=(1<<i)) x=fa[x][i],k-=(1<<i);
	return x;
}
int LCA(int x,int y,int id){
	if(st[x]>st[y]) swap(x,y); rx=x,ry=y;
	if(dep[x]<dep[y]) swap(x,y); yx=x,yy=y;
	for(int i=15;~i;i--) if(dep[fa[x][i]]>=dep[y]) x=fa[x][i];
	if(x==y) lca=x,q[id]={st[rx],st[ry],0,id};
	for(int i=15;~i;i--) if(fa[x][i]!=fa[y][i]) x=fa[x][i],y=fa[y][i];
	if(x!=y) lca=fa[x][0],q[id]={ed[rx],st[ry],lca,id};
	//找 lca，并处理出莫队的 q 数组 
	dex=dep[yx]-dep[lca]+1,dey=dep[yy]-dep[lca]+1;
	kx=lg[dex],ky=lg[dey];
	p.reset();
	p|=f[yx][kx]|f[yy][ky];
	p|=f[kfa(yx,dex-(1<<kx))][kx]|f[kfa(yy,dey-(1<<ky))][ky];
	//倍增跳合并，这里只跳了常数次 
	return p.count();
}
void upd(int x){
	if(a[x]==1) return;
	//a[x] 不等于 1，就是有大于 B 的质因子 
	if(!vis[x]) res+=(++t[a[x]]==1);
	else res-=(--t[a[x]]==0);
	vis[x]^=1;
}
void mo_algo(){
	kc=(2*n>=sqrt(m)?2*n/sqrt(m):sqrt(2*n));
	for(int i=1;i<=n*2;i++) pos[i]=(i+kc-1)/kc;
	sort(q+1,q+m+1,cmb);
	for(int i=1,l=1,r=0;i<=m;i++){
		while(l>q[i].l) upd(el[--l]);
		while(r<q[i].r) upd(el[++r]);
		while(l<q[i].l) upd(el[l++]);
		while(r>q[i].r) upd(el[r--]);
		if(q[i].ex) upd(q[i].ex);
		ans[q[i].id]+=res;
		if(q[i].ex) upd(q[i].ex);
	}
}
signed main(){
	init();
	scanf("%d%d",&n,&m);
	for(int i=2;i<=n;i++) lg[i]=lg[i>>1]+1;
	for(int i=1;i<=n;i++){
		scanf("%d",&a[i]);
		for(int j=2;j<=B;j++) while(a[i]%j==0) f[i][0][to[j]]=1,a[i]/=j;
		//找出每个数的质因子集合
	}
	for(int i=1;i<n;i++){
		scanf("%d%d",&x,&y);
		g[x].pb(y); g[y].pb(x);
	}
	dfs(1,0);
	for(int i=1;i<=m;i++){
		scanf("%d%d",&x,&y);
		ans[i]=LCA(x,y,i);//小于根号 V 的部分 
	}
	mo_algo();//大于根号 V 的部分 
	for(int i=1;i<=m;i++) printf("%d\n",ans[i]);
	return 0;
}
```
