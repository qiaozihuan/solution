## 题解
首先用最值分治去掉最小值的限制，即为每次分治时把最小值的位置找出来，算出所有经过这个位置的答案，然后左右递归处理。

对于计算这部分答案的方法，考虑当前已经限制了最高高度为 $mi=\min_{i=l}^r h_i$。对于长度为 $len$ 的区间最小高度为 $\lceil \frac{p}{len}\rceil$，于是对于一段确定区间，答案即为 $mi-\lceil \frac{p}{len}\rceil+1$。

那么我们扫描两边分出的区间更小的那一边，下文以左端点 $l$ 为例。
找到用最大高度需要的最短长度即为 $\lceil \frac{p}{mi}\rceil$，也就确定了最小的右端点，设为 $x$，那么接下来我们直接用上文的公式确定每个的答案，即为。

$\sum_{j=x}^r mi-\lceil \frac{p}{j-i+1}\rceil+1$。

发现 $j-i+1$ 是一段区间，于是直接前缀和。其实整个分治过程实现精细一点可以做到 $O(n)$。

细节看代码，复杂度是 $O(n\log n)$，但是常数很大。
### AC_Code
```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define PII pair<int, int>
#define xx first
#define yy second
const int N = 1e5 + 10, INF = 1e9;
int n, p, h[N], ans, s[N];
PII f[N][20];
PII ask(int l, int r){
    int len = r - l + 1, k = log2(len);
    return min(f[l][k], f[r - (1 << k) + 1][k]);
}
void sol(int l, int r){
    if(l > r)return;
    int mi = ask(l, r).xx, mp = ask(l, r).yy;
    sol(l, mp - 1), sol(mp + 1, r);
    int len = (p + mi - 1) / mi;
    if(mp - l < r - mp)for(int i = mp; i >= l; i --){
        if(i + len - 1 <= r){
            int x = max(mp, i + len - 1);
            ans += (mi + 1) * (r - x + 1) - s[r - i + 1] + s[x - i];
        }
    }
    else for(int i = mp; i <= r; i ++){
        if(i - len + 1 >= l){
            int x = min(mp, i - len + 1);
            ans += (mi + 1) * (x - l + 1) - s[i - l + 1] + s[i - x];
        }
    }
} 
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0), cout.tie(0);
    cin >> n >> p;
    for(int i = 1; i <= n; i ++){
        cin >> h[i];
        f[i][0] = {h[i], i};
        s[i] = s[i - 1] + (p + i - 1) / i;
    }
    for(int j = 1; j < 20; j ++){
        for(int i = 1; i + (1 << j) - 1 <= n; i ++){
            f[i][j] = min(f[i][j - 1], f[i + (1 << (j - 1))][j - 1]);
        }
    }
    sol(1, n);
    cout << ans;
    return 0;
}
```
_完结撒花。_
