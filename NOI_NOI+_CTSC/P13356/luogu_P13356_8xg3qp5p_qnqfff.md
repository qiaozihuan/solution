### 思路

考虑维护 $k$ 个森林，最后我们只需要找到两个点使得它们在每个森林上连通即可。

对于一条边 $(u,v)$，如果这两个点在所有森林上都连通，我们就找到了一组解，否则找到编号最小的这两个点不连通的森林将这条边连上。

如果在连边的过程中没有找到解，则前 $k-1$ 个森林都是一棵树，且第 $k$ 个森林有至少一条边，于是我们在第 $k$ 个森林上随便找一条边即可。

### 代码

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
#define getchar() (p1==p2&&(p2=(p1=buf)+fread(buf,1,1<<21,stdin),p1==p2)?EOF:*p1++)
char buf[1<<23],*p1=buf,*p2=buf;
int read(){int p=0,flg=1;char c=getchar();while(c<'0'||c>'9'){if(c=='-') flg=-1;c=getchar();}while(c>='0'&&c<='9'){p=p*10+c-'0';c=getchar();}return p*flg;}
int T,n,m,k;
struct Tree{
	vector<int>fa,f,dep;vector<vector<int>>e;
	void init(){fa.resize(n+1);f.resize(n+1);dep.resize(n+1);for(int i=1;i<=n;i++) fa[i]=i;e.resize(n+1);}
	int find(int x){return fa[x]==x?x:fa[x]=find(fa[x]);}
	void merge(int x,int y){fa[find(x)]=find(y);e[x].push_back(y);e[y].push_back(x);}
	void solve(){
		function<void(int,int)>dfs=[&](int u,int fa){f[u]=fa;dep[u]=dep[fa]+1;for(auto v:e[u]) if(v^fa) dfs(v,u);};
		for(int i=1;i<=n;i++) if(!dep[i]) dfs(i,0);
	}
	vector<int>get(int u,int v){
		vector<int>A,B;for(;dep[u]-1>=dep[v];u=f[u]) A.push_back(u);for(;dep[v]-1>=dep[u];v=f[v]) B.push_back(v);
		for(;u^v;u=f[u],v=f[v]) A.push_back(u),B.push_back(v);A.push_back(u);reverse(B.begin(),B.end());for(auto i:B) A.push_back(i);return A;
	};
};
void solve(){
	n=read();m=read();k=(m+n-2)/(n-1);vector<Tree>A(k+1);for(int i=1;i<=k;i++) A[i].init();
	int x=0,y=0;for(int i=1;i<=m;i++){
		int u=read(),v=read(),l=1,r=k,mid,res=0;auto check=[&](int x){return A[x].find(u)^A[x].find(v);};
		while(l<=r) check(mid=l+r>>1)?res=mid,r=mid-1:l=mid+1;if(res) A[res].merge(u,v);else{x=u;y=v;}
	}for(int i=1;i<=k;i++) A[i].solve();if(!x){for(int i=1;i<=n;i++) if(A[k].f[i]){x=i;y=A[k].f[i];break;}if(!x){cout<<-1<<'\n';return ;}}
	cout<<x<<' '<<y<<'\n';for(int i=1;i<=k;i++ ){auto res=A[i].get(x,y);cout<<res.size()<<' ';for(auto i:res) cout<<i<<' ';cout<<'\n';}
}
signed main(){
	T=read();while(T--) solve();
	return 0;
} 
```
