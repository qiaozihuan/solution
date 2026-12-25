首先说明一件事情，有的题解说建反图，其实这不严谨，因为反图是把所有边反向，这个题建立的是补图。

我不确定这能不能过题解，但是想分享一下骗分做法，不放在题解区也可以。

首先来看一个**貌似正确**的做法：枚举每个点 $i$ 和初始颜色 $j$ 去染色，先对 $i$ 染成 $j$ 色，然后对未染色的点染成 $j$ 色，然后记录最好的方案的 $i$ 和 $j$，最后按这种方案染色。这个时候就拿到 85 分了。

很容易 hack，如果原图是完全图，会生成 $n$ 个大小为 $1$ 的连通快，那所有点都是相同颜色，有一个集合会空，不符合题意。

优化：我们可以把所有大小为 $1$ 的连通块单独存下来，最后加入到较小的集合中。这个时候已经 90 分了，程序如下：
```
#include<bits/stdc++.h>
using namespace std;const unsigned N=101;
#define void inline void
#define int register unsigned
vector<unsigned>a[N],c[2];bitset<N>b[N],d;unsigned char id[N],ans,p;
#define add(a,u,v) a[u].emplace_back(v)
inline bool dfs(int u,int f){id[u]=f;c[f].emplace_back(u);for(int v:a[u]){
	if(id[v]==0xff){if(dfs(v,f^1))return 1;}else if(id[v]==f)return 1;}return 0;
}bool f;unsigned n;void init(){memset(id,0xff,sizeof id);c[0].resize(0),c[1].resize(0);}
void aa(int i,bool f1){init();if(dfs(i,f1))return cout<<"No solution",exit(0);
	for(int j=n;j;--j)if(id[j]==0xff&&!d[j])if(dfs(j,f1))return cout<<"No solution",exit(0);}
void ac(int i,bool f1){for(int i=n;i;--i)if(d[i])if(c[0].size()>c[1].size())
	add(c,1,i);else add(c,0,i);int _=min(c[0].size(),c[1].size());if(_>ans)ans=_,p=i,f=f1;
}void ab(register bool x){sort(c[x].begin(),c[x].end());cout<<c[x].size();for(int i:c[x])cout<<' '<<i;cout<<'\n';}
signed main(){ios::sync_with_stdio(0);cin>>n;for(int i=1,x;i<=n;b[i][i]=1,++i)while(cin>>x,x)b[i][x]=1;
	for(int i=n,j;i;--i)for(j=n;j;--j)if(!b[i][j])a[i].emplace_back(j),a[j].emplace_back(i);
	for(int i=n;i;--i)if(a[i].size()==0)d[i]=1;
	for(int i=n,j;i;--i)if(!d[i])aa(i,1),ac(i,1),aa(i,0),ac(i,1);aa(p,f);ac(p,f);
	if(ans==0)return cout<<"No solution",0;ab(0);ab(1);
}
```


这个做法仍然可以 hack，如果有很多连通块大小为 $3$ 的连通块，显然所有连通块中两种颜色分别的个数都相同一定不优，这个时候我们可以用随机化在对各个连通块的起点染色时，随机的染成另一种颜色，由于上面的程序在极限数据下跑 $4ms$,我们完全可以让这个程序跑 $200$ 遍，把每次随机最优的方案记下了，记录每个连通块的起点和颜色，遇到更优方案则直接覆盖，由于以上面的程序的正确率能得 $90$ 分，随机的正确率大概率大于一半，所以错误率小于 $2^{-200}$，保守估计小于 $2^{-50}$，只需要改一下记录方案，然后加上一层循环即可，程序不放了
