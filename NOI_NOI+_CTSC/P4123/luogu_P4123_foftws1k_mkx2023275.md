# 最小割树

设求一对点最小割的时间复杂度为 $O(t)$，则最小割树可以用 $O(nt)$ 的时间复杂度求出任意两个点的最小割，相比于枚举点对依次求最小割的 $O(n ^ 2 t)$ 效率更高。

## 算法流程

### 分治

我们假设有一张需要求解的图。

![](https://cdn.luogu.com.cn/upload/image_hosting/2cp0d3a4.png)

我们任意取两个点，并求最小割。

![](https://cdn.luogu.com.cn/upload/image_hosting/pjbvfu9l.png)

其中 $S$ 和 $T$ 表示要求最小割的两个点，红色点和蓝色点表示被割开的两部分，绿色代表割边。

此时我们发现，任意一个红点和一个蓝点的最小割一定不大于 $S$ 到 $T$ 的最小割，原因也很简单，任意一对红蓝点都可以通过上面的方式割开。

但是我们只知道答案上界，求具体值还需要把左面集合和右面集合取两点的情况计算。于是我们分别递归红色和蓝色求解。以红色为例，还是选择两个点，此时一个要求是原来选过的 $S$，另一个我们设为 $F$。求 $S$ 和 $F$ 的最小割，割边用紫色表示，用灰色框表示割开的两个集合。

![](https://cdn.luogu.com.cn/upload/image_hosting/i76pjg8f.png)

此时和之前一样，我们发现，在不同集合内的最小割不超过 $S$ 和 $F$ 的最小割，证明同上。然后再往下递归，右面同理。递归结束后，所有限制所构成的上界就是答案。

### 建树

此时我们突然发现，这些点可以构造一棵带边权的树，使得任意两个点之间的所有边权的最小值正好为这两个点的最小割，构造方法如下：

1. 按上面方法取 $S$ 和 $T$ 并求出最小割。
2. 将 $S$ 和 $T$ 之间连一条边权为最小割的边。
3. 分别递归割开的两个集合，重复以上操作。

然后直接求树上两个点之间的最小边权即可。

## 代码实现

其实这题不需要真正将树建出来，直接用 $ans$ 数组维护就行，具体看代码。

还有一点是 $S$ 和 $T$ 的取值。使用数组维护递归点集，每次取数组的前两项，这样的话求往下递归的两部分时如果从前往后枚举每一项，$S$ 和 $T$ 都会跑到最前面，下一次递归就又能取到了。

把所有最小割的值放到一个数组里，排序去重。

```cpp
#include <iostream>
#include <cstring>
#include <algorithm>

using namespace std;

const int N = 860, M = 8510 * 4, INF = 2e9;

int n, m, S, T, Q;
int h[N], e[M], f[M], ne[M], idx;
int q[N], d[N], cur[N];
int ans[N][N], q3[N], q1[N], q2[N];
int res[N * N];

void add(int a, int b, int c)
{
    e[idx] = b, f[idx] = c, ne[idx] = h[a], h[a] = idx ++ ;
    e[idx] = a, f[idx] = 0, ne[idx] = h[b], h[b] = idx ++ ;
}

bool bfs()
{
    int hh = 0, tt = 0;
    memset(d, -1, sizeof d);
    q[0] = S, d[S] = 1, cur[S] = h[S];
    while (hh <= tt)
    {
        int t = q[hh ++ ];
        for (int i = h[t]; ~i; i = ne[i])
        {
            int ver = e[i];
            if (d[ver] == -1 && f[i])
            {
                d[ver] = d[t] + 1;
                cur[ver] = h[ver];
                if (ver == T)  return true;
                q[ ++ tt] = ver;
            }
        }
    }
    return false;
}

int find(int u, int limit)
{
    if (u == T) return limit;
    int flow = 0;
    for (int i = cur[u]; ~i && flow < limit; i = ne[i])
    {
        cur[u] = i;
        int ver = e[i];
        if (d[ver] == d[u] + 1 && f[i])
        {
            int t = find(ver, min(f[i], limit - flow));
            if (!t) d[ver] = -1;
            f[i] -= t, f[i ^ 1] += t, flow += t;
        }
    }
    return flow;
}

int dinic()
{
	for (int i = 0; i < idx; i += 2)
		f[i] = (f[i] + f[i ^ 1]), f[i ^ 1] = 0;
    int r = 0, flow;
    while (bfs()) while (flow = find(S, INF)) r += flow;
    return r;
}

void solve(int l, int r)
{
	if (l == r) return;
	S = q3[l], T = q3[l + 1];
	int t = dinic(), ss = q3[l], tt = q3[l + 1];
	ans[S][T] = ans[T][S] = t;
	int top1 = 0, top2 = 0;
	for (int i = l; i <= r; i ++ )
		if (d[q3[i]] >= 0) q1[ ++ top1] = q3[i];
		else q2[ ++ top2] = q3[i];
	for (int i = 1; i <= top1; i ++ ) q3[i + l - 1] = q1[i];
	for (int i = 1; i <= top2; i ++ ) q3[top1 + i + l - 1] = q2[i];
	solve(l, l + top1 - 1), solve(l + top1, r);
	for (int i = 1; i <= top1; i ++ )
		for (int j = 1; j <= top2; j ++ )
		{
			int ii = q3[i + l - 1], jj = q3[j + top1 + l - 1];
			ans[ii][jj] = ans[jj][ii] = min(min(ans[ii][ss], ans[tt][jj]), ans[ss][tt]);
		}
}

int main()
{
    scanf("%d%d", &n, &m);
    memset(h, -1, sizeof h);
    memset(ans, 0x3f, sizeof ans);
    while (m -- )
    {
        int a, b, c;
        scanf("%d%d%d", &a, &b, &c);
        add(a, b, c), add(b, a, c);
    }
    for (int i = 1; i <= n; i ++ ) q3[i] = i;
    
    solve(1, n);
    
    int top = 0;
    for (int i = 1; i <= n; i ++ )
    	for (int j = i + 1; j <= n; j ++ )
    		res[ ++ top] = ans[i][j];
    sort(res + 1, res + 1 + top);
    top = unique(res + 1, res + 1 + top) - res - 1;
    
    printf("%d\n", top);
	
    return 0;
}
```
