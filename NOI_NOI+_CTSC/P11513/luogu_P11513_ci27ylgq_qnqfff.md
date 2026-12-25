### 思路

首先对于两个限制 $(u,k1)$ 和 $(v,k2)$ 若 $u$ 是 $v$ 的祖先且 $dep_u+k1=dep_v+k2$ 则第一条限制没用，所以把没用的限制删掉，则每个点只会属于一个限制。

现在问题变成有很多个集合，每个集合里面选一个数，使得选择的数的 $\max$ 减 $\min$ 最小，扫描线枚举 $\min$，每个集合维护当前最小的大于等于目前 $\min$ 的指针即可。

### 代码

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
#define getchar() (p1==p2&&(p2=(p1=buf)+fread(buf,1,1<<21,stdin),p1==p2)?EOF:*p1++)
char buf[1<<23],*p1=buf,*p2=buf;
int read(){char c=getchar();int p=0,flg=1;while(c<'0'||c>'9'){if(c=='-') flg=-1;c=getchar();}while(c>='0'&&c<='9'){p=p*10+c-'0';c=getchar();}return p*flg;}
int n,m,dep[200010],vis[200010],bel[200010],tag[200010];vector<int>e[200010],use[200010],D[200010];vector<array<int,2>>Q[200010];
signed main(){
	n=read();for(int i=2;i<=n;i++) e[read()].push_back(i);m=read();for(int i=1;i<=m;i++){int x=read(),d=read();Q[x].push_back({d,i});}
	function<void(int,int)>dfs=[&](int u,int fa){
		dep[u]=dep[fa]+1;for(auto v:Q[u]){while(!D[dep[u]+v[0]].empty()){vis[D[dep[u]+v[0]].back()]=1;D[dep[u]+v[0]].pop_back();}D[dep[u]+v[0]].push_back(v[1]);}
		for(auto v:e[u]) if(v^fa) dfs(v,u);if(!D[dep[u]].empty()) use[D[dep[u]].back()].push_back(u);for(auto v:Q[u]) if(!vis[v[1]]) D[dep[u]+v[0]].pop_back();
	};dfs(1,0);for(int i=1;i<=m;i++) if(!vis[i]){sort(use[i].begin(),use[i].end());for(auto j:use[i]) bel[j]=i;}
	int L=1e18,R=0;for(int i=1;i<=m;i++) if(!vis[i]){L=min(L,use[i].front());R=max(R,use[i].front());}
	int pL=L,pR=R;for(int i=1,lst=-1;i<=n;i++) if(bel[i]){
		if(!~lst) lst=i;
		else{pL=i;tag[bel[lst]]++;if(tag[bel[lst]]>=use[bel[lst]].size()) break;pR=max(pR,use[bel[lst]][tag[bel[lst]]]);lst=i;}
		if(pR-pL+1<R-L+1||(pR-pL+1==R-L+1&&pL<L)) L=pL,R=pR;
	}cout<<L<<' '<<R<<'\n';
	return 0;
}
```
