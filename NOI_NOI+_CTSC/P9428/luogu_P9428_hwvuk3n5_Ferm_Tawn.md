设 $\mathrm{ans}[u]$ 表示从节点 $u$ 出发到根节点的期望时间，并维护两个状态：$\mathrm{f}[u]$ 表示尝试祖先跳板产生的期望贡献，$\mathrm{q}[u]$ 表示所有祖先跳板都失败的概率。

如果所有跳板都失败，就只能一步步走到根，花费 $\mathrm{dep}[u]$。所以

$$
ans[u]=f[u]+q[u]\cdot dep[u]
$$

考虑从父亲 $u$ 转移到儿子 $v$。

如果 $u$ 不是跳板，那么能尝试的跳板没有变化，直接继承：

$$
f[v]=f[u],\qquad q[v]=q[u]
$$

如果 $u$ 是跳板，就要先尝试它。成功的概率是 $1-p$，成功后花费 `1` 的时间到达 $u$，再继续走，因此贡献为

$$
(1-p)(ans[u]+1)
$$

如果失败，概率为 $p$，就继续尝试原来的祖先跳板。此时原来的跳板整体向后推了一次，需要额外花费 `1`；但如果原来的跳板全部失败，就不应该把这额外的时间算进 $\mathrm{f}$，因为这部分已经由 $\mathrm{q}[v] \times \mathrm{dep}[v]$ 统一计算。因此

$$
f[v]=(1-p)(ans[u]+1)+p(f[u]+1-q[u])
$$

而所有跳板全部失败的概率，还要乘上这次失败的概率：

$$
q[v]=pq[u]
$$

最后 $\mathrm{DFS}$ 计算每个节点的答案，累加后除以 $n$ 即可，时间复杂度为线性。

```cpp
#include<bits/stdc++.h>
using namespace std;
int n , m;
int vis[1000005] , dep[1000005];
double p , sum;
double ans[1000005] , f[1000005] , q[1000005];
vector<int> vec[1000005];
void dfs(int x , int fa){
	for(int i : vec[x]){
		if(i == fa) continue;
		dep[i] = dep[x] + 1;
		if(vis[x]){
			f[i] = (1 - p) * (ans[x] + 1) + p * (f[x] + 1 - q[x]);
			q[i] = p * q[x];
		}
		else{
			f[i] = f[x] , q[i] = q[x];
		}
		ans[i] = f[i] + q[i] * dep[i];
		sum += ans[i];
		dfs(i , x);
	}
}
int main(){
	ios::sync_with_stdio(false);
	cin.tie(0) , cout.tie(0);
	cin >> n >> m >> p;
	for(int i = 1 ; i < n ; i++){
		int u , v; cin >> u >> v;
		vec[u].push_back(v);
		vec[v].push_back(u);
	}
	for(int i = 1 ; i <= m ; i++){
		int x; cin >> x;
		vis[x] = 1;
	}
	q[1] = 1;
	dfs(1 , 0);
	cout << fixed << setprecision(2) << sum / n;
	return 0;
}
```
