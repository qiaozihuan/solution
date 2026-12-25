弱化版 [P17894](https://www.luogu.com.cn/problem/P17894)，不强制在线，单点修。

问题是经典的，`(` 视作 $+1$，`)` 视作 $-1$，记录前缀和 $sum$。

我们考虑如果一个 $(l,r)$ 是合法的，那么当且仅当 $sum_l=sum_r$ 且 $\forall i \in [l,r],sum_i-sum_{l-1} \ge 0$。

然后对着这个做就没有什么前途了，我们改变想法，考虑对于 $[l,r]$ 的这一段，用栈消除掉所有的 `()`，那么剩下的必然是 `)` 前缀和 `(` 后缀，且两两之间都有一个可以为空的合法括号序列，那么这个答案就是 $\max_{l'<i\le r'} (p_i-p_{i-1}+1)$。

这个时候考虑又是修改又是区间查询，考虑线段树，问题在于如何合并两个区间，那么我们就是让 $L$ 的后缀和 $R$ 的前缀括号消除，剩下的会并入整体。

然后我们发现这个问题其实就做完了：合并的时候确认出多余的是左侧的还是右侧的然后合并。

修改的话略有不同，因为是区间修改所以肯定不能维护实时状态，但是我们发现对于一段区间来说，它其实可以视作不断异或 $1$ 来决定状态，也就是我们维护一个反状态以及线段树，每次修改就是交换对应的节点，然后我们在正状态上处理查询，就做完了。

线段树要维护什么呢？大概就是上面说的那些东西，具体维护方式因人而异。思路想通了实现起来其实不是太难。

```cpp
#include<bits/stdc++.h>
using namespace std;
struct node{
    int len;
    int ans;
    int fst;
    int lst;
    int sum;
    int minn;
    int lazy;
};
int n,m;
int a[4000005];

struct Node{
    node tree[16000005];
}T1,T2;

inline void lazy(int p){
    if (T1.tree[p].lazy){
        if (T1.tree[p].len == 1){
            T1.tree[p].lazy = T2.tree[p].lazy = 0;
            return;
        }
        T1.tree[p<<1].lazy ^= 1;
        T1.tree[p<<1|1].lazy ^= 1;
        T2.tree[p<<1].lazy ^= 1;
        T2.tree[p<<1|1].lazy ^= 1;
        swap(T1.tree[p<<1], T2.tree[p<<1]);
        swap(T1.tree[p<<1|1], T2.tree[p<<1|1]);
        T1.tree[p].lazy = T2.tree[p].lazy = 0;
    }
}

inline int findf(int p,int val){
    if (T1.tree[p].len==1) return 1;
    lazy(p);
    if (T1.tree[p<<1].minn < val){
        return findf(p<<1,val);
    } else {
        return findf(p<<1|1,val - T1.tree[p<<1].sum) + T1.tree[p<<1].len;
    }
}

inline int findl(int p,int val){
    if (T1.tree[p].len==1) return 1;
    lazy(p);
    if (T1.tree[p<<1|1].minn - T1.tree[p<<1|1].sum < val){
        return findl(p<<1|1,val);
    } else {
        return findl(p<<1,val + T1.tree[p<<1|1].sum) + T1.tree[p<<1|1].len;
    }
}

inline node update(node ls,node rs,int p){
    node res;
    res.len = ls.len + rs.len;
    res.sum = ls.sum + rs.sum;
    res.minn = min(ls.minn, ls.sum + rs.minn);
    res.lazy = 0;

    int l = ls.len - ls.fst;
    int r = rs.lst;

    if (ls.minn <= ls.sum + rs.minn){
        res.fst = ls.fst;
    } else {
        res.fst = ls.len + rs.fst;
        r = findf(p<<1|1, ls.minn - ls.sum) - 1;
    }
    if (ls.minn < ls.sum + rs.minn){
        res.lst = ls.lst;
        l = findl(p<<1, rs.minn) - 1;
    } else {
        res.lst = ls.len + rs.lst;
    }
    res.ans = max(max(ls.ans, rs.ans), l + r);
    return res;
}
inline int FINDF(int p,int val){
    if (T2.tree[p].len==1) return 1;
    lazy(p);
    if (T2.tree[p<<1].minn < val){
        return FINDF(p<<1,val);
    } else {
        return FINDF(p<<1|1,val - T2.tree[p<<1].sum) + T2.tree[p<<1].len;
    }
}

inline int FINDL(int p,int val){
    if (T2.tree[p].len==1) return 1;
    lazy(p);
    if (T2.tree[p<<1|1].minn - T2.tree[p<<1|1].sum < val){
        return FINDL(p<<1|1,val);
    } else {
        return FINDL(p<<1,val + T2.tree[p<<1|1].sum) + T2.tree[p<<1|1].len;
    }
}

inline node UPDATE(node ls,node rs,int p){
    node res;
    res.len = ls.len + rs.len;
    res.sum = ls.sum + rs.sum;
    res.minn = min(ls.minn, ls.sum + rs.minn);
    res.lazy = 0;

    int l = ls.len - ls.fst;
    int r = rs.lst;

    if (ls.minn <= ls.sum + rs.minn){
        res.fst = ls.fst;
    } else {
        res.fst = ls.len + rs.fst;
        r = FINDF(p<<1|1, ls.minn - ls.sum) - 1;
    }
    if (ls.minn < ls.sum + rs.minn){
        res.lst = ls.lst;
        l = FINDL(p<<1, rs.minn) - 1;
    } else {
        res.lst = ls.len + rs.lst;
    }
    res.ans = max(max(ls.ans, rs.ans), l + r);
    return res;
}

inline void build(int p,int l,int r){
    T1.tree[p].lazy = 0;
    T1.tree[p].len = r-l+1;
    if (l==r){
        T1.tree[p].ans = 0;
        T1.tree[p].sum = a[l];
        T1.tree[p].minn = min(0, a[l]);
        if (a[l] < 0){
            T1.tree[p].fst = 1;
            T1.tree[p].lst = 1;
        } else {
            T1.tree[p].fst = 0;
            T1.tree[p].lst = 0;
        }

        T2.tree[p].lazy = 0;
        T2.tree[p].len = 1;
        T2.tree[p].ans = 0;
        T2.tree[p].sum = -a[l];
        T2.tree[p].minn = min(0, -a[l]);
        if (-a[l] < 0){
            T2.tree[p].fst = 1;
            T2.tree[p].lst = 1;
        } else {
            T2.tree[p].fst = 0;
            T2.tree[p].lst = 0;
        }
        return;
    }
    int mid=(l+r)/2;
    build(p<<1,l,mid);
    build(p<<1|1,mid+1,r);
    T1.tree[p] = update(T1.tree[p<<1], T1.tree[p<<1|1], p);
    T2.tree[p] = UPDATE(T2.tree[p<<1], T2.tree[p<<1|1], p);
}

inline void change(int p,int l,int r,int L,int R){
    if (L<=l && r<=R){
        swap(T1.tree[p], T2.tree[p]);
        T1.tree[p].lazy ^= 1;
        T2.tree[p].lazy ^= 1;
        return;
    }
    lazy(p);
    int mid=(l+r)/2;
    if (L<=mid) change(p<<1,l,mid,L,R);
    if (mid<R) change(p<<1|1,mid+1,r,L,R);
    T1.tree[p] = update(T1.tree[p<<1], T1.tree[p<<1|1], p);
    T2.tree[p] = UPDATE(T2.tree[p<<1], T2.tree[p<<1|1], p);
}

inline node query(int p,int l,int r,int L,int R){
    if (L<=l && r<=R){
        return T1.tree[p];
    }
    lazy(p);
    int mid=(l+r)/2;
    if (R<=mid) return query(p<<1,l,mid,L,R);
    if (mid<L) return query(p<<1|1,mid+1,r,L,R);
    return update(query(p<<1,l,mid,L,R), query(p<<1|1,mid+1,r,L,R), p);
}
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
    cin>>n>>m;
    for (int i=1;i<=n;i++){
        int x; cin>>x;
        a[i] = x ? -1 : 1;
    }
    build(1,1,n);
    int lst=0;
    while (m--){
        int op,l,r;
        cin>>op>>l>>r;
        l = (lst + l) % n + 1;
        r = (lst + r) % n + 1;
        if (l > r) swap(l,r);
        if (op==1){
            int ans = query(1,1,n,l,r).ans;
            cout << ans << '\n';
            lst = ans;
        } else {
            change(1,1,n,l,r);
        }
    }
    return 0;
}
```
