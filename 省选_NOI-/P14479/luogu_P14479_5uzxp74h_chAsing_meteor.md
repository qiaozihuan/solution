首先你会发现至多 $\lfloor\log_2 n\rfloor$ 次操作后就会的到原序列，否则无解。

我们先进行基础转化，把题目的操作转化为对 $a$ 的划分。

我们先试着 dp，我们定义状态 $f_i$ 为进行若干次操作后，结尾为 $i$ 的方案数，转移就是：$f_i=\max(f_{i-1},f_{\lfloor\frac{i}{2}\rfloor}+dis(a[1,\lfloor\frac{i}{2}\rfloor],a[\lfloor\frac{i}{2}\rfloor+1,n]))$，其中 $dis(A,B)$ 表示将 $B$ 插在 $A$ 后面是否会造成贡献，这个暴力做是 $O(n^2)$ 的，不过数据极其水，所以如果找到一个满足两个相等的就退出，是可以通过的。（这个不确定，反正这个做法所有的非优化成正确复杂度的优化方式都可以卡 T）。

这个东西感觉很难优化，因为你发现题目的判断条件很难做，就算使用随机化优化后复杂度至少要 $O(qnk\sqrt n)$，其中 $k$ 是增加正确率的常数，大致需要 $40$。

于是启发我们去贪心，我们猜测一个结论，如果我们按照题意模拟，我们每次都会贪心的选择最近的满足可以造成贡献的点结束，如果没有则退出，但请注意，我们每次确定的那一个点是上一个序列的右端点而不是这一次的。

:::info[Proof]
首先先证明如果要造成贡献，这么做最优：我们发现，如果额外往右拓展，是没有必要的，因为那样只是缩小了我们下一次能造成贡献的概率。

然后证明如果中间夹着一个不造成贡献的，一定不优：我们发现，如果这样，你不如上一个的右端点拓展一下。
:::

我们考虑如何找到最前的一个这样的点。不难发现这样的一个点 $k$ 满足：$\exist~i,j\in[1,n]\wedge Z$ 满足 $j-i=k,a_i=a_j,i\le k$。

于是我们将所有相同的点放入一个 vector，然后每次二分找到最小的大于最低限度（即要能满足序列长度翻倍）的点，然后取最小值即可。直接这么做是 $O(qn\log^2 n)$ 的。

然后我们发现把二分换成双指针可以做到 $O(qn\log n)$。

这个时候就很难从优化找最小 $k$ 入手了，感觉很难办。

但是我们发现，我们并没有很好的利用需要满足 $i\le k$ 这个限制，我们总感觉，由于顺序枚举我们不知道 $k$ 的上界，所以没办法优化，于是考虑倒序枚举。

倒序枚举之后，你会发现我们要找最大的 $k$，具体细节没什么变化，但是，由于要满足 $i\le k$，而 $k$ 每次最少减半，因此 $i$ 的数量每次也会减半，而 $j\le 2k$，所以 $j$ 的数量每次也会减半，所以复杂度是 $O(q\sum_{i=0}^{\lfloor\log n\rfloor} 2^i)=O(qn)$。

实现上的话，你不能每次枚举所有可能取值，而是应当枚举下标，维护每个数下一个跟他值相同的数，然后双指针跳动。

:::info[删除快读及头文件后的 code]
```cpp
const uni N = 1e6 + 8;
uni n, q, m, l, r, a[N], b[N], cnt[N], nxt[N], lst[N], k[N];
vector<uni> vec[N];

inline uni get(uni x) {
	uni ans = l - 1;
	for (uni i = l; i <= x; ++i) {
		if (!k[a[i]]) k[a[i]] = i;
		while (nxt[k[a[i]]] - i + l - 1 <= x) k[a[i]] = nxt[k[a[i]]];
		if (i > k[a[i]] - i + l - 1) continue;
		ans = max(ans, k[a[i]] - i + l - 1);
	}
	for (uni i = l; i <= x; ++i) k[a[i]] = 0;
	return ans;
}

inline uni solve() {
	uni p = r, res = 0;
	while (p >= l) {
		uni t = get((l + p - 1) >> 1);
		if (t >= l) {
			p = t;
			++res;
		} else break;
	}
	return res;
}

int main() {
	fio >> n >> q;
	for (uni i = 1; i <= n; ++i) fio >> a[i];
	fill(lst, lst + n + 1, n + n);
	for (uni i = n; i; --i) {
		nxt[i] = lst[a[i]];
		lst[a[i]] = i;
	}
	for (uni i = 1; i <= q; ++i) {
		fio >> l >> r;
		fio << solve() << '\n';
	}
	return 0;
}
```
:::
