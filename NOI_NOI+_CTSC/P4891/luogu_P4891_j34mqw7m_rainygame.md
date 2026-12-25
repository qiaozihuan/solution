以下认为 $n,q$ 同阶。

看到 $10^5$ 可以考虑分块。

首先考虑操作 1 的本质，其实就是对 $C$ 的一个区间 $[l,r]$ 赋值操作，其中 $l=x$，$r$ 为 $l$ 后面第一个大于等于 $A_x$ 的 $A$ 的位置减 $1$。$r$ 可以通过维护每块的 $A_{\max}$ 来 $O(\sqrt{n})$ 求出。显然当 $C$ 是散块修改时，暴力复杂度是对的。

考虑整块修改，设 $t$ 表示一个整块修改的块被修改的值，$L$ 为块左端点，$R$ 为块右端点。对所有块维护块内升序的 $B$，设为 $B^\prime$，对于被整块修改的块，维护一个指针 $p$，表示 $B^\prime_p$ 是第一个大于 $t$ 的数，那么对于 $i < p$，答案是 $B^\prime_i$，对于 $i \ge p$，答案是 $t$。所以最终整个块的答案为 $(\prod\limits_{i=L}^{p-1}B^\prime_i)\times t^{R-p+1}$，注意 $p$ 可能为 $R+1$。

注意到 $C$ 单调不降，所以对于多次被整块修改的块，它们的 $p$ 也单调不降，在移动指针时记录修改就可以更新答案。所以在不考虑块重构的情况下，指针最多推 $O(n)$ 次，而块重构每个操作最多会有常数个块重构，每个重构最劣情况下会把指针移回 $L$ 处，增加 $O(\sqrt n)$ 次移动指针的次数，有 $O(n)$ 次查询。又注意到移动一个块的指针需要重新计算对答案的贡献，逆元需要 $O(\log M)$（$M$ 为模数）计算，所以复杂度为 $O(n\sqrt n \log M)$。

考虑操作 2，这个比较简单。对于单点修改的维护块内升序，直接暴力 `swap` 可以做到 $O(\sqrt n)$ 实现。剩下的对整个块重构就可以了。复杂度 $O(\sqrt n)$。

综上，时间复杂度为 $O(n\sqrt n \log M)$。

注意的点：

- 对于一个块移动指针更新答案，有简单的 $O(\log M)$ 求逆元维护答案的做法（我的代码也写的是这个），但是也可以用线段树维护块内答案前缀后缀积实现 $O(\log \sqrt n)$ 处理。（当然常数会更大）
- 对于答案为 $0$ 的情况，注意到这一定是答案序列的一个前缀（也就是在第一个答案不为 $0$ 的操作后面不会有答案为 $0$ 的操作），可以先处理出那些答案为 $0$ 的操作（直接修改序列），并从第一个答案不为 $0$ 的操作开始建块。（具体见代码）
- 注意取模和 `long long`。
- 需要将块长设为 $2048$ 以通过（拜谢 _maojun_）。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
const int MOD(1e9+7);
#define MAXN 100001
#define MAXB 320

int n, m, ans(1);
int a[MAXN], b[MAXN];
set<int> st;

int uread(){
	int x(0); char ch;
	while ((ch = getchar()) < 48);
	do x = (x << 1) + (x << 3) + (ch ^ 48);
	while ((ch = getchar()) > 47);
	return x;
}

int qpow(int x, int k=MOD-2){
	int res(1);
	for (; k; k>>=1){
		if (k & 1) res = (res * x) % MOD;
		x = (x * x) % MOD;
	}
	return res;
}

