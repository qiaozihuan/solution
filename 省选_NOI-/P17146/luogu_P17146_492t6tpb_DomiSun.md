# 线段树 + 线性基

## 题目描述

给定一个序列 $a_i$ 和一个正整数 $K$。
有 $Q$ 次询问，每次询问一个区间 $[l,r]$，求该区间中任取元素集合的异或和 $sum$ 与 $K$ 取或 $(sum | K)$ 的最大值。

---

## 解题思路

我们先不考虑 $K$，考虑求区间异或和最大值，显然用线段树合并线性基即可求解。$($ 不会线性基的可以先自行学习 $)$

考虑 $K$ 的每一位，如果为 $1$，则这一位在最终结果必然为 $1$，故**线性基**中可以不考虑这一位，把所有的数这一位都置为 $0$。其他位对线性基没有影响，照常取最大值即可。

我们不难发现上面这段是一个对 $K$ 取反变成 $K'$，再把每个数与 $K'$ 取与的操作。

线段树 + 线性基合并即可。复杂度 $O(pn + Qp^3)$，$p$ 是二进制位数 $p = 30$。

---

## 代码实现
```cpp
#include <bits/stdc++.h>
using namespace std;
const int N = 10005;
const int M = 31;
struct node{
    int b[M];
    node(){memset(b,0,sizeof(b));}
    void clear(){memset(b,0,sizeof(b));}
    void insert(int x){
        for(int i = M - 1;i >= 0;i--){
            if(!(x >> i & 1)) continue;
            if(!b[i]){b[i] = x;return;}
            x ^= b[i];
        }
    }
    void merge(const node& other){
        for(int i = M - 1;i >= 0;i--) if(other.b[i]) insert(other.b[i]);
    }
    int querymax(int base){
        int res = base;
        for(int i = M - 1;i >= 0;i--) if((res ^ b[i]) > res) res ^= b[i];
        return res;
    }
};
int n,q,k;
int a[N];
node tree[N << 2];
node mergenode(const node& x,const node& y){
    node res;
    res.merge(x);
    res.merge(y);
    return res;
}
void build(int p,int l,int r){
    tree[p].clear();
    if(l == r){
        tree[p].insert(a[l]);
        return;
    }
    int mid = (l + r) >> 1;
    build(p << 1,l,mid);
    build(p << 1 | 1,mid + 1,r);
    tree[p] = mergenode(tree[p << 1],tree[p << 1 | 1]);
}
node query(int p, int l, int r, int L, int R){
    if(L <= l && r <= R) return tree[p];
    int mid = (l + r) >> 1;
    if(R <= mid) return query(p << 1,l,mid,L,R);
    if(L > mid) return query(p << 1 | 1,mid + 1,r,L,R);
    node left = query(p << 1,l,mid,L,R);
    node right = query(p << 1 | 1,mid + 1,r,L,R);
    return mergenode(left,right);
}
int main(){
    int T;
    cin >> T;
    while(T--){
        cin >> n >> q >> k;
        int mask = (~k);
        for(int i = 1;i <= n;i++){
            cin >> a[i];
            a[i] &= mask;
        }
        build(1,1,n);
        while(q--){
            int l,r;
            cin >> l >> r;
            node cur = query(1,1,n,l,r);
            int ans = cur.querymax(k);
            cout << ans << '\n';
        }
    }
    return 0;
}
```
