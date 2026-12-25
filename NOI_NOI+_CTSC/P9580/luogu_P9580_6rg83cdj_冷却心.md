让他们见识一下吧，线性基！

为了方便叙述，这里称最后异或和为零为失败，非零则胜利。

记 $f_{i,x}$ 表示取完前 $i$ 个数字，总异或和为 $x$ 的状态是否**必败**。初始 $f_{n,0}=1$。转移：

- 对于 $b_i=0$，转移有 $f_{i,x}= f_{i,x}\wedge f_{i+1,x \oplus a_i}$；
- 对于 $b_i=1$，转移有 $f_{i,x}=f_{i,x}\vee f_{i+1,x\oplus a_i}$。

观察这个转移。不妨考察 $S_i$ 表示 $f_{i,x}=1$ 的异或和 $x$ 集合。从后往前考虑，$S_n=\{0\}$，碰到一个 $b_i=0$，$S$ 扩大为其中的数异或上 $a_i$ 的集合与原集合的并集。直到碰到一个 $b_p=1$，首先能发现 $S$ 是一堆 $a_i$ 构成的线性基，如果当前的 $a_p$ 能在线性基中表示，那么显然对于任意 $S$ 之内的 $x$，$x \oplus a_p$ 也在 $S$ 内，对于不在 $S$ 中的 $x$，$x\oplus a_p$ 也不在 $S$ 内，换言之，$S$ 没有任何变化；若 $a_p$ 不能被线性基表示，和前文相反，此时 $S$ 会被清空，故后面均必胜。如果直到最后 $S$ 都非空，那么必败，因为 $0$ 肯定在线性基内。

据此我们有一个判定是否**必败**的算法：必败当且仅当任意 $b_i=1$，$a_i$ 能被由 $j>i$ 且 $b_j=0$ 的 $a_j$ 组成的线性基表示。

故考虑统计必败方案，最后用总数减去即可得到答案。显然我们可以找到每个位置第一次能被表示的右端点 $p_i$，如果 $b_i=0$ 那么 $p_i=0$，则一个区间 $[l,r]$ 必败当且仅当 $\max p[l,r] \le r$。

假设我们已经求出了 $p$ 数组。考虑扫描线查询 $[L,R]$ 有多少个子区间必败。扫描右端点 $r$，维护每个左端点 $l$ 有多少个以他开头的区间必败，记之为 $c_l$，维护单调栈每次找到最右的 $\max p[l,r] > r$ 的位置 $u$，让 $[u+1,r]$ 的 $c_l$ 区间加一，查询即在扫描到 $R$ 时查询区间和。复杂度 $O((n+q)\log n)$。这里本以为 $q=1.5 \times 10^6$ 需要卡常，结果直接写懒标记线段树加 vector 存询问依然跑的挺快，不到 1s 就过了。

接下来考察 $p$ 数组的预处理。经典地贪心维护后缀的线性基。从右往左维护当前位置 $p$ 到末尾的后缀中 $b_i=0$ 的 $a_i$ 的线性基，但是对线性基的每个位置记录一下这个位置的值来源于哪个下标，每次插入一个数时，如果他比这一位更前面，那么用他代替这一位原本的值，并交换二者继续插入。查询一个 $x$ 直接到线性基里面查，对经过所有位置的下标取最大值就是 $p$ 数组。复杂度 $O(n \log V)$。

总时间复杂度 $O(n\log V+(n+q)\log n)$。

