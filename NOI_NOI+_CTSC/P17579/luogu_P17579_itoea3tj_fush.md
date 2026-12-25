考虑同[优秀的拆分](https://www.luogu.com.cn/problem/solution/P1117)的做法。

枚举 $m$ 然后统计所有长度为 $2m$ 的子序列。

我们在序列上每隔 $m$ 就撒一个点，那么每个子序列必然经过两个点。考虑相邻的三个段，统计在他范围的子序列个数。计算一下第一段和第二段的 LCS 与第二段和第三段 LCP（后一个段要取反），答案贡献就是 $\text{LCS} + \text{LCP} - m + 1$，可以画图理解一下，要注意一下刚好在点上的，不要算重了。

可以直接哈希做到 $O(n \log^2 n)$，或者 $sa$ 做到 $O(n \log n)$。
```c++
#include<bits/stdc++.h>
using namespace std;
#define endl '\n'
#define FL(a,b,c) for(int a=(b),a##end=(c);a<=a##end;++a)
#define FR(a,b,c) for(int a=(b),a##end=(c);a>=a##end;--a)
#define lowbit(x) ((x)&-(x))
#define eb emplace_back
#define sz(x) (int)((x).size())
#define ALL(x) (x).begin(),(x).end()
#define int long long
#define vt vector
#define fr first
#define se second
bool IOS=(cin.tie(0)->sync_with_stdio(0),0);
// #define LOCAL 
#ifdef LOCAL
bool IOS1=(freopen(LOCAL".in", "r", stdin),1);
bool IOS2=(freopen(LOCAL".out", "w", stdout),1);
#endif
#define mmt(x, y) memset(x, y, sizeof(x))
#define PII pair<int, int>
#define max(a, b)({auto f7r=(a);auto j3h=(b);f7r<j3h?j3h:f7r;})
#define cmax(a, b)({auto j3h=(b);(j3h>a)&&(a=j3h,1);})
#define min(a, b)({auto f7r=(a);auto j3h=(b);f7r>j3h?j3h:f7r;})
#define cmin(a, b)({auto j3h=(b);(j3h<a)&&(a=j3h,1);})
constexpr int N = 1e6 + 10, mod = 998244353, b1 = 10737403, b2 = 10737405;
int a[N], n, ans;
int s1[N], s2[N], pw1[N], pw2[N];
bool cmp(int l1, int l2, int len) {
	int r1 = l1 + len, r2 = l2 + len;
	return!((s1[r1] + s1[r2] - (s1[l1] + s1[l2]) * pw1[len]) % mod)
		&&!((s2[r1] + s2[r2] - (s2[l1] + s2[l2]) * pw2[len]) % mod);
}
int LCP(int i, int j, int len) {
	if(a[i] != -a[j])return 0;
    cmin(len, n - i + 1), cmin(len, n - j + 1);
    if(cmp(i - 1, j - 1, len))return len;
	int l = 0, r = len;
	while(l < r) {
		int mid = l + r + 1 >> 1;
		(cmp(i - 1, j - 1, mid) ? l = mid : r = mid - 1);
	}
	return l;
}
int LCS(int i, int j, int len) {
	if(a[i] != -a[j])return 0;
    cmin(len, i), cmin(len, j);
    if(cmp(i - len, j - len, len))return len;
	int l = 0, r = len;
	while(l < r) {
		int mid = l + r + 1 >> 1;
		(cmp(i - mid, j - mid, mid) ? l = mid : r = mid - 1);
	}
	return l;
}
void ___(int len) {
    for(int l = len + 1; l <= n; l += len){
        int s = LCS(l - len - 1, l - 1, len - 1);
        int p = LCP(l - len, l, len);
        ans += max(0, s + p - len + 1);
    }
}
void ___(){
    cin >> n, ans = 0;
    FL(i, 1, n)cin >> a[i];
    s1[0] = s2[0] = 0, pw1[0] = pw2[0] = 1;
    FL(i, 1, n)
        s1[i] = (s1[i - 1] * b1 + a[i] + mod) % mod,
        s2[i] = (s2[i - 1] * b2 + a[i] + mod) % mod,
        pw1[i] = pw1[i - 1] * b1 % mod, pw2[i] = pw2[i - 1] * b2 % mod;
    FL(i, 1, n / 2)___(i);
    cout << ans << endl;
}
int32_t main(){
    int t = 1;
    // cin >> t;
    while(t--)___();
    return 0;
}
```
