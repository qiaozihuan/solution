只考虑 $k\neq 1$ 的情况。首先 $A$ 是 $S[1:i]$ 的 border，自然想到建出来失配树。合法的 $S[1:i]$ 的 border 的长度是有单调性的，可以在树上倍增。于是只需要会对于一个前缀，判断是否有一个长度为 $x$ 的 border 在 $S[1:i-x]$ 出现了至少 $k-1$ 次。对于每个长度 $x$，贪心的找到所有在 $S$ 中的不交的出现的尽量靠前位置。对于所有长度，总出现次数是 $O(n\log n)$ 的，可以找出每一次出现的位置，并存到对应长度的 vector 里面，查询就在 vector 上二分即可知道在某个前缀两两不交的出现了多少次。对于一个长度 $x$，当前出现在 $[p,p+x-1]$，要找到下一次出现的位置，就是要找到最小的 $j\in [p+x,n],\operatorname{LCP}(S[p:n],S[j:n])\ge x$。后缀排序之后上可持久化线段树即可。时间复杂度 $O((n+q)\log^2 n)$，空间复杂度 $O(n\log n)$。

```cpp
#include <bits/stdc++.h>
using namespace std;

namespace z {

const int N = 2e5 + 5;
int rk[N << 1], rk1[N << 1], tsa[N], sa[N], ht[N], st[N][19], cnt[N];
int rt[N], lc[N * 20], rc[N * 20], sz[N * 20], tot;
int nxt[N], dep[N], fa[N][20];
vector<int> p[N];
string s;
int n;
vector<int> tr[N];
int ins(int p, int l, int r, int x) {
    int i = ++tot;
    lc[i] = lc[p], rc[i] = rc[p], sz[i] = sz[p] + 1;
    if(l == r) return i;
    int mid = (l + r) >> 1;
    if(x <= mid) lc[i] = ins(lc[p], l, mid, x);
    if(x > mid) rc[i] = ins(rc[p], mid + 1, r, x);
    return i;
}
int qry(int p, int q, int l, int r, int k) { 
    if(l == r) return sz[q] - sz[p];
    int mid = (l + r) >> 1;
    if(mid < k) return sz[lc[q]] - sz[lc[p]] + qry(rc[p], rc[q], mid + 1, r, k);
    else return qry(lc[p], lc[q], l, mid, k);
}
int qrykth(int p, int q, int l, int r, int k) {
    if(l == r) return l;
    int mid = (l + r) >> 1;
    int cnt = sz[lc[q]] - sz[lc[p]];
    if(k <= cnt) return qrykth(lc[p], lc[q], l, mid, k);
    else return qrykth(rc[p], rc[q], mid + 1, r, k - cnt);
}
int LCP(int l, int r) {
    if(l == r) return n - sa[l] + 1;
    assert(l + 1 <= r);
    int k = __lg(r - l);
    return min(st[l + 1][k], st[r - (1 << k) + 1][k]);
}
void dfs(int u) {
    for(int v : p[u]) {
        dep[v] = dep[u] + 1;
        fa[v][0] = u;
        for(int i = 1; i < 19; i++) fa[v][i] = fa[fa[v][i - 1]][i - 1];
        dfs(v);
    }
}
void main() {

    ios::sync_with_stdio(false);
    cin.tie(nullptr);cout.tie(nullptr);
    cin >> n >> s; s = " " + s;
    for(int i = 1; i <= n; i++) rk[i] = s[i] - 'a' + 1;
    for(int p = 1; ; p <<= 1) {
        memset(cnt, 0, sizeof(cnt));
        for(int i = 1; i <= n; i++) cnt[rk[i + p]]++;
        for(int i = 1; i <= n; i++) cnt[i] += cnt[i - 1];
        for(int i = n; i >= 1; i--) tsa[cnt[rk[i + p]]--] = i;
        memset(cnt, 0, sizeof(cnt));
        for(int i = 1; i <= n; i++) cnt[rk[i]]++;
        for(int i = 1; i <= n; i++) cnt[i] += cnt[i - 1];
        for(int i = n; i >= 1; i--) sa[cnt[rk[tsa[i]]]--] = tsa[i];
        memcpy(rk1, rk, sizeof(rk));
        rk[sa[1]] = 1;
        int k = 1;
        for(int i = 2; i <= n; i++) {
            if(rk1[sa[i]] != rk1[sa[i - 1]] || rk1[sa[i] + p] != rk1[sa[i - 1] + p]) k++;
            rk[sa[i]] = k;
        }
        if(k == n) break;
    }
    for(int i = 1, k = 0; i <= n; i++) {
        if(rk[i] == 1) continue;
        if(k) k--;
        while(s[i + k] == s[sa[rk[i] - 1] + k]) k++;
        ht[rk[i]] = k;
    }
    for(int i = 1; i <= n; i++) st[i][0] = ht[i];
    for(int j = 1; j < 19; j++)
        for(int i = 1; i + (1 << j) - 1 <= n; i++)
            st[i][j] = min(st[i][j - 1], st[i + (1 << (j - 1))][j - 1]);
    for(int i = 1; i <= n; i++) rt[i] = ins(rt[i - 1], 1, n, sa[i]);
    for(int i = 1; i <= n; i++) {
        int p = 1;
        tr[i].push_back(i);
        int L = rk[1], R = rk[1];
        int l, r;
        l = 1, r = rk[1];
        while(l <= r) {
            int mid = l + r >> 1;
            if(LCP(mid, rk[1]) >= i) {
                L = mid;
                r = mid - 1;
            } else l = mid + 1;
        }
        l = rk[1], r = n;
        while(l <= r) {
            int mid = l + r >> 1;
            if(LCP(rk[1], mid) >= i) {
                R = mid;
                l = mid + 1;
            } else r = mid - 1;
        }
        while(1) {
            if(p + i > n) break;
            int cnt = qry(rt[L - 1], rt[R], 1, n, p + i - 1);
            if(sz[rt[R]] - sz[rt[L - 1]] == cnt) break;
            int k = qrykth(rt[L - 1], rt[R], 1, n, cnt + 1);
            p = k;
            tr[i].push_back(p + i - 1);
        }
    }
    nxt[1] = 0;
    for(int i = 2, j = 0; i <= n; i++) {
        while(j && s[j + 1] != s[i]) j = nxt[j];
        if(s[j + 1] == s[i]) nxt[i] = ++j;
    }
    for(int i = 1; i <= n; i++) p[nxt[i]].push_back(i);
    dfs(0);
    int q; cin >> q;
    while(q--) {
        int l, k; cin >> l >> k;
        if(k == 1) {
            cout << 1 << '\n';
            continue;
        }
        int x = l;
        for(int i = 19; i >= 0; i--) {
            int tmp = fa[x][i];
            if(tmp && upper_bound(tr[tmp].begin(), tr[tmp].end(), l - tmp) - tr[tmp].begin() < k - 1)
                x = tmp;
        }
        cout << dep[fa[x][0]] << '\n';

    }

}

#undef int

}


int main()
{
    z::main();
    return 0;
}
```
