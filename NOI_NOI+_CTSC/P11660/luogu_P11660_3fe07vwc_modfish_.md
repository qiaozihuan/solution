## 思路
考虑两个数 $x,y$，不妨令 $x\le y$，那么何时有 $f(x)=f(y)$ 呢？

第一个显然的条件是 $y-x<b$，否则 $f(x)$ 与 $f(y)$ 至少差 $1$。

第二个条件，记 $u=x\bmod b,v=y\bmod b,c=a\bmod p$。分情况讨论：

- $\displaystyle\lfloor\frac{x}{b}\rfloor=\lfloor\frac{y}{b}\rfloor$，此时必有 $u\le v$，条件为 $0\le c<b-v$ 或 $b-u\le c<b$。

- $\displaystyle\lfloor\frac{x}{b}\rfloor+1=\lfloor\frac{y}{b}\rfloor$，此时必有 $u\ge v$，条件为 $b-u\le c\le b-v$。

以上两个条件都挺好推，也比较显然。

那么一个想法是记录前缀 $[1,i]$ 内，在 $b=j,a\bmod b=k$ 时的答案 $f_{i,j,k}$。这个处理可以简单地使用差分完成。时空复杂度为 $O(nb^2)$，无法通过。

考虑分块，处理出第 $i$ 个块内，$b=j,a\bmod b=k$ 时的答案 $g_{i,j,k}$ 即可。

下面分析块长。设块长为 $B$。则时间复杂度为 $O(q(B+\frac{n}{B})+\frac{n}{B}b^2)$，空间复杂度为 $O(\frac{n}{B}b^2)$。为了均匀应取 $qB=\frac{n}{B}b^2$，得 $B=\sqrt{\frac{n}{q}}b$。取 $B=500$ 即可。

## 代码

```cpp
#include <bits/stdc++.h>

using namespace std;

const int maxn = 1e5 + 5, sqtn = 205;

int bid[maxn], L[sqtn], R[sqtn], cnt[505][sqtn][505], A[maxn];

int query(int l, int r, int a, int b){
    int s = bid[l], t = bid[r];
    int res = 0;
    if(s == t){
        for(int i = l; i <= r; i ++) res += ((A[i] + a) / b) == ((A[i - 1] + a) / b);
        return res;
    }
    int aa = a % b;
    if(l == L[s]) res += cnt[b][s][aa];
    else for(int i = l; i <= R[s]; i ++) res += ((A[i] + a) / b) == ((A[i - 1] + a) / b);
    s ++;
    if(r == R[t]) res += cnt[b][t][aa];
    else for(int i = L[t]; i <= r; i ++) res += ((A[i] + a) / b) == ((A[i - 1] + a) / b);
    t --;
    for(int i = s; i <= t; i ++) res += cnt[b][i][aa];
    return res;
}

int main(){
    int n, q;
    scanf("%d %d", &n, &q);
    int bl = 500;
    for(int i = 1; i <= n; i ++){
        scanf("%d", &A[i]);
        bid[i] = (i - 1) / bl + 1;
        if(i > 1){
            int m = min(A[i], A[i - 1]), M = max(A[i], A[i - 1]), d = M - m;
            for(int j = 500; j > d; j --){
                int rm = m % j, rM = M % j;
                if(m / j == M / j) cnt[j][bid[i]][0] ++, cnt[j][bid[i]][j - rM] --, cnt[j][bid[i]][j - rm] ++;
                else cnt[j][bid[i]][j - rm] ++, cnt[j][bid[i]][j - rM] --;
            }
        }
    }
    for(int i = 1; i <= bid[n]; i ++){
        L[i] = R[i - 1] + 1, R[i] = min(L[i] + bl - 1, n);
        for(int j = 1; j <= 500; j ++) for(int k = 1; k < j; k ++) cnt[j][i][k] += cnt[j][i][k - 1];
    }
    int lans = 0;
    for(int i = 1; i <= q; i ++){
        int l, r, a, b;
        scanf("%d %d %d %d", &l, &r, &a, &b);
        l ^= lans, r ^= lans, a ^= lans, b ^= lans;
        lans = query(l + 1, r, a, b);
        printf("%d\n", lans);
    }
    return 0;
}
```
