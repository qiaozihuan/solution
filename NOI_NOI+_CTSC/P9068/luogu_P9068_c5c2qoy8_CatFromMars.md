奶龙题，但是因为我奶龙了导致被卡了很久 TAT

首先考虑不带修的本质不同逆序对数。为了保证不重不漏，我们不难想到以权值为更优先的关键字。更具体的，对于值 $x$ 我们令它在序列中第一次出现在位置 $fir_x$ 上，最后一次出现在位置 $lst_x$ 上。如果存在 $x > y, fir_x < lst_y$，那么就会产生 $(x, y)$ 的一个逆序对。

接下来我们考虑带修。因为我们只关心 $fir, lst$，所以可以在修改的时候用 set 维护 $fir, lst$ 的修改情况。对于 $x$，它每一个阶段的 $fir_x, lst_x$ 都会有一个“存在时间”，在第一次修改的时候和被更新的时候，我们要分别加上和减去它的贡献。我们记录这样一个多元组 $(ope, bgt, edt, pos, val)$，其中 $pos$ 代表值，$val$ 代表所在位置，也就是 $fir_{pos}$ 或者 $lst_{pos}$（这里似乎有点反人类……），$[bgt, edt]$ 是 $val$ 存在的时间，$ope$ 代表是 $fir$ 还是 $lst$，规定 $ope = 0$ 是 $fir$，$ope = 1$ 是 $lst$。

我们考虑一次修改产生的贡献。在时刻 $t$，如果要 $ope_x = 0, ope_y = 1$，$x$ 对 $y$ 产生贡献，那么要求 $pos_x > pos_y, bgt_x \le t \le edt_x, val_x < val_y$，$t \in \{bgt_y, edt_y\}$。这是一个显然的三维偏序板子，不过中间的 $bgt_x \le t \le edt_x$ 似乎不太好做。以 $t = bgt_y$ 为例，第一维 $pos$ 排序，第二维先按照 $bgt$ 从小到大排序，树状数组维护 $val$ 这一维度。将加入的 $x$ 按照 $edt$ 从小到大排序放到一个集合里面。每次把 $edt$ 已经无法包含的情况踢掉就行。$t = edt_y$ 将 $bgt, edt$ 在时间区间上对称一下即可。

还有 $y$ 对 $x$ 的贡献，同理。跑四遍三维偏序即可。因为我奶龙症犯了，卡常了很久。实现比较丑陋 QAQ。

