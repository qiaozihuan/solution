
给定长为 $n$ 的序列 $a$，求有多少个区间存在绝对众数，即出现次数超过区间一半的众数。

下面列举一下这题要用的绝对众数的trick：

- 固定一个端点，则**绝对众数**的个数不超过 $\log$ 个。

- 若区间 $[l,r]$ 的绝对众数为 $x$，则区间 $[l,mid]$ 和 $[mid+1,r]$ 至少一个满足绝对众数为 $x$。（可以考虑反证，易得）。

不能枚举所有左端点，思考怎么固定一个端点。

考虑分治。求 $[l,r]$ 的贡献，转换成 $[l, mid]$ 和 $[mid+1,r]$ 单独的贡献，以及跨越中点 $mid$ 的区间的贡献。

仔细观察，第三组贡献相当于我们我们有 $i \in [l, mid]$ 以及 $j \in [mid + 1, r]$，合并区间 $[i,mid]$ 和 $[mid+1,r]$。$mid$ 和 $mid+1$ 已知，则这两段均有一端点固定，则区间 $[i,j]$ 至多有 $2\times \log$ 个可能的众数。

接下来就明确了。通过上面的trick，我们可以求出所有过点 $mid$ 的区间可能的众数。枚举众数，设为 $x$，$pre_i$ 表示满足 $[a_j=x],j \in[1,i]$ 的前缀和，然后看满足 $x$ 为区间 $[l,r]$ 绝对众数的条件：

$pre_r-pre_{l-1} > r-l+1 - (pre_r-pre_{l-1})$，

移项，$2pre_r-2pre_{l-1} > r-(l-1)$，

拆成偏序问题 $2pre_r - r > 2pre_{l-1} - (l - 1)$。

用桶维护即可。

```
#include<bits/stdc++.h>
#define pii pair<int, int>
#define mpr make_pair
#define x first
#define y second
#define up(i, a, b) for(int i = a; i <= (int)b; ++i)
#define dn(i, a, b) for(int i = a; i >= (int)b; --i)
#define vc vector
#define pb push_back
#define itset set< int >::iterator
#define lowbit(x) (x & -x)
#define max(a, b) ((a > b) ? a : b)
#define min(a, b) ((a < b) ? a : b)
#define ll long long

using namespace std;

const int MN = 4e5 + 5;
const int N = 2e5 + 1;

int n, a[MN], cnt[MN], tp[MN], t0;

vc<int> w;
bool vis[MN];
int pre[MN];
ll ans;
void solve(int l, int r){
	if(l == r){	ans++; return; }
	int mid = l + r >> 1;
	solve(l, mid), solve(mid + 1, r);
	w.clear();
	dn(i, mid, l){
		cnt[a[i]]++;
		if(!vis[a[i]] && (cnt[a[i]] << 1) > mid - i + 1){
			w.pb(a[i]);
			vis[a[i]] = 1;
		}
	}
	dn(i, mid, l) cnt[a[i]]--;
	up(i, mid + 1, r){
		cnt[a[i]]++;
		if(!vis[a[i]] && (cnt[a[i]] << 1) > i - mid){
			w.pb(a[i]);
			vis[a[i]] = 1;
		}
	}
	up(i, mid + 1, r) cnt[a[i]]--;
	for(int y : w){
		int tot = 0, mn = N - l + 1, mx = N - l + 1; pre[N - l + 1] = 1;
		up(i, l, mid - 1){
			if(a[i] == y) tot++;
			int vl = (tot << 1) - i + N;
			pre[vl]++;
			mn = min(mn, vl), mx = max(mx, vl);
		}
		if(a[mid] == y) tot++;
		int t2 = tot;
		up(i, mid, r){
			if(a[i] == y) tot++;
			int vl = (tot << 1) - i + N;
			mn = min(mn, vl), mx = max(mx, vl);
		}
		up(i, mn + 1, mx)
			pre[i] += pre[i - 1];
		tot = t2;
		up(i, mid + 1, r){
			if(a[i] == y) tot++;
			ans += pre[(tot << 1) - i + N - 1];
		}
		up(i, mn, mx) pre[i] = 0;
	}
	up(i, l, r) vis[a[i]] = 0;
}

signed main(){
	scanf("%d", &n);
	up(i, 1, n){
		scanf("%d", &a[i]);
		tp[i] = a[i];
	}
	sort(tp + 1, tp + 1 + n);
	t0 = unique(tp + 1, tp + 1 + n) - tp - 1;
	up(i, 1, n){
		a[i] = lower_bound(tp + 1, tp + 1 + t0, a[i]) - tp;
	} 
	solve(1, n);
	printf("%lld\n", ans);
	
	return 0;
}
```
