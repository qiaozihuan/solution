## 引入：
我们先提出这样一个问题：

操作一：给定 $l$ 和 $r$，将区间 $\left[l, r\right]$ 的数赋值为 $x$。

操作二：查询 $a_x$ 的值。

对于这样一个问题，解法是很多的，线段树、分块都是可行的。但我们引入一种新做法：使用 `STL` 中的 `set`。

对于每一组修改操作，我们挨个访问与它有交集的线段，此时便会衍生出四种情况（定义 $\left[L_1,R_1\right]$ 表示新线段，$\left[L_2,R_2\right]$ 为与新线段有交集的线段）：

- 情况一：

![](https://cdn.luogu.com.cn/upload/image_hosting/oduxma3u.png)

对于这种情况 $\left[L_2, R_1\right]$ 部分被新线段更新了，只剩下 $\left[R_1+1,R_2\right]$ 保持原样。
- 情况二：

![](https://cdn.luogu.com.cn/upload/image_hosting/xafynkfe.png)

对于这种情况 $\left[L_1, R_2\right]$ 部分被新线段更新了，只剩下 $\left[L_2,L_1-1\right]$ 保持原样。
- 情况三：

![](https://cdn.luogu.com.cn/upload/image_hosting/opniuth8.png)


对于这种情况原线段全部被更新，直接删除。
- 情况四：

![](https://cdn.luogu.com.cn/upload/image_hosting/tufx5yn1.png)

对于这种情况 $\left[L_1, R_1\right]$ 部分被新线段更新了，剩下 $\left[L_2,L_1-1\right]$ 和 $\left[R_1+1,R_2\right]$ 保持原样。

所以我们可以用 `set` 存储三元组 $\left(l, r, cl\right)$。每加入一个新线段，枚举与这条新线段有交集的线段，分四种情况讨论，在删掉原线段的同时，添加剩余线段（指每个原线段所剩下保持原样的部分）。

对于每一个查询操作，在 `set` 中二分找出它所在的线段，输出该线段的颜色即可。
## 思路：
在本题中，`set` 中存储三元组 $\left(r, l, t\right)$（$r$ 放在第一位是方便二分找位置）。制造每一个部件，相当于新加入一个公差为 $1$ 的等差数列。每一个区间的颜色设置为该等差数列的第一项的值（输入时预处理）。枚举所有与新线段相交的线段，同样分类讨论四种情况，在删掉原线段的同时，添加剩余线段（指每个原线段所剩下保持原样的部分）。

- 情况一：
![](https://cdn.luogu.com.cn/upload/image_hosting/y6cecxue.png)

算出新线段在 $L_2$ 位置的时间 $t_1$，原线段在 $L_2$ 位置的时间 $t_2$，在位置 $\left[L_2,R_1\right]$ 内的机器被启动时都有 $t_1 - t_2 - 1$ 的时间没有启动。

- 情况二：
![](https://cdn.luogu.com.cn/upload/image_hosting/v3v95egk.png)

算出原线段在 $L_1$ 位置的时间 $t_2$，新线段在 $L_1$ 位置的时间 $t_1$，在位置 $\left[L_1,R_2\right]$ 内的机器被启动时都有 $t_1 - t_2 - 1$ 的时间没有启动。

- 情况三：
![](https://cdn.luogu.com.cn/upload/image_hosting/r1d8ja7j.png)

算出原线段在 $L_2$ 位置的时间 $t_2$，新线段在 $L_2$ 位置的时间 $t_1$，在位置 $\left[L_2,R_2\right]$ 内的机器被启动时都有 $t_1 - t_2 - 1$ 的时间没有启动。

- 情况四：
![](https://cdn.luogu.com.cn/upload/image_hosting/et9cr2uj.png)

算出原线段在 $L_1$ 位置的时间 $t_2$，新线段在 $L_1$ 位置的时间 $t_1$，在位置 $\left[L_1,R_1\right]$ 内的机器被启动时都有 $t_1 - t_2 - 1$ 的时间没有启动。

最后对于 $q$ 个安全系数 $s_i$，由于 $s_i$ 的数值很大，我们对其离散化。若安全系数为 $s_i$，则没有被启动的时间大于等于 $s_i$ 的机器都要被检查，所以在添加线段时，我们算出的没有被启动的时间并先暂时在第一个小于等于它的 $s_i$ 所在的位置处存储。最后对贡献数组求后缀和再输出答案。

## AC 代码：
```cpp
#include<bits/stdc++.h>
#define int long long
#define PII pair<int, pair<int, int>>
using namespace std;
const int N = 2e5 + 10;
int n, m, q;
set<PII> st, st2, st3;
int L[N], R[N], s[N], b[N], ans[N];
signed main() {
	cin >> n >> m >> q;
	int t = 1;

	for (int i = 1; i <= m; i++) {
		cin >> L[i] >> R[i];
	}

	for (int i = 1; i <= q; i++) {
		cin >> s[i];
		b[i] = s[i];
	}

	sort(b + 1, b + 1 + q);
	int al = unique(b + 1, b + 1 + q) - b - 1;

	for (int i = 1; i <= m; i++) {
		int l = L[i], r = R[i];
		auto it = st.lower_bound({l, {0, 0}});
//		cout << i << ":\n";
		st2.clear();
		st3.clear();

		for (; it != st.end(); it++) {
			int r2 = (*it).first, l2 = (*it).second.first, t2 = (*it).second.second;
//			cout << l2 << ' ' << r2 << ' ' << t2 << '\n';

			if (l2 > r) {
				break;
			}

			st2.insert(*it);

			if (l2 < l && r2 > r) {
//				cout << 'z' << ":\n";
//				cout << 'a' << ": " << l2 << ' ' << l - 1 << ' ' << t2 << '\n';
//				cout << 'b' << ": " << r + 1 << ' ' << r2 << ' ' << t2 + r - l2 + 1 << '\n';
				st3.insert({l - 1, {l2, t2}});
				st3.insert({r2, {r + 1, t2 + r - l2 + 1}});
				int lx = t2 + l - l2;
//				cout << "val: " << t - lx - 1 << '\n';
				int itt = upper_bound(b + 1, b + 1 + al, t - lx - 1) - b;

				if (itt > 1) {
					itt--;
					ans[itt] += r - l + 1;
				}
			} else if (l2 < l && r2 <= r) {
//				cout << 'x' << ": " << l2 << ' ' << l - 1 << ' ' << t2 << '\n';
				st3.insert({l - 1, {l2, t2}});
				int lx = t2 + l - l2;
//				cout << "val: " << t - lx - 1 << '\n';
				int itt = upper_bound(b + 1, b + 1 + al, t - lx - 1) - b;

				if (itt > 1) {
					itt--;
					ans[itt] += r2 - l + 1;
				}
			} else if (l2 >= l && r2 > r) {
//				cout << 'y' << ": " << r + 1 << ' ' << r2 << ' ' << t2 + r - l2 + 1 << '\n';
				st3.insert({r2, {r + 1, t2 + r - l2 + 1}});
				int rx = t + l2 - l;
//				cout << "val: " << rx - t2 - 1 << '\n';
				int itt = upper_bound(b + 1, b + 1 + al, rx - t2 - 1) - b;

				if (itt > 1) {
					itt--;
					ans[itt] += r - l2 + 1;
				}
			} else {
//				cout << "del\n";
				int lx = t + l2 - l;
//				cout << "val: " << lx - t2 - 1 << '\n';
				int itt = upper_bound(b + 1, b + 1 + al, lx - t2 - 1) - b;

				if (itt > 1) {
					itt--;
					ans[itt] += r2 - l2 + 1;
				}
			}
		}

		st3.insert({r, {l, t}});

		for (auto p : st2) {
			st.erase(p);
		}

		for (auto p : st3) {
			st.insert(p);
		}

		t += r - l + 1;
//		cout << '\n';
	}

	for (int i = al; i >= 1; i--) {
		ans[i] += ans[i + 1];
	}

	for (int i = 1; i <= q; i++) {
		int x = lower_bound(b + 1, b + 1 + al, s[i]) - b;
		cout << ans[x] << ' ';
	}

	return 0;
}

/*
4 3 4
3 4
2 3
1 4
2 2 1 2
*/
```
