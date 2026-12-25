## 分析

定义状态函数 $f_{i,j}$ 为前 $i$ 个，铺了 $j$ 条铁路的最大得分。有：

1. $f_{i,j}\gets f_{i-1,j}$。
2. $f_{i,j}\gets f_{i-k,j-k}+w(i-k+1,i)$。其中 $w(l,r)$ 为被 $[l,r]$ 包含的区间得分和。

换维，$f_{i,j}$ 为前 $i$ 个，铺了 $i+j$ 条铁路的最大得分。有：

1. $f_{i,j}\gets f_{i-1,j+1}$。
2. $f_{i,j}\gets f_{i-k,j}+w(i-k+1,i)$。

记 $g_{i,j} = f_{i,j}+w(i+1,u)$，其中 $u$ 为当前转移点。那么每次相当于对一个 $R = i$ 的区间 $[L,R]$，将 $x\in [1,L-1]$ 的 $g_{x,*}$ 都增加 $v$。如果令 $\delta_x$ 为 $g_{x,*}$ 在这一轮的增加量，那么 $\delta_x \ge \delta_{x+1}$。那么对于一个 $g_{x,k}$，若存在 $y < x\land g_{y,k}\ge g_{x,k}$，则 $g_{x,k}$ 不可能在之后用来转移。

如果能对每个 $k$ 维护出 $g_{x,k}$ 的单调栈，那么转移就是 $O(1)$ 的了。

对每个 $k$，维护单调栈的差分。记为 $(p_i,d_i)$ 为单调栈中第 $i$ 个元素在原序列的下标，$d_i = g_{p_i,k}-g_{p_{i-1},k}$。每次将 $[1,L-1]$ 的 $g_{x,k}$ 增加 $v$，相当于执行：

1. $d_1 \gets d_1 + v$。
2. 找到最大的 $i$，使得 $p_i \le L-1$。若 $d_{i+1}-v \le 0$，则将 $d_{i+2}$ 修改成 $d_{i+2}+d_{i+1}-v$，并删去 $(p_{i+1},d_{i+1})$。重复执行此过程，直到 $d_{i+1}-v>0$。此时将 $d_{i+1}$ 修改成 $d_{i+1}-v$。

并查集维护每个点前面第一个在栈中的元素位置即可。时间复杂度 $O(n(n+m)\alpha(n))$ 或 $O(n(n+m)\log n)$。

## 代码

```cpp
const int N = 1e4 + 10, inf = 1e18;
int n, m;
int f[N][2];
int res[N];
vector<pii> vec[N];
int fa[N], nxt[N], d[N];

il int find(int x){
    if(fa[x] == x) return x;
    return fa[x] = fa[fa[x]] = find(fa[fa[x]]);
}

il void solve(int id){ 
    n = rd, m = rd;
    {
        U(i, 0, n) vec[i].clear(), res[i] = 0;
        U(x, 0, 1) U(i, 0, n) f[x][i] = -inf;
    }
    U(i, 1, m){
        int l = rd, r = rd, v = rd;
        vec[r].emplace_back(l, v);
    }
    int I = 0; 
    f[0][I] = 0;
    D(j, 0, -n){
        U(i, 1, n) f[i][I] = max(f[i][I], f[i - 1][I ^ 1]);
        U(i, 0, n + 1) fa[i] = i, nxt[i] = i + 1, d[i] = 0;
        int premax = f[0][I]; d[0] = f[0][I];
        U(i, 1, n){
            for(auto [l, v]: vec[i]){
                int u = find(l);
                d[0] += v;
                if(nxt[u] >= i) premax += v;
                else{
                    while(nxt[u] < i && d[nxt[u]] - v <= 0){
                        fa[find(nxt[u])] = find(u);
                        if(nxt[nxt[u]] >= i){
                            premax += v - d[nxt[u]];
                            nxt[u] = nxt[nxt[u]];
                        }
                        else{
                            d[nxt[nxt[u]]] += d[nxt[u]];
                            nxt[u] = nxt[nxt[u]];
                        }
                    }
                    if(nxt[u] < i) d[nxt[u]] -= v;
                }
            }
            f[i][I] = max(f[i][I], premax);
            int u = find(i - 1);
            nxt[u] = i;
            d[i] = f[i][I] - premax;
            premax = f[i][I];
            if(i + j >= 0) res[i + j] = max(res[i + j], f[i][I]);
        }
        I ^= 1;
        U(i, 0, n) f[i][I] = -inf;
    }
    U(i, 1, n){
        cout << res[i];
        if(i < n) cout << " ";
    }
    puts("");
	return ;
}
```
