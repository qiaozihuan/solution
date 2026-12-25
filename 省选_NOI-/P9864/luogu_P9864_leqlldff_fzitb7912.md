## 分析

先考虑 $k =1$ 的答案。那么就是 $2(n-1) - \max\limits_{i=1}^{n}\operatorname{dis}(p,i)$。其中 $p$ 是那个关键点。

因为每天只能移动一个人，所以将树分成 $k$ 个连通块（每个连通块恰好有一个关键点）后，最小代价应该是 $\sum\limits_{i=1}^{k}2(|T_i|-1)-f(i)$，其中 $f(i)$ 为第 $i$ 个连通块中每个点和这个连通块里关键点距离的最大值。有：
$$
\sum\limits_{i=1}^{k}2(|T_i|-1)-f(i)\\
= 2(n - k)-\sum\limits_{i=1}^{k}f(i)
$$
那么原问题可以转化为，给每个关键点分配一条以它为起点的链，使得这些链不交且长度和最大。

考虑直接去 DP。定义状态函数 $f_{u,0/1/2}$ 表示 $u$ 为根的子树，当前 $(u,fa_u)$ 的边不被某条链覆盖；被子树内某个关键点的链覆盖；可能在之后和某个关键点的链匹配而形成一条由子树内延伸上来且不经过关键点的链时最大长度和。

1. $u$ 不是关键点。
   1. $f_{u,0}$。
      1. 可能是直接合并上来。$f_{u,0} = \max(\sum\limits_{v\in son_u}^{}f_{v,0},\max\limits_{v\in son_u}^{}(f_{v,1} +\sum\limits_{w\in son_u\land w\ne v}^{}f_{v,0}))$。
      2. 可能是某个关键点覆盖到 $u$ 再往下。$f_{u,0} = \max\limits_{x,y \in son_u \land x\ne y}^{}(f_{x,1}+f_{y,2} + \sum\limits_{z\in son_u \land z\ne x\land z\ne y}^{}f_{z,0})$。
   2. $f_{u,1}=\max\limits_{v\in son_u}^{}(f_{v,1} +\sum\limits_{w\in son_u\land w\ne v}^{}f_{v,0})+1$。
   3. $f_{u,2} =\max(\sum\limits_{v\in son_u}^{}f_{v,0},\max\limits_{v\in son_u}^{}(f_{v,2} +\sum\limits_{w\in son_u\land w\ne v}^{}f_{v,0}))+1$。
2. $u$ 是关键点。
   1. $f_{u,0} = \max(\sum\limits_{v\in son_u}^{}f_{v,0} ,\max\limits_{v\in son_u}^{}(f_{v,2}+\sum\limits_{w\in son_u\land v\ne w}^{}f_{w,0}))$。
   2. $f_{u,1} = (\sum\limits_{v\in son_u}^{}f_{v,0}) + 1$。
   3. $f_{u,2} = -\infin$。

如果以 $1$ 为根，答案就是 $2(n-k)-f_{1,0}$。时间复杂度 $O(n)$。

## 代码

```cpp
const int N = 5e5 + 10, inf = 1e9 + 7;
int n, k;
vector<int> e[N];
int f[N][3];
bool flg[N];

il void dfs(int u, int fa){
	U(i, 0, 2) f[u][i] = -inf; f[u][0] = 0;
	for(auto v: e[u]) if(v != fa) dfs(v, u);
	if(!flg[u]){
		// f[u][0]
		int mx = 0, sum = 0;
		for(auto v: e[u]) if(v != fa){
			sum += f[v][0];
			mx = max(mx, f[v][1] - f[v][0]);
		}
		f[u][0] = max(f[u][0], mx + sum);
		pii a1 = {-inf, 0}, a2 = {-inf, 0};
		pii b1 = {-inf, 0}, b2 = {-inf, 0};
		for(auto v: e[u]) if(v != fa){
			int val;
			val = f[v][1] - f[v][0];
			if(val >= a1.x){
				a2 = a1;
				a1 = {val, v};
			}
			else if(val >= a2.x) a2 = {val, v};
			val = f[v][2] - f[v][0];
			if(val >= b1.x){
				b2 = b1;
				b1 = {val, v};
			}
			else if(val >= b2.x) b2 = {val, v};			
		}
		if(a1.y != b1.y) f[u][0] = max(f[u][0], a1.x + b1.x + sum);
		else f[u][0] = max(f[u][0], a1.x + b2.x + sum);
		if(a2.y != b1.y) f[u][0] = max(f[u][0], a2.x + b1.x + sum);
		else f[u][0] = max(f[u][0], a2.x + b2.x + sum);
		// f[u][1]
		mx = -inf, sum = 0;
		for(auto v: e[u]) if(v != fa){
			sum += f[v][0];
			mx = max(mx, f[v][1] - f[v][0]);
		}
		f[u][1] = max(f[u][1], mx + sum + 1);		
		// f[u][2]
		f[u][2] = max(f[u][2], sum + 1);
		mx = -inf, sum = 0;
		for(auto v: e[u]) if(v != fa){
			sum += f[v][0];
			mx = max(mx, f[v][2] - f[v][0]);
		}
		f[u][2] = max(f[u][2], mx + sum + 1);
	}
	else{
		int mx, sum;
		// f[u][0]
		mx = -inf, sum = 0;
		for(auto v: e[u]) if(v != fa){
			sum += f[v][0];
			mx = max(mx, f[v][2] - f[v][0]);
		}
		f[u][0] = max({f[u][0], sum, mx + sum});
		// f[u][1]
		f[u][1] = max(f[u][1], sum + 1);
	}
	return ;
}

il void solve(){
	n = rd, k = rd;
	U(i, 1, k) flg[rd] = 1;
	UU(i, 1, n){
		int u = rd, v = rd;
		e[u].push_back(v),
		e[v].push_back(u);
	}
	dfs(1, 0);
	cout << 2 * (n - k) - f[1][0] << "\n";
	return ;
}
```
