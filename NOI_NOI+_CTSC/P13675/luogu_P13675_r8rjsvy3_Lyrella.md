# 题解

考虑一个修改带来的影响，其实就是交换相邻的两个签，再结合 $w\le20$ 这一点我们可以想到直接维护一个置换的形态。现在考虑知道一个置换后我们怎么最快还原？我们考虑最开始有 $m$ 个置换环，最后有 $n$ 个置换环，那么实际上我们的目标等价于进行一些删除操作使置换环数量增加，直到总数变为 $n$ 的最少步数。考虑当 $m<n$ 的时候一定存在 $i<j,p_i>p_j$，为什么会有这个呢？考虑我们一定存在一次交换 $p_i,p_j$ 的操作，因为是相邻交换，不然就不能出现前面的情况。所以我们删掉这条边就能让环数加一，所以答案有一个下界是 $n-m$。现在考虑是否存在更优的操作，答案是否定的，因为如果对于一个置换里面的操作不用上述做法一定更劣，对于两个置换环操作我们反而会让环数减一，所以不存在更优的结果，于是我们就只用维护置换形态，每次查询暴力统计置换环数量即可。

# 代码

```cpp
int n, m, q, op[N], m1, m2;
struct perm{int A[25]; inline int & operator [](int x){return A[x];}}tr[N << 2];
inline perm operator * (perm a, perm b){perm c; for(int i = 1; i <= n; ++i)c[i] = b[a[i]]; return c;}
inline void init(perm &a){for(int i = 1; i <= n; ++i)a[i] = i;}
inline int get(perm a){
    int s = 0, vs[22]; for(int i = 1; i <= n; ++i)vs[i] = 0;
    for(int i = 1; i <= n; ++i)if(! vs[i]){
        ++s; while(! vs[i])vs[i] = s, i = a[i];
    }
    return s;
}

#define ls x << 1
#define rs ls | 1
#define lson ls, l, mid
#define rson rs, mid + 1, r

inline void pu(int x){tr[x] = tr[ls] * tr[rs];}
inline void bd(int x, int l, int r){
    init(tr[x]); if(l == r)return;
    int mid = l + r >> 1; bd(lson); bd(rson);
}
inline void mdf(int x, int l, int r, int pos, bool o){
    if(l == r){
        if(o)swap(tr[x][m1], tr[x][m2]);
        else init(tr[x]);
        return;
    } int mid = l + r >> 1;
    pos <= mid ? mdf(lson, pos, o) : mdf(rson, pos, o); pu(x);
}

const string FileName = "kon";
signed main(){
    // fileio(FileName);
    n = rd(), m = rd(), q = rd(); bd(1, 1, m);
    for(int i = 1, h; i <= q; ++i){
        h = rd(), m1 = rd(), m2 = rd();
        mdf(1, 1, m, h, op[h] ^= 1);
        wt(n - get(tr[1])); pc('\n');
    }
    return 0;
}
```
