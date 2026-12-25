## 分析

定义状态函数 $f_{u,x}$ 为考虑完 $u$ 子树，且 $B_u = x$ 的最小操作次数和。

记 $l_u$ 为 $u$ 左儿子，$r_u$ 为 $u$ 右儿子。那么：$f_{u,x}=(\min\limits_{a+b=x}^{}f_{l_u,a}+f_{r_u,b})+|x-A_u|$。

注意到 $f_{u}$ 是一个下凸的函数，做 $(\min,+)$ 卷积后仍然是下凸的。那么考虑用闵可夫斯基和优化这个。

维护差分数组 $d_{u,x} = f_{u,x}-f_{u-1,x}$。那么 $d_u$ 可以通过以下方式得到：

1. 将 $d_{l_u},d_{r_u}$ 归并得到 $d_{u}$。
2. 将 $d_{u,-\infin}$ 增加 $|-\infin - A_u|$，并将 $x\in (-\infin,A_u]$ 的 $d_{u,x}$ 减少 $1$。
3. 将 $x\in [A_u+1,+\infin)$ 的 $d_{u,x}$ 增加 $1$。

显然 $d_{u,x}$ 的种类数 $T(u)$ 满足 $T(u)\le \max(T(l_u),T(r_u))+O(1)$。所以 $d_{u,x}$ 的连续段只有 $O(n)$ 个。

那么对每个 $u$ 维护这 $O(n)$ 个连续段 $(len,\Delta)$ 就行了。最后答案即为前缀和最小值。

时间复杂度 $O(n2^n+qn^2)$。

## 代码

```cpp
#define ls(x) (x << 1)
#define rs(x) (x << 1 | 1)

const int N = 19, inf = 2e9 + 7;
int n, q;
int a[1 << N];
vector<pii> f[1 << N];
pii s[1 << N];

il void upd(int u){
    f[u].clear();
    if((u << 1) > (1ll << n) - 1){
        s[u] = {-inf, abs(-inf - a[u])};
        f[u].push_back({a[u] - (-inf), -1});
        f[u].push_back({inf - a[u], 1});
        return ;
    }
    s[u] = {s[ls(u)].x + s[rs(u)].x, s[ls(u)].y + s[rs(u)].y};
    for(re int i = 0, j = 0; i < f[ls(u)].size() || j < f[rs(u)].size(); ){
        pii x;
        if(i == f[ls(u)].size()) x = f[rs(u)][j ++];
        else if(j == f[rs(u)].size()) x = f[ls(u)][i ++];
        else if(f[ls(u)][i].y < f[rs(u)][j].y) x = f[ls(u)][i ++];
        else x = f[rs(u)][j ++];
        if(!f[u].empty() && f[u].back().y == x.y){
            x.x += f[u].back().x;
            f[u].pop_back();
        }
        f[u].push_back(x);
    }
    s[u].y += abs(s[u].x - a[u]);
    vector<pii> vec; vec.clear();
    int pos = s[u].x;
    for(auto x: f[u]){
        if(pos + x.x < a[u]) vec.push_back({x.x, x.y - 1}), pos += x.x;
        else if(pos > a[u]) vec.push_back({x.x, x.y + 1}), pos += x.x;
        else if(pos < a[u] && pos + x.x >= a[u]){
            int len1 = a[u] - pos;
            int len2 = x.x - len1;
            if(len1) vec.push_back({len1, x.y - 1});
            if(len2) vec.push_back({len2, x.y + 1});
            pos += x.x;
        }
    }
    f[u] = vec;
    return ;
}

il void solve(){ 
    n = rd;
    U(i, 1, (1ll << n) - 1) a[i] = rd;
    D(i, (1ll << n) - 1, 1) upd(i);
    q = rd;
    while(q --){
        int x = rd, v = rd;
        a[x] = v;
        while(x) upd(x), x /= 2;
        int Min = 1e18, sum = s[1].y;
        for(auto x: f[1]){
            sum += x.y * x.x;
            Min = min(Min, sum);
        }
        cout << Min << "\n";
    }
	return ;
}
```
