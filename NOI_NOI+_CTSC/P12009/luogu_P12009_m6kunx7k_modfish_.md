## 思路
考虑先对原来的 $n$ 个序列差分，这样区间 $(l,r)$ 异或转化为两个单点 $(l,r+1)$ 异或。

假定当前插入了一对新的单点异或 $(x,y)$，且存在另一个单点异或 $(x,z)$，那么不难发现：$(x,y)$ 等价于 $(y,z)$。同理，若存在另一个单点异或 $(w,y)$，那么 $(x,y)$ 等价于 $(w,x)$。

意思就是说，如果插入的 $(x,y)$ 中的 $x$ 或 $y$ 已经作为单点异或对中的一个出现过了，那么可以将其换成另一个。

我们希望达成这种性质：对于每一个位置 $x$，它至多在单点异或对中出现两次，且一次作为较大值出现，一次作为较小值出现。

这样的话，我们可以把每一个单点异或对的较小值向较大值连边，最终将形成一个树形结构。容易发现，我们可以任意地操控这个树上的除根以外的任意一个点的点权，只要从叶子开始向上层层贪心考虑即可。

这样的话，不妨将每一个序列的除根以外的这些位置都变成 $0$，这样，两个序列等价当且仅当此时它们完全相等。

至于插入时如何维护这个树状结构，可以视作一开始每个点自成一树。每次加入一个单点异或对 $(x,y)$ 时，若它们中有一个不是根（设为 $x$），根据前面推得的理论，这个单点异或对等效于 $(fa_x,y)$，其中 $fa_x$ 是 $x$ 在树上的父亲。对 $y$ 同理，于是这两个节点在树上无论怎么跳来跳去，结果都是等价的。

不妨令它们都跳到树根，若它们在同一棵树上，说明它等价于 $(r,r)$，显然是无效的。否则，它等价于 $(r_x,r_y)$，把其中较小的向较大的连边，即可得到新树。顺带把每个序列中较小的（设为 $r_x$）所在的位置变成 $0$ 即可。

使用并查集维护树的形态，哈希判断是否等价，复杂度为 $O(q\alpha(n)+nm)$。

## 代码

```cpp
#include <bits/stdc++.h>
#define ll __int128

using namespace std;

const int maxn = 5e6 + 5;
const ll p = (ll)1e18 + 3, bas = 1331;

char s[maxn << 1];
int fa[maxn], sz[maxn], rt[maxn];
ll hsh[maxn], bp[maxn];

inline int find(int x){
    if(fa[x] == x) return x;
    return fa[x] = find(fa[x]);
}
inline void merge(int x, int y){
    if(x == y) return;
    if(sz[x] < sz[y]) swap(x, y);
    fa[y] = x, sz[x] += sz[y], rt[x] |= rt[y];
}
inline int read(){
    int x = 0;
    char c = getchar();
    while(!isdigit(c)) c = getchar();
    while(isdigit(c)) x = (x << 3) + (x << 1) + (c ^ 48), c = getchar();
    return x;
}

int main(){
    int n = read(), m = read(), q = read();
    scanf("%s", s + 1);
    bp[0] = 1;
    for(int i = 1; i <= m + 1; ++ i) fa[i] = i, sz[i] = 0, rt[i] = i, bp[i] = bp[i - 1] * bas % p;
    for(int i = 1; i <= n; ++ i){
        for(int j = m; j > 1; -- j) if(j > 1) s[(i - 1) * m + j] = s[(i - 1) * m + j] == s[(i - 1) * m + j - 1] ? '0' : '1';
        hsh[i] = 0;
        for(int j = 1; j <= m; ++ j) hsh[i] = (hsh[i] * bas % p + s[(i - 1) * m + j]) % p;
    }
    while(q --){
        int op = read(), l = read(), r = read();
        if(op == 1){
            l = find(l), r = find(r + 1);
            if(l == r) continue;
            if(rt[l] > rt[r]) swap(l, r);
            int x = rt[l], y = rt[r];
            rt[l] = 0, merge(l, r);
            for(int i = 1; i <= n; ++ i){
                if(s[(i - 1) * m + x] == '1'){
                    hsh[i] = (hsh[i] + p - bp[m - x] * s[(i - 1) * m + x] % p) % p;
                    s[(i - 1) * m + x] = '0';
                    hsh[i] = (hsh[i] + bp[m - x] * s[(i - 1) * m + x] % p) % p;
                    if(y <= m){
                        hsh[i] = (hsh[i] + p - bp[m - y] * s[(i - 1) * m + y] % p) % p;
                        s[(i - 1) * m + y] = s[(i - 1) * m + y] == '1' ? '0' : '1';
                        hsh[i] = (hsh[i] + bp[m - y] * s[(i - 1) * m + y] % p) % p;
                    }
                }
            }
        }else{
            printf(hsh[l] == hsh[r] ? "Masuko\n" : "Haru\n");
        }
    }
    return 0;
}
```
