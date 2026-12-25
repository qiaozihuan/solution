挺好的题目，考察到了贪心、数据结构、图论等多个方面，非常立体。

首先考虑转化题目的意思。由于最终只有一个终点 $t$，每个人直接去终点 $t$ 肯定是最划算的。如果有两个人的路径冲突了，可以任选一个在原地等待即可。可以这么想，就是既然现在走的已经是最优的路线，所以绕路肯定不会走到堵你的人前面；而如果你和他持平，那么到 $t$ 过后你还是需要等，所以没有必要。

考虑最后的答案怎么计算。还是和刚才一样，由于到终点的时候是最大的瓶颈，所以我们干脆建反图考虑，贪心地，肯定是让路远的先出发，而从大到小排序，你的 $dis$ 是第 $rnk$ 大的，那么你就需要等待 $rnk$ 的时间和 $dis$ 的路上时间，一共 $rnk+dis$ 才可以到达，所有的 $rnk+dis$ 的最大值就是答案。

可是这一题还需要动态修改，于是我们还需要考虑怎样维护这个数据结构。发现路径 $dis$ 最大也就是 $n$，所以可以建立一棵权值线段树，我们 $sum$ 维护子树里面的人的数量，$mx$ 维护对于子树内，$dis+rnk$ 的最大值。注意这个是对于子树内的 $rnk$。然后合并的时候，我们发现左子树的 $rnk$ 统一要加上右子树的 $sum$，如果左子树是 $x$，右子树是 $y$，就是这样：

$$
mx_u=\max(mx_y,sum_y+mx_x)
$$

$$
sum_u=sum_x+sum_y
$$

其他的就是单点修改就好，没有什么好讲的，建树和查询都不用写，还是比较好完成的。

下面是参考代码：

```cpp
#include <bits/stdc++.h>
using namespace std;

const int maxn = 1e6+10;
vector<int> g[maxn];
vector<int> ng[maxn];
void addedge(int x,int y,bool dou=false){
	g[x].push_back(y);
	if(dou)g[y].push_back(x);

	ng[y].push_back(x);
	if(dou) ng[x].push_back(y);
}

int dis[maxn];
void bfs(int z){
	queue<int> q;
	dis[z]=1;
	q.push(z);
	while(q.size()){
		int u=q.front();
		q.pop();

		for(auto v:ng[u]){
			if(dis[v]) continue;
			dis[v]=dis[u]+1;
			q.push(v);
		}
	}
	return ;
}

int mx[maxn<<2],sum[maxn<<2];
void pushup(int u){
	sum[u]=sum[u<<1]+sum[u<<1|1];
	mx[u] = max(mx[u<<1|1] , sum[u<<1|1]+mx[u<<1]);
}
void update(int u,int l,int r,int p,int val){
	if(l==r){
		sum[u]+=val;
		mx[u]=sum[u]?l+sum[u]-1:0;
		return ;
	}
	int mid=l+((r-l)>>1);
	if(p<=mid) update(u<<1,l,mid,p,val);
	else update(u<<1|1,mid+1,r,p,val);
	pushup(u);
}

bool vis[maxn];


int main(){
	ios::sync_with_stdio(0);
	cin.tie(0);

	//freopen("_.in","r",stdin);

	int n,m,k,t;
	cin>>n>>m>>k>>t;
	for(int i=1;i<=m;i++){
		int x,y;
		cin>>x>>y;
		addedge(x,y);
	}
	
	bfs(t);


	for(int i=1;i<=k;i++){
		int x;
		cin>>x;
		vis[x]^=1;
		update(1,1,n,dis[x],vis[x]?1:-1);
		cout<<mx[1]<<"\n";
	}
	return 0;
}
```

本文使用 ChatGPT 辅助检查错别字并规范 Markdown、LaTeX 排版。
