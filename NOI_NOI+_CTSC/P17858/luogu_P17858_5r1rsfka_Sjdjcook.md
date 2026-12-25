# [P17858](https://www.luogu.com.cn/problem/P17858)

~~根本没有这样的签到题。~~

最开始可以考虑暴力一些的思路，考虑对于每个颜色维护一个并查集，修改直接暴力重构，显然是难以通过的。

列数 $m$ 极小，可以考虑一次性维护若干行，每行 $m$ 列的信息，再考虑合并过程，两个区间合并时只需要上下行的信息即可合并，考虑对于行建立线段树，发现一个局部连通块如果不接触当前节点的上边界或下边界，它就不可能和节点外部连通，因此可以永久留在当前节点，不再上传。所以每个节点维护上下行每列的所有信息和节点内并查集。

```cpp
struct node{  
	uint sum;  //节点所有权值和 用于处理操作 4
	int b[22];  //上下边界每个位置所在的局部连通块代表元
	int up[42]; //儿子节点上下行每列连通块在当前节点并查集里的编号
	int fa[42],siz[42]; //块内并查集 连通块大小，用于修改
	uint tag[42],res[42]; //连通块懒标记，和
	bool lazy; // 是否存在懒标记 用于快速判断是否需要下放
	void intt(){
		sum=0;
		lazy=false;
		memset(fa,0,sizeof fa);
		memset(siz,0,sizeof siz);
		memset(tag,0,sizeof tag);
		memset(up,0,sizeof up);
		memset(b,0,sizeof b);
		memset(res,0,sizeof res);
	}
}w[N*4];
```

叶子节点初始化直接对于每个点建立并查集逐列合并即可。\
向上合并时考虑将儿子节点所有边界点重编号，上儿子边界编号从 $1∼2m$，下儿子边界编号从 $2 \times m+1 ∼ 4 \times m$，便于存储。然后枚举每一列，将中间相邻同色两行 $mid,mid+1$ 逐列合并，不同色则不合并。

对于操作 1，递归下去找到第 x 行代表的叶子节点，下放懒标记并重构并查集，再向上合并。

对于操作 2，考虑在建树时将每个线段树叶子的编号映射回对应的行，操作时找到对应节点的编号，再根据维护的 up 数组向上跳，一直跳到 up 数组里找不到操作点对应颜色的编号，就能找到包含操作连通块的一个**深度**极大节点，在这个节点打上标记，再向上跳祖先更新祖先的区间和即可。

由于修改权值是连通块修改，打懒标记直接对深度极大节点里维护的连通块并查集打上懒标记即可。

对于询问 3，同样找到包含询问连通块的深度极大节点，直接输出这个节点并查集里保存的连通块和即可。

对于询问 4，就是普通的线段树区间和查询，通过每个节点维护的 sum 可以快速处理。

时间复杂度为 $O((n+q)m\log n)$。

