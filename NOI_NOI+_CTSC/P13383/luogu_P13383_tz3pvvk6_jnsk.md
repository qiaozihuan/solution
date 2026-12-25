# 今天模拟赛 T4 放了这个题

@[MatrixGroup](luogu://user/483824) 说原题为 60s 的时限，时间复杂度是 $O(nm \log^4(nm))$。

但是经过 chen\_zhe 的强化后，时限由 60s 调到了 6s，所以 @[MatrixGroup](luogu://user/483824) 给出了 $O(nm \log(nm))$ 的做法。

@[MatrixGroup](luogu://user/483824) 表示这个算法还可以更优，然后 DeepSeep 给出了 $O(nm)$ 的做法。

虽然在本题中的 $O(nm)$ 做法不如 $O(nm \log(nm))$ 做法，但是在 @[MatrixGroup](luogu://user/483824) 的加强版中 $O(nm)$ 的时间远远小于 $O(nm \log(nm))$ 做法。

---

# $O(nm \log(nm))$ 的做法

## 题意

有 $n$ 行 $m$ 列的城市，城市之外的格点高度为 $0$，而初始第 $i$ 行第 $j$ 列的格点高度为 $a_{i,j}$。对于一个高度数组，定义它不断下雨，可以向外流出的雨都会流出，最终得到的水位高度为 $p_{i,j}$（若没有积水，则 $p_{i,j} = a_{i,j}$；对于城市之外的格点，水位高度定义为 $0$）。每天，假如一个格子的水位高度大于周围四格的最小水位（显然，此时它根本没有积水，否则会流出，因此其水位必然就是其高度），其高度会降低为周围四格的最小水位，但是最多会减少 $w$，更多的就不会减少。减少完之后的高度会在第二天重新计算水位，循环往复。对于每个格点，求出它多少天之后水位变成 $0$。

---

## 简要分析

先考虑给定一个高度数组，如何计算一个点的水位是什么。显然，它一定会积水直到存在一条向外流出的路径。这类似于最短路问题，只不过路径的权值从边的长度之和变成了点权最大值，同样可以使用 Dijkstra 解决：松弛变成

$$
d_v \leftarrow \min(p_v, \max(a_v, p_u))
$$

即可，从边界作为源点。这样就可以 $O(nm \log(nm))$ 地单次求出水位。

显然，一个格点至少需要 $h_{i,j} = \lceil a_{i,j}/w \rceil$ 天才能归零，这是一个下界。对于边界上的点，显然答案直接就是这个界，因为它旁边是网格外部，高度恒为 $0$。接下来考虑怎么求内部的点的答案（记为 $c_{i,j}$）。

对于 $a_{i,j} = 0$ 的点，显然它只要周围任意一个格子水位归零，它的水位就会归零，否则会被周围四格堵着水流不出去。因此它的 $c$ 是周围四个的最小值，记作 $c_v = \min c_u$，其中 $u$ 是所有与 $v$ 相邻的格子。对于初始高度非零的点呢？

---

对于初始高度非零的格子，我们还能给出它 $c$ 的一个下界：只要它周围四个格子水位还没降到零，它第二天的高度也不会降到零。因此它的 $c$ 至少是周围四格 $c$ 的最小值再加 $1$。而实际上，这两个下界放一起就是实际的答案。换言之，我们可以得到

$$
c_u = \max(h_u, \min c_v + 1)
$$

成立。这个结论看着还挺直观的，但是正确性证明要稍微费一些功夫。

---

### 正确性证明

因为已经证明是下界了，只需要证明这是上界即可。换言之，在递推时得到的 $c_u$ 这一时刻，该格高度已然归零。

考虑 $u$ 和其相邻一个格子 $v$，则需要证明 $c_u \le \max(h_u, c_v + 1)$。可以分两种情况考虑。下记 $i$ 天后格子 $u$ 的高度为 $a_u(i)$，水位为 $p_u(i)$。

- 若 $h_u > c_v + 1$。因为每天高度至多下降 $w$，故水位也至多下降 $w$（水位是高度的最短路）。而 $p_v(c_v) = 0$，故 $p_v(c_v - k) \le kw$。而因为 $h_u > c_v + 1$，故 $a_u(0) > (c_v + 1)w$，$a_u(i) > (c_v + 1 - i)w \ge p_v(i) + w$。因此 $a_u(i)$ 在 $c_v$ 天前每天都会减少 $w$，而之后因为邻居有水位 $0$ 故也是每天减少 $w$，故 $c_u = h_u$。

- 若 $h_u \leq c_v + 1$，则 $a_u(0) \leq (c_v + 1)w$。可以归纳证明 $i \leq c_v$ 时 $a_u(i) \leq (c_v + 1 - i)w$。这是因为有 $i \leq c_v$ 时 $p_v(i) \leq (c_v - i)w$，而 $a_u(i + 1)$ 一定不超过 $\max(a_u(i) - w, p_v(i)) \leq (c_v - i)w$，因此归纳成立。

然而这个递推不一定有唯一解！例如 $n = 3, m = 4$，周围一圈数都很大，中间有两个 $0$，它们的 $c$ 是任意小的相等值时都满足这个递推式。究其原因是 $a_u(0) = 0$ 时递推式的循环依赖，考虑改写 $0$ 高度时 $c$ 的递推式。

---

## 转化递推式

考虑一个高度为 $0$ 的连通块。水流在这个连通块上畅通无阻，因此它们的 $c$ 值是相同的，并且只要四周与它们相邻的任意一个格子水位变为 $0$ 则它们的水位也会变成 $0$，故 $c$ 为与它们相邻的所有格子的 $c$ 的最小值。特别的，如果连通块与边界连通，则 $c$ 值为 $0$。

这样一个递推就有唯一解了！具体的，$c$ 值其实是这样更新的最短路的值：若 $a_u = 0$，则 $c_u \leftarrow \min(c_u, c_v)$，否则 $c_u \leftarrow \min(c_u, \max(h_u, c_v + 1))$。这是因为考虑任何一个 $c$，考虑展开它的递推式，如果 $a_u$ 等于 $0$ 则其必然来源于一个 $a_v$ 非零的 $v$，而若 $a_u$ 非零则必然有周围一个严格比 $c$ 它小的 $v$。这样每展开两次 $c$ 必然减小，而因为只有有限个 $c$，因此最终展开递推式一定能对应一条到外界的路径，展开递推式可以得到这个最短路形式。

---

## 最终做法

最终，我们要求出

$$
c_u \leftarrow \min(c_u, \max([a_u/w], c_v + [a_u > 0]))
$$

这样一个形式的最短路。这同样可以使用 Dijkstra 算法，因为一个点松弛别的点的时候松弛的结果一定不小于自己的最短路。以边界结点为源即可，总时间复杂度 $O(nm \log(nm))$。

## 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
long long n,m,w,a[805][805];
long long c[805][805];
long long f[805][805];
long long dx[]={0,1,0,-1,0};
long long dy[]={0,0,-1,0,1};
long long cnt=0;
int T;
struct node{
	long long x,y,w;
	 bool operator<(const node& other) const {
        return w > other.w;
    }
};
void slove()
{
	long long ans=0;
	cin>>n>>m>>w;
	priority_queue<node> q;
	memset(f,0,sizeof(f));
	memset(c,0x3f,sizeof(c));
	for(long long i=1;i<=n;i++)
	{
		for(long long j=1;j<=m;j++)
		{
			cin>>a[i][j];
		}
	}
	for(long long i=1;i<=n;i++)
	{
		c[i][1]=((a[i][1]+w-1)/w);
		c[i][m]=((a[i][m]+w-1)/w);
		q.push({i,1,c[i][1]});
		q.push({i,m,c[i][m]});
	}
	for(long long j=1;j<=m;j++)
	{
		c[1][j]=((a[1][j]+w-1)/w);
		c[n][j]=((a[n][j]+w-1)/w);
		q.push({1,j,c[1][j]});
		q.push({n,j,c[n][j]});
	}
	while(!q.empty())
	{
		auto t=q.top();
		q.pop();
		if(f[t.x][t.y]==1)
		{
			continue; 
		} 
		f[t.x][t.y]=1;
		for(long long i=1;i<=4;i++)
		{
			long long nx=t.x+dx[i];
			long long ny=t.y+dy[i];
			if(nx>1&&nx<n&&ny>1&&ny<m)
			{
				c[nx][ny]=min(c[nx][ny],max(((a[nx][ny]+w-1)/w),c[t.x][t.y]+(a[nx][ny]>0)));
				q.push({nx,ny,c[nx][ny]});
			} 
		}
	}
	for(long long i=1;i<=n;i++)
	{
		for(long long j=1;j<=m;j++)
		{
			ans=max(ans,c[i][j]);
		}
	}
	cout<<"Case #"<<cnt<<": "<<ans<<"\n";
 } 
int main(){
	std::ios::sync_with_stdio(false);
	std::cin.tie(nullptr);
	cin>>T;
	while(T--)
	{
		cnt++;
		slove();
	}
	return 0;
} 
```

---

# $O(nm)$ 的做法

## 关键结论

记

$$
H_u = \begin{cases}
\left\lceil \dfrac{a_u}{w} \right\rceil, & a_u > 0,\\
0, & a_u = 0.
\end{cases}
$$

设 $c_u$ 为格点 $u$ 水位归零所需天数。则 $c_u$ 满足：

$$
c_u = 
\begin{cases}
\min\limits_{v \sim u} c_v, & a_u = 0,\\[6pt]
\min\limits_{v \sim u} \max(H_u,\, c_v + 1), & a_u > 0.
\end{cases}
$$

其中 $v \sim u$ 表示 $v$ 与 $u$ 四连通，外部源点 $c = 0$。

### 正确性直观证明

- **下界**：
  - 非零格每天至多降低 $w$，所以至少需要 $H_u$ 天。
  - 非零格的水位归零，必须等周围至少一个格子的水位先归零，所以至少比周围最小 $c$ 多 1 天。
  - 零格的水流畅通，只要周围有一个格子归零，它同一天就归零，所以 $c_u = \min c_v$。

- **上界**：\
  归纳可证，在 $c_u$ 这一天，格点 $u$ 的高度一定已经归零。证明略（题解末尾可补充，但核心是递推式已经包含了所有限制）。

- **零连通块**：\
  高度为 0 的格点彼此连通时，水流无阻碍，它们的 $c$ 值相同，且等于与它们相邻的所有非零格 $c$ 的最小值。因此可以将零连通块视为一个整体，递推有唯一解。

最终，问题转化为在这个图上求最短路，边权松弛形式为：

- 若 $a_v = 0$：$c_v \leftarrow \min(c_v, c_u)$
- 若 $a_v > 0$：$c_v \leftarrow \min(c_v, \max(H_v, c_u + 1))$

## 算法

直接使用 Dijkstra 可以在 $O(nm \log(nm))$ 内解决，但我们可以做到严格线性 $O(nm)$。

### 核心观察

在 Dijkstra 中，一个格点第一次被已确定的邻居碰到时，它的 $c$ 值就已经确定。\
因为时间 $c$ 是单调递增处理的，第一次碰到的邻居就是 $c$ 最小的邻居。

于是不需要堆，只需要按时间 $t$ 分层 BFS：

- **当前层 $q$**：所有 $c = t$ 的格点。
- **下一层 $q_{next}$**：所有将在 $c = t+1$ 激活的非零格点。
- **等待桶 $wait[H]$**：所有满足 $H_u > t+1$ 的非零格点，它们要等到时间 $H_u$ 才激活。

处理当前层时，对于每个邻居 $v$：

- 若 $a_v = 0$，则 $c_v = c_u = t$，直接加入当前层 $q$（零连通块同层扩散）。
- 若 $a_v > 0$，则 $act = \max(H_v, t+1)$：
  - 若 $act = t+1$，加入 $q_{next}$；
  - 若 $act > t+1$，加入等待桶 $wait[act]$。

时间推进：

- 若 $q_{next}$ 非空，下一时间 $t+1$，合并 $q_{next}$ 和 $wait[t+1]$ 作为新的当前层。
- 否则直接跳到最小的非空等待桶时间。

每个格点最多入队 / 入桶一次，每个格点的四个邻居最多检查一次。\
为了快速找到 $H$ 值对应的桶，我们先把所有非零格点的 $H$ 值收集起来，用基数排序 + 去重，得到升序的桶编号。这样总时间复杂度为 $O(nm)$。

## 复杂度

- 时间：$O(nm)$
- 空间：$O(nm)$

## 代码（C++）

```cpp
#include <bits/stdc++.h>
using namespace std;
int T,cnt;
void slove()
{
	long long n, m,ans=0;
    long long w;
    cin >> n >> m >> w;

    int N = n * m;
    vector<long long> a(N);
    for (int i = 0; i < N; ++i) cin >> a[i];

    // H[u] = ceil(a[u] / w)，a[u]=0 时 H=0
    vector<long long> H(N, 0);
    for (int i = 0; i < N; ++i) {
        if (a[i] > 0) H[i] = (a[i] + w - 1) / w;
    }

    // 收集所有非零格点的 H 值，基数排序 + 去重
    vector<long long> vals;
    vals.reserve(N);
    for (int i = 0; i < N; ++i) {
        if (a[i] > 0) vals.push_back(H[i]);
    }

    // 64 位非负整数基数排序，4 趟 16 位
    {
        int sz = (int)vals.size();
        if (sz > 0) {
            vector<long long> tmp(sz);
            const int BITS = 16;
            const int MASK = (1 << BITS) - 1;
            for (int shift = 0; shift < 64; shift += BITS) {
                vector<int> cnt(1 << BITS, 0);
                for (int i = 0; i < sz; ++i) {
                    cnt[(vals[i] >> shift) & MASK]++;
                }
                int sum = 0;
                for (int i = 0; i < (1 << BITS); ++i) {
                    int t = cnt[i];
                    cnt[i] = sum;
                    sum += t;
                }
                for (int i = 0; i < sz; ++i) {
                    int idx = (vals[i] >> shift) & MASK;
                    tmp[cnt[idx]++] = vals[i];
                }
                vals.swap(tmp);
            }
        }
    }
    vals.erase(unique(vals.begin(), vals.end()), vals.end());
    int K = (int)vals.size();

    // 每个非零格点的 H 值在 vals 中的下标
    vector<int> rk(N, -1);
    for (int i = 0; i < N; ++i) {
        if (a[i] > 0) {
            rk[i] = (int)(lower_bound(vals.begin(), vals.end(), H[i]) - vals.begin());
        }
    }

    vector<long long> c(N, -1);          // 答案
    vector<vector<int>> buckets(K);      // 等待桶：按 H 值下标分桶
    vector<int> q, q_next;               // 当前层 / 下一层

    // 初始化边界：外部水位恒为 0
    for (int i = 0; i < n; ++i) {
        for (int j = 0; j < m; ++j) {
            if (i == 0 || i == n - 1 || j == 0 || j == m - 1) {
                int u = i * m + j;
                if (a[u] == 0) {
                    c[u] = 0;
                    q.push_back(u);
                } else {
                    c[u] = H[u];               // max(H[u], 0+1) = H[u]
                    if (H[u] == 1) {
                        q_next.push_back(u);    // 时间 1 激活
                    } else {
                        buckets[rk[u]].push_back(u); // 等到 H[u] 再激活
                    }
                }
            }
        }
    }

    const int dx[4] = {-1, 1, 0, 0};
    const int dy[4] = {0, 0, -1, 1};

    long long t = 0;
    int p = 0; // 单调扫描 buckets 的指针

    while (true) {
        // 处理当前时间 t 的所有格点
        while (!q.empty()) {
            int u = q.back();
            q.pop_back();
            int i = u / m, j = u % m;

            for (int d = 0; d < 4; ++d) {
                int ni = i + dx[d], nj = j + dy[d];
                if (ni < 0 || ni >= n || nj < 0 || nj >= m) continue;
                int v = ni * m + nj;
                if (c[v] != -1) continue; // 已经确定

                if (a[v] == 0) {
                    // 零格：水流畅通，同层扩散
                    c[v] = t;
                    q.push_back(v);
                } else {
                    // 非零格：至少 H[v]，且比邻居晚 1 天
                    long long act = max(H[v], t + 1);
                    c[v] = act;
                    if (act == t + 1) {
                        q_next.push_back(v);
                    } else {
                        buckets[rk[v]].push_back(v);
                    }
                }
            }
        }

        // 当前层处理完，决定下一个时间
        if (!q_next.empty()) {
            // 时间 +1
            ++t;
            q = move(q_next);
            q_next.clear();

            // 把 H 值恰好等于 t 的等待桶合并进来
            while (p < K && vals[p] < t) ++p;
            if (p < K && vals[p] == t) {
                for (int u : buckets[p]) q.push_back(u);
                buckets[p].clear();
                ++p;
            }
        } else {
            // 直接跳到下一个非空等待桶
            while (p < K && buckets[p].empty()) ++p;
            if (p == K) break;
            t = vals[p];
            for (int u : buckets[p]) q.push_back(u);
            buckets[p].clear();
            ++p;
        }
    }

    // 输出答案
    for (int i = 0; i < n; ++i) {
        for (int j = 0; j < m; ++j) {
            ans=max(ans,c[i*m+j]);
        }
    }
   	cout<<"Case #"<<cnt<<": "<<ans<<"\n";
}
int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
	cin>>T;
	while(T--)
	{
		cnt++;
		slove();
	}
    

    return 0;
}
```

### 代码说明

- 用基数排序将所有非零格点的 $H$ 值离散化到升序桶中，避免二分查找。
- 用 `q` 表示当前时间 $t$ 的格点，`q_next` 表示将在 $t+1$ 激活的格点。
- `buckets` 按 $H$ 值分桶，存储需要等待到 $H$ 才激活的非零格点。
- 指针 `p` 单调扫描桶，保证线性。
- 每个格点只被处理一次，总时间 $O(nm)$。

---

:::info[声明]
本题解的 $O(nm)$ 的做法部分为 deepseek 生成。

$O(nm \log(nm))$ 的做法部分为人类完成。
:::
