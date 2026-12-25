## 闲谈

首先，我之前出过一道与这个题很类似的题目，像作为我们比赛的一题，现在这个比赛烂尾了（找不到验题人），也发现其实那道题已经在 ICPC 的赛场上出现了。

另外，为什么我发现很多题解都是喜欢把过程扔进一个 ```solve()``` 函数里做啊？这是什么传统吗？

~~最后，我认为这道题可以评紫，因为它真的很难想。~~

**注：我这个算法已经有人写过题解了，但是写的并不是很明白，所以我打算从写一个。**

## 写在前面：这道题可以用珂朵莉树做

### 珂朵莉树是什么

珂朵莉树可以维护一个拥有相同数字的区间，也就是在区间 $[l,r]$ 中，所有数字的值都是一样的，运用 ```set``` 中包含的一些现有函数进行各种各样神奇的操作，一般很容易被卡掉。

关于珂朵莉树的实现，本篇文章不过多赘述，如果想了解可以参见[这篇文章](https://www.luogu.com.cn/article/v75h91bh)。

### 为什么可以用珂朵莉树

用以下样例举例（我绝对不会告诉你这是我出的那道题的样例）：

```
6 2 4 0 9 3 5 1 2 3
```

|f[i]|1  |2  |3  |4  |5  |6  |7  |8  |9  |10 |
|:--:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
|num |6  |<  |<  |<  |9  |<  |<  |<  |<  |<  |

|g[i]|1  |2  |3  |4  |5  |6  |7  |8  |9  |10 |
|:--:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
|num |9  |<  |<  |<  |<  |5  |<  |3  |<  |<  |

仔细观察就能发现，$f_i$ 和 $g_
i$ 都是连续且单调的，因此可以用 **珂朵莉树** 维护，更确切的说，是借助了珂朵莉树合并与分裂的思想。

## 问题分析

我们需要计算：
$$
ans = \sum_{i=1}^n \left( \min(f_i, g_i) - a_i \right)
$$

其中：
- $f_i = \max(a_1, a_2, \cdots, a_i)$
- $g_i = \max(a_i, a_{i+1}, \cdots, a_n)$

我们发现 $\sum_{i=1}^n a_i$ 好求很多，因此考虑展开。

得：

$$
ans = \sum_{i=1}^n \min(f_i, g_i) - \sum_{i=1}^n a_i
$$

接下来就要处理 $\sum_{i=1}^n \min(f_i, g_i)$ 了。

对于任意实数 $x,y$，有恒等式：

$$
\min(x,y) = x + y - \max(x,y)
$$

应用到我们的问题中：

$$
\min(f_i, g_i) = f_i + g_i - \max(f_i, g_i)
$$

因此可得：

$$
\sum_{i=1}^n \min(f_i, g_i) = \sum_{i=1}^n f_i + \sum_{i=1}^n g_i - \sum_{i=1}^n \max(f_i, g_i)
$$

注意到对于任意位置 $i$，有：

$$
\max(f_i, g_i) = \max(a_1, a_2, \cdots, a_n) = M
$$

其中 $M$ 为全局最大值。

**证明**：

- $f_i$ 是前缀最大值，$g_i$ 是后缀最大值
- 整个序列的最大值 $M$ 必然出现在某个位置 $p$
- 对于任意 $i$：
  - 如果 $i \leq p$，则 $g_i \geq M$（因为 $M$ 在位置 $p \geq i$）
  - 如果 $i \geq p$，则 $f_i \geq M$（因为 $M$ 在位置 $p \leq i$）
- 因此 $\max(f_i, g_i) \geq M$，而 $M$ 是全局最大值，所以 $\max(f_i, g_i) = M$

因此：

$$
\sum_{i=1}^n \max(f_i, g_i) = \sum_{i=1}^n M = n \times M
$$

代入得：

$$
\sum_{i=1}^n \min(f_i, g_i) = \sum_{i=1}^n f_i + \sum_{i=1}^n g_i - n \times M
$$

所以：

$$
\text{ans} = \left( \sum_{i=1}^n f_i + \sum_{i=1}^n g_i - n \times M \right) - \sum_{i=1}^n a_i
$$

整理得：

$$
\text{ans} = \sum_{i=1}^n f_i + \sum_{i=1}^n g_i - n \times M - \sum_{i=1}^n a_i
$$

也就是说，只要我们求出来了前后缀最大值之和，这道题就迎刃而解了。

## 代码实现

### 1.输入+计算最大值、序列和

这一步很简单，不进行讲解。

### 2.计算前后缀最大值

我们定于函数 `updata` 来对区间 $[l , n]$ 对 $v$ 取最大值并更新前后缀最大值和 $sum$、$M$，~~这也是为什么这么多人这道题用吉司机做~~，因为两个序列都是单调的，所以当我们找到第一个大于等于 $v$ 的数，可以证明后面的任何数都是大于等于 $v$ 的，因此直接停止，这样大大降低了搜索次数。

这样，$g$ 数组从后往前搜，$f$ 数组从前往后搜，对 $a[i]$ 取最大值，就维护了前后缀的最大值。

### 3.对于更新操作和最终答案

每一次更新，我们需要重新维护一遍前后缀最大值，即执行 `updata` 函数，并计算 $sum$、$M$，与前面过程类似。

然后根据上面的推理，我们的 $ans$ 只需要计算：

```cpp
f.sum + g.sum - M * n - sum
```

最后输出就可以了。

## AC代码

```cpp
#include <bits/stdc++.h>
#define ll long long 
#define inf 0x3f3f3f3f
#define mem(a , b) memset(a , b , sizeof a)
using namespace std;
const int N = 1e6 + 10;
ll n , m , t , a[N] , sum , M , x , y;
struct Node {
    ll l, r;	
    mutable ll v;

    Node(ll l, ll r = 0, ll v = 0) : l(l), r(r), v(v) {}

    bool operator<(const Node &a) const {
        return l < a.l;
    }
};
struct ODT {
	ll sum = 0;
	set<Node> s;
	auto split(int pos) {
	    auto it = s.lower_bound(Node(pos));
	    if (it != s.end() && it->l == pos) {
	        return it;
	    }
	    it--;
	    if (it->r < pos) return s.end();
	    ll l = it->l;
	    ll r = it->r;
	    ll v = it->v;
	    s.erase(it);
	    s.insert(Node(l, pos - 1, v));
	    return s.insert(Node(pos, r, v)).first;
	}

/*
	void add(ll l, ll r, ll x) {
	    auto itr = split(r + 1), itl = split(l);
	    for (auto it = itl; it != itr; ++it) {
	        it->v += x;
	    }
	}
	void assign(ll l, ll r, ll x) {
	    auto itr = split(r + 1), itl = split(l);
	    s.erase(itl, itr);
	    s.insert(Node(l, r, x));
	}
以上为珂朵莉树的板子（区间加和区间推平，不过这道题目里并没有用）
*/
	void init() {
		s.clear();
		sum = 0;
		s.insert(Node(1 , n));
	}
//对区间取最大值
	void updata(ll l , ll v) {
		auto it = split(l);
		auto i = it;
		for( ; i != s.end() ; i++) {
			if(i->v >= v) break; //遇到 >=v 的值就停止
			sum += (v - i->v) * (i->r - i->l + 1);
		}
		ll r = (i == s.end()) ? n : i->l - 1; //若搜到了最后，说明这个是新的全局最大值 
		s.erase(it , i);
		s.insert(Node(l , r , v));
	}
}; 
int main() {
	ios::sync_with_stdio(false);
	cin.tie(NULL);
	ODT f , g;
	cin >> t;
	while(t--) {
		cin >> n;
		M = 0;
		sum = 0;
//----------Step 1----------
		for(int i = 1 ; i <= n ; i++) {
			cin >> a[i];
			sum += a[i];
			M = max(M , a[i]);
		}
		f.init();
		g.init();
//----------Step 2----------
		for(int i = 1 ; i <= n ; i++) f.updata(i , a[i]) , g.updata(n - i + 1 , a[i]);
//----------Step 3----------
		cin >> m;
		for(int i = 1 ; i <= m ; i++) {
			cin >> x >> y;
			a[x] += y;
			sum += y;
			M = max(M , a[x]);
			
			f.updata(x , a[x]);
			g.updata(n - x + 1 , a[x]);
			
			cout << (f.sum + g.sum - M*n - sum) << '\n';
		}
		
	}
}
/*
变量名：
g、f分别是后缀最大值序列和前缀最大值序列，g、f中的sum都是计算这两个数组的总和，sum是柱子序列的总和，M是全局最大值。
*/
```

## 算法复杂度分析

珂朵莉树的时间复杂度不稳定，不过我们可以大概分析一下。

对于 ```updata``` 函数：不是很稳定，均摊大约 $O(\log n)$。

对于预处理过程：维护初始前后缀和，使用 $2n$ 次 ```updata```，时间复杂度 $O(n\log n)$。

对于每次修改：依旧维护前后缀和，使用 $2q$ 次 ```updata```，时间复杂度 $O(q\log n)$。

总复杂度大约 $O((n+q) \log n)$，满足题目要求。