:::success[Code：]
```cpp
#include<bits/stdc++.h>
using namespace std;
#define uint unsigned int
#define ll long long
#define N 150010
#define il inline
il int read(){
	int x=0;
	char c=getchar();
	while(!isdigit(c)) c=getchar();
	while(isdigit(c)) x=x*10+c-48,c=getchar();
	return x;
}
int n,m,q;
int c[11][N];
uint a[11][N];
struct node{
	uint sum;
	int b[22];
	int up[42];
	int fa[42],siz[42];
	uint tag[42],res[42];
	bool lazy;
	void intt(){
		sum=0;
		memset(fa,0,sizeof fa);
		memset(siz,0,sizeof siz);
		memset(tag,0,sizeof tag);
		memset(up,0,sizeof up);
		memset(b,0,sizeof b);
		memset(res,0,sizeof res);
	}
}w[N*4];
int find(int u,int x){
	while(x!=w[u].fa[x]) x=w[u].fa[x]=w[u].fa[w[u].fa[x]];
	return x;
}
void mer(int u,int x,int y){
	x=find(u,x),y=find(u,y);
	if(x==y) return ;
	if(w[u].siz[x]<w[u].siz[y]) swap(x,y);
	w[u].fa[y]=x;
	w[u].siz[x]+=w[u].siz[y];
	w[u].res[x]+=w[u].res[y];
}
void merge(int u,int mid){
	w[u].intt();
	w[u].sum=w[u<<1].sum+w[u<<1|1].sum;
	int posl[42]={},posr[42]={};
	// 左儿子边界点编号 1 - 2m 右儿子边界点编号 2m+1 - 4m 
	for(int i=1;i<=2*m;i++){
		int x=find(u<<1,w[u<<1].b[i]);
		if(!posl[x]) {
			posl[x]=i;
			w[u].fa[i]=i;
			w[u].siz[i]=w[u<<1].siz[x];
			w[u].res[i]=w[u<<1].res[x];
		}else w[u].fa[i]=posl[x];
		w[u<<1].up[x]=posl[x];
	}
	for(int i=1;i<=2*m;i++){
		int x=find(u<<1|1,w[u<<1|1].b[i]);
		int j=2*m+i;
		if(!posr[x]) {
			posr[x]=j;
			w[u].fa[j]=j;
			w[u].siz[j]=w[u<<1|1].siz[x];
			w[u].res[j]=w[u<<1|1].res[x];
		}else w[u].fa[j]=posr[x];
		w[u<<1|1].up[x]=posr[x];
	}
	for(int i=1;i<=m;i++) {
		if(c[mid][i]==c[mid+1][i]){
			mer(u,i+m,i+m*2);
		}
	}
	for(int i=1;i<=m;i++){
		w[u].b[i]=find(u,i);
		w[u].b[i+m]=find(u,i+3*m);
	}
}
int id[N];
void bldlf(int u,int k){
	for(int i=1;i<=m;i++){
		w[u].fa[i]=i;
		w[u].siz[i]=1;
		w[u].res[i]=a[k][i];
	}
	for(int i=1;i<m;i++){
		if(c[k][i]==c[k][i+1]) {
			mer(u,i,i+1);
		}
	}
	for(int i=1;i<=m;i++){
		w[u].b[i]=w[u].b[i+m]=find(u,i);
	}
	for(int i=1;i<=m;i++) w[u].sum+=a[k][i];
}
void bld(int u,int l,int r){
	if(l==r){
		w[u].intt();
		bldlf(u,l);
		id[l]=u;
		return ;
	}
	int mid=l+r>>1;
	bld(u<<1,l,mid);
	bld(u<<1|1,mid+1,r);
	merge(u,mid);
}
void make_tag(int u,int x,uint z){
	uint del=w[u].siz[x]*z;
	w[u].res[x]+=del;
	w[u].sum+=del;
	w[u].tag[x]+=del;
	w[u].lazy=true;
}
void pushdown(int u){
	if(!w[u].lazy) return ;
	w[u].lazy=false;
	for(int i=1;i<=2*m;i++){
		int x=find(u<<1,w[u<<1].b[i]);
		int k=w[u<<1].up[x];
		if(k!=i) continue;
		uint z=w[u].tag[find(u,k)];
		if(z) make_tag(u<<1,x,z);
	}
	for(int i=1;i<=2*m;i++){
		int x=find(u<<1|1,w[u<<1|1].b[i]);
		int k=w[u<<1|1].up[x];
		if(k!=2*m+i) continue;
		uint z=w[u].tag[find(u,k)];
		if(z) make_tag(u<<1|1,x,z);
	}
	memset(w[u].tag,0,sizeof w[u].tag);
}
void change(int u,int l,int r,int x){
	if(l==r){
		for(int i=1;i<=m;i++){
			a[x][i]+=w[u].tag[find(u,i)];
		}
		memset(w[u].tag,0,sizeof w[u].tag);
		bldlf(u,l);
		return ;
	}
	int mid=l+r>>1;
	pushdown(u);
	if(x<=mid) change(u<<1,l,mid,x);
	else change(u<<1|1,mid+1,r,x);
	merge(u,mid);
}
pair<int,int> get(int x,int y){
	int u=id[x];
	int k=find(u,y);
	while(w[u].up[k]) {
		k=w[u].up[k];
		u>>=1;
		k=find(u,k);
	}
	return {u,k};
}
uint query(int u,int l,int r,int L,int R){
	if(L<=l&&r<=R) return w[u].sum;
	uint res=0;
	int mid=l+r>>1;
	pushdown(u);
	if(L<=mid) res+=query(u<<1,l,mid,L,R);
	if(mid<R) res+=query(u<<1|1,mid=1,r,L,R);
	return res;
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin>>n>>m>>q;
	for(int i=1;i<=n;i++){
		for(int j=1;j<=m;j++){
			cin>>c[i][j];
		}
	}
	bld(1,1,n);
	while(q--){
		int op;
		cin>>op;
		if(op==1){
			int x,y,nc;
			cin>>x>>y>>nc;
			int u,k;
			tie(u,k)=get(x,y);
			if(c[x][y]!=nc) {
				c[x][y]=nc;
				change(1,1,n,u);
			}
		}else if(op==2){
			int x,y;
			uint z;
			cin>>x>>y>>z;
			int u,k;
			tie(u,k)=get(x,y);
			uint del=z*w[u].siz[k];
			w[u].tag[k]+=z;
			w[u].res[k]+=del;
			w[u].sum+=del;
			w[u].lazy=true;
			for(int p=(u>>1);u;u>>=1){
				w[p].sum+=del;
			}
		}else if(op==3){
			int x,y;
			cin>>x>>y;
			int u,k;
			tie(u,k)=get(x,y);
			cout<<w[u].res[k]<<'\n';
		}else{
			int l,r;
			cin>>l>>r;
			cout<<query(1,1,n,l,r)<<'\n';
		}
	}
}
```
:::
