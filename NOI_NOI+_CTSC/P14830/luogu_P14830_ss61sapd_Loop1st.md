感觉这个 trick 比较难自己想到。下文 $s[l:r]$ 表示 $s_ls_{l+1}\dots s_r$。

每次都要求线性，所以不考虑后缀结构。

每次我们需要求出所有 $l+r=k$ 的 $s[l:r]$ 的 border 个数，考虑令 $L=\max(1,k-n), R=\min(n,k-1)$，显然所有 $l+r=k$ 的子串都可以表示成 $s[L+x:R-x]$。

考虑构造一个字符串 $t=s_Ls_Rs_{L+1}s_{R-1}\dots s_Rs_L$。容易发现，$s[L+x:R-x]$ 的一个长为 $d$ 的 border 对应着 $t[2x:2x+2d-1]$ 是一个偶回文串。然后直接 manacher 就做完了，时间复杂度 $\mathcal{O}(nq)$。

```cpp
namespace Loop1st {
int n, Q, d2[N << 1];
string s;
void Main() {
    cin >> n >> Q >> s;
    s = ' ' + s;
    while (Q--) {
        int k; cin >> k;
        int L = max(1, k - n), R = min(n, k - 1), m = R - L + 1, len = m << 1;
        string t;
        for (int i = 0; i < m; i++) t += s[L + i], t += s[R - i];
        int l = 0, r = -1;
        for (int i = 0; i < len; i++) {
            int k = (i > r) ? 0 : min(d2[l + r - i + 1], r - i + 1);
            while (0 <= i - k - 1 && i + k < len && t[i - k - 1] == t[i + k]) k++;
            d2[i] = k--;
            if (i + k > r) l = i - k - 1, r = i + k;
        }
        ll ans = 0;
        for (int i = 0; i <= m; i++) {
            int x = 1, y = d2[i];
            if ((x & 1) != (i & 1)) x++;
            if (x > y) continue;
            ans += (y - x) / 2 + 1;
        }
        cout << ans << '\n';
    }
}

}
```
