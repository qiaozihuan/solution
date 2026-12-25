看到这道题，发现范围比较小，那么一看就不是那些正常复杂度的做法。

发现是那么多人最后到的时间最早，一眼二分答案。

发现不好搜索，往网络流方向思考。

建分层图，对于相邻时间的图连边，代表一天的经历，那么直接二分时间跑网络流即可

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
namespace Wll{
	struct node{
		int v,nxt,w;
	}e[200005];
	int cnt=1;
	int head[200005],now[200005],bfn[200005];
	int n,s,t,vis;
	inline void add(int x,int y,int w){
		e[++cnt].v=y;
		e[cnt].w=w;
		e[cnt].nxt=head[x];
		head[x]=cnt;
		e[++cnt].v=x;
		e[cnt].w=0;
		e[cnt].nxt=head[y];
		head[y]=cnt;
	}
	inline void init(int N,int S,int T){
		for(int i=1;i<=n;i++){
			head[i]=0;
		} 
		cnt=1;
		n=N;
		s=S;
		t=T;
	}
	void bfs(int st){
		vis=1;
		for(int i=1;i<=n;i++){
			bfn[i]=0;
		}
		queue<int> q;
		q.push(st);
		bfn[st]=1;
		while(q.size()){
			int id=q.front();
			q.pop();
			now[id]=head[id];
			for(int i=head[id];i!=0;i=e[i].nxt){
				int v=e[i].v,w=e[i].w;
				if(bfn[v] || w==0){
					continue;
				}
				bfn[v]=bfn[id]+1;
				q.push(v);
				
			}
		}
		if(bfn[t]==0){
			vis=0;
		}
	}
	int dfs(int cur,int W){
		if(cur==t){
			return W; 
		}
		int ans=0; 
		for(int i=now[cur];i!=0;i=e[i].nxt){
			now[cur]=i;
			int v=e[i].v,w=e[i].w;
			if(w>0 && bfn[v]==bfn[cur]+1){
				int WW=dfs(v,min(w,W));
				e[i].w-=WW;
				e[i^1].w+=WW;
				ans+=WW;
				W-=WW;
				if(W==0){
					return ans;
				}
			}
		}
		return ans;
	}
	int solve(){
		long long ans=0;
		while(1){
			bfs(s);
			if(vis==0){
				return ans;
			}
			ans+=dfs(s,1e17);
		}
	}
}
vector<pair<pair<int,int> ,int> > vec;
int n,m,t;
bool check(int mid){
	Wll::init(n+mid*n,1,n+mid*n);
	for(int i=0;i<vec.size();i++){
		for(int j=0;j<mid;j++){
			int x=vec[i].first.first,y=vec[i].first.second,w=vec[i].second;
			Wll::add(j*n+x,(j+1)*n+y,w);
		}
	}
	for(int i=1;i<=n;i++){
		for(int j=0;j<mid;j++){
			Wll::add(j*n+i,(j+1)*n+i,1e9);
		}
	}
	int ans=Wll::solve();
	return ans>=t;
} 
signed main(){
	cin>>n>>m>>t;
	for(int i=1;i<=m;i++){
		int x,y,w;
		cin>>x>>y>>w;
		vec.push_back(make_pair(make_pair(x,y),w));
	}
	int l=0,r=100,ans=101;
	while(l<=r){
		int mid=(l+r)/2;
		if(check(mid)){
			r=mid-1;
			ans=mid;
		}else{
			l=mid+1;
		}
	}
	cout<<ans;
	return 0;
} 
```
