首先看到这样的题目，可以很快地想到把这道题用图论建模来做。然后对于取最小值的操作，可以把原数组排个序，然后取出一个数 $a_i$，向 $[i-a_i,i+a_i]$ 的还没被取掉的数连双向边，然后把这个点标记为已取出，然后去跑 01bfs 就好了。

但是发现建边的复杂度太高了，发现是区间连边，可以用线段树优化建边来做，标记为已取出的时候，在线段树上表现为把这个点给抹掉，然后和其他的建图没什么区别了。

时间复杂度 $O(n\log n)$。然后内存跑了 500 多 MB，直接竞选最唐的代码。这样就写完了，代码再见！
```cpp
#include<bits/stdc++.h>
// #define int long long
#define pl1 lson[p1]
#define pr1 rson[p1]
#define pl2 lson[p2]
#define pr2 rson[p2]
#define pl lson[p]
#define pr rson[p]
#define mst(x,y) memset(x,y,sizeof x)
#define D(x) cout<<#x<<": "<<x<<endl;
#define DE(x) cout<<#x<<": "<<x<<" ";
#define MAXSIZE 1<<21
using namespace std;
constexpr int N=200000+10,M=10000000+10,inf=0x3f3f3f3f,base=46313246,mod=1000000007;
int T,n,s,t,a[N],tot,cnt,rt1,rt2,dis[M];
vector<pair<int,bool>> G[M];
int tr[M],lson[M],rson[M],rt[M];
inline void build(int &p1,int &p2,int L,int R){
	if(!p1) p1=++cnt;
	if(!p2) p2=(L==R)?p1:++cnt;
	if(L==R){
		rt[p1]=rt[p2]=L;
		return;
	}
	int mid=(L+R)>>1;
	build(pl1,pl2,L,mid); build(pr1,pr2,mid+1,R);
	rt[p1]=++tot; rt[p2]=++tot; dis[tot]=dis[tot-1]=inf;
	G[rt[p1]].push_back({rt[pl1],0});
	G[rt[p1]].push_back({rt[pr1],0});
	G[rt[pl2]].push_back({rt[p2],0});
	G[rt[pr2]].push_back({rt[p2],0});
}
inline void change(int &p1,int &p2,int L,int R,int x,int k){
	if(L==R){
		rt[p1]=rt[p2]=k;
		return;
	}
	int mid=(L+R)>>1;
	if(x<=mid) change(pl1,pl2,L,mid,x,k);
	else change(pr1,pr2,mid+1,R,x,k);
	rt[p1]=++tot; rt[p2]=++tot; dis[tot]=dis[tot-1]=inf;
	if(rt[pl1]) G[rt[p1]].push_back({rt[pl1],0});
	if(rt[pr1]) G[rt[p1]].push_back({rt[pr1],0});
	if(rt[pl2]) G[rt[pl2]].push_back({rt[p2],0});
	if(rt[pr2]) G[rt[pr2]].push_back({rt[p2],0});
}
inline void update(int p,int L,int R,int l,int r,int x,bool opt){
	if(l<=L&&R<=r){
		if(rt[p]){
			if(opt) G[rt[p]].push_back({x,1});
			else G[x].push_back({rt[p],1});
		}
		return;
	}
	int mid=(L+R)>>1;
	if(l<=mid) update(pl,L,mid,l,r,x,opt);
	if(r>mid) update(pr,mid+1,R,l,r,x,opt);
}
inline void bfs(int s,int t){
	deque<int> q;
	q.push_back(s);
	dis[s]=0;
	while(!q.empty()){
		int x=q.front(); q.pop_front();
		for(auto i:G[x]){
			int y=i.first,w=i.second;
			if(dis[y]>dis[x]+w){
				dis[y]=dis[x]+w;
				if(w) q.push_back(y);
				else q.push_front(y);
			}
		}
	}
}
signed main(){
	ios::sync_with_stdio(0),cout.tie(0),cout.tie(0);
    cin>>T;
	while(T--){
		rt1=rt2=0;
		for(int i=0;i<=tot;i++) G[i].clear(),lson[i]=rson[i]=0;
		cin>>n>>s>>t;
		tot=n; cnt=0;
		for(int i=1;i<=n;i++) cin>>a[i];
		set<pair<int,int>> S;
		for(int i=1;i<=n;i++) S.insert({a[i],i});
		for(int i=1;i<=n;i++) dis[i]=inf;
		build(rt1,rt2,1,n);
		while(!S.empty()){
			auto it=S.begin();
			int x=(*it).second; S.erase(it);
			int l=max(x-a[x],1),r=min(x+a[x],n);
			update(rt1,1,n,l,r,x,0);
			update(rt2,1,n,l,r,x,1);
			change(rt1,rt2,1,n,x,0);
		}
		bfs(s,t);
		cout<<dis[t]<<"\n";
	}
    return 0;
}
/*
1
10 2 9
4 1 1 1 5 1 1 1 1 5
*/
```
