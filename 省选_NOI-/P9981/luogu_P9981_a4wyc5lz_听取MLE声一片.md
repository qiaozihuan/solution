首先把每个点为起点的最长路径求出来，以此来建出分层图，满足最长路径的限制。

对于分层图的每一层，对每个点开始的路径字典序排序。分层图从终点向起点处理，对于当前层，每个点都连向能连的字典序最小的点。连完之后对当前层的点进行排序，对于两个点，若这两个点标签不同则直接比较，若相同则直接按照指向的点的大小关系比较即可。

标签之和顺带维护即可。

瓶颈为排序，时间复杂度 $O(n\log n)$。

```
#include<iostream>
#include<cstdio>
#include<cmath>
#include<string>
#include<cstring>
#include<algorithm>
#include<queue>
#include<stack>
#include<vector>
#include<map>
#include<set>
#include<bitset>
#include<ctime>
#include<random>
#define int long long
#define pii pair<int,int>
#define mkp make_pair
#define fi first
#define se second
using namespace std;
inline int read(){
	int x=0,f=1;char ch=getchar();
	while(ch<'0'||ch>'9'){if(ch=='-')f=-1;ch=getchar();}
	while(ch>='0'&&ch<='9'){x=x*10+ch-'0';ch=getchar();}
	return x*f;
}
const int N=2e5+10;
int n,m,k,a[N],in[N],dis[N],sum[N],to[N],val[N],b[N];
vector<pii>e[N],E[N];
vector<int>id[N];
queue<int>q;
int cmp(int x,int y){
	if(val[x]!=val[y])
		return val[x]<val[y];
	return b[to[x]]<b[to[y]];
}
signed main()
{
	n=read(),m=read();
	for(int i=1;i<=m;i++){
		int u=read(),v=read(),w=read();
		e[u].push_back(mkp(v,w));
		in[v]++;
	}
	for(int i=1;i<=n;i++)
		if(!in[i])q.push(i);
	int tim=0;
	while(!q.empty()){
		int u=q.front();
		q.pop();
		a[++tim]=u;
		for(pii i:e[u]){
			int v=i.fi;
			in[v]--;
			if(!in[v])q.push(v);
		}
	}
	for(int i=n;i>=1;i--){
		int u=a[i],res=0;
		for(pii i:e[u]){
			int v=i.fi,w=i.se;
			res=max(res,dis[v]+1);
		}
		dis[u]=res;
		id[res].push_back(u);
		for(pii i:e[u]){
			int v=i.fi,w=i.se;
			if(dis[v]+1==res){
				if(E[u].empty()){
					E[u].push_back(i);
					continue;
				}
				int p=E[u][0].se;
				if(p<w)continue;
				if(p==w){
					E[u].push_back(i);
					continue;
				}
				E[u].clear();
				E[u].push_back(i);
			}
		}
		k=max(k,res);
	}
	b[n+1]=n+1;
	for(int i=1;i<=k;i++){
		for(int u:id[i]){
			int p=n+1;
			val[u]=E[u][0].se;
			for(pii j:E[u]){
				int v=j.fi;
				if(b[v]<b[p])
					p=v;
			}
			to[u]=p;
			sum[u]=val[u]+sum[p];
		}
		sort(id[i].begin(),id[i].end(),cmp);
		for(int j=0;j<id[i].size();j++)
			b[id[i][j]]=j;
	}
	for(int i=1;i<=n;i++)
		cout<<dis[i]<<' '<<sum[i]<<'\n';
	return 0;
}
```
