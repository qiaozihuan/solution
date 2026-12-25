对于每个宝箱，我们采用贪心策略：若存在钥匙可以打开宝箱，则我们一定用钥匙打开它，若有多个钥匙，则用最近拿到的钥匙打开宝箱，这样做显然不劣。

对于一个钥匙 $x$，其在贪心策略下和宝箱的匹配方式只和到达 $x$ 后行走的路线有关，所有我们预处理出所有的**有序**二元组 $(x,y)$，表示若路径 $s\to t$ 包含路径 $x\to y$，则 $(x,y)$ 一定会对 $s\to t$ 产生贡献。

具体地，我们从钥匙 $x$ 处 dfs，若遇到颜色相同的宝箱则打开、遇到颜色相同的钥匙则收起来，若在到达颜色相同的宝箱 $y$ 时钥匙 $x$ 被使用，则我们找到了一个有序二元组 $(x,y)$。显然我们遇到颜色相同的宝箱或钥匙时才会操作，所以我们对所有颜色相同的宝箱和钥匙建立虚树，在虚树上 dfs，因为同一种的钥匙最多只有 $5$ 把，所以暴力 dfs 预处理有序二元组的复杂度是正确的。

然后考虑有序二元组 $(x,y)$ 对询问 $s\to t$ 的贡献，我们把问题放在二维平面上，点 $(s,t)$ 的权值表示路径 $s\to t$ 的答案，则有序二元组 $(x,y)$ 对路径 $s\to t$ 的贡献可以看成矩阵加一，把询问离线，扫描线加树状数组维护即可。

总时间复杂度为 $O(n\log n)$。

