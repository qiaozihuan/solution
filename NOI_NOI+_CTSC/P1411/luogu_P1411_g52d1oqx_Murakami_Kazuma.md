# P1411 树  题解

题意：选择任意数量的边切割，使得剩余联通块的节点数的乘积最大。
\
这个题乍一看是挺简单的，但其实动态规划的转移会比较难以理解一点。我们从部分分打起，一步一步推至正解。

---

**算法一：对于 $5\%$ 的数据，保证 $n < 5$。**
\
对于这么小的数据范围，我们可以直接对要切割和不切割的边进行 dfs，然后就可以拿到这一部分分。期望得分 10pts。
\
代码虽然有实现难度，但因为思路简单，直接展示代码。

::::info[代码如下]
```cpp line-numbers
/*
定义：
    连接叶子的边为不可切割边。
    因为切除叶子只能 *1，而且还减少了上方连通块的大小，所以此时切割一定不如不切。

*/

#include<bits/stdc++.h>
using namespace std;

typedef long long ll;
typedef pair<ll, ll> pll;

ll n;
vector<ll> adj[705];            //               邻接表
vector<ll> siz(705);            // siz[i]        表示以i为根的子树大小
vector<ll> block(705);          // block[i]      表示i在的连通块大小
vector<ll> father(705);         // father[i]     表示i的父节点
vector<pll> edge;               // edge[i]       表示一条非不可切割边
ll product, ans;                // product       表示当前乘积       

inline void sizdfs(ll u, ll fa) {
    siz[u] = 1;
    father[u] = fa;
    for(auto v : adj[u]) {
        if(v == fa) continue;
        sizdfs(v, u);
        siz[u] += siz[v];
    }
}

inline void edgedfs(ll u, ll fa) {
    for(auto v : adj[u]) {
        if(v == fa) continue;
        if(siz[v] != 1) edge.push_back({u, v});
        edgedfs(v, u);
    }
}

void dfs(ll i) {        // i表示已经dfs到了第i条边
    if(i == edge.size()) return;

    ll u = edge[i].first, v = edge[i].second;
    ll fa = u;
    while(father[u] != 0) u = father[u];
    if(block[u] - siz[v] > 1) {
        /* 
            其实条件应该是 block[u] - siz[v] > 0，但是为什么是 > 1 呢？
            因为我可能通过其他边的切割，导致原来不是叶子节点的 v 变成了叶子节点，此时不满足条件，所以需要  > 1。
        */

        product /= block[u];
        father[v] = 0;
        block[u] -= siz[v];
        block[v] = siz[v];
        product *= (block[v] * block[u]);
        ans = max(ans, product);

        dfs(i + 1);

        product /= (block[v] * block[u]);
        block[u] += siz[v];
        block[v] = 0;
        product *= block[u];
    }
    father[v] = fa;
    dfs(i + 1);

    return ;
}

int main() {
    ios::sync_with_stdio(false); cin.tie(0); cout.tie(0);
    cin >> n;
    for(int i = 1; i < n; i++) {
        ll u, v;
        cin >> u >> v;
        adj[u].push_back(v);
        adj[v].push_back(u);
    }
    
    sizdfs(1, -1); edgedfs(1, -1);

    ans = product = block[1] = siz[1];
    father[1] = 0;

    dfs(0);

    cout << ans;

    return 0;
}

// 最终得分：20pts
```
::::

复杂度：$O(n \cdot 2^n)$

还是比较惊喜的多捞了 10 分。

---

**算法二：另有 $30\%$ 的数据，保证给出的树是一条链。**
\
其实很好写的，先 check 它是不是一条链，然后运用数学规律，就可以了。在这里我们发现需要用到高精度。
\
易得：对于$n \le 4$的情况下，答案就是 $n$，而到了$n > 4$的时候，我们要尽可能的拆 $3$ 出来。

- 如果 $n \bmod 3 = 0$，直接全拆成 $3$ 相乘。
- 如果 $n \bmod 3 = 1$，我们把最后一个 $3$ 和余数 $1$ 拼到一起组成 $4$，然后和之前的 $3$ 乘起来。
- 如果 $n \bmod 3 = 2$，把剩余的 $2$ 和之前的 $3$ 乘起来。

例如：$5 < 3\times2,6 < 3\times3,7 < 3\times4,8 < 3\times3\times2,9 < 3\times3\times3...$。

对于如何 check 它是一条链，我们容易想到叶子数为 $1$ 时必然是一条链，但是如果根节点在中间呢（如样例 3）？此时叶子数为 $2$ 且根节点的孩子为 $2$。

