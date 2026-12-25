提供一种倍增做法。

这题是问路径上数的质因数的并集大小，所以对于每个质因数分别考虑它有没有出现过。

运用经典套路，把质因数以 $\sqrt V$ 为界分开考虑。这里分解质因数可以先 $O(V)$ 做一次线性筛，筛出每个数的最小质因子，然后每次除以其最小质因子就可以 $O(\text{log}\ V)$ 快速分解。

对于大于 $\sqrt V$ 的质因数，每个点上至多有一个，所以用树上莫队数颜色的方法维护就行，不详细讲。

对于小于等于 $\sqrt V$ 的质因数，总的种类数不会很多，也就是 $10000$ 以内的质数个数，只有 $1229$ 个。所以对于每个点，用 bitset 维护其质因数集合，再用倍增来合并路径信息。

具体的，令 $f_{u,k}$ 表示树上 $u$ 节点到其 $2^k$ 级祖先路径上的数的质因数的并集，转移是容易的。查询路径信息时，因为合并的区间可以有重复，所以可以使用类似 st 表的方式来合并，具体见代码。

但是，空间超了。发现 $f$ 数组占用了太多内存，只要把 $f$ 数组定义中的 $2^k$ 改成 $4^k$ 就行了，还能稍微平衡一下时间复杂度。再加上一些小优化就可以通过此题了。

时间复杂度 $O(V+n\sqrt q+\frac{n\pi(\sqrt V)\text{log}_4 n+q\pi(\sqrt V)}{w})$，其中 $\pi(\sqrt V)$ 指 $\sqrt V$ 以内的质数个数，$w$ 指 $64$。

代码：


```cpp
//写得很丑不要喷我 QwQ
#include<bits/stdc++.h>
#define pb push_back 
using namespace std;
const int N=3e5+5,V=1e8+5,v=V-5,vv=5.8e6,vvv=1230,B=1e4,M=10;
int isp[vv],tot,el[N<<1],st[N],ed[N],b[N],cnt,mi[V/2],pos[N<<1],t[N],a[N],n,m,x,y;
int dep[N],to[N],fa[N][M],rx,ry,dex,dey,kx,ky,lg4[N],ans[N],vis[N],res,kc,lca,yx,yy;
bool h[V];
vector<int> g[N];
bitset<vvv> f[N][M],p;
int i,j,k;
struct mo{
	int l,r,ex,id;
}q[N];
bool cmb(mo x,mo y){
	if(pos[x.l]!=pos[y.l]) return pos[x.l]<pos[y.l];
	if(pos[x.l]&1) return x.r<y.r;//莫队奇偶优化 
	return x.r>y.r;
}
void init(){
	for(i=2;i<=v;i++){
		if(!h[i]){
			isp[++tot]=i; 
			if(i&1) mi[i/2]=i;
			//小优化，偶数的最小质因子肯定是 2，不用存，下面同理 
			if(i<=B) to[i]=tot;
		}
		for(j=1;j<=tot&&i*isp[j]<=v;j++){
			h[i*isp[j]]=1; 
			if(i*isp[j]&1) mi[i*isp[j]/2]=isp[j];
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
		for(int k=1;k<M;k++) 
		fa[j][k]=fa[fa[fa[fa[j][k-1]][k-1]][k-1]][k-1],
		f[j][k]=f[j][k-1]|f[fa[j][k-1]][k-1]|f[fa[fa[j][k-1]][k-1]][k-1]|f[fa[fa[fa[j][k-1]][k-1]][k-1]][k-1];
		// 把倍增的 2^k 改成 4^k 其实很简单，只需要改一下转移，并把一些地方的 if 改成 while 就行了 
		dfs(j,x);
	}
	el[++tot]=x; ed[x]=tot;
}
int kfa(int x,int k){//x 的 k 级祖先 
	for(i=M-1;~i;i--) while(k>=(1<<2*i)) x=fa[x][i],k-=(1<<2*i);
	return x;
}
int LCA(int x,int y,int id){
	if(st[x]>st[y]) swap(x,y); rx=x,ry=y;
	if(dep[x]<dep[y]) swap(x,y); yx=x,yy=y;
	for(int i=M-1;~i;i--) while(dep[fa[x][i]]>=dep[y]) x=fa[x][i];
	if(x==y) lca=x,q[id]={st[rx],st[ry],0,id};
	for(int i=M-1;~i;i--) while(fa[x][i]!=fa[y][i]) x=fa[x][i],y=fa[y][i];
	if(x!=y) lca=fa[x][0],q[id]={ed[rx],st[ry],lca,id};
	//找 lca，并处理出莫队的 q 数组 
	dex=dep[yx]-dep[lca]+1,dey=dep[yy]-dep[lca]+1;
	kx=lg4[dex],ky=lg4[dey];
	p.reset();
	p|=f[kfa(yx,dex-(1<<kx*2))][kx]|f[kfa(yy,dey-(1<<ky*2))][ky];
	while(dep[fa[yx][kx]]>=dep[lca]) p|=f[yx][kx],yx=fa[yx][kx];
	while(dep[fa[yy][ky]]>=dep[lca]) p|=f[yy][ky],yy=fa[yy][ky];
	//倍增跳合并，这里只跳了常数次 
	return p.count();
}
void upd(int x){
	if(a[x]==1) return;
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
	for(int i=4;i<=n;i++) lg4[i]=lg4[i>>2]+1;
	for(int i=1;i<=n;i++){
		scanf("%d",&a[i]);
		while(a[i]%2==0) f[i][0][1]=1,a[i]/=2;
		while(mi[a[i]/2]&&mi[a[i]/2]<=B) f[i][0][to[mi[a[i]/2]]]=1,a[i]/=mi[a[i]/2];
		//找出每个数的质因子集合，/2 的原因见第 25 行 
		if(a[i]>1) b[++cnt]=a[i];
	}
    sort(b+1,b+cnt+1);
	cnt=unique(b+1,b+cnt+1)-b-1;
	for(int i=1;i<=n;i++) if(a[i]>1) a[i]=lower_bound(b+1,b+cnt+1,a[i])-b+1;
	//为防止和原本就等于 1 的 a[i] 重复，这里加了 1 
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
