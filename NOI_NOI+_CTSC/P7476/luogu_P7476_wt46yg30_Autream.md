## 题意简述
维护 $n$ 个可重集，需要支持 $3$ 种操作：
- 区间插入一个数。
- 区间删除最大值，如有重复，只删除一个。
- 区间查询最大值。
## 题目分析
可以先想想 10 pts 的暴力怎么打：对于每一个位置开一个堆，然后在 $[l, r]$ 上直接修改。
区间操作自然而然地就会想到线段树。

开一颗线段树，需要维护最大值，以及每个区间的可重集，其中可重集可以配合大根堆实现区间最大值。

如果没有删除操作这道题就很方便，使用标记永久化，在遍历到每个点时把父亲插入的最大的值传下来。

接下来考虑如何处理删除操作。

显然，我们需要首先求出区间最大值，然后在线段树递归时对于每个满足被删的需求的区间分类讨论（设树上的区间为 $[l, r]$，询问给出的区间为 $[x,y]$）：
- 如果 $[l, r] \subseteq [x, y]$，那么直接弹出堆顶，上传最大值即可。
- 否则，区间 $[l, x) \cup (y,r]$ 就会被多删，此时可以调用区间加的函数把多删的加回来。

均摊时间复杂度 $O(n \log ^2 n)$。
## AC Code
```cpp
// Problem: P7476 「C.E.L.U-02」苦涩
// Contest: Luogu
// URL: https://www.luogu.com.cn/problem/P7476#submit
// Memory Limit: 256 MB
// Time Limit: 2000 ms
// Date: 2024/11/26 15:26:01
// Author: Li_Feiy
#include <bits/stdc++.h>
#define mem(a, x) memset(a, x, sizeof a)
#define CI const int
int read() {
	char ch = getchar();
	int r = 0, w = 1;
	while(ch < '0' || ch > '9') w = ch == '-' ? -1 : w, ch = getchar();
	while(ch >= '0' && ch <= '9') r = (r << 3) + (r << 1) + (ch ^ 48), ch = getchar();
	return r * w;
}

void print(int x) {
	if(x < 0) putchar('-'), x = -x;
	if(x >= 10) print(x / 10);
	putchar(x % 10 + '0');
}template<typename ...Args>
void print(int s, Args... args) { print(s), print(args...); }

void printl(int x) { print(x), putchar('\n'); }
template<typename ...Args>
void printl(int s, Args... args) { printl(s), printl(args...); }

void printk(int x) { print(x), putchar(' '); }
template<typename ...Args>
void printk(int s, Args ... args) { printk(s), printk(args...); }
CI N = 4e5 + 5;
int n, m;
struct Segment_Tree {
#define ls k << 1
#define rs k << 1 | 1
	std::priority_queue<int> s[N << 2];
	int ma[N << 2];
	Segment_Tree() { mem(ma, -1); }
	void pushup(int k) { ma[k] = std::max({ ma[ls], ma[rs], s[k].empty() ? -1 : s[k].top() }); }
	void update_add(int x, int y, int v, int k = 1, int l = 1, int r = n) { // 区间加
		if(y < l || x > r) return ;
		if(x <= l && r <= y) {
			s[k].push(v), ma[k] = std::max(ma[k], v); // 相当于打上一个值为 v 的标记
			return ;
		}
		int mid = l + r >> 1;
		if(x <= mid) update_add(x, y, v, ls, l, mid);
		if(y > mid) update_add(x, y, v, rs, mid + 1, r);
		pushup(k);
	}
	void update_minus(int x, int y, int v, int k = 1, int l = 1, int r = n) {
		if(y < l || x > r || ma[k] < v) return ;
		if(!s[k].empty() && s[k].top() == v) {
			s[k].pop();
			if(l < x) update_add(l, x - 1, v); // 删除多加的部分
			if(r > y) update_add(y + 1, r, v);
			pushup(k);
			return ;
		}
		int mid = l + r >> 1;
		if(x <= mid) update_minus(x, y, v, ls, l, mid);
		if(y > mid) update_minus(x, y, v, rs, mid + 1, r);
		pushup(k);
	}
	int query(int x, int y, int k = 1, int l = 1, int r = n) {
		if(y < l || x > r) return -1;
		if(x <= l && r <= y) return ma[k];
		int mid = l + r >> 1, ans = s[k].empty() ? -1 : s[k].top(); // 标记永久化的标记下传
		if(x <= mid) ans = std::max(ans, query(x, y, ls, l, mid));
		if(y > mid) ans = std::max(ans, query(x, y, rs, mid + 1, r));
		return ans;
	}
#undef ls
#undef rs
} st;
signed main() {
	n = read(), m = read();
    while(m --){
		int op = read(), l = read(), r = read();
        if(op == 1) st.update_add(l, r, read());
        else if(op == 2) {
            int ma = st.query(l, r);
            if(~ma) st.update_minus(l, r, ma);
        } else printl(st.query(l, r));
    }
	return 0;
}
```
