# 简单题

先正反图最短路求出每个点到总部和总部到每个点的距离。

假设分部 $i$ 在一个处理同一个子任务的团队 $s$ 里，设总部为 $r$。

则代价为 $cost = \sum^{s}_{i=1}[dist(i,r) \times (s_{size} - 1) + \sum^s_{j=1}dist(r,j) - dist(r,i)]$。

打个草稿就可以看出, 从 $i$ 出发了多少次,也就会从其他地方回来多少次。

所以可以化简得 $cost = (s_{size}-1 )\times \sum^s_{i=1}dist(i,r)+dist(r,i)$。

根据贪心思想,越小的越好, 排序一下就能直接打 dp 了。

设 $f_{i,j}$ 为将前 $i$ 个分成 $j$ 团的最小代价。

得出 $f_{i,j} = min^{i - 1}_{k=0} \{f_{k,j-1} + (i - k - 1) \times \sum^i_{p=k}[dist(p,r)+dist(r,p)]\}$。

对于后面那个求和打个前缀和就能 O(1) 处理。

再打个区间 dp 就能拿到 70 分的好成绩。

### 对于优化

[四边形不等式优化 - OI Wiki (oi-wiki.com)](http://oi-wiki.com/dp/opt/quadrangle/)

发现方程本质符合：

$f_i = min^i_{j=1}f_{j-1} + w(j,i)$

设函数 $w(i,j)$ 为  $(i - j - 1) \times \sum^i_{p=j}[dist(p,r)+dist(r,p)]$。

且对于任意 $i\le j\le k \le p$：

有 $w(i,k)+w(j,p) \le w(i,p) + w(j,k)$。

符合四边形不等式。

套板子优化即可。

还有，卡空间，记得打滚动数组。


```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N = 1e6+10;
const int INF = 0x3f3f3f3f;

struct edge{
	int to , val, nxt;
}e1[N<<1],e2[N<<1];

int t, n, b,s,m,edges1,edges2,dis1[N],dis2[N],book[N],last1[N],last2[N],f[N][2],sum[N],opt[N][2];
priority_queue<pair<int,int>> q;

void build1(int x,int y,int z){
	e1[++edges1] = {y,z,last1[x]};
	last1[x] = edges1;
}

void build2(int x,int y,int z){
	e2[++edges2] = {y,z,last2[x]};
	last2[x] = edges2;
}

void dijkstra1(int x){
	memset(dis1,INF,sizeof(dis1));
	memset(book,0,sizeof(book));
	dis1[x] = 0;
	q.push({0,x});
	
	while(q.size()){
		int top = q.top().second;
		q.pop();
		if(book[top]) continue;
		book[top] = 1;
		for(int i = last1[top]; i; i = e1[i].nxt){
			int t = e1[i].to;
			if(dis1[t] > dis1[top] + e1[i].val){
				dis1[t] = dis1[top] + e1[i].val;
				q.push({-dis1[t],t});
			}
		}
	}
}

void dijkstra2(int x){
	memset(dis2,INF,sizeof(dis2));
	memset(book,0,sizeof(book));
	dis2[x] = 0;
	q.push({0,x});
	
	while(q.size()){
		int top = q.top().second;
		q.pop();
		if(book[top]) continue;
		book[top] = 1;
		for(int i = last2[top]; i; i = e2[i].nxt){
			int t = e2[i].to;
			if(dis2[t] > dis2[top] + e2[i].val){
				dis2[t] = dis2[top] + e2[i].val;
				q.push({-dis2[t],t});
			}
		}
	}
}

signed main(){
	freopen("assignment.in","r",stdin);
	freopen("assignment.out","w",stdout);
	scanf("%lld%lld%lld%lld",&n,&b,&s,&m);
	for(int i = 1; i <= m; i++){
		int x , y, z;
		scanf("%lld%lld%lld",&x,&y,&z);
		build1(x,y,z);
		build2(y,x,z);
	}
	dijkstra1(b+1);
	dijkstra2(b+1);
	for(int i = 1; i <= b; i++) dis1[i] += dis2[i];
	sort(dis1+1,dis1+b+1);
	for(int i = 1; i <= b; i++) sum[i] = sum[i-1] + dis1[i];
	memset(f,INF,sizeof(f));
	f[0][0] = 0;
	int flag = 0;
	for(int j = 1; j <= s; j++){
		opt[b+1][j&1] = b;
		for(int i = b; i >= 1; i--){
			for(int k = (!flag ? 0 : opt[i][(j-1)&1]); k <= opt[i+1][j&1] && k < i; k++){
				int val = f[k][(j-1)&1] + (i - k - 1) * (sum[i] - sum[k]);
				if(f[i][j&1] > val){
					f[i][j&1] = val;
					opt[i][j&1] = k; 
				}	
			}
		}
		flag = 1;
	}
	printf("%lld\n",f[b][s&1]);
	return 0;
}
```
