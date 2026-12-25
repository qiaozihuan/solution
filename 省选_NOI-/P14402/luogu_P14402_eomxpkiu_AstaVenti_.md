从一个点开始，有两种移动方案：

- 直接到达它在某方向尽头的点，代价为 $1$；
- 通过到达尽头再返回，间接地到达与它相邻的点，代价为 $2$。

若要到达一个周围没有 `#` 的点，则通过以上两种方法的组合一定可以到达，且没有比它更优的方法。

这样我们就可以建图跑最短路了。

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
ll n,m,stx,sty,edx,edy;
struct node{
	ll v,w;
	friend bool operator<(node x,node y){
		return x.w>y.w;
	}
};
ll get(ll x,ll y){
	return (x-1)*m+y;
}
vector<ll>dis;
vector<bool>vis;
vector<vector<node>>e;
void D(ll s){
	priority_queue<node>q;
	q.push({s,0});
	fill(dis.begin(),dis.end(),INT_MAX);
	dis[s]=0;
	while(q.size()){
		auto [v,w]=q.top();
		q.pop();
		if(!vis[v]){
			vis[v]=1;
			for(auto [vv,ww]:e[v]){
				if(dis[vv]>dis[v]+ww){
					dis[vv]=dis[v]+ww;
					q.push({vv,dis[vv]});
				}
			}
		}
	}
} 
int main(){
	cin>>n>>m;
	vector<string>mp(n+2);
	dis.resize(n*m*2);
	vis.resize(n*m*2);
	e.resize(n*m*2);
	vector<ll> l(n*m+1,-1),r(n*m+1,-1),u(n*m+1,-1),d(n*m+1,-1);
	for(ll i=1;i<=n;i++){
		cin>>mp[i];
		mp[i]=' '+mp[i]+' ';
	}
	cin>>stx>>sty>>edx>>edy;
	// cout<<"CASE #1:\n";
	for(ll i=1;i<=n;i++){
		for(ll j=1;j<=m;j++){
			if(mp[i][j]=='#')l[get(i,j)]=-1;
			if(mp[i][j-1]=='#')l[get(i,j)]=get(i,j);
			else l[get(i,j)]=l[get(i,j-1)];
		}
	}
	// cout<<"CASE #2:\n";
	for(ll i=1;i<=n;i++){
		for(ll j=m;j>=1;j--){
			if(mp[i][j]=='#')r[get(i,j)]=-1;
			if(mp[i][j+1]=='#')r[get(i,j)]=get(i,j);
			else r[get(i,j)]=r[get(i,j+1)];
		}
	}
	// cout<<"CASE #3:\n";
	for(ll j=1;j<=m;j++){
		for(ll i=1;i<=n;i++){
			if(mp[i][j]=='#')u[get(i,j)]=-1;
			if(mp[i-1][j]=='#')u[get(i,j)]=get(i,j);
			else u[get(i,j)]=u[get(i-1,j)];
		}
	}
	// cout<<"CASE #4:\n";
	for(ll j=1;j<=m;j++){
		for(ll i=n;i>=1;i--){
			if(mp[i][j]=='#')d[get(i,j)]=-1;
			if(mp[i+1][j]=='#')d[get(i,j)]=get(i,j);
			else d[get(i,j)]=d[get(i+1,j)];
		}
	}
	// cout<<"CASE #5:\n";
	for(ll i=2;i<n;i++){
		for(ll j=2;j<m;j++){
			if(mp[i][j]=='#')continue;
			ll pos=get(i,j);
			if(l[pos]!=-1&&l[pos]!=pos)e[pos].push_back({l[pos],1});
			if(r[pos]!=-1&&r[pos]!=pos)e[pos].push_back({r[pos],1});
			if(u[pos]!=-1&&u[pos]!=pos)e[pos].push_back({u[pos],1});
			if(d[pos]!=-1&&d[pos]!=pos)e[pos].push_back({d[pos],1});
			if(mp[i][j-1]!='#')e[pos].push_back({pos-1,2});
			if(mp[i][j+1]!='#')e[pos].push_back({pos+1,2});
			if(mp[i-1][j]!='#')e[pos].push_back({pos-m,2});
			if(mp[i+1][j]!='#')e[pos].push_back({pos+m,2});
		}
	}
	// cout<<"CASE #6:\n";
	D(get(stx,sty));
	// cout<<"CASE #7:\n";
	if(dis[get(edx,edy)]!=INT_MAX){
		cout<<dis[get(edx,edy)];
	}else{
		cout<<-1;
	}
}
```
