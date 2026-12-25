放 D 纯粹是怕前三题放交互会被骂。

可以通过表现来判断是否是 $\verb!aa!$。考虑有 $\verb!aa!$ 的情况。我们发现，$\verb!aa!$ 跟剩下两种基因型杂交会有以下情况：

- 与 $\verb!Aa!$ 杂交，相等概率出现 $\verb!Aa,aa!$，即 $\frac12$ 概率表现为 $\verb!a!$。
- 与 $\verb!AA!$ 杂交，只会出现 $\verb!Aa!$，永远表现为 $\verb!A!$。

于是我们可以用 $\verb!aa!$ 与其余基因型杂交 $k_1$ 次，若出现 $\verb!a!$ 则为 $\verb!Aa!$，否则为 $\verb!AA!$。这部分失误概率为 $2^{-k_1}$。

但是没有 $\verb!aa!$ 这个做法就爆炸了。重新考虑，对原序列两两分组，每一组有 $\{\verb!AA!,\verb!AA!\},\{\verb!Aa!,\verb!Aa!\},\{\verb!AA!,\verb!Aa!\},\{\verb!Aa!,\verb!AA!\}$ 四种可能。还是通过杂交出 $\verb!aa!$ 来判断。有如下方法：

- 两个基因型（我们称为亲代）杂交 $k_2$ 次，得到 $k_2$ 个基因型（我们称为子代）。每个子代再分别与两个亲代各杂交一次。

如果子代里已经有了 $\verb!a!$，那么可以确定这一组是 $\{\verb!Aa!,\verb!Aa!\}$ 了。否则，在子代里很有可能出现 $\verb!Aa!$。此时再与亲代杂交会出现 $\verb!Aa!\times\verb!Aa!$ 的情况，有 $\frac14$ 的概率出现 $\verb!aa!$。若出现了即可直接判定。

由于对于每组两个基因型，我们需要操作 $3k_2$ 次，所以这种方法对于每个基因型的平均操作次数是 $\frac 32 k_2$。他能否达到我们的准确度要求呢？不妨来算一算：

- $\{\verb!AA!,\verb!AA!\}$。此种情况不会误判。
- $\{\verb!Aa!,\verb!Aa!\}$。错误率为 $(\frac34)^{k_2}$。
- $\{\verb!AA!,\verb!Aa!\}$ 或 $\{\verb!Aa!,\verb!AA!\}$。此种情况下，枚举子代中出现的 $\verb!Aa!$ 的个数，得到误判概率为：

$$
\begin{aligned}
&\dfrac1{2^{k_2}}\sum^{k_2}_i\dbinom{k_2}i\left(1-\dfrac14\right)^{k_2i}\\
=&\dfrac1{2^{k_2}}\left(2-\dfrac14\right)^{k_2}\\
=&\left(\dfrac78\right)^{k_2}\\
\end{aligned}
$$

在题目的限制下，$k_2\le 15$。此时光单组的最大误判概率就约为 $0.135$，总共一万多组就直接爆炸了。

有这样一个小优化。在该方法的过程中，判断 $\verb!Aa!$ 出现的标志正是杂交出 $\verb!aa!$。也就是说，若找到一个 $\verb!Aa!$，我们就再也不需要这个方法了，因为我们用这个 $\verb!aa!$ 来判剩下的即可。

然后这个做法就直接对了。为什么呢？因为这个方法是不会将 $\verb!AA!$ 错判的，而判 $\verb!Aa!$ 也只有最多一次判断机会，因为只要判成功了也就造出了一个 $\verb!aa!$，换用有 $\verb!aa!$ 的方法即可。所以乘进概率里面只用乘一次，不会对最终正确率造成多大影响。

最后就是调参了。取 $k_1=22,k_2=15$，操作次数为 $n\times\max(k_1,\frac32k_2)=22.5n\le 4.5\times10^5$，单组数据错误概率约为 $0.135$。本题数据下有 $15$ 个点需要动用此方法，通过概率为 $(1-0.135)^{15}\approx0.123$，期望交 $8$ 次可过。此处估算有较大误差，事实上标程经过五次重复试验得到的期望提交次数是 $3.4$ 次。

```cpp
#include <bits/stdc++.h>

using namespace std;

char query(int k);
void cross(int i, int j);

vector<string> guess(int n) {
	int p = 0, tot = n;
	vector<char> a(n);
	vector<string> ans(n);
	for (int i = 1; i <= n; i++) a[i - 1] = query(i);
	for (int i = 0; i < n; i++) if (islower(a[i])) ans[i] = "aa", p = i + 1;
	if (!p) {
		int pre = 0, f = 0;
		for (int i = 2; i <= n; i += 2) {
			for (int j = 0; j < 15; j++) cross(i - 1, i), a.push_back(query(++tot));
			f = 0;
			for (int j = 1; j <= 15; j++) if (islower(a[tot - j])) { f = 1, p = tot - j + 1; break; }
			if (f) { ans[i - 2] = ans[i - 1] = "Aa"; break; }
			pre = tot, ans[i - 2] = ans[i - 1] = "AA";
			for (int j = 0; j < 15; j++) cross(i - 1, pre - j), a.push_back(query(++tot));
			for (int j = 1; j <= 15; j++) if (islower(a[tot - j])) { f = 1; p = tot - j + 1; break; }
			if (f) { ans[i - 2] = "Aa"; break; }
			for (int j = 0; j < 15; j++) cross(i, pre - j), a.push_back(query(++tot));
			for (int j = 1; j <= 15; j++) if (islower(a[tot - j])) { f = 1; p = tot - j + 1; break; }
			if (f) { ans[i - 1] = "Aa"; break; }
		}
	}
	for (int i = 1; i <= n; i++) {
		if (ans[i - 1] != "") continue;
		for (int j = 0; j < 22; j++) {
			cross(i, p);
			if (islower(query(++tot))) { ans[i - 1] = "Aa"; break; }
		}
		if (ans[i - 1] == "") ans[i - 1] = "AA";
	}
	return ans;
}
```