::::info[代码如下]
```cpp line-numbers
#include<bits/stdc++.h>
using namespace std;

typedef long long ll;
typedef pair<ll, ll> pll;

struct Int {
	short len, num[125];

	Int(int x) {
		len = 0; memset(num, 0, sizeof(num));
        while(x) {
            num[len++] = x % 10;
            x /= 10;
        }
	}

	void print() {
		for(int i = len - 1; i >= 0; i--) cout << num[i];
	}

    Int operator * (Int b) const {
        Int res(0);
        res.mul(*this, b);
        return res;
    }

	void mul(Int a, Int b) {
		if(a.len == 1 && a.num[0] == 0 || b.len == 1 && b.num[0] == 0) {
			len = 0;
			num[0] = 0;
			return;
		}

		for(int i = 0; i < a.len; i++)
			for(int j = 0; j < b.len; j++) {
				num[i + j] += a.num[i] * b.num[j];
				num[i + j + 1] += num[i + j] / 10;
				num[i + j] = num[i + j] % 10;
			}

		len = a.len + b.len;
		if(num[len - 1] == 0) len--;
	}
} ;

ll n;
vector<ll> adj[705];            //               邻接表
vector<ll> siz(705);            // siz[i]        表示以i为根的子树大小
vector<ll> block(705);          // block[i]      表示i在的连通块大小
vector<ll> father(705);         // father[i]     表示i的父节点
vector<pll> edge;               // edge[i]       表示一条非不可切割边
ll product, ans;                // product       表示当前乘积       
ll leafnum;                     // leafnum       表示叶子节点个数

inline void sizdfs(ll u, ll fa) {
    siz[u] = 1;
    father[u] = fa;
    for(auto v : adj[u]) {
        if(v == fa) continue;
        sizdfs(v, u);
        siz[u] += siz[v];
    }
    if(siz[u] == 1) leafnum++;
}

inline void edgedfs(ll u, ll fa) {
    for(auto v : adj[u]) {
        if(v == fa) continue;
        if(siz[v] != 1) edge.push_back({u, v});
        edgedfs(v, u);
    }
}

void dfs(ll i) {
    if(i == edge.size()) return;

    ll u = edge[i].first, v = edge[i].second;
    ll fa = u;
    while(father[u] != 0) u = father[u];
    if(block[u] - siz[v] > 1) {
        product /= block[u];
        father[v] = 0;
        block[u] -= siz[v];
        block[v] = siz[v];
        product *= (block[v] * block[u]);
        ans = max(ans, product);

        dfs(i + 1);

        product /= (block[v] * block[u]);
        block[u] += siz[v];
        block[v] = 0;
        product *= block[u];
    }
    father[v] = fa;
    dfs(i + 1);

    return ;
}

bool checkchain() {
    if(leafnum > 2 || leafnum == 2 && adj[1].size() != 2) return false;
    else {
        Int res(1);
        ll x = n;
        for(int i = 1; i <= n / 3 - 1; i++) {res = res * 3; x -= 3;}
        if(x == 3) res = res * 3;
        else if(x == 4) res = res * 4;
        else if(x == 5) res = res * 6;
        res.print();
        return true;
    }
}

int main() {
    ios::sync_with_stdio(false); cin.tie(0); cout.tie(0);
    cin >> n;

    if(n <= 4) { cout << n; return 0; }
    for(int i = 1; i < n; i++) {
        ll u, v;
        cin >> u >> v;
        adj[u].push_back(v);
        adj[v].push_back(u);
    }
    
    sizdfs(1, -1); edgedfs(1, -1);

    if(checkchain()) {return 0;}

    ans = product = block[1] = siz[1];
    father[1] = 0;

    dfs(0);

    cout << ans;

    return 0;
}

// 最终得分 50pts
```
::::

复杂度：$O(n \cdot 2^n)$

---

**算法三：不含高精度的正解（即对于 $30\%$ 的数据，保证 $n < 100$）。**

上手很容易能想到树形动态规划，但是状态的定义会稍微难想。

> 定义：我们在遍历整棵树时，会分为两部分，一部分是遍历到的，一部分是没有遍历到的。我们称目前已经遍历到的子树为当前树。
> 
> 设 $size_u$ 表示以 $u$ 为根的子树的**当前结点个数**；
> 
> 此处**当前结点**表示当前树的节点个数。

设 $f_{u,j}$ 表示在以 $u$ 为根的子树中，除了包含 $u$ 的大小为 $j$ 的连通块之外其它连通块的最大贡献。

设 $v$ 为 $u$ 在树中的一个子节点，当前情况是遍历刚刚从 $v$ 回溯到 $u$。这隐含着两个信息：

- 第一，以 $v$ 为根的刚刚子树全部遍历完成；