```cpp
// qwq
#include <bits/stdc++.h>
#define gc getchar()
using namespace std;
inline int in(){
	char c; int x=0,bo=0;
	while(!isdigit(c=gc))if(c=='-')bo=1;
	while(isdigit(c))x=(x<<3)+(x<<1)+(c^48),c=gc;
	return bo?-x:x;
}
inline void wr(int x){
	if(x>=10)wr(x/10);
	putchar(x%10+'0');
}
constexpr int N=1e6+9;
struct Node{int a,b,c;};
int n,m,dep[N],dfn[N],dft,ans[N];
int ti[N],ci[N],sz[N];
vector<int>e[N],arr[N];
vector<Node>A[N];
vector<pair<int,int>>qt[N];

void Mat(int x,int y,int ox,int oy){
	//cout<<x<<' '<<y<<' '<<ox<<' '<<oy<<'\n';
	A[x].push_back({ox,oy,1});
	A[y+1].push_back({ox,oy,-1});
}

struct Tree1{
	int st[N][21];
	void dfs(int u,int fa){
		st[u][0]=fa,sz[u]=1,dep[u]=dep[fa]+1,dfn[u]=++dft;
		for(int i=1;i<20;i++)st[u][i]=st[st[u][i-1]][i-1];
		for(int v:e[u])if(v^fa)dfs(v,u),sz[u]+=sz[v];
	}
	int lca(int x,int y){
		if(dep[x]<=dep[y])swap(x,y);
		for(int i=19;~i;i--)
			if(dep[st[x][i]]>=dep[y])
				x=st[x][i];
		if(x==y)return x;
		for(int i=19;~i;i--)
			if(st[x][i]^st[y][i])
				x=st[x][i],y=st[y][i];
		return st[x][0];
	}
	int jp(int x,int to){
		for(int i=19;~i;i--)
			if(dep[st[x][i]]>dep[to])
				x=st[x][i];
		return x;
	}
}Tr1;

bool In(int x,int y){
	return dfn[y]>=dfn[x]&&dfn[y]<=dfn[x]+sz[x]-1;
}
void chn(int x,int y){
	//cout<<x<<"->"<<y<<'\n';
	if(In(x,y)){
		int t=Tr1.jp(y,x);
		if(dfn[t]+sz[t]<=n)Mat(dfn[t]+sz[t],n,dfn[y],dfn[y]+sz[y]-1);
		if(dfn[t]>1)Mat(1,dfn[t]-1,dfn[y],dfn[y]+sz[y]-1);
		return;
	}
	if(In(y,x)){
		int t=Tr1.jp(x,y);
		if(dfn[t]+sz[t]<=n)Mat(dfn[x],dfn[x]+sz[x]-1,dfn[t]+sz[t],n);
		if(dfn[t]>1)Mat(dfn[x],dfn[x]+sz[x]-1,1,dfn[t]-1);
		return;
	}
	Mat(dfn[x],dfn[x]+sz[x]-1,dfn[y],dfn[y]+sz[y]-1);
}

struct Tree2{
	vector<int>g[N];
	int st[N],top;
	void Add(int x,int y){
		g[x].push_back(y),g[y].push_back(x);
	}
	void cls(int x,int fa){
		for(int v:g[x])if(v!=fa)cls(v,x);
		g[x].clear();
	}
	void ins(int x){
		if(!top){st[++top]=x;return;}
		int t=Tr1.lca(x,st[top]);
		if(t==st[top]){st[++top]=x;return;}
		int tmp=top;
		while(top&&dfn[st[top]]>dfn[t])top--;
		for(int i=top+1;i<tmp;i++)
			Add(st[i],st[i+1]);
		if(st[top]==t){
			Add(st[top],st[top+1]);
			st[++top]=x;
		}
		else{
			Add(t,st[top+1]);
			st[++top]=t,st[++top]=x;
		}
	}
	void dp(int u,int fa,int c,int st){
		if(ci[u]==ci[st])c+=(ti[u]==1?1:-1);
		if(!c)return chn(st,u);
		for(int v:g[u])if(v!=fa)dp(v,u,c,st);
	}
	void init(vector<int>&ar){
		sort(ar.begin(),ar.end(),[=](int x,int y){
			return dfn[x]<dfn[y];
		});
		top=0; for(int i:ar)ins(i); int RT=st[1];
		//puts("/*******************************************/");
		//puts("ok");
		while(top>1)Add(st[top-1],st[top]),top--;
		for(auto i:ar)if(ti[i]==1)dp(i,0,0,i);
		//puts("finish");
		//cout<<RT<<' '<<ar[0]<<'\n';
		cls(ar[0],0); top=0;
	}
}Tr2;

struct Tree{
	int c[N];
	void Add(int x,int v){
		for(;x<=n;x+=x&-x)
			c[x]+=v;
	}
	void Add(int x,int y,int z){
		Add(x,z),Add(y+1,-z);
	}
	int Q(int x){
		int res=0;
		for(;x;x-=x&-x)
			res+=c[x];
		return res;
	}
}Tr;

int main(){
	//freopen("a.in","r",stdin);
	//freopen("a.out","w",stdout);
	n=in(),m=in();
	for(int i=1;i<=n;i++)
		ti[i]=in(),ci[i]=in(),
		arr[ci[i]].push_back(i);
	for(int i=1,x,y;i<n;i++)
		e[x=in()].push_back(y=in()),
		e[y].push_back(x);
	Tr1.dfs(1,0);
	for(int i=1,x,y;i<=m;i++)cin>>x>>y,
		qt[dfn[x]].push_back({i,dfn[y]});
		//cout<<"? "<<dfn[x]<<' '<<dfn[y]<<'\n';
	//puts("ok");
	for(int i=1;i<=n;i++)
		if(arr[i].size()>1ull)
			Tr2.init(arr[i]);
	//puts("ok");
	for(int i=1;i<=n;i++){
		for(auto j:A[i]) Tr.Add(j.a,j.b,j.c);
		for(auto j:qt[i]){
			ans[j.first]=Tr.Q(j.second);
			//cout<<i<<' '<<j.second<<' '<<ans[j.first]<<'\n';
		}
	}
	for(int i=1;i<=m;i++)
		wr(ans[i]),putchar('\n');
	return 0;
}
```
