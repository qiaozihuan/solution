### 题解
我给个比较简单易懂的代码。思路部分是参考了出题人题解。

首先，对于 $m=1$ 的部分，我们每次就是把值域上一段覆盖成 $1$ 且只加不减。考虑把已经覆盖成 $1$ 的一段区间合并为一个集合，并记录他后面的第一个没覆盖的位置。在每次覆盖时，只要不断跳转再用树状数组在序列维度上加 $1$ 表示这个点的 $a_i$ 已经在 $S$ 中即可。

因为每个值只会覆盖一次，所以总复杂度为 $O(n\log n)$。

然后我们考虑其他情况。首先每个集合之间的操作是互不影响的，所以我们可以单独操作。考虑一个集合就是两种操作：
* 把一段值域覆盖为 $1$。
* 查询一个区间内数为 $1$ 的个数。

首先，我们发现序列和值是两个维度，如果不遍历每个数可能不太好做。考虑序列分块，每个块维护一个值域上的前缀和表示值在 $[1,i]$ 内的数这个块里有多少个。

那么对于每次操作，我们其实就是对值域上若干个区间覆盖为 $1$。考虑颜色段均摊，每次我们就可以知道每次操作是对值域的哪个区间进行了覆盖，且一定不会有数被覆盖两次。
对于复杂度，因为一段区间只会被覆盖一次且每次最多增加一个区间，于是总复杂度显然为 $O((n+q)\log n)$。

那么对于散块来说，其实就是看现在有没有被覆盖即可。区间加单点查，因为修改的系数为 $O(n)$，而查询的系数为 $O(q\sqrt n)$，考虑平衡，使用值域分块。修改 $O(\sqrt n)$，查询 $O(1)$。