- 第二，以 $u$ 为根的当前树，$v$ 是该子树的最右侧孩子。

**因此以 $v$ 为根的子树和 $u$ 所属的连通块之间有两种可能的情况：**

- 以 $v$ 为根子树中有**部分**或**全部**结点包含在该连通块中（即 $u$ 的连通块包含当前树中 $v$ 的部分子孙节点，或者只包含 $v$ 一个）
  
  假设以 $v$ 为根的子树中有 $x (1 \leq x \leq j-1 \land x \le size_v)$ 个结点在连通块中，则此时以 $u$ 为根的子树中连通块乘积为： $f_{u,j-x} \times f_{v,x}$
  
  由于无法预知 $x$ 的什么取值会使 $f_{u,j}$ 达到最大，所以
$$f_{u,j}=\underset{1 \leq x \leq \min(j-1,size_v)}{\max}{f_{u,j-x} \times f_{v,x}}\quad\quad(1)$$

- 以 $v$ 为根的子树中结点**都不在**该连通块之中
  
  设 $f_{v,0}$ 表示以 $v$ 为根的子树所能构成的最大连通块乘积
$$f_{v,0}=\underset{1 \le i \le size_v }{\max}{f_{v,i} \times i}$$
则此时，
  
$$f_{u,j}=f_{u,j} \times f_{v,0}=f_{u,j-0} \times f_{v,0}=\underset{x=0}{ }(f_{u,j-x} \times f_{v,x}) \quad \quad(2)$$
  
  其中，等号右侧 $f_{u,j}$ 表示以 $u$ 为根的当前子树在不连通以 $v$ 为根的子树时的最大乘积。

我们不知道情况一的 $(1)$ 式和情况二的 $(2)$ 式谁会更大，所以正确结果应是：$\max((1),(2))$

所以结合 $(1)(2)$，可得

$$
f_{u,j}=\underset{0 \le x \le min(j-1,size_v)}
{\max}{f_{u,j-x} \times f_{v,x}} \quad\quad(3)
$$


设 $k=j-x$，则 $x=j-k$

$$
0 \leq x \leq \min(j-1,size_v)
$$

$$
\begin{align*}
&\underset{\times (-1)}\implies 0 \ge -x \ge -\min(j-1,size_v) \\
&\underset{ }\implies 0 \ge -x \ge \max(-j+1,-size_v) \\
&\underset{+j}\implies j \ge j-x \ge j+\max(-j+1,-size_v) \\
&\underset{ }\implies j \ge j-x \ge \max(1,j-size_v) \\
&\underset{ }\implies \max(1,j-size_v) \le j-x \le j \\
&\underset{k=j-x}\implies \max(1,j-size_v) \le k \le j
\end{align*}
$$

将上述代入 $(3)$，可得

$$
f_{u,j}=\underset{\max(1,j-size_v) \le k \le j}
{\max}{f_{u,k} \times f_{v,j-k}} \quad\quad(4)
$$

又根据 $k$ 的含义（以 $u$ 为根的当前树在去掉其最右侧孩子 $v$ 的子树后，该连通块还包含的结点个数），容易得到：$k \le size_u-size_v$

结合 $(4)$，可得

$$
f_{u,j}=\underset{\max(1,j-size_v) \le k \le \min(j,size_u-size_v)}
{\max}{f_{u,k} \times f_{v,j-k}} \quad\quad(5)
$$

> 其中，$1 \le j \le size_u$。（注意：$size_u$ 为 $u$ 为根的当前树结点个数）


- 关于 $(5)$ 的计算顺序：
  
  $j,k$ 由大到小计算子问题（因为 $j,k$ 分别表示的是当前树 $u,v$ 所属连通块的大小，该连通块越大则当前子树的其它连通块越小——$f_{u,j}$ 表示的是其它连通块的乘积——我们的**计算顺序**是**先算小问题再算大问题**，由小问题推大问题）

- 关于 $(5)$ 的一般情况：对 $\forall u$ 有 $f_{u,1}=1$ 
  
  其逻辑含义是 $u$ 为当前子树中唯一结点，其乘积为 $1$



**重要错误：** 我在第一次写代码时，用到了如下函数：
```cpp
inline void szdfs(ll u, ll fa) {
    sz[u] = 1;
    for(auto v : adj[u]) {
        if(v == fa) continue;
        szdfs(v, u);
        sz[u] += sz[v];
    }
}
```

即提前算好了size数组，但是这样有一个问题就是，假设说我的当前树的 $u$ 节点下只有 $1$ 个节点，但是完整的树有 $3$ 个节点。那么我们就会访问到**非法**的 $f_{u,j}$（此情景中即为 $f_{u,3}$）。在当前树中是不存在的。所以我们的 `size` 数组一定要随同 dfs 一起算

