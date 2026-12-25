看到这题目类似一个距离之类的返回，考虑把 $a_i$ 视为一个位于 $a_i$ 的点，每次询问两个两点间距离相加。

由于是排列，所以这 $n$ 个点是相邻的。

考虑三个点 $A,B,C$，我们询问 $AB+BC,BC+AC,AB+AC$，可以用三次询问确定出这三个点之间的位置关系，具体的，如果 $AB+BC$ 最小，则 $A,C$ 位于两端而 $B$ 在中间，且 $AC=AB+BC$，若 $BC+AC,AB+AC$ 最小也类似。

于是每两个点对的距离关系都是确定的，相对位置关系只有左右无法确定，考虑直接钦定一个左端。

设询问得出的三个点两端的左边为 $L$，右侧的为 $R$，之间距离为 $len$，我们用 $n$ 次 $DL+LR$ 询问可以得出 $DL$，然后我们考虑会有一些距离出现次数为 $2$，一些出现次数为 $1$，类似下图。

![](https://cdn.luogu.com.cn/upload/image_hosting/eq17k7zy.webp)

这些出现次数为一的点位置关系是统一的，询问一次即可，但这些出现次数为二的不好处理，我们希望出现次数为二的尽可能少。

我们发现如果 $len$ 很大的时候，出现次数为二的距离会很小，像这样。

![](https://cdn.luogu.com.cn/upload/image_hosting/1icdkrwr.webp)

出现次数为二的看起来需要一次询问来确定一个点的距离，另一个点也随之确定了，一次询问就是问 $DR+LR$，减去 $len$ 即能得出 $DR$，在 $len$ 比较大的时候距离 $R$ 距离大于 $LR$ 那这个点就在 $L$ 左边。这样的询问最多需要 $n-len$ 次，加上前面问的 $n$ 次于是询问次数最大是 $(n-len)+n=2n-len$。

给的询问次数是 $100000$，我们钦定 $len \geq \frac{4n}{5}$，于是现在需要的次数是 $\frac{6n}{5}=96000$。

那有人就问了还剩 $4000$ 次询问用来干啥呢？我们注意到前面需要得出一个长度大于 $\frac{4n}{5}$ 的区间，$4000$ 次询问用来随到这个区间，大概有 $\frac{1}{50}$ 概率随到的区间长度大于 $\frac{4n}{5}$，而每次随机区间需要3次询问，于是我们有大概 $1333$ 询问次数，随不到的概率是 $(\frac{49}{50})^{1333}≈2 \times 10^{-12}$，我认为这不太可能通不过。

！？代码？！

~~~cpp
#include <bits/stdc++.h>
using namespace std;

int mdf[10];

int query (int i, int j, int k);

mt19937 myrand(time(NULL));

vector<int> w[80005];
int _p[160005], l, r;
	
vector<int> solve (int n, int sid) {
	l = r = 80002;
	vector<int> ans;
	while (1) {
		int a = myrand() % n + 1, b = myrand() % n + 1, c = myrand() % n + 1;
		if (a == b || a == c || b == c) continue;
		int qabc = query(a, b, c), qbca = query(b, c, a), qcab = query(c, a, b);
		if (min(min(qabc, qbca), qcab) >= n * 4 / 5) {
			long long len = min(min(qabc, qbca), qcab);
			if (qbca == len) c = a, a = b;
			if (qcab == len) a = c, c = b;
			for (int i = 1; i <= n; i++) {
				if (i != a && i != c) {
					int q = query(i, a, c) - len;
					w[q]. push_back(i);
				}
				if (i == c) w[len]. push_back(i);
			}
			int flag = 0;
			_p[l] = a;
			for (int i = 1; i <= n; i++) {
				if (w[i]. empty()) break;
				if (w[i]. size() == 2) {
					if (w[i][0] == c) _p[++r] = c, _p[--l] = w[i][1];
					else {
						int q = query(w[i][0], c, a) - len;
						if (q > len) _p[--l] = w[i][0], _p[++r] = w[i][1];
						else _p[++r] = w[i][0], _p[--l] = w[i][1];
					}
				} else {
					if (!flag) {
						int q = query(w[i][0], c, a) - len;
						if (q > len) flag = 1;
						else flag = 2;
					}
					if (flag == 1) _p[--l] = w[i][0];
					else _p[++r] = w[i][0];
				}
			}
			ans. resize(n);
			for (int i = l; i <= r; i++) ans[_p[i] - 1] = i - l + 1;
			break;
		}
	}
	return ans;
}
~~~
