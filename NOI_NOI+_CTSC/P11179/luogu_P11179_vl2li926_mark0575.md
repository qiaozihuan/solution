### 前言
感谢 [Chinese_zjc_](https://www.luogu.com.cn/user/118239) 大神的思路。

### 思路
既然已经有题解讲了 $\mathcal{O}(n^3)$ 的做法，那我就讲一下 $\mathcal{O}(n^2)$ 的做法吧。

其他部分基本上与 $\mathcal{O}(n^3)$ 的做法相同。令 $d_i$ 表示点 $i$ 在树中的深度，$dp_{u,i}$ 表示以 $u$ 点为根的子树都被检查过一遍，并且从点 $u$ 往上到深度 $i$ 的这一条链也都被检查过的最小费用。

我们从下往上开始转移。假如说一个字符串可以在树上被检查到，那一定是从下往上的一条链。我们把这条路径深度最小的点看成链首，深度最大的先看成链尾。要使以 $u$ 为根的子树都被覆盖一遍，说明 $u$ 到它子节点之间的边一定会被它的子节点上的链覆盖的，花费即为 $\sum_{v\in son_u} dp_{v,d_u}$。如果 $1\le i<d_u$，那么一定有 $dp_{v,d_u} \le dp_{v,i}$，因此这个花费一定是把 $u$ 覆盖到的方案中最小的，记为 $sum$。

接下来枚举 $i$ 表示点 $u$ 往上到深度 $i$ 的这一条链都被覆盖过。那么显然，这条链的链尾可能是在 $u$ 的子树中。枚举 $u$ 的子节点，那么包含这条链的答案一定在 $u$ 的某个子节点中被计算过了，但是因为我们之前已经算过该子节点到 $u$ 的贡献了，所以要减去原来的，转移即为 $dp_{u,i}=\min(sum-dp_{v\in son_u,d_u}+dp_{v\in son_u,i})$。

如果说链首为 $i$ 的这条链它的链尾为 $u$ 怎么办？显然，我们需要找到是否有符合的字符串。因为在 $i$ 往上枚举的过程中，我们可以得到经过的字符组成的字符串，可以通过把 $st_i$ 的反串在 trie 树上建出来，在 $i$ 往上跳的过程中判断有没有符合的串就行了。只需要考虑最长的那条边即可因为加多了也只与最长的有关。设 $p$ 为经过的字符串的最小花费，那么转移即为 $dp_{u,i}=\min(sum+p)$。

假设 $1\le i\le j\le d_u$，那么显然 $dp_{u,i}$ 是包含 $dp_{u,j}$ 的，我们也要用 $dp_{u,i}$ 的答案去更新 $dp_{u,j}$，复杂度是 $\mathcal{O}(n^2)$ 的。


输出方案可以直接从终点状态倒推回来。类似上面的过程，假设 $dep$ 表示当前答案处理到的 $dp$ 数组的第二维，那么如果有 $dp_{u,dep}=sum-dp_{v\in son_u,d_u}+dp_{v\in son_u,dep}$，那么就继续遍历 $get(v,dep)$，$u$ 除了 $v$ 这个节点的其他子节点都遍历 $get(k ,d_u)$，另一种情况也同样道理，具体实现可以看代码。

### code
```cpp
#include<bits/stdc++.h>
using namespace std;

#define int long long
#define REP(i,l,r) for(int i=l;i<=r;i++)
#define DEP(i,r,l) for(int i=r;i>=l;i--)
#define MAX(a, b) (a) = max((a), (b))
#define MIN(a, b) (a) = min((a), (b))
#define pii pair<int, int>
#define fi first
#define se second
#define pb push_back

void read(){}
template<typename T1,typename ...T2>inline void read(T1 &x,T2 &...oth)
{
    x=0;
    int f=0,ch=getchar();
    while(ch<'0'||ch>'9')
    {
        if(ch=='-')
        {
            f=1;
        }
        ch=getchar();
    }
    while('0'<=ch&&ch<='9')
    {
        x=(x<<3)+(x<<1)+(ch^48);
        ch=getchar();
    }
    if(f)
    {
        x=-x;
    }
    read(oth...);
}

namespace YZLK{
    const int N = 5e3 + 10;
    const int M = 1e6 + 10;
    const int inf = 1e16;
    int n, m;
    int fa[N];
	char c[N];
	vector<int> ve[N];
	int dep[N];
	int w[M];
	string s[M];
	int rt, idx;
	int v[M], to[M][30];
	int dp[N][N];
    struct nd{
        int x, y, z;
    };
    vector<nd> ans;

	void insert(string t, int id) {
		int u = rt;
        if (!u) u = rt = ++idx;
		REP(i, 0, t.size() - 1) {
			if (!to[u][t[i] - 'a'])	to[u][t[i] - 'a'] = ++idx;
			u = to[u][t[i] - 'a'];
		}
		if (!v[u] or w[v[u]] > w[id])	v[u] = id;
		return;
	}
	void dfs(int u) {//求答案
		int sum = 0;
		for(auto v:ve[u]) {
			dfs(v);
			sum += dp[v][dep[u]];
		}
		fill(dp[u], dp[u] + 1 + dep[u], inf);
		for(int i = dep[u], j = u, t = rt;i >= 0;i--, t = to[t][c[j] - 'a'], j = fa[j]) {
			int tp = w[v[t]];
			if (tp)	dp[u][i] = min(dp[u][i], sum + tp);
			for(auto v:ve[u]) {
				dp[u][i] = min(dp[u][i], sum - dp[v][dep[u]] + dp[v][i]);
			}
		}
		REP(j, 1, dep[u])	dp[u][j] = min(dp[u][j], dp[u][j - 1]);
	}
    void get(int u, int d) {//还原答案
        int sum = 0;
		for(auto v:ve[u]) {
			sum += dp[v][dep[u]];
		}
        for(auto v:ve[u]) {
            if (dp[u][d] == sum - dp[v][dep[u]] + dp[v][d]) {
                get(v, d);
                for(auto it:ve[u]) {
                    if (it != v)    get(it, dep[u]);
                }
                return;
            }
        }
        int x = u, y = rt;
        while(dep[x] > d) {
            y = to[y][c[x] - 'a'];
            x = fa[x];
        }
        while(1) {
            if (dp[u][d] == w[v[y]] + sum) {
                ans.pb({x, u, v[y]});
                for(auto it:ve[u])  get(it, dep[u]);
                return;
            }
            if (dep[x]) {
                y = to[y][c[x] - 'a'];
                x = fa[x];
            }
            else    break;
        }
    }
    void main() {
        read(n, m);
        REP(i, 2, n) {
			cin >> fa[i] >> c[i];
			ve[fa[i]].pb(i);
			dep[i] = dep[fa[i]] + 1;
		}
		REP(i, 1, m) {
			cin >> w[i] >> s[i];
			reverse(s[i].begin(), s[i].end());
            // insert(s[i].begin(), s[i].end(), i, rt);
			insert(s[i], i);
		}
		dfs(1);
        if (dp[1][0] >= inf)    return puts("-1"), void();
        cout << dp[1][0] << "\n";
        get(1, 0);
        cout << ans.size() << "\n";
        for(auto it:ans) {
            cout << it.x << " " << it.y << " " << it.z << "\n";
        }
        return ;
    }
}

signed main()
{
    //freopen("jzyydz.in","r",stdin);
    //freopen("jzyydz.out","w",stdout);
    int T=1;
    // read(T);
    while(T--)
    {
        YZLK::main();
    }

    //fclose(stdin);
    //fclose(stdout);
    return 0;
}

```
