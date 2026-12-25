## 分析


记 $\omega(x)$ 为 $x$ 的质因子构成集合。

有：$\varphi(p_i\times p_j)=\varphi(p_i)\cdot \varphi(p_j) \cdot \prod\limits_{x\in \omega(p_i)\cap \omega(p_j)}^{}(\frac{x}{x-1})$。

因为 $\frac{x}{x-1} > 1$，所以直接枚举 $\omega(p_i)\cap \omega(p_j) = s$ 是对的。

枚举 $s$，得到子序列 $q_{1\sim k}$，表示所有满足 $s\subseteq \omega(p_i)$ 的下标 $i$ 序列。那么询问 $[l,r]$ 相当于找到 $q_i\in [l,r]$ 中 $\varphi(p_{q_i})$ 的最大值 $a$ 与次大值 $b$。贡献为 $\varphi(a)\cdot \varphi(b)\cdot \prod\limits_{x\in s}^{}\frac{x}{x-1}$。

对于一个询问 $[l,r]$不妨设最大次大为 $\varphi(p_{q_i}),\varphi(p_{q_j})$。那么应该满足：

- $\varphi(p_{q_i})$ 是 $\varphi(p_{q_j})$ 左边或右边第一个比它大的位置。

因为如果不是第一个位置，说明区间内至少存在两个比 $\varphi(p_{q_j})$ 大的元素，此时 $\varphi(p_{q_j})$ 不是次大值。

那么对每个 $\varphi(p_{q_i})$ 找到左右第一个比它大的位置 $j$。贡献为 $\varphi(p_{q_i})\cdot \varphi(p_{q_j})\cdot \prod\limits_{x\in s}^{}\frac{x}{x-1}$。一共可以得到 $O(\sum\limits_{x=1}^{n}2^{\omega(x)})$ 对形如 $(L,R,v)$ 的三元组，表示若 $l\le L,R\le r$，那么询问 $[l,r]$ 的答案可以是 $v$。

扫描线一下即可。时间复杂度 $O(\sum\limits_{x=1}^{}2^{\omega(x)}\log n + q\log n)$。

## 代码

```cpp
const int N = 5e5 + 10;
int n, q;
int p[N], delt[2][N];
int pri[N], vis[N], cnt, mp[N], phi[N];
vector<int> vec[N];
int a[N], len;
int st[N], top;
struct node{ int r, w; };
vector<node> vc[N];
vector<pii> qry[N];
int ans[N], tr[N];

il void mdf(int x, int y){
    while(x <= n) tr[x] = max(tr[x], y), x += x & (-x);
    return ;
}
il int Qry(int x){
    int mx = 0;
    while(x) mx = max(mx, tr[x]), x -= x & (-x);
    return mx;
}
il void dfs(int u, int s, int v1, int v2, int id){
    if(u > len){
        delt[0][s] = v1,
        delt[1][s] = v2;
        vec[s].emplace_back(id);
        return ;
    }
    dfs(u + 1, s, v1, v2, id);
    dfs(u + 1, s * a[u], v1 * a[u], v2 * (a[u] - 1), id);
    return ;
}

il void solve(){ 
    n = rd;
    {
        phi[1] = 1;
        U(i, 2, n){
            if(!vis[i]) pri[++ cnt] = i, mp[i] = i, phi[i] = i - 1;
            for(re int j = 1; j <= cnt && pri[j] * i <= n; ++j){
                mp[pri[j] * i] = pri[j];
                vis[pri[j] * i] = 1;
                if(i % pri[j] == 0){
                    phi[pri[j] * i] = phi[i] * pri[j];
                    break ;
                }
                phi[pri[j] * i] = phi[i] * phi[pri[j]]; 
            }
        }
    }
    U(i, 1, n){
        p[i] = rd;
        len = 0;
        int u = p[i];
        while(u > 1){
            int x = mp[u];
            while(u % x == 0) u /= x;
            a[++ len] = x;
        }
        dfs(1, 1, 1, 1, i);
    }
    U(s, 1, n) if(!vec[s].empty()){
        int m = vec[s].size();
        {
            st[top = 0] = 0;
            U(i, 0, m - 1){
                while(top && phi[p[vec[s][st[top]]]] < phi[p[vec[s][i]]]) --top;
                if(top){
                    int u = vec[s][st[top]], v = vec[s][i];
                    int val = phi[p[u]] * phi[p[v]] / delt[1][s] * delt[0][s];
                    vc[min(u, v)].push_back({max(u, v), val});  
                }
                st[++ top] = i;
            }           
        }
        {
            st[top = 0] = 0;
            D(i, m - 1, 0){
                while(top && phi[p[vec[s][st[top]]]] < phi[p[vec[s][i]]]) --top;
                if(top){
                    int u = vec[s][st[top]], v = vec[s][i];
                    int val = phi[p[u]] * phi[p[v]] / delt[1][s] * delt[0][s];
                    vc[min(u, v)].push_back({max(u, v), val});  
                }
                st[++ top] = i;
            }
        }
    }
    q = rd;
    U(i, 1, q){
        int l = rd, r = rd;
        qry[l].push_back({r, i});
    }
    D(l, n, 1){
        for(auto [r, v]: vc[l]) mdf(r, v);
        for(auto [r, id]: qry[l]) ans[id] = Qry(r);
    }
    U(i, 1, q) printf("%lld\n", ans[i]);
	return ;
}
```
