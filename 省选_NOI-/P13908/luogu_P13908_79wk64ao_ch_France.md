kruskal 重构树是我第一时间反应的正确做法，为什么是正确做法呢？因为我用 kruskal 重构树做了一遍发现过了才这么说的。

发现每一次拆边就分成了连通块 $L$ 和 $R$。贡献为 $\mathbin{2|V_L||V_r|c_{e_i}}$。

为了最大化点权和，我们很容易想到贪心。所以先删除大边权在删除小边权，此时疲劳度已经确定。所以删除顺序就是边权从大到小第一关键字，编号从小到大第二关键字。

接下来就是要想强制在线的问题。

我们还是想离线的过程，我们可以倒着跑去连边，每次不是直接连，而是新建一个节点，分别连两个节点所在连通块的根作为儿子。最后的 kruskal 重构树竟然让把原先的树压成了一条链。所以这个问题就转化为了链上问题。

接着就是用树状数组就可以了。这里涉及到询问单点权值、单点减、单点加。

# AC 代码：
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
struct edge{
	int u,v,w,id;
}e[1000010];
bool cmp(edge x,edge y){
	if(x.w==y.w) return x.id>y.id;
	return x.w<y.w;
}
int fa[1000010];
int find_father(int x){
	if(x==fa[x]) return x;
	return fa[x]=find_father(fa[x]);
}
int l[1000010],r[1000010],lc[1000010],rc[1000010],a[1000010],cnt=0,n;
void dfs(int x){
	if(!x) return;
	if(x>n){
		l[x]=cnt+1;
		dfs(lc[x-n]);
		dfs(rc[x-n]);
		r[x]=cnt;
	}
	else{
		cnt++;
		a[x]=l[x]=r[x]=cnt;
	}
}
int c[1000010];
int lowbit(int x){
	return x&(-x);
}
void add(int x,int k){
	while(x<=n){
		c[x]+=k;
		x+=lowbit(x);
	}
}
int query(int x){
	int res=0;
	while(x){
		res+=c[x];
		x-=lowbit(x);
	}
	return res;
}
void add_(int l,int r,int k){
	add(l,k);
	add(r+1,-k);
}
int sum=0,x=0,ans=0,u,v,t,w;
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	cin>>n;
	for(int i=1;i<n;i++){
		cin>>e[i].u>>e[i].v>>e[i].w;
		e[i].id=i;
	}
	sort(e+1,e+n,cmp);
	for(int i=1;i<n*2;i++){
		fa[i]=i;
	}
	for(int i=1;i<n;i++){
		lc[i]=find_father(e[i].u);
		rc[i]=find_father(e[i].v);
		fa[lc[i]]=fa[rc[i]]=i+n;
	}
	dfs(n*2-1);
	for(int i=n-1;i>=1;i--){
		u=lc[i];
		v=rc[i];
		int ll,rr;
		ll=r[u]-l[u]+1;
		rr=r[v]-l[v]+1;
		add_(l[u],r[u],rr*e[i].w);
		add_(l[v],r[v],ll*e[i].w);
		sum=sum+ll*rr*2*e[i].w;
		cin>>t>>w;
		t^=x;
		w^=x;
		t=a[t];
		int q=query(t);
		sum-=q;
		add_(t,t,w-q);
		sum+=w;
		x=sum;
		ans^=sum;
	}
	cout<<ans<<endl;
	return 0;
}
```
如果还是有不懂的地方可以私信我。
