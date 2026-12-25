超级好的一道题，吹爆！

这个报告希望可以更加详细明确的探讨一下这道题的思维过程，欢迎各位来探讨交流 qwq

---
首先我们战术观察一下这道题目。Democy 子曰，字典序最小就是贪心，所以我们这道题的大框架就是贪心。我们看到这个交换很有意思，$a_n$ 和 $a_{\lfloor\frac{n}{2}\rfloor}$ 换。。如果你二叉树学的很扎实或者做过相似的题目（举个例子[这题](https://www.luogu.com.cn/problem/P2606)）那么我们就会想到把它放到一个完全二叉树上去。那么每次交换操作就是交换一个儿子和父亲了。

现在我们已经确定了大框架：在完全二叉树上跑贪心。

---
然后我们继续深入思考。

这道题让我们字典序最小，其实是什么？是我从上到下从左到右把每个点的值串下来的最小字典序。

每次交换儿子和父亲，而且是从 $i = 2\sim n$ 这样依次交换，放到完全二叉树上，就是从上到下，从左到右的交换。

拿样例举例子，像这样：
[![pCvOFRx.png](https://s1.ax1x.com/2023/07/27/pCvOFRx.png)](https://imgse.com/i/pCvOFRx)

这道题的操作是交换，从上到下从左到右交换自己的父亲，这有什么性质？我们可以把一个点通过它的儿子们不断的交换交换交换到下面去，但是不可能把它通过儿子交换上来，这就颇有几分“不同层之间互不干扰”的意味（当然还是有一定干扰的）。在不同子树之间又是基本上互不影响的，我们可以根据不同的子树划分子问题。这就启发我们每次考虑一个父亲和它的两个儿子，然后递归下去。像这样
[![pCvO0Wq.png](https://s1.ax1x.com/2023/07/27/pCvO0Wq.png)](https://imgse.com/i/pCvO0Wq)

由于我们不可能把 A 点换上去，所以一个子树是基本独立的。然后呢？我们肯定会考虑 B，C 怎么换。这一共有四种换发
1. 不换
2. B 换 C 不换
3. B 不换 C 换
4. B，C 都换。

通过手玩不难找到这四种情况对应的序列
1. A-B-C
2. B-A-C
3. C-B-A
4. C-A-B

为了字典序最小，首先根肯定要最小，这很容易理解。也就是说，如果 $a(A)$ 或 $a(B)$ 是 $a(A), a(B), a(C)$ 三者中的最小者，那么我们可以直接确定。但是 $C$ 呢？A，B 可以在子树中继续交换，这就不简单了。因为我们并不知道 A 和 B 放在哪。我们来幻想一下 A 在左子树 B 在右子树和 A 在右 B 在左的情况。画一下图

[![pCvXi7Q.png](https://s1.ax1x.com/2023/07/27/pCvXi7Q.png)](https://imgse.com/i/pCvXi7Q)

我们会发现这样一点，我们只需要知道 A，B 在左右子树中最优能在哪个位置就好了。这个位置是在整个二叉树中的编号。我们肯定希望这里面小的的编号小。不妨设 $a(A) < a(B)$。令 $a(A)$ 在左子树的最优位置是 $pos1$，在右边的是 $pos2$。如果 $pos1 < pos2$ 就让 A 去左边，反之去右边。$a(A) > a(B)$ 同理。

那么我们怎么求这个 $pos1$ 和 $pos2$ 呢？这个子问题让我们很想 dp 一下（雾，我们可以定义 $f(u, val)$ 代表以编号 $u$ 为根的子树根节点的值变成了 $val$ 后，$val$ 所处的最优位置。这个问题可以通过上面的策略解决。这样一个 $val$ 只可能出现在 $u$ 的祖先上，所以一共只有 $O(n\log_2 n)$ 种状态，记忆化一下时间复杂度 $O(n\log2_n)$。这样说很笼统，但是重新叙述一遍又太累赘，所以具体看代码吧 awa

```cpp
#include <bits/stdc++.h>
using namespace std;
const int MAXN = 4e5;
int a[MAXN + 10], n;
unordered_map <int, unordered_map <int, int> > f;
int getpos(int now, int val) {
	if(!a[2 * now]) return now;
	if(!a[2 * now + 1]) {
		if(a[2 * now] < val) return 2 * now;
		else return now;
	}
	if(f[now][val]) return f[now][val];

	int A = val, B = a[2 * now], C = a[2 * now + 1];
	if(A < B && A < C) return f[now][val] = now;
	else if(B < A && B < C) return f[now][val] = getpos(2 * now, val);
	else {
		if(A < B) return f[now][val] = min(getpos(2 * now, val), getpos(2 * now + 1, val));
		else {
			if(getpos(2 * now, B) > getpos(2 * now + 1, B))
				return f[now][val] = getpos(2 * now, val);
			else return f[now][val] = getpos(2 * now + 1, val);
		}
	}
	return f[now][val];
}
void dfs(int now) {
	if(!a[2 * now]) return ;
	if(!a[2 * now + 1]) {
		if(a[now] > a[2 * now]) swap(a[now], a[2 * now]);
		return ;
	}
	int &A = a[now], &B = a[2 * now], &C = a[2 * now + 1];
	if(A < B && A < C) dfs(2 * now), dfs(2 * now + 1);
	else if(B < A && B < C) {
		swap(A, B);
		dfs(2 * now), dfs(2 * now + 1);
	}
	else {
		int aa = A, bb = B, cc = C;
		if(getpos(2 * now, min(A, B)) < getpos(2 * now + 1, min(A, B))) B = min(aa, bb), C = max(aa, bb);
		else B = max(aa, bb), C = min(aa, bb);
		a[now] = cc;
		dfs(2 * now), dfs(2 * now + 1);
	}
	return ;
}
void init() {
    scanf("%d", &n);
	for(int p = 1; p <= n; p++)
		scanf("%d", &a[p]);

	dfs(1);
	for(int p = 1; p <= n; p++)
        printf("%d ", a[p]);
}
int main() {
	init();
}
```