::::info[代码如下]
```cpp line-numbers
#include<bits/stdc++.h>
#define ChkMax(a, b) ((a) = max((a), (b)))
using namespace std;

typedef long long ll;

ll n;
vector<ll> adj[705];
vector<vector<ll>> dp(705, vector<ll>(705, 0));
// dp[u][j] 表示以 u 为根节点, 除了包含 u 的大小为 j 的联通块之外的其他联通块的最大贡献。
// dp[u][j] = max(dp[v][k] * dp[u][j - k])

vector<ll> sz(705);

void dfs(ll u, ll fa) {
    sz[u] = 1; dp[u][1] = 1;
    for(auto v : adj[u]) {
        if(v == fa) continue;
        dfs(v, u);
        sz[u] += sz[v];
        for(ll j = sz[u]; j >= 1; j--) {
            for(ll k = min(j, sz[u] - sz[v]); k >= max(1ll, j - sz[v]); k--) {
                ChkMax(dp[u][j], dp[v][j - k] * dp[u][k]);
            }
        }

        for(ll i = 1; i <= sz[u]; i++) {
            ChkMax(dp[u][0], dp[u][i] * i);
        }
    }
}

int main() {
    cin >> n;
    for(int i = 1; i < n; i++) {
        ll u, v;
        cin >> u >> v;
        adj[u].push_back(v);
        adj[v].push_back(u);
    }
    
    dfs(1, -1);

	cout << dp[1][0];

    return 0;
}
```
::::
最坏时间复杂度：$O(n^3)$


---

**算法四：正解**

直接加个高精度就可以了，有个坑点是需要用``short``,不然会 MLE。

::::success[代码如下]

```cpp line-numbers
#include<bits/stdc++.h>
using namespace std;

typedef long long ll;

struct Int {
	short len, num[125];

	Int() {
		len = 0; memset(num, 0, sizeof(num));
	}

	void print() {
		for(int i = len - 1; i >= 0; i--) cout << num[i];
	}

	
    // 比较运算符
    bool operator < (const Int& b) const {
        if (len != b.len) return len < b.len;
        for (int i = len - 1; i >= 0; i--) {
            if (num[i] != b.num[i]) {
                return num[i] < b.num[i];
            }
        }
        return false;
    }

	Int& operator = (ll x) {
        len = 0;
        memset(num, 0, sizeof(num));
        
        if (x == 0) {
            len = 1; num[0] = 0;
            return *this;
        }
        
        while (x > 0) {
            num[len++] = x % 10;
            x /= 10;
        }
        
        return *this;
    }

    Int operator * (Int b) const {
        Int res;
        res.mul(*this, b);
        return res;
    }

	void mul(Int a, Int b) {
		if(a.len == 1 && a.num[0] == 0 || b.len == 1 && b.num[0] == 0) {
			len = 0;
			num[0] = 0;
			return;
		}

		for(int i = 0; i < a.len; i++)
			for(int j = 0; j < b.len; j++) {
				num[i + j] += a.num[i] * b.num[j];
				num[i + j + 1] += num[i + j] / 10;
				num[i + j] = num[i + j] % 10;
			}

		len = a.len + b.len;
		if(num[len - 1] == 0)
			len--;
	}
} ;

ll n;
vector<ll> adj[705];
vector<vector<Int>> dp(705, vector<Int>(705));

vector<ll> sz(705);

void dfs(ll u, ll fa) {
    sz[u] = 1; dp[u][1] = 1;
    for(auto v : adj[u]) {
        if(v == fa) continue;
        dfs(v, u);
        sz[u] += sz[v];
        for(ll j = sz[u]; j >= 1; j--) {
            for(ll k = min(j, sz[u] - sz[v]); k >= max(1ll, j - sz[v]); k--) {
                dp[u][j] = max(dp[u][j], dp[v][j - k] * dp[u][k]);
            }
        }
    }

    for(ll i = 1; i <= sz[u]; i++) {
        Int I; I = i;
        dp[u][0] = max(dp[u][0], dp[u][i] * I);
    }
}

int main() {
    scanf("%lld", &n);
    for(int i = 1; i < n; i++) {
        ll u, v;
        scanf("%lld%lld", &u, &v);
        adj[u].push_back(v);
        adj[v].push_back(u);
    }
    
    dfs(1, -1);

	dp[1][0].print();

    return 0;
}
```

::::
最坏时间复杂度：$O(n^3)$ 

---

本题实现难度较大，主要难点是在动态规划的设计上和动态规划的转移。

感谢 @[王老汉](luogu://user/87427) 老师给予我的帮助
