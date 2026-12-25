由于学校 OJ 过于猎奇导致现目前所有（没卡过常的）题解都没法通过。因为标算写的 $O(n\log V\alpha(n))$，所以时限很紧。

设 $\max([l,r])=\max_{i=l}^ra_i$。

定义 $L_i,R_i$ 表示 $[L_i,R_i]$ 为最大满足 $\max([L_i,R_i])=a_i$ 的区间（也就是单调栈求的那个东西）

枚举 $i$，$[l,r]\subseteq[L_i,R_i]$：
- 枚举 $\left\lfloor\dfrac {\max([l,r])}{a_i}\right\rfloor=x$，那么 $\max([l,r])\in [xa_i,(x+1)a_i)$。

考虑用差分方法，只留下一个界。

然后我们就可以二分左端点、右端点。

因此做到了比较垃圾的 $O(n\log V\log n)$。

:::success[code]
```cpp
#include<bits/stdc++.h>
using namespace std;
#ifndef LOCAL
#define endl '\n'
#endif
#define fi first
#define se second
const int maxn = 3e5 + 10, Log = 20;
int st[2][Log][maxn], a[maxn], n;
void init(){
	for(int i = 1; i <= n; i++) st[0][0][i] = st[1][0][i] = a[i];
	for(int j = 1; j < Log; j++){
		for(int i = 1; i <= n; i++){
			if(i + (1 << j) - 1 <= n){
				st[0][j][i] = min(st[0][j - 1][i], st[0][j - 1][i + (1 << (j - 1))]);
				st[1][j][i] = max(st[1][j - 1][i], st[1][j - 1][i + (1 << (j - 1))]);
			}
		}
	}
}
inline int rmq1(int l, int r){
	int len = __lg(r - l + 1);
	return max(st[1][len][l], st[1][len][r - (1 << len) + 1]);
}
inline int rmq2(int l, int r){
	int len = __lg(r - l + 1);
	return min(st[0][len][l], st[0][len][r - (1 << len) + 1]);
}
int maxa;
inline int sl(int i, int k){
	int L = 1, R = i - 1, ans = 0;
	while(L <= R){
		// cout << L << ' ' << R << endl;
		int mid = (L + R) >> 1;
		if(rmq2(mid, i) < k) L = mid + 1, ans = mid;
		else R = mid - 1;
	}
	return ans;
}
inline int sr(int i, int k){
	int L = i + 1, R = n, ans = n + 1;
	while(L <= R){
		int mid = (L + R) >> 1;
		if(rmq2(i, mid) < k) R = mid - 1, ans = mid;
		else L = mid + 1;
	}
	return ans;
}
int L[maxn], R[maxn];
inline long long qless(int i, int k){
	if(a[i] > k) return 0;
	int L = 1, R = i - 1, L1 = 0;
	while(L <= R){
		int mid = (L + R) >> 1;
		if(rmq1(mid, i) > k) L = mid + 1, L1 = mid;
		else R = mid - 1;
	}
	L = i + 1, R = n;
	int R1 = n + 1; 
	while(L <= R){
		int mid = (L + R) >> 1;
		if(rmq1(i, mid) > k) R = mid - 1, R1 = mid;
		else L = mid + 1;
	}
	L1 = max(::L[i], L1 + 1);
	R1 = min(::R[i], R1 - 1);
	if(L1 > R1) return 0;
	return 1ll * (i - L1 + 1) * (R1 - i + 1);
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0), cout.tie(0);
	freopen("ratiosum.in", "r", stdin);
	freopen("ratiosum.out", "w", stdout);
	cin >> n;
	for(int i = 1; i <= n; i++) cin >> a[i], maxa = max(maxa, a[i]);
	// cout << "Yes1" << endl;
	init();
	// cout << "Yes2" << endl;
	long long ans = 0;
	for(int i = 1; i <= n; i++) L[i] = sl(i, a[i]) + 1, R[i] = sr(i, a[i]) - 1;
	for(int i = 1; i <= n; i++){
		for(int x = 1; a[i] * x <= maxa; x++) ans += x * (qless(i, (x + 1) * a[i] - 1) - qless(i, x * a[i] - 1));
	}
	cout << ans;
	return 0;
}
/*
例えばどしゃぶりの雨だって
ずぶぬれでどうしようもなくても
青空に見える眼鏡あれば
晴れのような気持ちでしょ
過去が変えられないものならば
良さげなとこだけツギハギで繋げて
偏向報道まがいの歩みでも
きっとそうやって生きてもいいよ


*/
```
:::

