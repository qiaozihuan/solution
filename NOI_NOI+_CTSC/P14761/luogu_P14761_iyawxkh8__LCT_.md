本题解统一用红色括号表示插入的括号，用黑色括号表示之前已经有的括号。
## 分析
假设你会文艺平衡树。

那么难点就不在单点插入，而是在统计有多少个括号的配对会改变。

注意到只有插入的括号在某一个之前的配对中间的时候才会需要改变。这个条件是充要的。

为什么呢？

::::success[证明]
- 如果这个括号的配对中不插入括号，那么配对不改变。
  - 显然。插入都没有影响你去乱改配对干什么？
- 如果这个括号的配对中间插入了括号，那么配对改变。
  - 插入前括号时，都可以抽象为这个情况：$(\color{red})\color{black})$。那么前括号配对会配到插入的后括号，后面的括号就到前面去找配对了。
  - 插入后括号的时候，都可以抽象为这个情况：$(\color{red}(\color{black})$。此时后扩跑配对会配对到插入的前括号，前面的括号就到后面去找配对了。
  - 综上，如果一个括号配对的中间插入了一个新括号，那么配对会改变。
::::

还有，假如左右括号都被插到了这个配对里面，那么是这个情况：$(\color{red}()\color{black})$。容易发现左右括号的配对不应该改变。

于是，关键在于找到有多少个配对的括号中间有且仅有一个插入的括号。

首先发现，由于这个配对的括号包含并且只包含一个插入的括号，所以肯定这个配对中有一个括号是在插入的左括号和右括号之间的。即位置关系必须是 $(\color{red}(\color{black})\color{red})$ 或者 $\color{red}(\color{black}(\color{red})\color{black})$。

于是只需要统计插入的左右括号中间有多少个没有配对上的括号。

我们使用一个括号串转到数列上的技巧，也就是把前括号作为 $1$，后括号作为 $-1$。比如下面这个括号序列：$)()(($ 转换为数列就是 $-1,1,-1,1,1$。

有了这个数列，我们该怎么统计里面有多少个没配对上的括号呢？其实令前缀和最小值为 $q_{\min}$，后缀和最大值为 $h_{\max}$，那么 $-q_{\min}+h_{\max}$ 就是答案。

比如上面的括号序列的前缀和是 $-1,0,-1,0,1$，后缀和是 $1,2,1,2,1$。那么有 $q_{\min}=-1,h_{\max}=2$，所以没有配对上的括号数量就是 $3$！正好与括号串相符。下面会给一个证明：

::::success[证明]
- $q_{\min}$ 表示不能配对的后括号个数。
  - 下面讨论的是前缀和第 $i$ 项的值非正的情况。
  - 如果前缀和的第 $i$ 项的值为 $x$，那么在 $[1,i]$ 区间内后括号比前括号多 $-x$ 个。这一点可以从之前转序列的性质很显然的推出。
  - 在序列 $[1,i]$ 区间内，有前缀和的第 $i$ 项个右括号不能和任何一个左括号配对。这一点很容易发现，由于所有的左括号都会和一个右括号配对。
  - 于是我们想要找到尽量多的右括号不配对，而这里前缀和会被转成是负的，当然是越小越好，故得证。
- 对于 $h_{\max}$ 的证明与上面类似，大家可以自己证一下，我就不赘述了。
::::

前缀和最小值，后缀和最大值，单点插入都可以用文艺平衡树维护，剩下的就只有敲代码了~
```cpp
#include <bits/stdc++.h>
#define endl '\n'
using namespace std;
const int N = 4e5 + 10;
struct node {
	int lc, rc, siz, fix, val;
	int h_max, q_min, sum; 
} t[N];
int root, tot;
int newn(int x) {
	tot++;
	t[tot].fix = rand();
	t[tot].lc = t[tot].rc = 0;
	t[tot].h_max = max(0, x);
	t[tot].q_min = min(0, x);
	t[tot].siz = 1;
	t[tot].val = t[tot].sum = x;
	return tot; 
}
void pushup(int x) {
	t[x].siz = t[t[x].lc].siz + t[t[x].rc].siz + 1;
	t[x].sum = t[t[x].lc].sum + t[t[x].rc].sum + t[x].val;
	t[x].h_max = max(
		t[t[x].rc].h_max,
		t[t[x].rc].sum + t[x].val + t[t[x].lc].h_max
	);
	t[x].q_min = min(
		t[t[x].lc].q_min,
		t[t[x].lc].sum + t[x].val + t[t[x].rc].q_min
	);
}
void split(int u, int x, int &L, int &R) {
	if(!u) return L = R = 0, void();
	if(t[t[u].lc].siz + 1 <= x) {
		L = u;
		split(t[u].rc, x - t[t[u].lc].siz - 1, t[u].rc, R);
	} else {
		R = u;
		split(t[u].lc, x, L, t[u].lc);
	}
	pushup(u);
}
int merge(int L, int R) {
	if(!L || !R) return L + R;
	if(t[L].fix <= t[R].fix) {
		t[L].rc = merge(t[L].rc, R);
		pushup(L);
		return L;
	}
	t[R].lc = merge(L, t[R].lc);
	pushup(R);
	return R; 
}
void insert(int pos, int val) {
	int L, R;
	split(root, pos, L, R);
	root = merge(merge(L, newn(val)), R);
}
int cal(int l, int r) {
	if(l > r) return 0;
	int L, R, mid;
	split(root, l - 1, L, R);
	split(R, r - l + 1, mid, R);
	int res = -t[mid].q_min + t[mid].h_max;
	root = merge(merge(L, mid), R);
	return res;
} 
int n, l, r;
int main() {
	srand(time(0));
	ios :: sync_with_stdio(0);
	cin.tie(0); cout.tie(0);
	cin >> n;
	for(int i = 1; i <= n; i++) {
		cin >> l >> r;
		cout << cal(l + 1, r) * 2 << endl;
		insert(r, -1);
		insert(l, 1);
	}
	return 0;
}
```
