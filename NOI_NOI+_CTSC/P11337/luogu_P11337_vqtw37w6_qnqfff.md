### 思路

容易发现若两个点之间颜色数为 $1$ 没啥用，直接缩起来就行了，然后发现缩完点后的树相邻两个点的颜色一定不同，于是考虑不断将一些路径颜色数为 $2$ 的点连起来，树的形态就确定了。

染色是简单的，dfs 考虑每个点 $u$，若一个已经考虑过的点 $v$ 和 $u$ 的路径中存在一个点和 $u$ 颜色相同，则 $a_{v,fa_u}=a_{v,u}$，找到最近的满足条件的 $v$ ，则 $v$ 的颜色就是 $u$ 的颜色，可以使用 bfs 实现，如果不存在合法的 $v$ 就给 $u$ 一个新的颜色即可。

### 代码

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
#define getchar() (p1==p2&&(p2=(p1=buf)+fread(buf,1,1<<21,stdin),p1==p2)?EOF:*p1++)
char buf[1<<23],*p1=buf,*p2=buf;
int read(){int p=0,flg=1;char c=getchar();while(c<'0'||c>'9'){if(c=='-') flg=-1;c=getchar();}while(c>='0'&&c<='9'){p=p*10+c-'0';c=getchar();}return p*flg;}
int T,n,a[3010][3010],col[3010],fa[3010],_fa[3010],st[3010],top,cnt,vis[3010];vector<int>e[3010];
int find(int x){return fa[x]==x?x:fa[x]=find(fa[x]);}
int _find(int x){return _fa[x]==x?x:_fa[x]=_find(_fa[x]);}
void dfs(int u,int fa){
	queue<int>q;if(fa) q.push(fa);memset(vis,0,sizeof(vis));
	while(!q.empty()&&!col[u]){
		int _u=q.front();q.pop();vis[_u]=1;if(a[_u][u]==a[_u][fa]) col[u]=col[_u];
		for(auto v:e[_u]) if(col[v]&&!vis[v]) q.push(v);
	}if(!col[u]) col[u]=++cnt;for(auto v:e[u]) if(v^fa) dfs(v,u);
}
signed main(){
	T=read();n=read();for(int i=1;i<=n;i++) for(int j=1;j<=n;j++) a[i][j]=read();vector<array<int,2>>ans;
	iota(fa+1,fa+1+n,1);for(int i=1;i<=n;i++) for(int j=i+1;j<=n;j++) if(a[i][j]==1){if(find(i)^find(j)){ans.push_back({i,j});fa[find(i)]=find(j);}}
	iota(_fa+1,_fa+1+n,1);for(int i=1;i<=n;i++) for(int j=i+1;j<=n;j++) if(a[i][j]==2){if(_find(find(i))^_find(find(j))){ans.push_back({i,j});e[find(i)].push_back(find(j));e[find(j)].push_back(find(i));_fa[_find(find(i))]=_find(find(j));}}
	dfs(find(1),0);for(int i=1;i<=n;i++) cout<<col[find(i)]<<' ';cout<<'\n';for(auto i:ans) cout<<i[0]<<' '<<i[1]<<'\n';
	return 0;
}
```
