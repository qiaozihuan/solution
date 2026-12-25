## 分析

结论：

>如果按照意向度从高到低的优先级跑匈牙利，那么一定存在一个点 $x$，使得 $x$ 匹配到了他意向度最高的点。

证明：

>考虑反证。假设不存在这样的点 $x$，那么匹配方式一定形如：$x_1\to c_1\to x_2\to c_2\dots\to x_k\to c_k\to x_1$。其中 $x_i$ 为左部点，$c_i$ 为 $x_i$ 意向度最高的点，$c_i\to x_{i+1}$ 为实际上这个右部点匹配的左部点。
>
>不妨设当前尝试匹配的点为 $x_1$。
>
>由于 $c_1$ 是 $x_1$ 意向度最高的点，所以在增广 $x_k$ 时如果 $c_k$ 被 $x_1$ 选择了，说明之前 $x_1$ 尝试匹配 $c_1$ 就已经失败了。此时不可能 $x_1$ 在已经匹配了 $c_k$ 的情况下又来尝试匹配 $c_1$。故不存在这种情况。

有这个结论，不难发现答案就等于最大匹配。

这样每次跑最大匹配，然后选一个可以的点复杂度是 $O(n^4)$ 的。

考虑随便跑一个最大匹配然后调整。

对于每个 $i$，设其意向度最高的点为 $c_i$ 且 $c_i$ 被 $x_i$ 匹配了。$i $ 向 $x_i$ 连边。得到的是内向基环树森林。

发现对于一个环 $x_1\to x_2\dots \to x_k \to x_1$，可以直接让他们匹配到自已意向度最高的点 $c_{x_i}$（相当于是整体右移一步）。这样整个环就都消去了。

之后再这样连边，就又是很多基环树。

显然最后一定能消完。复杂度 $O(n^3)$。

## 代码

```cpp
const int N = 505;
int n, m;
int cnt[N], used[N], to[N];
vector<int> e[N];
int mat[N][N];
bool vis[N], vs[N];
vector<int> vec;
pii st[N];
int stk[N], top;

il bool dfs(int u){
    if(vis[u]) return false;
    vis[u] = 1;
    for(auto v: e[u]) U(x, 1, cnt[v]){
        if(!mat[v][x] || dfs(mat[v][x])){
            st[u] = {v, x};
            mat[v][x] = u;
            return true;
        }
    }
    return false;
}
il void Dfs(int u){
    if(vis[u]) return ;
    vs[u] = 1;
    stk[++ top] = u;
    if(vis[to[u]]) return ;
    if(vs[to[u]]){
        while(1){
            int x = stk[top];
            -- top;
            vis[x] = 1;
            mat[st[x].x][st[x].y] = 0;
            ++ used[st[x].x];
            vec.push_back(x);
            st[x] = {0, 0};
            if(x == to[u]) break;
        }
        return ;
    }
    Dfs(to[u]);
    return ;
}

il void solve(){
    n = rd, m = rd;
    vec.clear();
    U(i, 1, m){
        cnt[i] = rd;
        used[i] = 0;
        U(j, 1, cnt[i]) mat[i][j] = 0;
    }
    U(i, 1, n) e[i].clear();
    U(i, 1, n){
        vis[i] = 0;
        st[i] = {0, 0};
        int k = rd;
        while(k --) e[i].push_back(rd);
    }
    int res = 0;
    U(i, 1, n){
        U(j, 1, m) vis[j] = 0;
        res += dfs(i);
    }
    U(i, 1, n) vis[i] = 0;
    cout << res << "\n";
    while(vec.size() < res){
        U(i, 1, n) if(st[i].x){
            int j = 0;
            while(cnt[e[i][j]] == used[e[i][j]]) ++ j;
            if(!mat[e[i][j]][used[e[i][j]] + 1]){
                vec.push_back(i);
                ++ used[e[i][j]];
                vis[i] = 1;
                mat[st[i].x][st[i].y] = 0;
                st[i] = {0, 0};
            }
            else to[i] = mat[e[i][j]][used[e[i][j]] + 1];
        }
        U(i, 1, n) if(st[i].x){
            U(j, 1, n) vs[j] = 0;
            top = 0;
            Dfs(i);
        }
        
    }
    U(i, 1, n) if(!vis[i]) vec.push_back(i);
    for(auto x: vec) cout << x << " "; puts("");
	return ;
}
```