```cpp
#include <bits/stdc++.h>
#define LL long long
#define ull unsigned long long
#define uint unsigned int
using namespace std;
const int N = 5e5 + 10;
const int QR = 1.5e6 + 10;
int n, Q, lim = 60; ull A[N], typ;
int rgt[N]; char S[N]; int L[QR], R[QR]; uint Ans[QR];

namespace Gen {
	using ul=unsigned long long;
	using ui=unsigned int;
	ui Ans,ans;
	ul Sd,Cnt;
	ul Rd(){Sd^=Sd<<19,Sd^=Sd>>12,Sd^=Sd<<29;return Sd^=++Cnt;}
	void GetA(ul &a){a=Rd()%((1ull<<60)-2)+1;}
	void GetLR(int &l,int &r){
		l=Rd()%n+1,r=Rd()%n+1;
		if(l>r)swap(l,r);
	}
	void generate() {
		Sd=typ,Cnt=0;
		for(int i=1;i<=n;++i)GetA(A[i]);
		for(int i=1;i<=Q;++i)GetLR(L[i], R[i]);
	}
}

namespace Sasaba {
	const int M = 70;
	ull basic[M]; int pos[M];
	void Solve() {
		for (int i = n; i >= 1; i --) {
			if (S[i] == '0') {
				ull t = A[i]; int idx = i;
				for (int j = lim - 1; j >= 0; j --) if ((t >> j) & 1) {
					if (!pos[j]) { basic[j] = t, pos[j] = idx; }
					else if (pos[j] > idx) 
						swap(basic[j], t), swap(pos[j], idx); 
					t ^= basic[j];
				}
			} else {
				ull t = A[i];
				for (int j = lim - 1; j >= 0; j --) if ((t >> j) & 1) {
					if (!pos[j]) break;
					t ^= basic[j], rgt[i] = max(rgt[i], pos[j]);
				}
				if (t) rgt[i] = n + 1;
			}		
		}
	}

}

namespace Sazusa {
	vector<pair<int, int> > qry[N];
	
	#define ls(x) (x << 1)
	#define rs(x) (x << 1 | 1)
	uint tr[N << 2], tag[N << 2];
	void update(int p, int l, int r, int x, int y) {
		if (x <= l && y >= r) { tag[p] ++; tr[p] += r - l + 1; return ; }
		int mid = (l + r) >> 1;
		if (x <= mid) update(ls(p), l, mid, x, y);
		if (y > mid) update(rs(p), mid + 1, r, x, y);
		tr[p] = tr[ls(p)] + tr[rs(p)];
	}
	uint query(int p, int l, int r, int x, int y) {
		if (x > r || y < l) return 0;
		if (x <= l && y >= r) return tr[p];
		int mid = (l + r) >> 1;
		if (tag[p]) 
			tr[ls(p)] += tag[p] * (mid - l + 1), tag[ls(p)] += tag[p],
			tr[rs(p)] += tag[p] * (r - mid), tag[rs(p)] += tag[p], tag[p] = 0;
		return query(ls(p), l, mid, x, y) + query(rs(p), mid + 1, r, x, y);
	}
	
	int stk[N], tp, val[N];
	void Solve() {
		for (int i = 1; i <= Q; i ++)
			qry[R[i]].push_back({L[i], i}), Ans[i] = (ull)(R[i] - L[i] + 2) * (R[i] - L[i] + 1) / 2;
		val[tp = n + 1] = n + 1;
		for (int i = 1; i <= n; i ++) {
			while (tp <= n && val[tp] <= rgt[i]) tp ++;
			stk[-- tp] = i; val[tp] = rgt[i];
			int p = upper_bound(val + tp, val + n + 1, i) - val;
			if (stk[p] < i) update(1, 1, n, stk[p] + 1, i);
			for (auto [l, id] : qry[i]) Ans[id] -= query(1, 1, n, l, i);
		}
		return ;
	}

}

int main() {
	freopen(".in", "r", stdin); freopen(".out", "w", stdout);
	ios::sync_with_stdio(false); cin.tie(0), cout.tie(0);
	cin >> n >> Q >> typ >> (S + 1);
	if (typ == 0) {
		for (int i = 1; i <= n; i ++) cin >> A[i];
		for (int i = 1; i <= Q; i ++) cin >> L[i] >> R[i];
	} else Gen::generate();
	Sasaba::Solve(); Sazusa::Solve();
	if (typ == 0) {
		for (int i = 1; i <= Q; i ++) cout << Ans[i] << "\n";
	} else {
		for (int i = 1; i <= Q; i ++) cout << Ans[i] << " " << L[i] << " " << R[i] << "\n";
		uint xorsum = 0;
		for (int i = 1; i <= Q; i ++) xorsum ^= Ans[i] * i;
		cout << xorsum << "\n";
	}
	return 0;
}
```
