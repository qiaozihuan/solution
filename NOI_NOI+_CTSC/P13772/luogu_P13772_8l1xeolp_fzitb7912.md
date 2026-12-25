为啥都是 $O(qn\log n)$ 啊。

## 分析

### P13772 [CERC 2021] Repetitions

枚举 $|t| = len$。每 $len$ 个点看做一个关键点，记某相邻两个关键点为 $(i,j)$。

维护 $i,j$ 开始的 LCP，$i,j$ 结尾的 LCS。记前者长度为 $x$，后者长度为 $y$，且均与 $len$ 取 $\min$。

那么显然地，如果 $i + x - 1  \ge j - y + 1 - 1$，任意 $id \in [j - y , i + x - 1]$ 都满足 $s_{id - len + 1, \dots, id ,id+1,\dots,id+len}$ 是一个 $tt$ 串。

我们将这些 $id$ 标记为 $1$。

那么对于一个询问 $(l,r)$，只要有一个 $id$ 满足它被标记且 $l+len-1 \le id \le r-len$ 就说明区间 $[l,r]$ 中存在一个长度为 $len$ 的 $tt$ 串。

那么对每个 $i$ 找到最小的 $id$，使得 $id \ge i$ 且 $id$ 被标记就行了。具体地，我们直接维护出 $O(\frac{n}{len})$ 个区间，每个区间表示一个 $[j-y,i+x-1]$，然后和询问双指针。

时间复杂度 $O(n\log n + qn)$。

## 代码

```cpp

const int N = 1e6 + 10;
struct SA{
	int rk[N << 1], sa[N << 1], cnt[N];
	int rk_[N << 1], ht[N], id[N << 1];
	int n; char s[N];
	int __[N], f[N][20];

	il void build(){
//		memset(f, 0, sizeof(f));
//		memset(rk, 0, sizeof(rk));
//		memset(sa, 0, sizeof(sa));
//		memset(id, 0, sizeof(id));
//		memset(ht, 0, sizeof(ht));
//		memset(cnt, 0, sizeof(cnt));
//		memset(rk_, 0, sizeof(rk_));
		int m = 128, idx = 0;

		U(i, 1, n) ++ cnt[rk[i] = s[i]];
		U(i, 1, m) cnt[i] += cnt[i - 1];
		D(i, n, 1) sa[cnt[rk[i]] --] = i;

		for(re int w = 1; ; w *= 2){
			idx = 0;
			U(i, n - w + 1, n) id[++ idx] = i;
			U(i, 1, n) if(sa[i] > w) id[++ idx] = sa[i] - w;
			U(i, 0, m) cnt[i] = 0;
			U(i, 1, n) ++ cnt[rk[i]];
			U(i, 1, m) cnt[i] += cnt[i - 1];
			D(i, n, 1) sa[cnt[rk[id[i]]] --] = id[i];
			U(i, 1, n) rk_[i] = rk[i];
			m = 0;
			U(i, 1, n){
				if(rk_[sa[i]] == rk_[sa[i - 1]] && rk_[sa[i] + w] == rk_[sa[i - 1] + w]) rk[sa[i]] = m;
				else rk[sa[i]] = ++m;
			}
			if(m == n) break;
		}

		U(i, 1, n){
			int k = max(0, ht[rk[i - 1]] - 1);
			while(s[sa[rk[i]] + k] == s[sa[rk[i] - 1] + k]) ++ k;
			ht[rk[i]] = k;
		}

		__[0] = 1;
		U(i, 1, n + 2) __[i] = log2(i);
		U(i, 1, n) f[i][0] = ht[i];
		U(j, 1, 19) U(i, 1, n - (1 << j) + 1){
			f[i][j] = min(f[i][j - 1], f[i + (1 << (j - 1))][j - 1]);
		}
		return ;
	}
	il int Q(int l, int r){
		if(l > r) swap(l, r);
		if(l == r) return n - sa[l] + 1;
		++ l;
		int k = __[r - l + 1];
		return min(f[l][k], f[r - (1 << k) + 1][k]);
	}
} A, B;

int n, q;
char s[N];
struct node{ int l, r, id; } Q[105];
pii res[105];
pii vec[N]; int idx;

il void solve(){
	n = rd, q = rd;
	scanf("%s", s + 1);
	U(i, 1, n) A.s[++ A.n] = s[i]; A.build();
	D(i, n, 1) B.s[++ B.n] = s[i]; B.build();
	U(i, 1, q) Q[i] = {rd, rd, i};
	sort(Q + 1, Q + q + 1, [](node x, node y){
		return x.l < y.l;
	});
	U(len, 1, n / 2){
		idx = 0;
		for(re int i = 1; i + len <= n; i += len){
			int j = i + len;
			int x = A.Q(A.rk[i], A.rk[j]); x = min(x, len);
			int y = B.Q(B.rk[n - i + 1], B.rk[n - j + 1]); y = min(y, len);
			if(i + x - 1 >= j - y + 1 - 1){
				int l = j - y + 1 - 1, r = i + x - 1;
				vec[++ idx] = {l, r};
			}
		}
		for(re int i = 1, j = 1; i <= idx && j <= q; ++ j){
			while(i <= idx && vec[i].y < Q[j].l + len - 1) ++ i;
			if(i <= idx){
				int L = max(Q[j].l + len - 1, vec[i].x);
				int R = min(Q[j].r - len, vec[i].y);
				if(L <= R) res[Q[j].id] = {len, L - len + 1};
			}
		}
	}
	U(i, 1, q) if(!res[Q[i].id].x) res[Q[i].id].y = Q[i].l;
	U(i, 1, q) cout << res[i].x << " " << res[i].y << "\n";
	return ;
}
```
