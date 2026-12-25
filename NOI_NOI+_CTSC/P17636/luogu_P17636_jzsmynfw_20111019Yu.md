### 题意
令一个可重集 $A$ 的价值为两两元素的异或平方和，对于树上每个结点，求以该结点为根的子树中深度小于等于 $k$ 的结点权值 $a_i$ 形成的集合价值。
### 思路
先弱化一下，如果没有平方，显然直接对于每一位讨论贡献，很简单的做法。

考虑能不能把上面的做法拓展到平方中，我们注意到一个数 $x$ 的平方可以被表示成：

$${(2^{v_1}+2^{v_2}+...+2^{v_m})}^2$$

拆开后得到若干有序数对 $(a,b)$，其贡献为 $2^{a+b}$。

我们尝试把平方转化成求数对 $(a,b)$ 个数，那么对于每个数对，维护子数内深度小于等于 $k$ 的第 $a,b$ 位分别为 $0,1$ 的个数，个数为 $c_{0,0}c_{1,1}+c_{0,1}c_{1,0}$（因为 $a,b$ 项都不同才有贡献）。

这个是容易维护的，直接从儿子继承然后删掉深度超过的结点，每对 $(a,b)$ 复杂度 $\mathcal{O}(n)$，总复杂度 $\mathcal{O}(n\log^2 V)$。

注意到 $(a,b)=(b,a)$，所以可以少掉一倍常数。（场上以为自己写的一堆 vector 不会超时，吃了一发，急哭了）

### code
::::success[$\mathcal{O}(n\log^2 V)$]
```cpp
#include <bits/stdc++.h>
#define int unsigned long long
using namespace std;
int n, k, a[100005], dep[100005], fa[100005], c[100005][2][2], ans[100005], rd[100005];
vector<int> vec[100005], lis[100005];

void dfs1(int x, int u, int v){
    c[x][(a[x] >> u) & 1][(a[x] >> v) & 1]++;
    for( int i : vec[x] ){
        dfs1(i, u, v);
        c[x][0][0] += c[i][0][0];
        c[x][0][1] += c[i][0][1];
        c[x][1][0] += c[i][1][0];
        c[x][1][1] += c[i][1][1];
        for( int j : lis[i] ) c[x][(a[j] >> u) & 1][(a[j] >> v) & 1]--;
    }
    ans[x] += ((c[x][0][0] * c[x][1][1] + c[x][0][1] * c[x][1][0] << u + v) << (u != v));
}
void dfs3(int x){
    rd[dep[x]] = x;
    if(dep[x] >= k){
        lis[rd[dep[x] - k]].emplace_back(x);
    }
    for( int i : vec[x] ){
        dep[i] = dep[x] + 1;
        dfs3(i);
    }
}

signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0), cout.tie(0);
    cin >> n >> k;
    for( int i = 1; i <= n; i++ ) cin >> a[i];
    for( int i = 2; i <= n; i++ ){
        cin >> fa[i];
        vec[fa[i]].emplace_back(i);
    }
    dfs3(1);
    for( int i = 0; i <= 29; i++ ){
        for( int j = i; j <= 29; j++ ){
            memset(c, 0, sizeof(c));
            dfs1(1, i, j);
        }
    }
    for( int i = 1; i <= n; i++ ) cout << ans[i] << '\n';
    return 0;
}
```
::::