```cpp
#include <bits/stdc++.h>
#define LL long long
using namespace std;
const int N = 2e5;
int n, q;
set <int> S[N + 10];
LL Ans[N + 10];
int fir[N + 10], lst[N + 10], lasta[N + 10], lastb[N + 10], sum[N + 10], a[N + 10], tot = 0;
inline int read() {
	int k = 0;
	char ch = getchar();
	while(ch < '0' || ch > '9') ch = getchar();
	while(ch >= '0' && ch <= '9') {
		k = k * 10 + ch - '0';
		ch = getchar();
	}
	return k;
}

int tmp[11], len = 0;
bool flag = 0;
inline void write(LL x) {
	len = 0;
	if(!x) {
		putchar('0');
		return ;
	}
	while(x) tmp[++len] = x % 10, x /= 10;
	for(int i = len; i >= 1; i--) putchar(char(tmp[i] + '0'));
}
struct node {
	int ope;
	int bgt, edt;
	int pos;
	int val;
	int ans[2];
} Q[N * 2 + 10], T[N * 2 + 10];
inline bool cmp1(node &x, node &y) {
	 if(x.pos == y.pos) return x.val > y.val;//特别注意排序关键字问题，这样的话 pos 相等的时候就不会产生相互影响了
	 else return x.pos > y.pos;
}

inline int lowbit(int x) {
	return x & (-x);
}
inline void upd(int pos, int val) {
	while(pos <= n) 
		sum[pos] += val, pos += lowbit(pos);
}
inline int qry(int pos) {
	int rest = 0;
	while(pos)
		rest += sum[pos], pos -= lowbit(pos);
	return rest;
}
int choice = 0;
namespace d1 {
	struct piar {
		int edt, val;
		inline bool operator < (const piar &other) const {
			return edt > other.edt;
		}
	};
	inline bool cmp2(node &x, node &y) {
		if(x.bgt != y.bgt) return x.bgt < y.bgt;
		else return x.edt > y.edt;
	}
	inline void divide(int l, int r) {
		if(l >= r) return ;
		int mid = (l + r) >> 1;
		divide(l, mid);
		divide(mid + 1, r);
		priority_queue <piar> in;
		int j = l;
		vector <int> qj;
		for(int i = mid + 1; i <= r; ++i) {
			if(!Q[i].ope) continue;
			if(!flag && !Q[i].bgt && Q[i].ope && choice == 0) continue;
			while(j <= mid && Q[j].bgt <= Q[i].bgt) {
				if(Q[j].ope == 0) {
					in.push((piar){Q[j].edt, Q[j].val});
					upd(Q[j].val, 1);
				}
				++j;
			}	
			while(!in.empty()) {
				piar t = in.top();
				int x = t.edt;
				if(x < Q[i].bgt) {
					int y = t.val;
					upd(y, -1);
					in.pop();
				}
				else break;
			}
			
			Q[i].ans[choice] += qry(Q[i].val - 1);
		}
		
		while(!in.empty()) {
			piar t = in.top();
			int x = t.edt;
			int y = t.val;
			upd(y, -1);
			in.pop();
		}
		j = l;
		int tot = l;
		for(int i = mid + 1; i <= r; ++i) {
			while(j <= mid && cmp2(Q[j], Q[i])) T[tot++] = Q[j], ++j;
			T[tot++] = Q[i];
		}
		while(j <= mid) T[tot++] = Q[j], ++j;
		for(int i = l; i <= r; ++i) Q[i] = T[i];
	}
	inline void init() {
		sort(Q + 1, Q + tot + 1, cmp1);
		divide(1, tot);
	}
}
namespace d2 {
	inline void init() {
		flag = 1;
		sort(Q + 1, Q + tot + 1, cmp1);
		for(int i = 1; i <= tot; ++i) {
			Q[i].bgt = N - Q[i].bgt;
			Q[i].edt = N - Q[i].edt;
			swap(Q[i].bgt, Q[i].edt);
		}
		choice = 1;
		d1::divide(1, tot);
	}
}
namespace t1 {
	inline void init() {
		for(int i = 1; i <= tot; ++i) {
			Q[i].bgt = N - Q[i].bgt;
			Q[i].edt = N - Q[i].edt;
			swap(Q[i].bgt, Q[i].edt);
			Q[i].ope ^= 1;
			Q[i].pos = n - Q[i].pos + 1;
			Q[i].val = n - Q[i].val + 1;
		}
		sort(Q + 1, Q + tot + 1, cmp1);
		choice = 0;
		d1::divide(1, tot);
	}
}
namespace t2 {
	inline void init() {
		for(int i = 1; i <= tot; ++i) {
			Q[i].bgt = N - Q[i].bgt;
			Q[i].edt = N - Q[i].edt;
			swap(Q[i].bgt, Q[i].edt);
		}
		sort(Q + 1, Q + tot + 1, cmp1);
		choice = 1;
		d1::divide(1, tot);
		for(int i = 1; i <= tot; ++i) {
			Q[i].bgt = N - Q[i].bgt;
			Q[i].edt = N - Q[i].edt;
			swap(Q[i].bgt, Q[i].edt);
		}
	}	
}
int main() {
	n = read();
	for(int i = 1; i <= n; ++i) 
		a[i] = read(), S[a[i]].insert(i);
	
	for(int i = 1; i <= n; ++i) {
		if(!S[i].empty()) {
			fir[i] = (*S[i].begin());
			lst[i] = (*S[i].rbegin());
			
			++tot;
			Q[tot].bgt = 0, Q[tot].edt = N;
			Q[tot].ope = 0, Q[tot].pos = i;
			Q[tot].val = fir[i];
			lasta[i] = tot;
			
			++tot;
			Q[tot].bgt = 0, Q[tot].edt = N;
			Q[tot].ope = 1, Q[tot].pos = i;
			Q[tot].val = lst[i];
			lastb[i] = tot;
		}
	}
	
	q = read();
	int x, y, pos, ff = 0, ll = 0;
	for(int i = 1; i <= q; ++i) {
		x = read(), y = read();
		pos = a[x];
		
		set <int>::iterator it = S[pos].lower_bound(x);
		S[pos].erase(it);
		if(S[pos].empty()) {
			Q[lasta[pos]].edt = Q[lastb[pos]].edt = i - 1;
			fir[pos] = lst[pos] = lasta[pos] = lastb[pos] = 0;
		}
		else {
			ff = (*S[pos].begin());
			ll = (*S[pos].rbegin());
			if(ff != fir[pos]) {
				Q[lasta[pos]].edt = i - 1;
				++tot;
				Q[tot].ope = 0, Q[tot].bgt = i, Q[tot].edt = N;
				Q[tot].pos = pos, Q[tot].val = ff;
				fir[pos] = ff;
				lasta[pos] = tot;
			}
			if(ll != lst[pos]) {
				Q[lastb[pos]].edt = i - 1;
				++tot;
				Q[tot].ope = 1, Q[tot].bgt = i, Q[tot].edt = N;
				Q[tot].pos = pos, Q[tot].val = ll;
				lst[pos] = ll;
				lastb[pos] = tot;
			}
		}
		a[x] = y;
		S[y].insert(x);
		ff = (*S[y].begin());
		ll = (*S[y].rbegin());
		if(ff != fir[y]) {
			Q[lasta[y]].edt = i - 1;
			++tot;
			Q[tot].ope = 0, Q[tot].bgt = i, Q[tot].edt = N;
			Q[tot].pos = y, Q[tot].val = ff;
			fir[y] = ff;
			lasta[y] = tot;
		}
		if(ll != lst[y]) {
			Q[lastb[y]].edt = i - 1;
			++tot;
			Q[tot].ope = 1, Q[tot].bgt = i, Q[tot].edt = N;
			Q[tot].pos = y, Q[tot].val = ll;
			lst[y] = ll;
			lastb[y] = tot;
		}
	}
	d1::init();
	d2::init();
	t1::init();
	t2::init();
	for(int i = 1; i <= tot; ++i) {
		if(Q[i].bgt == 0 && Q[i].ope == 0) continue;
		Ans[Q[i].bgt] += (1LL) * Q[i].ans[0];
	}
	for(int i = 1; i <= tot; ++i)
		if(Q[i].edt + 1 <= q)
			Ans[Q[i].edt + 1] -= (1LL) * Q[i].ans[1];//在删除的下一刻后才会产生影响
	write(Ans[0]), putchar('\n');
	for(int i = 1; i <= q; ++i)
		Ans[i] += Ans[i - 1], write(Ans[i]), putchar('\n');
}
```
