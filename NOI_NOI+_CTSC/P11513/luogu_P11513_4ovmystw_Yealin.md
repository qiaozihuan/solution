考虑对要求分类，第 $i$ 个要求是在 $dep_{u_i}+k_i$ 这个深度中找点，不妨就把这些点一起考虑。

首先考虑一个点 $v$ 会对那些要求有贡献，显然满足 $dep_v=dep_{u_i}+k_i$，且 $in_u \leq id_v \leq out_u$。

不难再发现一个性质，对于在同一深度的要求，形如 $dep_{u_i}+k_i=dep_{u_j}+k_j$，若 $j$ 是 $i$ 的祖先，那满足了 $i$ 一定满足 $j$，所以可以去掉 $j$，然后我们得到了若干**不相交**的区间。

然后用双指针表示当前答案区间，接下来就对于每层深度的每个区间维护 $cnt$，表示答案区间中有多少点给这个区间做贡献，若所有区间 $cnt$ 的最小值大于零，就满足条件。

时间复杂度 $O(n \log n)$，因为是单点修改，可以不用线段树。

```cpp
#include<bits/stdc++.h> 
#define ll long long 
#define x first 
#define y second 
#define il inline 
#define em emplace 
#define eb emplace_back 
#define debug() puts("-----") 
using namespace std; 
typedef pair<int,int> pii; 
il int read(){ 
	int x=0,f=1; char ch=getchar(); 
	while(ch<'0'||ch>'9'){ if(ch=='-') f=-1; ch=getchar(); } 
	while(ch>='0'&&ch<='9') x=(x<<1)+(x<<3)+(ch^48),ch=getchar(); 
	return x*f; 
} 
const int INF=1e9+7; 
const int N=2e5+10,M=50; 
int n; 
int dep[N]; 
int siz[N]; 
int out[N]; 
int id[N],cnt=0; 
int rt[N],idx=0; 
vector<int> e[N],q[N]; 
struct Node{ 
	int ls,rs,w; 
}tr[N*M]; 
il void dfs(int u,int fa){ 
	id[u]=++cnt; 
	dep[u]=dep[fa]+1; 
	for(auto to:e[u]) dfs(to,u); 
	out[u]=cnt; 
} 
il void pushup(int u){ 
	tr[u].w=min(tr[tr[u].ls].w,tr[tr[u].rs].w); 
} 
il void build(int &u,int l,int r){ 
	u=++idx; 
	if(l==r) return ; 
	int mid=l+r>>1; 
	build(tr[u].ls,l,mid),build(tr[u].rs,mid+1,r); 
} 
il void modify(int &u,int l,int r,int x,int w){ 
	if(!u) u=++idx; 
	if(l==r){ 
		tr[u].w+=w; 
		return ; 
	} int mid=l+r>>1; 
	if(x<=mid) modify(tr[u].ls,l,mid,x,w); 
	else modify(tr[u].rs,mid+1,r,x,w); 
	pushup(u); 
} 
il bool cmp1(int a,int b){ return id[a]>id[b]; } 
il bool cmp2(int a,int b){ return id[a]<id[b]; } 
int Tr[N]; 
#define low(x) x&-x 
il void add(int x,int w){ 
	for(int i=x;i;i-=low(i)) Tr[i]=min(Tr[i],w); 
} 
il void clear(int x){ 
	for(int i=x;i;i-=low(i)) Tr[i]=INF; 
} 
il int qry(int x){ 
	int res=INF; 
	for(int i=x;i<=n;i+=low(i)) res=min(res,Tr[i]); 
	return res; 
} 
multiset<int> s; 
il void work(int u,int w){ 
	int L=0,R=q[dep[u]].size()-1,p=-1; 
	while(L<=R){ 
		int mid=L+R>>1; 
		if(id[q[dep[u]][mid]]<=id[u]) L=mid+1,p=mid; 
		else R=mid-1; 
	} if(p!=-1&&id[q[dep[u]][p]]<=id[u]&&id[u]<=out[q[dep[u]][p]]){ 
		s.erase(s.find(tr[rt[dep[u]]].w)); 
		modify(rt[dep[u]],1,q[dep[u]].size(),p+1,w); 
		s.insert(tr[rt[dep[u]]].w); 
	} 
} 
signed main(){ 
	n=read(); 
	for(int i=1;i<=n;i++) Tr[i]=INF; 
	for(int i=2,x;i<=n;i++) x=read(),e[x].eb(i); 
	dfs(1,0); int m=read(); 
	while(m--){ 
		int u=read(),k=read(); 
		q[dep[u]+k].eb(u); 
	} for(int i=1;i<=n;i++){ 
		vector<int> vec,del; 
		sort(q[i].begin(),q[i].end(),cmp1); 
		for(auto u:q[i]){ 
			if(qry(id[u])<=out[u]) continue; 
			add(id[u],out[u]); del.eb(id[u]),vec.eb(u); 
		} for(auto u:del) clear(id[u]); 
		q[i]=vec; sort(q[i].begin(),q[i].end(),cmp2); 
		if(!q[i].empty()) s.insert(0),build(rt[i],1,q[i].size()); 
	} int l=1,r=0; 
	int ans=INF,ql=0,qr=0; 
	while(l<=n){ 
		while(r<n&&*s.begin()==0) r++,work(r,1); 
		if(*s.begin()>0){ 
			if(r-l+1<ans) ans=r-l+1,ql=l,qr=r; 
		} work(l,-1); l++; 
	} printf("%d %d\n",ql,qr); 
	return 0; 
} 
```
