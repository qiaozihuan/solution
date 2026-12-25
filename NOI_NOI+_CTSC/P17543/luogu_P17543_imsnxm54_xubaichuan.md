CSP 信心赛搬这题作为 T4，当时场切这题爽飞了。

赛时用了费用流辅助分析，我觉得比较形象，在这里记录一下。

---

先想想静态问题怎么做。这是一个很经典的贪心或反悔贪心，但为了避免一些奇怪的细节，我们用一种更形象的方法分析。

假设目前 $n=2$，一共 $4$ 个字符，用费用流模型刻画问题：

:::align{center}
![](https://cdn.luogu.com.cn/upload/image_hosting/9eclgmxw.webp?x-oss-process=image/resize,m_lfit,h_250)
:::

如果边 $s \rightarrow i$ 有流量，则称点 $i$ 有流量。每个有流量的点 $i$ 会流到某个点 $j$ 处，然后通过 $j \rightarrow t$ 进行结算。

把有流量的点看成左括号，反之为右括号。显然，在网络的最大流下，一共有 $n$ 个左括号，前 $k$ 个字符至少有 $\lceil \frac k 2 \rceil$ 个左括号，该费用流问题和原问题完全等价，求出最大费用最大流就是答案。

考虑操作三，在末尾加两个数，我们可以直接在网络上加点：

:::align{center}
![](https://cdn.luogu.com.cn/upload/image_hosting/0zphmi32.webp?x-oss-process=image/resize,m_lfit,h_250)
:::

为了保证总流量最大，我们需要在 $1, 2, 3, 4, u$ 中选择一个没有流量的点 $i$ 流到 $u$ 结算，相当于在这些右括号里找一个 $w$ 最大的变成左括号即可。

类似的操作一，在开头加两个数，也可以加点：

:::align{center}
![](https://cdn.luogu.com.cn/upload/image_hosting/u71h3d17.webp?x-oss-process=image/resize,m_lfit,h_250)
:::

此时 $v$ 一定有流量且自己结算，只需考虑 $u$ 要不要流量。显然，只要 $1, 2, 3, 4$ 中存在一个有流量且 $w$ 不如 $x$ 的点 $i$，就可以把 $i$ 的流量让给 $u$。我们只需要找到 $w$ 最小的左括号并判断是否用 $u$ 替代它即可。

对于操作二，前后同时加加一个数，这时原有的 $i \rightarrow t$ 边全部错位，看起来很麻烦。

所以，有一个暴力的策略，统计目前一共执行了多少次操作二，先用一轮模拟计算出偶数次的答案。然后重新模拟一轮，提前在左右各加一个数，这保证了我们只要每次只在首或尾各加偶数个数，就能计算出所有奇数次的答案。

具体实现方式可以参考下面代码：

```cpp
int main() {
	int T, q;
	cin >> T;
	while (T--) {
		cin >> q;
		vector<int> t(q), L, R;			// 先用 L,R 存下所有数，方便后续模拟
		for (int i = 0, x, y; i < q; i++) {
			cin >> t[i] >> x >> y;
			if (t[i] <= 2) {
				L.push_back(x);
			} else {
				R.push_back(x);
			}
			if (t[i] == 1) {
				L.push_back(y);
			} else {
				R.push_back(y);
			}
		}
		vector<long long> ans(q);
		for (int z : {0, 1}) {				// 奇偶各跑一遍
			priority_queue<int, vector<int>, greater<int>> H1;	// 已有的左括号
			priority_queue<int> H2;								// 已有的右括号
			long long sum = 0;
			auto push_front = [&](int x, int y) {			// 在开头加两个数
				if (!H1.empty() && H1.top() < x) {		// 可以替换掉一个原有的左括号
					sum += x - H1.top();
					H2.push(H1.top());
					H1.pop();
					H1.push(x);
				} else {								// 否则默认为右括号
					H2.push(x);
				}
				sum += y;
				H1.push(y);
			};
			auto push_back = [&](int x, int y) {			// 在末尾加两个数
				H2.push(x);
				sum += H2.top();						// 挑最优的结算
				H1.push(H2.top());
				H2.pop();
				H2.push(y);
			};
			if (z) {
				if (L.empty() || R.empty()) {
					break;
				}
				push_back(L[0], R[0]);
			}
			int cl = 0, cr = 0, pl = z, pr = z;			// cl, cr 表示目前左右各应加几个数
														// pl, pr 表示目前左右实际加了几个数
			for (int i = 0; i < q; i++) {
				t[i] <= 2 ? cl++ : cr++;
				t[i] == 1 ? cl++ : cr++;
				if (cl % 2 == z) {				// 奇偶性相符，模拟加数
					for (; pl < cl; pl += 2) {
						push_front(L[pl], L[pl + 1]);
					}
					for (; pr < cr; pr += 2) {
						push_back(R[pr], R[pr + 1]);
					}
					ans[i] = sum;
				}
			}
		}
		for (int i = 0; i < q; i++) {
			cout << ans[i] << '\n';
		}
	}
	return 0;
}
```
