你有一个 $n$ 个数的集合 $A$，和初始为空的无序多重集 $S$ 每天若 $S$ 非空，则你有 $P$ 的概率失去 $S$ 中最小的一个数，$1 - P$ 的概率，从 $A$ 中等概率随机一个数加入 $S$，要求这个数加入后它成为最小的数（容许并列），求期望多少天之后 $S$ 中的所有数总和超过 $T$。

由于一个集合的生成过程是确定的，考虑把加入这件事情刻画成一个树结构，对于一个点设其代表的集合为 $S_p$ 那么其孩子为所有添加一个数能得到的新 $S$，父亲为干掉最小的数后的 $S$。特别的，若这个点总和大于 $T$，则不设置孩子，设置该点为终止点。

假设该点最小数字是 $A_i$，一个点的期望次数就可以直接写转移：

$$
E(u) = 1 + P \cdot E(fa(u)) + \frac{1 - P}{i} \sum_{j = 1}^{i} E(v_j)
$$

以下推导 K 和 B 的部分我写的比较乱，使用 AI 进行了整理。

---

状态转移带有后效性，无法直接转移，进行树上高消，设：$E(u) = K_u \cdot E(fa(u)) + B_u$。

- 对于终止节点（$s > T$），$E = 0$，即 $K = 0, B = 0$。
- 对于子节点 $v_j$（$s + A_j \le T$），其父节点就是 $u$，故有：
  $$E(v_j) = K_{v_j} \cdot E(u) + B_{v_j}$$

将其代入 $E(u)$ 的转移方程中：
$$E(u) = 1 + P \cdot E(fa(u)) + \frac{1 - P}{i} \sum_{j=1, s+A_j \le T}^{i} \big(K_{v_j} E(u) + B_{v_j}\big)$$

令：
$$S_K = \sum_{j=1, s+A_j \le T}^{i} K_{v_j}, \quad S_B = \sum_{j=1, s+A_j \le T}^{i} B_{v_j}, \quad c = \frac{1 - P}{i}$$

整理可得：
$$E(u) \cdot (1 - c \cdot S_K) = P \cdot E(fa(u)) + (1 + c \cdot S_B)$$

从而解得关于父节点 $fa(u)$ 的消元系数 $K_u$ 与常数项 $B_u$：
$$K_u = \frac{P}{1 - c \cdot S_K}, \quad B_u = \frac{1 + c \cdot S_B}{1 - c \cdot S_K}$$

---

树结构是巨大的，考虑压缩重复结构，发现转移只依赖子节点，而子节点集合在确定当前 $\text{sum}(s)$ 和 $S$ 最小数 $i$ 后完全确定，故 $\text{sum}(s), i$ 相同的任何点 DP 相同。而由于子节点 $\text{sum}(s)$ 总是更大，$i$ 总是不变大，所以转移构成大哥，按照 $\text{sum}(s)$ 递减顺序转移即可。

求根状态较为简易，按照前面的推导法解出 $E(rt)$ 即可。

```cpp
using namespace std;
double P;
int T, n, a[60];
double K[60][60], B[60][60];
signed main() {
	while(cin >> P >> T >> n) {
		for(int i = 1; i <= n; i++) cin >> a[i];
		sort(a + 1, a + n + 1);
		for(int i = 0; i <= T; i++) for(int j = 1; j <= n; j++) K[i][j] = B[i][j] = 0;
		for(int i = T; i >= 1; i--) {
			for(int j = 1; j <= n; j++) {
				double sK = 0, sB = 0;
				for(int k = 1; k <= j; k++)
					if(i + a[k] <= T) sK += K[i + a[k]][k], sB += B[i + a[k]][k];
				K[i][j] = P / (1 - (1 - P) / j * sK), B[i][j] = (1 + (1 - P) / j * sB) / (1 - (1 - P) / j * sK);
			}
		}
		double sK = 0, sB = 0;
		for(int i = 1; i <= n; i++) if(a[i] <= T) sK += K[a[i]][i], sB += B[a[i]][i];
		cout << fixed << setprecision(3) << (1 + (1.0 / n) * sB) / (1 - (1.0 / n) * sK) << '\n';;
	}
	return 0;
}
```