namespace Block{
#define bl(x) (((x)-1)/len+1)
#define L(x) (((x)-1)*len+1)
#define R(x) min((x)*len, n)
#define br(x) ((x)-L(bl(x))+1)
	int len, tot;
	int p[MAXB], mxn[MAXB], tag[MAXB], bans[MAXB];
	int c[MAXN], sb[MAXN];
	void push_up(int x){  // 重构完毕后更新块信息
		mxn[x] = 0;
		ans = (ans * qpow(bans[x])) % MOD;
		bans[x] = 1;
		for (int i(L(x)); i<=R(x); mxn[x]=max(mxn[x], a[i++])) bans[x] = (bans[x]*min(b[i], c[i])) % MOD;
		ans = (ans * bans[x]) % MOD;
	}
	void push_down(int x){  // 重构块
		while (~tag[x]){
			for (int i(L(x)); i<=R(x); c[i++]=tag[x]);
			tag[x] = -1;
		}
	}
	void line(int x, int k){  // 第 x 块的线移到 k
		// cout << ans << ' ' << x << ' ' << bans[x] << '\n';
		ans = (ans * qpow(bans[x])) % MOD;
		if (tag[x] == -1){
			bans[x] = 1;
			for (p[x]=L(x); p[x]<=R(x) && sb[p[x]] <= k; ++p[x]) bans[x] = (bans[x] * sb[p[x]]) % MOD;
			bans[x] = (bans[x] * qpow(tag[x]=k, R(x)-p[x]+1)) % MOD;
		}else{
			int res(1);
			for (; p[x] <= R(x) && sb[p[x]] <= k; ++p[x]){
				bans[x] = (bans[x] * sb[p[x]]) % MOD;
				res = (res * tag[x]) % MOD;
			}
			bans[x] = (bans[x] * qpow(res)) % MOD;
			bans[x] = (bans[x] * qpow(qpow(tag[x], R(x)-p[x]+1))) % MOD;
			bans[x] = (bans[x] * qpow(tag[x]=k, R(x)-p[x]+1)) % MOD;
		}
		ans = (ans * bans[x]) % MOD;
		// cout << ans << ' ' << x << ' ' << bans[x] << '\n';
	}

	void build(){
		memset(tag, -1, sizeof(tag));
		memcpy(sb, b, sizeof(b));
		for (int i(1); i<=n; ++i) c[i] = max(c[i-1], a[i]);

		len = sqrt(n);
		tot = (n-1)/len+1;
		for (int i(1); i<=tot; ++i){
			sort(sb+L(i), sb+R(i)+1);
			bans[i] = 1;
			push_up(i);
		}
	}

	int grt(int x, int k){
		for (int i(x); i<=R(bl(x)); ++i) if (a[i] >= k) return i-1;
		for (int i(bl(x)); i<=tot; ++i){
			if (mxn[i] >= k){
				for (int j(L(i)); j<=R(i); ++j) if (a[j] >= k) return j-1;
			}
		}
		return n;
	}
	void modify1(int x, int k){  // A_x <- k
		if (c[x] >= k || tag[bl(x)] >= k) return;
		int r(grt(x, k));
		a[x] = k;
		if (bl(x) == bl(r)){
			push_down(bl(x));
			for (int i(x); i<=r; c[i++]=k);
			push_up(bl(x));
			return;
		}

		push_down(bl(x));
		for (int i(x); i<=R(bl(x)); c[i++]=k);
		push_up(bl(x));
		for (int i(bl(x)+1); i<bl(r); line(i++, k));
		push_down(bl(r));
		for (int i(L(bl(r))); i<=r; c[i++]=k);
		push_up(bl(r));
	}

	void modify2(int x, int k){  // B_x <- k
		for (int i(L(bl(x))), fl(0); i<=R(bl(x)); ++i){
			if (sb[i] == b[x] && !fl) sb[i] = k, fl = 1;
			if (i < R(bl(x)) && sb[i] > sb[i+1]) swap(sb[i], sb[i+1]);
		}
		b[x] = k;
		push_down(bl(x));
		push_up(bl(x));
		// cout << bans[bl(x)] << '\n';
	}
}

signed main(){
	n = uread(); m = uread();
	for (int i(1); i<=n; a[i++]=uread());
	for (int i(1); i<=n; b[i++]=uread());
	for (int i(1); i<=n; ++i) if (!b[i]) st.insert(i);
	if (a[1] && st.empty()) Block::build();

	for (int opt, x, y; (!a[1] || st.size()) && m; --m){
		opt = uread(); x = uread(); y = uread();
		if (opt){
			b[x] = y;
			if (y && st.count(x)) st.erase(x);
		}else a[x] = y;
		if (a[1] && st.empty()){
			Block::build();
			printf("%lld\n", ans);
		}else puts("0");
	}

	for (int opt, x, y; m; --m){
		opt = uread(); x = uread(); y = uread();
		if (opt) Block::modify2(x, y);
		else Block::modify1(x, y);
		printf("%lld\n", ans);
		// for (int i(1); i<=4; cout << Block::tag[i++] << ' '); cout << '\n';
		// for (int i(1); i<=4; cout << Block::bans[i++] << ' '); cout << '\n';
	}

	return 0;
}

```
