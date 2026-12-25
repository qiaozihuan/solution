> 官方题解。

记排序之后的 $A$ 集合为 $s_1, s_2, \ldots, s_n$。

分析给定的 $B$ 式子可以拆成如下的形式，两个形式都是经典的：

$$
B = \sum_{i \le j} |a_i' - a_j'| - \sum_{i = 1}^{n - 1} |a_i' - a_{i + 1}'|.
$$

前半部分的式子是一个关于排序后的 $s_i$ 的齐次线性多项式。系数是从最大项的 $n - 1$ 到最小项的 $-n + 1$ 逐项 $-2$ 递减的，这个值和 $a_i$ 最终如何排列没有关系。

那此时我们构造的排列顺序只需要考虑让后半部分值最大，可以参考 [AT_tenka1_2018_c](https://www.luogu.com.cn/problem/AT_tenka1_2018_c)，此时应满足以下两种情况中的一种：
-  $a_1 \ge a_2 \le a_3 \ge a_4 \ldots$ 或者 $a_1 \le a_2 \ge a_3 \le a_4 \ldots$。

::::info[简要的构造证明]
- 这时候我们的排列不应该存在 $a_i < a_{i + 1} < a_{i + 2}$，因为 $a_{i + 1}$ 没有贡献，这时候把 $a_{i + 1}$ 挪出来放到序列的头／尾总是更优秀的，$a_i > a_{i + 1} > a_{i + 2}$ 亦然。
- 则此时应有 $a_1 \ge a_2 \le a_3 \ge a_4 \ldots$ 或者 $a_1 \le a_2 \ge a_3 \le a_4 \ldots$ 这两种排列。
- 根据这两个大小排列，我们可以计算出  
  $\sum_{i = 1}^{n - 1} |a_i' - a_{i + 1}'|$ 对应每一位的系数，此时我们应该将更大的系数分配给更大的数字，更小的系数分配给更小的数字，这仍然会构成一个关于排序后的 $s_i$ 的齐次线性多项式。
- 需要注意到在 $n$ 为偶数的时候两种排列等价，在 $n$ 为奇数的时候两者不等价，并且由于计算过程中可能出现负数，因此不存在两者中是否存在更优的说法，这表明我们需要对两个式子的形式进行分开讨论其谁更大。
::::


具体的，记：

$$
\max_{\text{over all the permutations}}\left\{\sum_{i = 1}^{n - 1} |a_i' - a_{i + 1}'|\right\}
= \max\left\{\sum_{i=1}^{n} b_i s_i, \ \sum_{i=1}^{n} c_i s_i\right\}.
$$

其中 $b_i，c_i$ 是我们讨论的两种系数（偶数时两者等价，$b_i = c_i$），$s_i$ 是 $a_i$ 排序之后的结果。

::::info[具体的系数 $b_i$ 和 $c_i$]

当 $n = 2k$ 为偶数时：

$$
b_i = c_i =
\begin{cases}
-2，& 1 \le i \le k - 1 \\
-1，& i = k \\
1，& i = k + 1 \\
2，& k + 2 \le i \le 2k
\end{cases}
$$

当 $n = 2k + 1$ 为奇数时：

$$
b_i =
\begin{cases}
-2，& 1 \le i \le k \\
1，& i = k + 1，k + 2 \\
2，& k + 3 \le i \le 2k + 1
\end{cases}
$$

$$
c_i =
\begin{cases}
-2，& 1 \le i \le k - 1 \\
-1，& i = k，k + 1 \\
2，& k + 2 \le i \le 2k + 1
\end{cases}
$$
::::


可以注意到区间数量很少，这样的式子就可以转化为维护多重集合的区间和问题了。

随后我们考虑怎么维护这两个信息，可以使用的数据结构是离散化之后的线段树。

我们需要维护下面的区间信息：

- 区间内元素个数 $cnt$。
- 区间内元素和 $sum$。
- 一段区间之内的 $tot = \sum_{i \le j} |a_i' - a_j'|$，由于离散化之后右边区间不小于左边，则这个合并可以用下面的式子：

$$
tot_{L + R} = tot_L + tot_R + sum_R \cdot cnt_L - sum_L \cdot cnt_R.
$$

---

我们需要维护下面的操作：

- 单点修改：我们的每一个题设操作即为在线段树上删去修改前的元素，随后加入修改后的元素。
- 查询线段树上第 $k$ 小元素用于确定维护第二个式子的区间端点，这个可以用线段树上二分实现。
- 区间查询 $sum$ 和 $tot$ 用于计算答案，第一个式子就是总体的 $tot$，第二个式子就是找到区间端点然后求区间和再乘上系数。

---

总体复杂度是 $ \mathcal{O}((n + m) \log (n + m)) $。

::::success[STD Code (Author: hater)]
```cpp
#include <bits/stdc++.h> 
#define fp(i, x, y) for(int i = (x); i <= (y); ++ i) 
#define fq(i, x, y) for(int i = (y); i >= (x); -- i) 
#define fb(i, x) for(int i = head[x]; i != -1; i = nxt[i])
#define int long long 
#define ls k << 1
#define rs k << 1 | 1
using namespace std;
const int N = 4e5 + 10;
int n, m, len, a[N], b[N], id[N], dt[N], cnt[N]; 
int pi(int x) { return lower_bound(b + 1, b + 1 + len, x) - b; } 
struct node { 
  int tot, ans, sum; 
  friend node operator + (node A, node B) { 
    node C;
    C.tot = A.tot + B.tot;
    C.sum = A.sum + B.sum;
    C.ans = A.ans + B.ans + B.sum * A.tot - A.sum * B.tot;
    return C;
  } 
} t[N << 2];
void build(int k, int l, int r) { 
  if(l == r) { 
    t[k].tot = cnt[l];
    t[k].sum = cnt[l] * b[l];
    t[k].ans = 0;
    return ;
  } 
  int mid = l + r >> 1;
  build(ls, l, mid); build(rs, mid + 1, r); 
  t[k] = t[ls] + t[rs]; 
} 
void modify(int k, int l, int r, int x, int z) { 
  if(l == r) { 
    t[k].sum += b[l] * z;
    t[k].tot += z;
    return ;
  } 
  int mid = l + r >> 1;
  if(x <= mid) modify(ls, l, mid, x, z); 
  else modify(rs, mid + 1, r, x, z);
  t[k] = t[ls] + t[rs]; 
}
int erfen(int k, int l, int r, int x) { 
  if(l == r) { 
    assert(x > 0 && x <= t[k].tot);
    return b[l];
  } 
  int mid = l + r >> 1;
  if(x <= t[ls].tot) return erfen(ls, l, mid, x);
  else return erfen(rs, mid + 1, r, x - t[ls].tot);
} 
int query(int k, int l, int r, int x) { 
  if(x <= 0) return 0;
  if(t[k].tot <= x) return t[k].sum;
  if(l == r) { assert(x <= t[k].tot); return x * b[l]; }  
  int mid = l + r >> 1; 
  return query(ls, l, mid, x) + query(rs, mid + 1, r, x - t[ls].tot); 
} 
signed main() {
  ios::sync_with_stdio(false);
  cin.tie(0);
  int T; cin >> T;
  while(T --) { 
    cin >> n >> m; len = 0;
    fp(i, 1, n) cin >> a[i], b[++ len] = a[i]; 
    fp(i, 1, m) cin >> id[i] >> dt[i], a[id[i]] += dt[i], b[++ len] = a[id[i]];
    fq(i, 1, m) a[id[i]] -= dt[i]; 
    sort(b + 1, b + 1 + len); 
    len = unique(b + 1, b + 1 + len) - (b + 1);
    fp(i, 1, len) cnt[i] = 0;
    fp(i, 1, n) cnt[pi(a[i])] ++; 
    build(1, 1, len); 
    fp(i, 1, m) { 
      int x = id[i], y = dt[i];
      modify(1, 1, len, pi(a[x]), - 1);
      a[x] += y;
      modify(1, 1, len, pi(a[x]), 1);
      if(n & 1) { 
        int t1 = erfen(1, 1, len, n / 2),
		    t2 = erfen(1, 1, len, n / 2 + 1),
			t3 = erfen(1, 1, len, n / 2 + 2);
		int sump = query(1, 1, len, n / 2 - 1), 
		    suma = t[1].sum - sump - t1 - t2 - t3;
		int ans = max(2 * (suma + t3) - 2 * sump - t1 - t2, 
		              2 * suma + t3 + t2 - 2 * (sump + t1));
		cout << t[1].ans - ans << '\n';   
	  } else { 
	    int t1 = erfen(1, 1, len, n / 2),
	        t2 = erfen(1, 1, len, n / 2 + 1);
	    int sump = query(1, 1, len, n / 2 - 1),
	        suma = t[1].sum - sump - t1 - t2;
	    int ans = 2 * suma + t2 - 2 * sump - t1;
	    cout << t[1].ans - ans << '\n';
	  } 
	} 
  } 
}  

```

::::

> 注：作者认为这个题是蓝。
