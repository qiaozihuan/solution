首先我们考虑没有先后顺序的要求，那么设按 $b$ 的顺序来做题，则期望得分为：$\sum_{i = 1}^{n} a_{b_{i}}\prod_{j = 1}^{i} p_{b_{i}}$，用邻项扰乱法，$b_{i}$ 题在 $b_{i + 1}$ 题前做当且仅当：
$$a_{b_{1}} \times p_{b_{1}} + \dots + a_{b_{i}} \times \prod_{j = 1}^{i} p_{b_{j}} + a_{b_{i + 1}} \times \prod_{j = 1}^{i + 1} p_{b_{j}} + \dots + a_{b_{n}} \times \prod_{j = 1}^{n} p_{b_{j}}$$
$$>$$
$$a_{b_{1}} \times p_{b_{1}} + \dots + a_{b_{i+1}} \times \prod_{j = 1}^{i-1} p_{b_{j}} \times p_{b_{i + 1}} + a_{b_{i}} \times \prod_{j = 1}^{i + 1} p_{b_{j}} + \dots + a_{b_{n}} \times \prod_{j = 1}^{n} p_{b_{j}}$$

由于无论是 $b_{i},b_{i+1}$ 还是 $b_{i+1},b_{i}$，$p_{b_{i}} \times p_{b_{i + 1}}$ 都是一定的，所以这两个式子的前 $i - 1$ 项和 $i + 1$ 后面的项都相同，所以只需比较 
$$a_{b_{i}} \times \prod_{j = 1}^{i} p_{b_{j}} + a_{b_{i + 1}} \times \prod_{j = 1}^{i + 1} p_{b_{j}}$$
与
$$a_{b_{i+1}} \times \prod_{j = 1}^{i-1} p_{b_{j}} \times p_{b_{i + 1}} + a_{b_{i}} \times \prod_{j = 1}^{i + 1} p_{b_{j}}$$
的大小即可。  
两边同除 $\prod_{j = 1}^{i - 1} p_{b_{j}}$，有：
$$a_{b_{i}} \times p_{b_{i}} + a_{b_{i + 1}} \times p_{b_{i}} \times p_{b_{i + 1}} > a_{b_{i + 1}} \times p_{b_{i + 1}} + a_{b_{i}} \times p_{b_{i}} \times p_{b_{i + 1}} $$
设 $V_{x} = a_{x} \times p_{x}$，将式子改为：
$$V_{b_{i}} + V_{b_{i + 1}} \times p_{b_{i}} > V_{b_{i + 1}} + V_{b_{i}} \times p_{b_{i + 1}} $$
移项有：
$$V_{b_{i}} \times (1 - p_{b_{i + 1}}) > V_{b_{i + 1}} \times (1 - p_{b_{i}})$$
$$\frac{V_{b_{i}}}{1 - p_{b_{i}}} > \frac{V_{b_{i + 1}}}{1 - p_{b_{i + 1}}}$$
所以无先后条件的问题就被我们解决了。  
那对于两个序列 $A$ 和 $B$，设 $V_{A}$ 为 $A$ 内部的最优期望，$V_{B}$ 为 $B$ 内部的最优期望，$P_{A}$ 为 $A$ 内部的概率乘积，$P_{B}$ 为 $B$ 内部的概率乘积，$A$ 应在 $B$ 前面时，也是与上面的判断条件一样。  

我们先建出个树，剩下的套路有个类似的题：AT_agc023_f。  
我们将每个点看成一个连通块，同时用优先队列维护 $\frac{V_{b_{i}}}{1 - p_{b_{i}}}$ 的最大值，每次将堆顶的连通块与这个连通块的最顶层的父亲的连通块合并，顺便更新一下父亲的 $\frac{V_{b_{i}}}{1 - p_{b_{i}}}$ 因为一旦他的父亲被做了那么下一个被做的一定是这个连通块，初始时就是将每个点看成一个连通块插入优先队列里即可。  
$O(n \log n)$。  

## CODE：
```cpp
#include <bits/stdc++.h>
using namespace std;
const long double eps = 1e-14;
struct node{
	int val; //权值 
	long double p, res; //当前连通块的概率乘积 最优策略下的得分 
}a[200005];
bool vis[100005];
int n;
int fa[100005], rl[100005];

int find(int x){
	if(rl[x] == x) return x;
	return rl[x] = find(rl[x]);
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0); cout.tie(0);
	cin >> n;
	for(int i = 1; i <= n; i++) cin >> a[i].val;
	for(int i = 1; i <= n; i++) {
		cin >> a[i].p;
		a[i].res = a[i].p * a[i].val; //只有一个点 
	}
	for(int i = 2; i <= n; i++) cin >> fa[i];
	for(int i = 1; i <= n; i++) rl[i] = i; //并查集 
	
	priority_queue<pair<long double, int> > q;
	for(int i = 1; i <= n; i++){
		q.push({a[i].res / (1 - a[i].p), i});
	}
	while(!q.empty()){
		int x = q.top().second;
		q.pop();
		if(vis[x]) continue;
		vis[x] = 1;
		
		if(fa[x] == 0) continue;
		a[find(fa[x])].res += a[find(x)].res * a[find(fa[x])].p; //合并，因为在x的连通块时一定会将父亲的题都做完 
		a[find(fa[x])].p *= a[find(x)].p;
		rl[find(x)] = find(fa[x]);
		
		q.push({a[find(fa[x])].res / (1 - a[find(fa[x])].p), find(fa[x])}); //更新 
	}
	cout << fixed << setprecision(15) << a[find(1)].res << endl; //最后会变成一个连通块 
	return 0;
}
```
