由于要让最大的数字尽可能小，需要使各数字的长度尽可能接近，故最长的数字长度为 $L=\lceil \frac{n}{k}\rceil$。

套路的断环成链，然后发现这很具有单调性，所以考虑二分最大的数字是什么。但是这也不好求。不如先将原串进行后缀排序后二分最大的排名不超过 $rnk_{mid}$。

然后枚举每一个串的初始某个数的位置，贪心地让他能填 $L$ 位就填 $L$ 位（这个可以通过比较 $rnk$ 得出），如果他把后面数字的位置吃了也无所谓，因为只会造成 $1$ 位的差距，谁拿都一样。

复杂度 $O(n \log n)$。

```cpp
const int N = 4e5 + 19;
int sa[N], rnk[N], h[N], n, m, siz[N], cnt[N], tmp[N], a[N], st[N][31], lg[N], in[N], ans[N], f[N][33];
char s[N],t[N];
void get_sa() {
	for (int i = 0; i < n; ++i) sa[i] = i;
	sort(sa, sa + n, [&](int x, int y) {
		return s[x] < s[y];
	} );
	for (int i = 0; i < n; ++i) {
		if (i && s[sa[i]] == s[sa[i - 1]]) rnk[sa[i]] = rnk[sa[i - 1]];
		else rnk[sa[i]] = i;
	}
	for (int w = 1; w < n; w <<= 1) {
		for (int i = 0; i < w; ++i) tmp[i] = i + n - w;
		for (int i = 0, j = w; j < n; ++i) if (sa[i] >= w) tmp[j++] = sa[i] - w;
		for (int i = 0; i < n; ++i) cnt[i] = 0;
		for (int i = 0; i < n; ++i) ++cnt[rnk[i]];
		for (int i = 1; i < n; ++i) cnt[i] += cnt[i - 1];
		for (int i = n - 1; ~i; --i) sa[--cnt[rnk[tmp[i]]]] = tmp[i];
		bool ok = 1;
		for (int i = 0; i < n; ++i) {
			if (i && rnk[sa[i - 1]] == rnk[sa[i]] && (sa[i - 1] + w < n ? rnk[sa[i - 1] + w] : -1u) == (sa[i] + w < n ? rnk[sa[i] + w] : -1u)) {
				ok = 0;
				tmp[sa[i]] = tmp[sa[i-1]];
			} else tmp[sa[i]] = i;
		}
		for (int i = 0; i < n; ++i) rnk[i] = tmp[i];
		if (ok) break;
	}
	for (int i = 0, k = 0; i < n; ++i) {
		if (!rnk[i]) continue;
		if (k) --k;
		while (s[i + k] == s[sa[rnk[i] - 1] + k]) ++k;
		h[rnk[i]] = k;
	}
}
void init() {
	for (int i=1;i<n;++i) st[i][0]=h[i];
	for (int i=2;i<N;++i) lg[i]=lg[i>>1]+1;
	for (int i=1;i<=lg[n];++i) for (int j=1;j+(1<<i)-1<n;++j) {
		st[j][i]=min(st[j][i-1],st[j+(1<<(i-1))][i-1]);
	}
}
int query(int l,int r) {
	int t=lg[r-l+1];
	return min(st[l][t],st[r-(1<<t)+1][t]);
}
signed main() {
	int n, k; read(n, k);
	scanf("%s",s);
	for (int i=0;i<n;++i) s[i+n]=s[i];
	::n=n*2; get_sa();
	int l=1,r=n+n,len=(n-1)/k+1;
	while (l<r) {
		int mid((l+r)>>1);
		int fg=0;
		for (int i=len;i;--i) {
			int sum=0;
			for (int j=1;j<=k;++j) {
				int now=(i+sum)%n;
				sum+=len-(rnk[now]>mid);
			} fg|=sum>=n;
		}
		if (fg) r=mid;
		else l=mid+1;
	}
	for (int i=0;i<len;++i) putchar(s[sa[r]+i]);
	return 0;
}
```
