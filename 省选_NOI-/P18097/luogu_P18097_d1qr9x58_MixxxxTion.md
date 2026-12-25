~~为什么我只用了 LCA 啊？！~~

观察题目，可以发现题目要求把 $A\oplus B$ 的串转化成全 $0$ 的串，然而我们可以发现，如果记 $a_i=A_i\oplus B_i$，$b_i=a_{i-1}\oplus a_i$ 的话，每次操作就变成修改 $b_l$ 和 $b_{r+1}$ 了，最终的目标就是把每个位置都变成 $0$。

把这题想象成一个图，我们就可以发现每个连通图里的点权之和为偶数，如果是奇数，因为一次修改两个，就无法完成，显然答案就是 $0$，否则为 $1$，问题转化为求每个连通图的点权之和。

如果一开始就存在一个连通图点权之和为奇数，就是无解，因为它只能拆分成一个奇数和偶数，怎么删边都没用。

显然对于每一条边，如果这不是一条割边，显然不会改变这个图的连通性。考虑每条割边，若它连接的两个子图有一个子图点权之和为奇数，就是不合法的，反之合法。

这里提供一种求割边的方法：随机找一颗这个图的生成树，对任意两个点，都在生成树上把这条路径上的所有边权加一，最后边权为 $1$ 的就是割边。因为如果边权超过 $1$，则一定会被此边所在环上的两种边各覆盖一次。若边权为 $1$，则只有被自己覆盖了，就是割边。不存在边权为 $0$ 的情况。

然后就做完了。
:::success[ACcode]{close}
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
int T,n,m,st[200005][25],a[200005],fa[200005],flag,siz[200005],vis[200005],b[200005],dep[200005];
pair<int,int> p[200005];
char c[200005];
vector<int> v[200005];
int find(int x){return (fa[x]==x?x:fa[x]=find(fa[x]));}
void merge(int x,int y){
	x=find(x);
	y=find(y);
	if(x!=y){
		fa[y]=x;
		a[x]^=a[y];
		a[y]=0;
	}
}
void dfs1(int x,int f){
	if(vis[x])return ;
	st[x][0]=f;
	vis[x]=1;
	dep[x]=dep[f]+1;
	for(int i=0;i<v[x].size();i++){
		if(vis[v[x][i]])continue;
		dfs1(v[x][i],x);
		siz[x]+=siz[v[x][i]];
	}
}
void dfs2(int x){
	if(vis[x])return ;
	vis[x]=1;
	for(int i=0;i<v[x].size();i++){
		if(vis[v[x][i]])continue;
		dfs2(v[x][i]);
		b[x]+=b[v[x][i]];
	}
}
int lca(int x,int y){
	if(dep[x]<dep[y])swap(x,y);
	for(int i=20;i>=0;i--){
		if(dep[y]+(1<<i)<=dep[x])x=st[x][i];
	}
	if(x==y)return x;
	for(int i=20;i>=0;i--){
		if(st[x][i]!=st[y][i]){
			x=st[x][i];
			y=st[y][i];
		}
	}
	return st[x][0];
}
signed main(){
	cin>>T;
	while(T--){
		cin>>n>>m;
		for(int i=1;i<=n;i++)cin>>c[i];
		for(int i=1;i<=n;i++){
			char x;
			cin>>x;
			a[i]=c[i]^x;
		}
		a[n+1]=0;
		for(int i=n;i>=1;i--)a[i+1]^=a[i];
		n++;
		for(int i=1;i<=n;i++)siz[i]=a[i];
		for(int i=1;i<=n;i++)v[i].clear();
		for(int i=1;i<=n;i++)fa[i]=i,vis[i]=0,b[i]=0;
		for(int i=1;i<=m;i++){
			int x,y;
			cin>>x>>y;
			y++;
			v[x].push_back(y);
			v[y].push_back(x);
			merge(x,y);
			p[i].first=x;
			p[i].second=y;
		} 
		flag=0;
		for(int i=1;i<=n;i++){
			if(a[i])flag=1;
		}
		if(flag){
			for(int i=1;i<=m;i++)cout<<"0";
			cout<<"\n";
			continue;
		}
		for(int i=1;i<=n;i++)dfs1(i,0);
		for(int j=1;j<=20;j++){
			for(int i=1;i<=n;i++){
				st[i][j]=st[st[i][j-1]][j-1];
			}
		}
		for(int i=1;i<=m;i++){
			int x=p[i].first,y=p[i].second,f=lca(x,y);
			b[f]-=2;
			b[x]++;
			b[y]++;
		}
		for(int i=1;i<=n;i++)vis[i]=0;
		for(int i=1;i<=n;i++)dfs2(i);
		for(int i=1;i<=m;i++){
			int x=p[i].first,y=p[i].second;
			if(dep[x]<dep[y])swap(x,y);
			if(b[x]==1&&(siz[x]&1))cout<<"0";
			else cout<<"1";
		}
		cout<<"\n";
	}
	return 0;
}
```
:::
