宵宫，对不起。

$100+16+0+12$，反复确认，没看错。

本来这篇题解应该是欢乐的基调，但是刚刚利用特性查到了分，挂惨了。

我真的不想说什么了，打了一个和自己付出完全不成正比的成绩。

## 题意
家妻给了你一棵 $n$ 个节点，$n-1$ 条边的树，要求对于每一个节点，查询：

- 记当前节点为 $u$，你需要输出以 $u$ 为根节点的最大联通块权值。

$n \le 2 \times 10^5$。
## 题解
注意到直接 DP 和我的 OI 生涯一样没有前途，考虑贪心。

对于一个根节点，选择的连通块一定能让贡献增加。考虑维护每一个子节点的贡献。

考虑怎么处理平均值，只配绿钩的我不会 0-1 分数规划。注意到我 CSP-S 2025 考场上只会了 T1，那道题目就是用了排序的方法处理了不好处理的东西。

所以我们根据平均值对于每个连通块排序，容易发现只有平均值最大的两个连通块在一起产生的贡献最大，所以我们只需要维护这一个信息即可。

具体地，我们用一个堆维护 $sm,sz$ 两个信息，其中 $sm$ 表示权值总和，$sz$ 表示点的数量。堆内按照平均值排序，每次取出一个贡献最大的块，然后统计当前块的答案，接下来把当前块的根节点的父亲节点加入这个块以方便下一次计算贡献。

使用并查集维护连通块容易做到 $O(n \log n)$，这辈子只配 A 这种复杂度简单的题。
## AC Code
```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
const int maxn = 2e5+100;
bool vis[maxn+100];
int n,p[maxn+100];
vector<int> G[maxn+100];
int fa[maxn+100],sz[maxn+100],sm[maxn+100];
double ans[maxn+100];
struct node{
	int id,sz,val;
	friend bool operator < (const node A,const node B){
		return A.val * B.sz < B.val * A.sz;
	}
};
priority_queue<node> q;
int findfa(int x){
	if(fa[x] == x) return x;
	return fa[x] = findfa(fa[x]);
}
signed main(){
	ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
	cin >> n;
	p[1] = 0;
	for(int i = 2;i <= n;i++){
		cin >> p[i];
		G[i].push_back(p[i]);
		G[p[i]].push_back(i);
	}
	for(int i = 1;i <= n;i++){
		cin >> sm[i];
		fa[i] = i,sz[i] = 1;
		q.push((node){i,1,sm[i]});
	}
	while(!q.empty()){
		node u = q.top(); q.pop();
		int x = u.id;
		if(fa[x] != x) continue;
		ans[x] = (1.00 * sm[x]) / (1.00 * sz[x]);
		int fat = findfa(p[x]);
		fa[x] = fat;
		if(fat != 0){
			sm[fat] += sm[x];
			sz[fat] += sz[x];
			q.push((node){fat,sz[fat],sm[fat]});
		}
		//cout << x << " " << sm[x] << '\n';
	}
	cout << fixed << setprecision(20);
	for(int i = 1;i <= n;i++){
		cout << ans[i] << '\n';
	}
	return 0;
}
```
## 后记
负面情绪输出，不喜退出。

不管是场上的四小时还是场下的四年，付出和收获完全没有成正比。

场上 T2 写一个 Kruskal 板子能有 30 不知道为什么暴力挂了的我只有 16。

T3 暴力挂了。

不想说话了。想哭。

我的 OI 生涯没有高光，即使像宵宫的烟花那样的一刹那都没有。

我曾经自以为我赢了，但是我一次都没有真正赢过。

期中考还有一周不到，NOIP 还有三周。

我还能赢吗？

来自另一个世界的忏悔录。
