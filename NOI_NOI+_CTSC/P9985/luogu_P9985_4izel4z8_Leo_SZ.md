暴力 + 乱搞优化过的。


---


先考虑朴素的 dp 会是怎么样的。

我们先把 $A$ 站的和 $B$ 站的分开来，按时间从小到大排序。

于是设 $f_{i,j,k}$ 表示 $A$ 站走了前 $i$ 辆，$B$ 站走了前 $j$ 辆，最后走的是来自 $A$ 站的，出发时刻为 $k$ 的最小延误时间和。同时设 $g_{i,j,k}$ 表示 $A$ 站走了前 $i$ 辆，$B$ 站走了前 $j$ 辆，最后走的是来自 $B$ 站的，出发时刻为 $k$ 的最小延误时间和。

转移并不复杂：

$$\begin{cases} f_{i, j, k} + \max(0,k-a_{i+1}) \to f_{i+1, j, \max(k,a_{i+1})} \\ f_{i, j, k} + \max(0,k+T-b_{j+1}) \to g_{i, j+1, \max(k+T,b_{j+1})} \\ g_{i, j, k} + \max(0,k-b_{j+1}) \to g_{i, j+1, \max(k,b_{j+1})} \\ g_{i, j, k} + \max(0,k+T-a_{i+1}) \to f_{i+1, j, \max(k+T,a_{i+1})}  \end{cases}$$

初始化：

$$\begin{cases} f_{0, 0, -T} \gets 0 \\ g_{0, 0, -T} \gets 0 \end{cases}$$

然而，直接存的话，$k$ 的那一维是存不下的。可以感觉一下，总的状态数并不多，于是可以尝试用 map。


---


接下来开始优化。

可以观察到，对于固定的 $i$ 和 $j$，$f_{i,j}$ 是具有一定的单调性的。即对于 $f_{i,j,k_1}$ 和 $f_{i,j,k_2}$，如果 $k_1 \lt k_2$，则一定有 $f_{i,j,k_1} \gt f_{i,j,k_2}$，否则 $f_{i,j,k_2}$ 就是无效的。$g_{i,j}$ 同理。

因此，我们每往 map 中加入某个元素的时候，与前后判断一下，动态地维护单调性。

MLE 了？那就滚动数组。

然后就可以通过 $N \leq 2000$ 的所有点。[洛谷提交记录（TLE）](https://www.luogu.com.cn/record/186876257)


---


尝试进一步优化时间。

把 map 换成 vector，只需要在往后转移之前，进行一次排序和单调性的处理，就能跑得飞快。

AC 代码：

```cpp
#include<bits/stdc++.h>
#define Maxn 5003
#define LL long long
using namespace std;
int n,tota,totb;
LL m,a[Maxn],b[Maxn];
vector<pair<LL,LL> > f[2][Maxn],g[2][Maxn],tmp;

void work(vector<pair<LL,LL> > &q){
	if(q.size() <= 1) return;
	sort(q.begin(), q.end());
	tmp.clear();
	
	for(pair<LL,LL> i : q){
		if(tmp.empty() || tmp.back().second > i.second){
			tmp.emplace_back(i);
		}
	}
	q.swap(tmp);
}

int main(){
	scanf("%d%lld",&n,&m);
	char op[5];
	LL x;
	for(int i=1; i<=n; i++){
		scanf("%s%lld",op,&x);
		(op[0] == 'A') ? (a[++tota] = x) : (b[++totb] = x);
	}
	sort(a+1, a+tota+1);
	sort(b+1, b+totb+1);
	
	f[0][0].emplace_back(-m, 0);
	g[0][0].emplace_back(-m, 0);
	int u, v;
	for(int i=0; i<=tota; i++){
		u = (i&1); v = (i&1)^1;
		for(int j=0; j<=totb; j++){
			f[v][j].clear();
			g[v][j].clear();
		}
		for(int j=0; j<=totb; j++){
//			cerr<<"\n"<<i<<" "<<j<<":\n";
			work(f[u][j]);
			for(pair<LL,LL> k : f[u][j]){
//				cerr<<k.first<<" "<<k.second<<"\n";
				if(i < tota){
					if(a[i+1] <= k.first){
						f[v][j].emplace_back(k.first, k.second+k.first-a[i+1]);
					} else {
						f[v][j].emplace_back(a[i+1], k.second);
					}
				}
				if(j < totb){
					if(b[j+1] <= k.first+m){
						g[u][j+1].emplace_back(k.first+m, k.second+k.first+m-b[j+1]);
					} else {
						g[u][j+1].emplace_back(b[j+1], k.second);
					}
				}
			}
//			cerr<<"--\n";
			work(g[u][j]);
			for(pair<LL,LL> k : g[u][j]){
//				cerr<<k.first<<" "<<k.second<<"\n";
				if(j < totb){
					if(b[j+1] <= k.first){
						g[u][j+1].emplace_back(k.first, k.second+k.first-b[j+1]);
					} else {
						g[u][j+1].emplace_back(b[j+1], k.second);
					}
				}
				if(i < tota){
					if(a[i+1] <= k.first+m){
						f[v][j].emplace_back(k.first+m, k.second+k.first+m-a[i+1]);
					} else {
						f[v][j].emplace_back(a[i+1], k.second);
					}
				}
			}
		}
	}
	u = tota&1; v = totb;
	if(f[u][v].empty()){
		printf("%lld\n", g[u][v].back().second); return 0;
	}
	if(g[u][v].empty()){
		printf("%lld\n", f[u][v].back().second); return 0;
	}
	printf("%lld\n", min(f[u][v].back().second, g[u][v].back().second));
	return 0;
}
```

洛谷单点最大 879ms，USACO 单点最大 1177ms。
