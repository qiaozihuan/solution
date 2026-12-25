### 思路

先考虑对于一个根怎么做，容易发现直接长剖取前 $k$ 大即可，然后考虑换根，容易发现只有两条链会发生改变，于是你需要支持动态插入删除和求前 $k$ 大的和，对顶堆维护即可。

### 代码

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
#define getchar() (p1==p2&&(p2=(p1=buf)+fread(buf,1,1<<21,stdin),p1==p2)?EOF:*p1++)
char buf[1<<23],*p1=buf,*p2=buf;
int read(){int p=0,flg=1;char c=getchar();while(c<'0'||c>'9'){if(c=='-') flg=-1;c=getchar();}while(c>='0'&&c<='9'){p=p*10+c-'0';c=getchar();}return p*flg;}
int n,k,mx[100010],son[100010],_mx[100010],_son[100010],f[100010],ans[100010];vector<array<int,2>>e[100010];
struct minhp{
	priority_queue<int,vector<int>,greater<int>>q,_q;int siz;unordered_map<int,int>mp;
	void ins(int x){q.push(x);siz++;mp[x]++;}
	void del(int x){_q.push(x);siz--;mp[x]--;}
	int get(){while(!_q.empty()&&!q.empty()&&q.top()==_q.top()) q.pop(),_q.pop();return q.top();}
}q;
struct maxhp{
	priority_queue<int>q,_q;int siz;unordered_map<int,int>mp;
	void ins(int x){q.push(x);siz++;mp[x]++;}
	void del(int x){_q.push(x);siz--;mp[x]--;}
	int get(){while(!_q.empty()&&!q.empty()&&q.top()==_q.top()) q.pop(),_q.pop();return q.top();}
}_q;
signed main(){
	n=read();k=read();for(int i=1;i<n;i++){int u=read(),v=read(),w=read();e[u].push_back({v,w});e[v].push_back({u,w});}
	int now=0;auto ins=[&](int u){if(!u) return ;q.ins(u);now+=u;if(q.siz>k){int mi=q.get();now-=mi;q.del(mi);_q.ins(mi);}};
	auto del=[&](int u){
		if(!u) return ;if(q.mp[u]){now-=u;q.del(u);}else{_q.del(u);return ;}
		if(q.siz<k&&_q.siz){int mx=_q.get();now+=mx;_q.del(mx);q.ins(mx);}
	};
	function<void(int,int)>dfs=[&](int u,int fa){
		f[u]=fa;for(auto v:e[u]) if(v[0]^fa){dfs(v[0],u);if(mx[v[0]]+v[1]>mx[u]){mx[u]=mx[v[0]]+v[1];son[u]=v[0];}}
		for(auto v:e[u]) if(v[0]^fa&&v[0]^son[u]){if(mx[v[0]]+v[1]>_mx[u]){_mx[u]=mx[v[0]]+v[1];_son[u]=v[0];}ins(mx[v[0]]+v[1]);}
	};dfs(1,0);ins(mx[1]);
	function<void(int,int)>upd=[&](int u,int fw){
		ans[u]=now;for(auto v:e[u]) if(v[0]^f[u]){
			del(mx[v[0]]+v[1]);ins(mx[v[0]]);int len=max(fw,v[0]^son[u]?mx[u]:_mx[u])+v[1];del(len-v[1]);ins(len);
			upd(v[0],len);del(len);ins(len-v[1]);del(mx[v[0]]);ins(mx[v[0]]+v[1]);
		}
	};upd(1,0);for(int i=1;i<=n;i++) cout<<ans[i]<<'\n';
	return 0;
}
```
