最优解一定只会全删行或者全删列，如果同时删行列那么去掉一种一定不劣。由于行列的情况可以通过旋转原矩阵等价，所以现在问题变成每次询问一个子矩阵，求每一行 $\text{mex}$ 的最小值。

不妨先来解决 $n=1$；区间 $\text{mex}$ 做法很多，但是需要找一个修改和查询形式都比较简洁、可以扩展的做法。

考虑对每个值 $j \in [0,m]$，考察其相邻两次出现的列 $c_1 < c_2$，则所有满足 $c_1 < y_1 \le y_2 < c_2$ 的询问答案都不会超过 $j$。

于是考虑从左到右扫描线，扫到位置 $j$ 时，对 $a_{j}$ 找到它的下一次出现 $a_{k}$，将区间 $(j,k)$ 对 $a_{j}$ 取 $\min$。在扫到 $y_1$ 时，$y_2$ 位置的值就是答案。

扩展到 $n\times m$ 的矩阵时，扫描每列时遍历所有行，对每行维护上述结构，到 $y_1$ 列时答案是 $y_2$ 列对应行区间的 $\min$。我们只需要完成 $\mathcal O(nm)$ 次行取 $\min$ 和 $\mathcal O(q)$ 次列求 $\min$，可以使用树套树完成。这里的树套树是 $n\times m$ 的，因此空间是线性。

时间复杂度 $\mathcal O((nm+q)\log^2 nm)$，空间复杂度 $\mathcal O(nm)$。

```cpp
/**
 *    author: sunkuangzheng
 *    created: 07.06.2025 20:45:33
**/
#include<bits/stdc++.h>
#ifdef DEBUG_LOCAL
#include <mydebug/debug.h>
#endif
using ll = long long;
const int N = 5e5+5;
using namespace std;
int T,n,m,q;
struct seg{
    vector<int> t; int n;
    void init(int _n){n = _n,t.assign(4 * n + 1,1e9);}
    void upd(int s,int l,int r,int x,int v){
        t[s] = min(t[s],v); if(l == r) return;
        int mid = (l + r) / 2;
        x <= mid ? upd(s*2,l,mid,x,v) : upd(s*2+1,mid+1,r,x,v); 
    }int qry(int s,int l,int r,int ql,int qr){
        if(ql <= l && r <= qr) return t[s];
        int mid = (l + r) / 2,ans = 1e9;
        if(ql <= mid) ans = min(ans,qry(s*2,l,mid,ql,qr));
        if(qr > mid) ans = min(ans,qry(s*2+1,mid+1,r,ql,qr));
        return ans;
    }void upd(int x,int v){upd(1,1,n,x,v);}
    int qry(int l,int r){return qry(1,1,n,l,r);}
};
struct SEG{
    vector<seg> t;
    void init(int n,int m){
        t.resize(4 * m + 1);
        for(int i = 1;i <= 4 * m;i ++) t[i].init(n);
    }void upd(int s,int l,int r,int ql,int qr,int x,int v){
        if(ql <= l && r <= qr) return t[s].upd(x,v),void();
        int mid = (l + r) / 2;
        if(ql <= mid) upd(s*2,l,mid,ql,qr,x,v);
        if(qr > mid) upd(s*2+1,mid+1,r,ql,qr,x,v);
    }int qry(int s,int l,int r,int x,int ql,int qr){
        int as = t[s].qry(ql,qr),mid = (l + r) / 2;
        if(l == r) return as;
        return min(as,x <= mid ? qry(s*2,l,mid,x,ql,qr) : qry(s*2+1,mid+1,r,x,ql,qr));
    }
}t;
int ans[N],tid; vector<tuple<int,int,int,int,int>> qu;
vector<pair<int,int>> f[N]; vector<tuple<int,int,int,int>> uq[N];
void solve(int n,int m,vector<vector<int>> a){
    t.init(n,m);
    auto id = [&](int i,int j){return (i - 1) * m + j;};
    for(int i = 1;i <= n * m;i ++) f[i].clear();
    for(int i = 1;i <= m;i ++) uq[i].clear();
    // for(int i = 1;i <= n;i ++) for(int j = 1;j <= m;j ++) cerr << a[i][j] << " \n"[j == m];
    for(auto [x1,y1,x2,y2,i] : qu) uq[y1].emplace_back(y2,x1,x2,i);
    for(int i = 1;i <= n;i ++){
        vector<vector<int>> pos(m + 1);
        for(int j = 0;j <= m;j ++) pos[j].push_back(0);
        for(int j = 1;j <= m;j ++) if(a[i][j] <= m) pos[a[i][j]].push_back(j);
        for(int j = 0;j <= m;j ++) pos[j].push_back(m + 1);
        for(int j = 0;j <= m;j ++){
            for(int k = 1;k < pos[j].size();k ++){
                int x = pos[j][k-1] + 1,y = pos[j][k] - 1;
                if(x <= y) f[id(i,x)].emplace_back(y,j);
            }
        }
    }for(int j = 1;j <= m;j ++){
        for(int i = 1;i <= n;i ++) 
            for(auto [r,v] : f[id(i,j)]) t.upd(1,1,m,j,r,i,v);
        for(auto [y,l,r,id] : uq[j]) ans[id] = max(ans[id],t.qry(1,1,m,y,l,r));
    }
}int main(){
    ios::sync_with_stdio(0),cin.tie(0);
    cin >> n >> m >> q;
    vector<vector<int>> a(n + 1,vector<int>(m + 1));
    for(int i = 1;i <= n;i ++) for(int j = 1;j <= m;j ++) cin >> a[i][j];
    qu.resize(q);
    for(auto &[x1,y1,x2,y2,i] : qu) cin >> x1 >> y1 >> x2 >> y2,i = ++tid;
    solve(n,m,a); swap(n,m);
    vector<vector<int>> b(n + 1,vector<int>(m + 1));
    for(int i = 1;i <= n;i ++) for(int j = 1;j <= m;j ++) b[i][j] = a[j][i];
    for(auto &[x1,y1,x2,y2,i] : qu) swap(x1,y1),swap(x2,y2);
    solve(n,m,b);
    for(int i = 1;i <= q;i ++) cout << ans[i] << "\n";
}
```

:::info[花絮]
- 赛时通过的 6 份代码中，只有 2 份复杂度是预期的 $\log^2$，另外 4 份有 2 份是根号有 2 份是根号 $\log$。
- 我自己编写的根号 $\log$ 算法是扫描 $n,m$ 较小的那一维。作为 data maker，我造了一些数据将它卡掉了，还造了一些卡以 $n\le2m,2n \le m$ 为分治界限的数据。赛时通过的根号 $\log$ 都是以 $m \le B$ 作为分治界限的，那么不难发现当 $B \ge 780$ 时就可以轻松通过（）
- 本题一些测试点的矩阵随机方式是值 $x \in [0,\max(n,m)+1]$ 的出现频率是 $\dfrac{1}{(x+1)^{1.2}}$，但是效果仍然比较一般（答案还是很小）。怎样随机可以造出更强的数据呢 :)
:::