考虑优化，我们就对于 $xa_i-1,(x+1)a_i-1$ 这些东西，离线下来，然后并查集处理连续段就可以了。

:::warning[出题人 AI 题解]
我怎么知道为什么是出题人题解。
```cpp
#include <bits/stdc++.h>
using namespace std;
vector<int> fa, sz, lo, hi;
int find(int x) {
    int r = x;
    while (fa[r] != r) r = fa[r];
    while (fa[x] != x) {
        int y = fa[x];
        fa[x] = r;
        x = y;
    }
    return r;
}
void merge(int x, int y) {
    x = find(x);
    y = find(y);
    if (x == y) return;
    if (sz[x] < sz[y]) swap(x, y);
    fa[y] = x;
    sz[x] += sz[y];
    lo[x] = min(lo[x], lo[y]);
    hi[x] = max(hi[x], hi[y]);
}
int main() {
    // freopen("ratiosum.in", "r", stdin);
    // freopen("ratiosum.out", "w", stdout);
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    int n;
    cin >> n;
    vector<int> a(n + 1);
    int V = 0;
    for (int i = 1; i <= n; i++) {
        cin >> a[i];
        V = max(V, a[i]);
    }
    vector<int> L(n + 1), R(n + 1), st;
    for (int i = 1; i <= n; i++) {
        while (!st.empty() && a[st.back()] > a[i]) st.pop_back();
        L[i] = st.empty() ? 0 : st.back();
        st.push_back(i);
    }
    st.clear();
    for (int i = n; i >= 1; i--) {
        while (!st.empty() && a[st.back()] > a[i]) st.pop_back();
        R[i] = st.empty() ? n + 1 : st.back();
        st.push_back(i);
    }
    vector<int> pos(V + 1), head(V + 1, -1), nxt(n + 1);
    vector<long long> last(n + 1);
    for (int i = 1; i <= n; i++) {
        pos[a[i]] = i;
        if (2 * a[i] <= V) {
            nxt[i] = head[2 * a[i]];
            head[2 * a[i]] = i;
        }
    }
    fa.resize(n + 2);
    sz.assign(n + 2, 1);
    lo.resize(n + 2);
    hi.resize(n + 2);
    iota(fa.begin(), fa.end(), 0);
    iota(lo.begin(), lo.end(), 0);
    iota(hi.begin(), hi.end(), 0);
    vector<bool> active(n + 2);
    long long ans = 0;
    for (int t = 1; t <= V; t++) {
        // 回答阈值 t 前，仅激活值严格小于 t 的位置。
        int u = pos[t - 1];
        if (u) {
            active[u] = true;
            if (active[u - 1]) merge(u, u - 1);
            if (active[u + 1]) merge(u, u + 1);
        }
        for (int i = head[t]; i != -1;) {
            int old_next = nxt[i];
            int rt = find(i);
            int l = max(L[i], lo[rt] - 1);
            int r = min(R[i], hi[rt] + 1);
            long long now = 1LL * (i - l) * (r - i);
            ans += 1LL * (t / a[i] - 1) * (now - last[i]);
            last[i] = now;
            if (t + a[i] <= V) {
                nxt[i] = head[t + a[i]];
                head[t + a[i]] = i;
            }
            i = old_next;
        }
    }
    for (int i = 1; i <= n; i++) {
        long long total = 1LL * (i - L[i]) * (R[i] - i);
        ans += 1LL * (V / a[i]) * (total - last[i]);
    }
    cout << ans << '\n';
    return 0;
}

```
:::
