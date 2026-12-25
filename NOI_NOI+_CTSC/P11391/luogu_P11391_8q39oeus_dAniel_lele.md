首先很显然三角剖分是一种广义串并联图。所以三角剖分完全是在逗你玩。

考虑删一缩二叠重边。

设计 $dp_{(u,v),0/1}$ 表示目前 $(u,v)$ 边，有多少种从 $u$ 走到 $v$ 的方式，对应的原图的部分有多少环。

显然删一度点不用管他。

对于缩二度点，考察 $(u,w)$ 与 $(w,v)$。容易得到转移：

* $f_0=dp_{(u,w),0}\times dp_{(w,v),0}$；
* $f_1=dp_{(u,w),1}+dp_{(w,v),1}$。

对于叠合重边，考虑叠合 $dp_{(u,v),0/1}$ 与 $dp'_{(u,v),0/1}$，考虑拼在一起的环即可，有转移：

* $f_0=dp_{(u,v),0}+dp'_{(u,v),0}$；
* $f_1=dp_{(u,v),1}+dp'_{(u,v),1}+dp_{(u,v),0}\times dp'_{(u,v),0}$。

最后缩成一条边 $(u,v)$ 输出 $dp_{(u,v),1}$ 即可。

总复杂度 $O(n\log n)$。

```cpp
#include <bits/stdc++.h>
#define int long long
#define double long double
#define mid ((l+r)>>1)
using namespace std;
const int mod=1e9+7;
map<pair<int,int>,int> f[2];
set<int> st[200005];
int ins[200005];
signed main(){
	int n; cin>>n;
	for(int i=1;i<=n;i++){
		int u=i,v=i%n+1; if(u>v) swap(u,v);
		st[u].insert(v);
		st[v].insert(u);
		f[0][make_pair(u,v)]=1;
	}
	for(int i=1;i<=n-3;i++){
		int u,v; cin>>u>>v; if(u>v) swap(u,v);
		st[u].insert(v);
		st[v].insert(u);
		f[0][make_pair(u,v)]=1;
	}
	queue<int> q;
	for(int i=1;i<=n;i++) if(st[i].size()==2) q.push(i),ins[i]=1;
	for(int j=1;j<=n-2;j++){
		int now=q.front(); q.pop();
		int x=*st[now].begin(),y=*next(st[now].begin());
		st[now].erase(x),st[now].erase(y);
		pair<int,int> p1=make_pair(now,x),p2=make_pair(now,y),p3=make_pair(x,y);
		if(p1.first>p1.second) swap(p1.first,p1.second);
		if(p2.first>p2.second) swap(p2.first,p2.second);
		if(p3.first>p3.second) swap(p3.first,p3.second);
		int tmp[2];
		tmp[0]=f[0][p1]*f[0][p2]%mod;
		tmp[1]=f[1][p1]+f[1][p2]%mod;
		(f[1][p3]+=tmp[0]*f[0][p3]+tmp[1])%=mod;
		(f[0][p3]+=tmp[0])%=mod;
		st[x].erase(now),st[y].erase(now);
		st[x].insert(y),st[y].insert(x);
		if(st[x].size()==2&&!ins[x]) q.push(x),ins[x]=1;
		if(st[y].size()==2&&!ins[y]) q.push(y),ins[y]=1;
	}
	int now=q.front();
	pair<int,int> p=make_pair(now,*st[now].begin());
	if(p.first>p.second) swap(p.first,p.second);
	cout<<f[1][p];
	return 0;
}
```
