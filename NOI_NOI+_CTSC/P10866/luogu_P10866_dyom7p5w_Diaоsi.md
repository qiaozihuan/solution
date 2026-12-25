[Colorful Tree](https://www.luogu.com.cn/problem/P10866)

又是这个经典 trick。

先维护染色的过程，由于总的变化次数是 $\mathcal{O}(n)$，所以我们可以暴力维护染色的过程。

考虑先用并查集维护黑色的连通块，在每个集合中记录深度最低的点。染色时模仿求 $\mathrm{lca}$ 的过程不断向上合并，合并完直接跳到当前连通块的最高点。

这样我们就可以对每个点求出这个点变黑的时刻，然后遍历整个时间轴，不断往森林中加点并维护直径。

维护直径的 trick 很经典，具体地说于两个点集 $S$ 和 $T$，其直径端点分别为 $(x,y)$ 和 $(u,v)$，合并两个点集后新的直径的两端点一定出自这四个节点中的两个，共 $\dbinom{4}{2}=6$ 种情况，可以 $\mathcal{O}(1)$ 判断。

这样我们就可以求出黑色部分的答案，白色部分的答案只需要把这个过程倒过来就可以了。

时间复杂度 $\mathcal{O}(n\log n)$。


```cpp
#include<bits/stdc++.h>
typedef long long ll;
typedef long double ld;
using namespace std;
const int N=200010,M=2000010,INF=0x3f3f3f3f;
inline int max(int x,int y){return x>y?x:y;}
inline int min(int x,int y){return x<y?x:y;}
inline void swap(int &x,int &y){x^=y^=x^=y;}
int T,n,m,ans[N],tag[N],col[N],cnt[N],fa[N],sz[N];
int d[N],in[N],out[N],lg[N<<1],st[N<<1][20],ts;
vector<int> h[N],v[N];
struct rec{
	int l,r,len;
}res[N];
void add(int x,int y){
	h[x].push_back(y);
}
void dfs(int x,int fa){
	d[x]=d[fa]+1;
	in[x]=++ts;st[ts][0]=x;
	for(int y:h[x]){
		if(y==fa)continue;
		dfs(y,x);
	}
	out[x]=++ts;
	if(fa)st[ts][0]=fa;
	else st[ts][0]=0;
}
void init(){
	for(int j=1;(1<<j)<=ts;j++)
		for(int i=1;i+(1<<j)-1<=ts;i++){
			int x=st[i][j-1],y=st[i+(1<<(j-1))][j-1];
			st[i][j]=(d[x]<d[y])?x:y;
		}
}
int lca(int x,int y){
	int l=in[x],r=in[y];
	if(l>r)swap(l,r);int ln=lg[r-l+1];
	return d[st[l][ln]]<d[st[r-(1<<ln)+1][ln]]?st[l][ln]:st[r-(1<<ln)+1][ln];
}
int dist(int x,int y){
	return d[x]+d[y]-2*d[lca(x,y)];
}
int get(int x){return x==fa[x]?x:fa[x]=get(fa[x]);}
void merge(int u,int v,int op){
	int x=get(u),y=get(v);
	if(x==y)return;
	if(op&&sz[x]>sz[y])swap(x,y);
	fa[x]=y;sz[y]+=sz[x];
}
void merge(int u,int v){
	int x=get(u),y=get(v);
	int l,r,len=0;
	if(x==y)return;
	int l1=res[x].l,r1=res[x].r;
	int l2=res[y].l,r2=res[y].r;
	int d1=res[x].len,d2=res[y].len;
	int d3=dist(l1,l2),d4=dist(r1,r2);
	int d5=dist(l1,r2),d6=dist(l2,r1);
	if(len<=d1)len=d1,l=l1,r=r1;
	if(len<=d2)len=d2,l=l2,r=r2;
	if(len<=d3)len=d3,l=l1,r=l2;
	if(len<=d4)len=d4,l=r1,r=r2;
	if(len<=d5)len=d5,l=l1,r=r2;
	if(len<=d6)len=d6,l=l2,r=r1;
	merge(x,y,1);
	res[get(x)]=(rec){l,r,len};
}
void solve(){
	ts=0;
	scanf("%d%d",&n,&m);
	for(int i=1;i<=n;i++){
		fa[i]=i,sz[i]=1;
		h[i].clear();
		tag[i]=m+1;
		col[i]=0;
	}
	for(int i=0;i<=m+1;i++)
		cnt[i]=ans[i]=0,v[i].clear();
	for(int i=1;i<n;i++){
		int x,y;
		scanf("%d%d",&x,&y);
		add(x,y);add(y,x);
	}
	dfs(1,0);
	init();
	for(int i=1;i<=m;i++){
		int x,y,z;
		scanf("%d%d",&x,&y);
		z=lca(x,y);
		while(d[x]>=d[z]){
			if(x==get(x))merge(x,st[out[x]][0],0);
			tag[x]=min(tag[x],i);
			x=get(x);
		}
		while(d[y]>=d[z]){
			if(y==get(y))merge(y,st[out[y]][0],0);
			tag[y]=min(tag[y],i);
			y=get(y);
		}
	}
	for(int i=1;i<=n;i++)
		v[tag[i]].push_back(i);
	for(int i=1;i<=n;i++){
		fa[i]=i,sz[i]=1;
		res[i]=(rec){i,i,0};
	}
	for(int i=1;i<=m+1;i++){
		ans[i]=ans[i-1];
		for(int x:v[i]){
			col[x]=1;
			for(int y:h[x]){
				if(col[x]!=col[y])continue;
				merge(x,y);
			}
			ans[i]=max(ans[i],res[get(x)].len);
		}
	}
	for(int i=1;i<=n;i++){
		fa[i]=i,sz[i]=1;
		res[i]=(rec){i,i,0};
	}
	for(int i=m+1;i>=1;i--){
		cnt[i-1]=cnt[i];
		for(int x:v[i]){
			col[x]=0;
			for(int y:h[x]){
				if(col[x]!=col[y])continue;
				merge(x,y);
			}
			cnt[i-1]=max(cnt[i-1],res[get(x)].len);
		}
	}
	for(int i=1;i<=m;i++)
		printf("%d\n",max(ans[i],cnt[i])+1);
}
int main(){
	for(int i=2;i<N<<1;i++)lg[i]=lg[i>>1]+1;
	scanf("%d",&T);
	while(T--)solve();
	return 0;
}
```
