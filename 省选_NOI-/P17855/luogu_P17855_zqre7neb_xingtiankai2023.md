# 思路
考虑先树剖转化成序列上的两个操作：
*  区间加 $1$。
*  查询区间最大值的位置并减 $1$。

那么我们只需要在线段树上维护三个值：
*  $pos_p$：静态最大值的位置（只在建树的时候算一次）。
*  $mx_p$：当前有效的区间最大值的位置。
*  $cnt_p$：整段被覆盖的次数（懒标记）。

这个东西显然不难维护，但直接写会 tle，只能拿 $60$ 分。  
考虑用 zkw 线段树，注意到一个重要的优化：如果一个节点的 $mx_p$ 没有被更新，则其祖先节点也不会被更新，然后我们就做完了。  
时间复杂度：$O(q\log^2m)$。
# 代码
```
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#ifdef _WIN32
    #define getchar _getchar_nolock
#else
    #define getchar getchar_unlocked
#endif
int read() {
    int x=0,f=1;char chr=getchar();
    while (chr<'0'||'9'<chr){if(chr=='-')f=-f;chr=getchar();}
    while ('0'<=chr&&chr<='9'){x=x*10+chr-'0';chr=getchar();}
    return x*f;
}
const int N = 1e6 + 10,Q = 2e6 + 10,MAXS = (1 << 21) + 10;
int n,q;
int fa[N],a[N];
int op[Q];
int sz[N],hson[N];
int dfn[N],num,tp[N],val[N];
struct Node {
    int cnt; // 整段被覆盖的次数
    int mx; // 段内有效的最大值的位置
    int pos; // 段内静态最大值位置，建树的时候计算
    #define cnt(i) tree[i].cnt
    #define mx(i) tree[i].mx
    #define pos(i) tree[i].pos
    #define p1 p << 1
    #define p2 p << 1 | 1
} tree[MAXS];
int pick(int x,int y) {
    return val[x] >= val[y] ? x : y;
}
int S,lg;
void up_add(int p) {
    while (p) {
        int nv;
        if (cnt(p)) {
            nv = pos(p);
        }
        else {
            nv = pick(mx(p1),mx(p2));
        }
        if (val[nv] <= val[mx(p)]) return;
        mx(p) = nv;
        p >>= 1;
    }
}
int stk[N],top;
void range_add(int l,int r) {
    top = 0;
    for (l += S - 1,r += S - 1; l <= r; l >>= 1,r >>= 1) {
        if (l & 1) {
            if (cnt(l) == 0) {
                stk[++top] = l >> 1;
            }
            cnt(l)++,mx(l) = pos(l);
            l++;
        }
        if ((r & 1) == 0) {
            if (cnt(r) == 0) {
                stk[++top] = r >> 1;
            }
            cnt(r)++,mx(r) = pos(r);
            r--;
        }
    }
    for (int i = 1; i <= top; i++) {
        up_add(stk[i]);
    }
}
void point_del(int i) {
    int p = S + i - 1;
    for (int k = lg; k >= 1; k--) {
        int q = p >> k;
        if (cnt(q)) {
            int lc = q << 1,rc = lc | 1;
            cnt(lc) += cnt(q),mx(lc) = pos(lc);
            cnt(rc) += cnt(q),mx(rc) = pos(rc);
            cnt(q) = 0;
        }
    }
    if (--cnt(p)) {
        mx(p) = pos(p);
    }
    else {
        mx(p) = 0;
    }
    p >>= 1;
    while (p) {
        int nv = pick(mx(p1),mx(p2));
        if (nv != mx(p)) {
            mx(p) = nv;
            p >>= 1;
        }
        else {
            return;
        }
    }
}
int main() {
    n = read(),q = read();
    for (int i = 1; i <= n; i++) {
        fa[i] = read();
    }
    for (int i = 1; i <= n; i++) {
        a[i] = read();
    }
    for (int i = 1; i <= q; i++) {
        if (read() == 1) {
            op[i] = read();
            sz[op[i]]++;
        }
        else {
            op[i] = 0;
        }
    }
    for (int i = n; i >= 1; i--) {
        if (fa[i]) {
            sz[fa[i]] += sz[i];
            if (sz[i] > sz[hson[fa[i]]]) hson[fa[i]] = i;
        }
    }
    for (int i = 1; i <= n; i++) {
        if (sz[i] == 0 || (fa[i] && hson[fa[i]] == i)) continue;
        for (int x = i; x; x = hson[x]) tp[x] = i,dfn[x] = ++num,val[num] = a[x];
    }
    S = 1,lg = 0;
    while (S < num) {
        S <<= 1;
        lg++;
    }
    for (int i = 1; i <= num; i++) {
        pos(S + i - 1) = i;
    }
    for (int p = S - 1; p >= 1; p--) {
        pos(p) = pick(pos(p1),pos(p2));
    }
    ll ans = 0;
    int j = 0;
    for (int i = 1; i <= q; i++) {
        if (op[i]) {
            int x = op[i];
            while (x) {
                range_add(dfn[tp[x]],dfn[x]);
                x = fa[tp[x]];
            }
        }
        else {
            j++;
            int p = mx(1);
            if (p) {
                ans ^= (ll)j * val[p];
                point_del(p);
            }
        }
    }
    cout << ans << "\n";
    return 0;
}
```