而对于整块，发现对于每个集合的同一个块，前缀和都是一样的。
于是为了避免每个集合每个块都要重算一遍前缀和使复杂度变为 $O(nq\sqrt n)$，我们在外层枚举块，在内层枚举集合，然后对于一次覆盖操作把当前答案加上 $s_r-s_{l-1}$ 即可，表示这段区间的数都在集合里了。
### AC_Code
代码看着很长，其实一大半都是板子和没有营养的预处理部分，主体部分可以结合注释理解。
```cpp
#include<bits/stdc++.h>
using namespace std;
#define PII pair<int, int>
#define xx first
#define yy second
const int N = 1e6 + 10;
int n, q, m, fa[N], a[N], s[N], ans[N], tag[N], pos[N], t, L[N], R[N], sum[N], num, idx, p[N];
int find(int x){
    if(fa[x] != x) fa[x] = find(fa[x]);
    return fa[x];
}
vector<PII> v;
struct node{
    int c[N];
    int lb(int x){return x & -x;}
    int ask(int x){int ans = 0;for(; x; x -= lb(x)) ans += c[x];return ans;}
    void add(int x, int v){for(; x <= n; x += lb(x)) c[x] += v;}
}tr;
struct query{int op, l, r, id;};
vector<query> G[N], o[N];
vector<int> co, b;
struct po{
    int l, r;
    mutable int c;
    po(int l, int r = 0, int c = 0) : l(l), r(r), c(c) {}
    bool operator < (const po &y)const{return l < y.l;}
};
set<po> odt;
auto split(int x){
    auto it = odt.lower_bound(po(x));
    if(it != odt.end() && it->l == x)return it;
    it --;
    int l = it->l, r = it->r, c = it->c;
    odt.erase(it);
    odt.insert(po(l, x - 1, c));
    return odt.insert(po(x, r, c)).first;
}
void add(int l, int r, int x){
    int p = pos[l], q = pos[r];
    if(p == q){
        for(int i = l; i <= r; i++)sum[i] += x;
    }else{
        for(int i = l; i <= R[p]; i++)sum[i] += x;
        for(int i = L[q]; i <= r; i++)sum[i] += x;
        for(int i = p + 1; i < q; i++)tag[i] += x;
    }
}
void assign(int l, int r, int v, int id) {
  	auto itr = split(r + 1), itl = split(l);
    for(auto i = itl; i != itr; i ++)if(i->c == 0){
        o[id].push_back({1, i->l, i->r, v});
        add(i->l, i->r, 1);
    }
  	odt.erase(itl, itr);
  	odt.insert(po(l, r, 1));
}
int findx(int x){return lower_bound(b.begin(), b.end(), x) - b.begin() + 1;}
unordered_map<int, int> ma;
int main(){
    ios::sync_with_stdio(0);
    cin.tie(0), cout.tie(0);
    cin >> n >> q >> m;
    if(m == 1){
        for(int i = 1; i <= n; i ++){
            cin >> a[i];
            v.push_back({a[i], i});
            fa[i] = i;
        }
        fa[n + 1] = n + 1;
        sort(v.begin(), v.end());
        for(int i = 1; i <= q; i ++){
            int op, l, r, k;
            cin >> op >> l >> r >> k;
            if(op == 1){
                int L = lower_bound(v.begin(), v.end(), (PII){l, 0}) - v.begin() + 1;
                int R = upper_bound(v.begin(), v.end(), (PII){r, n}) - v.begin();//找到真实有效的边界
                L = find(L);
                while(L <= R){
                    tr.add(v[L - 1].yy, 1);//对序列进行操作
                    fa[L] = fa[L + 1];//指向下一个
                    L = find(L + 1);//跳
                }
            }else cout << tr.ask(r) - tr.ask(l - 1) << '\n';//直接查
        }
    }else{
        t = 2000;//调参
        num = n / t;
        if(n % t)num ++;
        for(int i = 1; i <= num; i ++){
            L[i] = (i - 1) * t + 1;
            R[i] = min(i * t, n);
        }
        for(int i = 1; i <= n; i ++){
            cin >> a[i];
            b.push_back(a[i]);
            pos[i] = (i - 1) / t + 1;
        }
        sort(b.begin(), b.end());
        b.erase(unique(b.begin(), b.end()), b.end());
        for(int i = 1; i <= n; i ++)a[i] = findx(a[i]);
        for(int i = 1; i <= q; i ++){
            int op, l, r, k;
            cin >> op >> l >> r >> k;
            p[i] = op;
            if(op == 1){
                l = lower_bound(b.begin(), b.end(), l) - b.begin() + 1;
                r = upper_bound(b.begin(), b.end(), r) - b.begin();
            }//找到真实有效的区间
            if(!ma.count(k))ma[k] = ++ idx;
            G[ma[k]].push_back({op, l, r, i});//k也要离散化，偷懒直接umap了
        }
        for(int i = 1; i <= idx; i ++){
            odt.clear();
            odt.insert(po(1, b.size() + 1, 0));
            for(auto j = 0; j < G[i].size(); j ++){
                if(G[i][j].op == 1){
                    if(G[i][j].l > G[i][j].r)continue;
                    assign(G[i][j].l, G[i][j].r, j, i);
                }//覆盖
                else{
                    if(pos[G[i][j].l] == pos[G[i][j].r])for(int k = G[i][j].l; k <= G[i][j].r; k ++)ans[G[i][j].id] += sum[a[k]] + tag[pos[a[k]]];
                    else{
                        for(int k = G[i][j].l; k <= R[pos[G[i][j].l]]; k ++)ans[G[i][j].id] += sum[a[k]] + tag[pos[a[k]]];
                        for(int k = L[pos[G[i][j].r]]; k <= G[i][j].r; k ++)ans[G[i][j].id] += sum[a[k]] + tag[pos[a[k]]];
                    }//散块
                }
            }
            for(auto j : o[i])add(j.l, j.r, -1);//清空分块
        }
        for(int j = 1; j <= num; j ++){
            for(int k = L[j]; k <= R[j]; k ++)s[a[k]] ++;
            for(int k = 1; k <= b.size(); k ++)s[k] += s[k - 1];//维护前缀和
            for(int i = 1; i <= idx; i ++){
                co.clear();
                for(auto k = 0; k < G[i].size(); k ++)if(G[i][k].op == 2)if(j > pos[G[i][k].l] && j < pos[G[i][k].r])co.push_back(k);//这个询问包含了这个块
                int res = 0;
                for(int k = 0, now = 0; k < co.size(); k ++){
                    while(now < o[i].size() && o[i][now].id < co[k]){
                        res += s[o[i][now].r] - s[o[i][now].l - 1];
                        now ++;
                    }//完成操作
                    ans[G[i][co[k]].id] += res;//直接加上
                }
            }
            for(int k = 0; k <= b.size(); k ++)s[k] = 0;//清空前缀和
        }
        for(int i = 1; i <= q; i ++)if(p[i] == 2)cout << ans[i] << '\n';
    }
    return 0;
}
```
_完结撒花。_
