这个空间限制让我想到了某道题……


这是一个在线做法。


贪心思路很简单，而且其他题解已经说的很清楚了，就不说了。所以现在问题在于如何在建出的树中快速找到点 $u$ 的祖先，使其为最浅的满足编号 $\ge L-1$ 的点。


考虑采用树剖，但是实测下来我们总共只能开下 $9$ 个 int 数组，怎么办呢？


初始给定了一个数组，预处理时我们需要一个 long long 数组来离散化，以及开一个桶存某个值最后一次出现位置，总共约需要 $4$ 个 int 数组。


接下来就必须重复利用了。将初始的存数列的数组 $a$ 用来存结点的 $fa$，将桶来存 $siz$，开 $dep,dfn,son$ 数组存深度，dfs 序和重儿子，开 $len$ 数组存重链长度，用离散化数组存 $top$。再加上链式前向星的 $3$ 个数组，共新增 $7$ 个数组。最后将 dfs 序对应的编号存在 $son$ 里。

这肯定会爆空间。但是注意到因为父亲到儿子的编号递增，所以同一条重链上的距离可以采用 $dfn$ 数组+二分求得。而且重链长度可以在线的用 $top,dfn$ 数组+二分得到。这样我们就省掉了两个数组。


但是这样使得时间复杂度为 $O(n\log^2 n)$，比离线做法稍劣些，我也不想优化了。


代码如下，但极其不可读：
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=4e5+5;
using ll=long long;
bool Mst;
int n,a[N],q,lcnt;
//a=fa
int ton[N],son[N];
//ton=siz,son=rk
ll pr[N];
//pr=top
int head[N],to[N],nxt[N],tot;
int dfn[N];
int cnt;
inline int gid(ll x){return lower_bound(pr+1,pr+1+lcnt,x)-pr;}
inline void add(int u,int v){nxt[++tot]=head[u],to[tot]=v,head[u]=tot;}
void dfs1(int u){
	ton[u]=1;son[u]=-1;
	for(int i=head[u];i;i=nxt[i]){
		int v=to[i];
		dfs1(v);
		ton[u]+=ton[v];
		if(son[u]==-1||ton[son[u]]<ton[v])son[u]=v;
	}
}
int top;
void dfs2(int u,int topu){
	pr[u]=topu;
	ton[++top]=u;dfn[u]=top;
	if(son[u]==-1)return ;
	dfs2(son[u],topu);
	for(int i=head[u];i;i=nxt[i])if(to[i]!=son[u])dfs2(to[i],to[i]);
}
inline int glen(int u){
	int l=1,r=top-dfn[u]+1;
	while(l<=r){
		int mid=(l+r)>>1;
		if(pr[son[dfn[u]+mid-1]]==pr[u])l=mid+1;
		else r=mid-1;
	}
	return l-1;
}
inline int gdis(int u,int v){
	int x=glen(u);
	if(son[dfn[u]+x-1]==v)return x-1;
	int l=1,r=x;
	while(l<=r){
		int mid=(l+r)>>1;
		int x=son[dfn[u]+mid-1];
		if(x!=n+1&&x>=v)r=mid-1;
		else l=mid+1;
	}
	return r;
}
inline int find(int u,int L){
	int ans=0;
	while(u!=-1&&pr[u]!=n+1&&u>=L){
		if(pr[u]==n+1||a[pr[u]]==-1||a[pr[u]]<L||pr[u]<L)break;
		ans+=gdis(pr[u],u);u=a[pr[u]];ans++;
	}
	if(u==-1)u=n+1;
	int prew=gdis(pr[u],u);
	u=pr[u];
	int l=1,r=glen(u);
	while(l<=r){
		int mid=(l+r)>>1;
		int x=son[dfn[u]+mid-1];
		if(x!=n+1&&x>=L)r=mid-1;
		else l=mid+1;
	}
	return ans+prew-r;
}
bool Med;
int main(){
	cerr<<(&Mst-&Med)/1024.0/1024.0<<"???\n";
	ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
	cin>>n;
	for(int i=1;i<=n;i++)cin>>a[i],pr[i]=pr[i-1]+a[i];
	for(int i=1;i<=n+1;i++)ton[i]=-1;
	pr[n+1]=0;
	ll cur=0;
	sort(pr+1,pr+2+n);lcnt=unique(pr+1,pr+2+n)-pr-1; 
	int las=-1;
	ton[gid(0)]=0;
	for(int i=1;i<=n;i++){
		cur+=a[i];
		if(~ton[gid(cur)]){
			int x=ton[gid(cur)];
			if(x>las){
				las=x;
				a[i]=x;
			}
			else a[i]=-1;
		}
		else a[i]=-1;
		ton[gid(cur)]=i;
	}
	memset(ton,0,sizeof ton);
	a[0]=-1;
	for(int i=1;i<=n;i++)a[i]=max(a[i-1],a[i]);
	for(int i=0;i<=n;i++){
		if(a[i]==-1)add(n+1,i);
		else add(a[i],i);
	}
	dfs1(n+1);memset(ton,0,sizeof ton);dfs2(n+1,n+1);
	for(int i=0;i<=n+1;i++)son[dfn[i]]=i;
	cin>>q;
	int l,r;
	for(int i=1;i<=q;i++){
		cin>>l>>r;
		if(a[r]==-1){cout<<"0\n";continue;}
		cout<<find(r,l-1)<<"\n";
	}
	return 0;
}
```
