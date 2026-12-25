# Transport

点分治

## 思路

令当前的根为点分治的根，那么我们可以分成两种情况。过跟和不过跟，那么我们还是此时只考虑过跟，把不过跟的情况放到处理子树里。

那么在任意时刻，都要满足油量 $\geq$ 路径长。

记录当前根节点到 $x$ 点时，在根节点至少需要 $val_{x}$ 的油量。

那么考虑现在哪些点能到根节点，以及到了根节点后剩余的油量。

搜索完当前子树，考虑和之前子树里的点进行配对。那么令 $t1_{x}$ 为当前这棵子树内某个点能到达根节点，且还有 $t1$ 这么多的油，令 $t2$ 为之前子树内如果到达 $x$ 至少需要在根节点有 $-t2$ 这么多的油量。那么排完序之后，考虑使用双指针。

现在考虑如何求 $t1,t2$。

一个点到根节点的后剩余的油量肯定为路径上的点权和 $-$ 边权和。现在考虑这个值合不合法的问题。什么意思呢？

![](https://cdn.luogu.com.cn/upload/image_hosting/s7wu9070.png)

就像当前图一样，很明显点权和 $>$ 边权和，但是他连第一步都迈不出。

这一点怎么处理呢？考虑令 $ch_{x}$ 为 $x$ 的点权 $-$ $x$ 到其父亲的边权。那么，此时如果 $x$ 能到达根节点的话，一定会保证 $x$ 到任何一个点的 $ch$ 和 $\geq 0$。（不包括 ch)。 所以此时我们维护最小的到其父亲节点的路径上的最小的 $ch$ 和。如果此时 $ch_{x}$ 加上这个东西依旧时合法的话，那么 $x$ 就一定能到达根节点。同时，因为其实每个 $ch$ 和都会加上 $ch_{x}$，相当于幅度变，那么此时最小的依旧这个数加上 $ch_{x}$。

现在考虑根节点到该子树内的点的条件。很明显，如果跟节点能直接到这个点的话，那么其他子树到根节点后的剩余值最低可以为 $0$。下文直接说初始值。否则，初始值就应该有个条件。

令 $dic_{x}$ 为根节点到 $x$ 前的点权和 $-$ 边权和。也是同一个道理，不一定合法。我们必须要保证 $x$ 的祖先节点都能到达。所以维护 $x$ 的祖先节点中 $dic$ 的最小值即可。即为到 $x$ 时所必需的初始值。当然是负数时才表示需要初始值啦。

那么说完这些之后，~~我们就能开心点分治啦！！！~~一点都不开心。

## 代码

```c++
#include<bits/stdc++.h>
#define endl '\n'

using namespace std;

const int N=1e5+10;

typedef long long ll;
typedef pair<int,int> pii;

int n;

vector<pii> e[N];

void add(int u,int v,int w){
	e[u].push_back({v,w});
}//end

ll s[N],a[N];

bool vis[N];
int rt;
int sz[N],sum,maxson[N];

void calcsiz(int x,int fa){
	sz[x]=1; maxson[x]=0; 
	for(auto nxt:e[x]){
		int y=nxt.first,w=nxt.second;
		if(y==fa||vis[y]) continue;
		calcsiz(y,x);
		sz[x]+=sz[y];
		maxson[x]=max(maxson[x],sz[y]);
 	}
 	maxson[x]=max(maxson[x],sum-sz[x]);
 	if(maxson[x]<maxson[rt]) rt=x;
}//end

int i1f,i1n,i2f,i2n;//下标 
ll t1f[N],t1n[N],t2f[N],t2n[N];

ll ch[N],dic[N];

void dfs2(int x,int fa,ll dianh,ll bianh){ 
	for(auto nxt:e[x]){
		int y=nxt.first,w=nxt.second;
		if(y==fa||vis[y]) continue;
		ch[y]=min(ch[x]+a[y]-w,a[y]-w);//维护最小前缀区间和 
		if(ch[y]>=0) t1n[++i1n]=dianh+a[y]-bianh-w;
		dfs2(y,x,dianh+a[y],bianh+w);
	}
}//end

void dfs3(int x,int fa,ll mindic){ 
	for(auto nxt:e[x]){
		int y=nxt.first,w=nxt.second;
		if(y==fa||vis[y]) continue;
		dic[y]=dic[x]+a[x]-w;
		ll nowmindic=min(mindic,dic[y]);
		t2n[++i2n]=nowmindic;
		dfs3(y,x,nowmindic);
	}
}//end

ll ans=0;

void solve(int x,int fa){
	vis[x]=1;
	ch[x]=0;
	
	i1f=i2f=0;
	
	t1f[++i1f]=0;//根节点本身 
	t2f[++i2f]=0;
	
	for(auto nxt:e[x]){
		int y=nxt.first,w=nxt.second;
		if(y==fa||vis[y]) continue;
		ch[y]=ch[x]+a[y]-w;//前缀和 
		dic[y]=a[x]-w;
		i1n=i2n=0;
		
		if(ch[y]>=0) t1n[++i1n]=ch[y];
		dfs2(y,x,a[y],w); 
		
		t2n[++i2n]=dic[y];
		dfs3(y,x,dic[y]);
		
		sort(t1n+1,t1n+i1n+1);
		sort(t2n+1,t2n+i2n+1);
		
		int r=i1f+1;
		for(int i=1;i<=i2n;i++){
			while(r>1&&t1f[r-1]+t2n[i]>=0) r--;
			ans+=(i1f-r+1);
		}
		
		r=i1n+1;
		for(int i=1;i<=i2f;i++){
			while(r>1&&t1n[r-1]+t2f[i]>=0) r--;
			ans+=(i1n-r+1);
		}
		
		for(int i=1;i<=i1n;i++) t1f[++i1f]=t1n[i];
		for(int i=1;i<=i2n;i++) t2f[++i2f]=t2n[i];
		
		sort(t1f+1,t1f+i1f+1);
		sort(t2f+1,t2f+i2f+1);
	}
	
	for(auto nxt:e[x]){
		int y=nxt.first,w=nxt.second;
		if(y==fa||vis[y]) continue;
		sum=sz[y];
		rt=0;
		calcsiz(y,x);
		calcsiz(rt,x);
		solve(rt,x);
	}
}//end

int main(){
	freopen("transport.in","r",stdin);
	freopen("transport.out","w",stdout);
	
	ios::sync_with_stdio(0);
	
	cin>>n;
	
	for(int i=1;i<=n;i++) cin>>a[i];
	
	for(int i=1;i<n;i++){
		int u,v,w; cin>>u>>v>>w;
		add(u,v,w); add(v,u,w);
	}
	
	maxson[0]=(int)1e9;
	rt=0; sum=n;
	calcsiz(1,0);
	calcsiz(rt,0);
	solve(rt,0);
		
	cout<<ans<<endl;
	
	return 0;
}//end
```
