这是一道被某位大佬评价为非常水的题，所以我就随便投到 unrated 赛中了。

此题不算难，但是有一些麻烦。显然这是一道线段树加上树链剖分的题，重点在于我们需要维护一些什么东西。

由于那个人只有两个篮筐，所以，他在某一个点上篮筐的状态只有五种，分别是没有鱼，一条阴鱼，两条阴鱼，一条阳鱼，两条阳鱼。那么我们就可以维护这一个区间内某个状态进来会以什么样的状态出去，又会吃掉几条阴阳鱼，显然这样的状态是可以递推的，即合并两个处理好的 $a$ 和 $b$ 的区间为 $c$：

- $ c.f[i]=b.f[a.f[i]]; $
- $ c.sum[i]=b.sum[a.f[i]]+sum[i]; $

大概解释一下，线段树最底层的状态一定是有一条阴鱼或一条阳鱼的一种，我们在最底层维护这两种情况的初始状态。

例：对于最底层只有一条阴鱼的状态，如果 进入这个区间的篮筐状态是两个阳鱼，那么维护离开这个区间的状态是一条阳鱼，然后此情况的 $sum=1$。

然后发现这个东西不具备取反区间的能力，所以我们还需要再维护一个数组表示反着走的情况，树剖的时候注意一下正反，剩下的就是树剖模板啦！！

代码如下：

```cpp
#include<bits/stdc++.h>
#define pi pair<int,int>
#define mid ((l+r)/2)
#define N 200001
#define endl '\n'
using namespace std;
int n,m,e[N],son[N],fa[N],siz[N],top[N],dep[N],id[N],cnt;
vector<int> q[N];
struct node{
	int f[5];
	int sum[5];
	node(){
	    for(int i=0;i<=4;i++)f[i]=i;
	    memset(sum,0,sizeof sum);
    	}
	node operator+(node b)const{
		node c;
		for(int i=0;i<=4;i++){
			c.f[i]=b.f[f[i]];
			c.sum[i]=b.sum[f[i]]+sum[i];
		}
		return c;
	}
}a[4*N],b[4*N];
void cge(int s,int l,int r,int x,int k){
	if(l==r){
		if(k==0){
			a[s].f[0]=1;
			a[s].f[1]=2;
			a[s].f[2]=2;
			a[s].f[3]=0;
			a[s].f[4]=3;
			a[s].sum[0]=0;
			a[s].sum[1]=0;
			a[s].sum[2]=0;
			a[s].sum[3]=1;
			a[s].sum[4]=1;
		}else{
			a[s].f[0]=3;
			a[s].f[1]=0;
			a[s].f[2]=1;
			a[s].f[3]=4;
			a[s].f[4]=4;
			a[s].sum[0]=0;
			a[s].sum[1]=1;
			a[s].sum[2]=1;
			a[s].sum[3]=0;
			a[s].sum[4]=0;
		}
		b[s]=a[s];
		return;
	}
	if(x<=mid)cge(s*2,l,mid,x,k);
	else cge(s*2+1,mid+1,r,x,k);
	a[s]=a[s*2]+a[s*2+1];
	b[s]=b[s*2+1]+b[s*2];
}
node ans(int s,int l,int r,int ll,int rr){
	if(ll<=l&&rr>=r){
		return a[s];
	}
	if(ll<=mid&&rr>mid)return ans(s*2,l,mid,ll,rr)+ans(s*2+1,mid+1,r,ll,rr);
	if(ll<=mid)return ans(s*2,l,mid,ll,rr);
	if(rr>mid)return ans(s*2+1,mid+1,r,ll,rr);
    exit(114514);
}
node bans(int s,int l,int r,int ll,int rr){
	if(ll<=l&&rr>=r){
		return b[s];
	}
	if(ll<=mid&&rr>mid)return bans(s*2+1,mid+1,r,ll,rr)+bans(s*2,l,mid,ll,rr);
	if(ll<=mid)return bans(s*2,l,mid,ll,rr);
	if(rr>mid)return bans(s*2+1,mid+1,r,ll,rr);
	exit(114514);
}
void dfs(int s){
	siz[s]=1;
	dep[s]=dep[fa[s]]+1;
	for(int i=0;i<q[s].size();i++){
		int l=q[s][i];
		if(fa[s]==l)continue;
		fa[l]=s;
		dfs(l);
		siz[s]+=siz[l];
		if(siz[son[s]]<siz[l]){
			son[s]=l;
		}
	}
	return;
}
void dfs2(int s,int topr){
	id[s]=++cnt;
	cge(1,1,n,id[s],e[s]);
	top[s]=topr;
	if(!son[s])return;
	dfs2(son[s],topr);
	for(int i=0;i<q[s].size();i++){
		int l=q[s][i];
		if(fa[s]==l||son[s]==l)continue;
		dfs2(l,l);
	}
	return;
}
int split(int x,int y){
	node l,r;
	int tx=top[x],ty=top[y];
	while(tx!=ty){
        if(dep[tx]>dep[ty]){
            l=l+bans(1,1,n,id[tx],id[x]);
            x=fa[tx];
        }else{
            r=ans(1,1,n,id[ty],id[y])+r;
            y=fa[ty];
        }
        tx=top[x],ty=top[y];
	}
	if(dep[x]>dep[y]){
        l=l+bans(1,1,n,id[y],id[x]);
	}else{
        r=ans(1,1,n,id[x],id[y])+r;
	}
	l=l+r;
	return l.sum[0];
}
signed main(){
    //freopen("fish12.in","r",stdin);
    //freopen("fish12.out","w",stdout);
	ios::sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);
	cin>>n>>m;
	for(int i=1;i<=n;i++){
		cin>>e[i];
	}
	for(int i=1;i<n;i++){
		static int u,v;
		cin>>u>>v;
		q[u].push_back(v);
		q[v].push_back(u);
	}
	dfs(1);
	dfs2(1,1);
	for(int i=1;i<=m;i++){
        static int op;
		cin>>op;
		if(op==1){
		    static int u;
			cin>>u;
			assert(e[u]>=0);
			cge(1,1,n,id[u],1-e[u]);
			e[u]=1-e[u];
		}else{
		    static int u,v;
			cin>>u>>v;
			cout<<split(u,v)<<endl;
		}
	}
	return 0;
}
```
