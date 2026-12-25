## 一、题目描述  

给一个序列 $a_1,\dots a_n$ 和一个正整数 $k$，$Q$ 次询问，每次询问一个区间 $l \sim r$ 求该区间中任取元素集合的异或结果 $v$ 与 $k$ 按位或（$v \cup k$）的最大值。

## 二、解题思路  

先不考虑 $k$ 考虑求区间异或和最大值，显然用线段树合并线性基即可求解。

考虑 $k$ 的每一位，如果为 $1$，则这一位在最终结果必然为 $1$，故线性基中可以不考虑这一位，把所有的数这一位都置为 $0$。其他位对线性基没有影响，照常取最大值即可。

我们发现这是一个对 $k$ 取反变成 $k1$，再把每个数与 $k1$ 取与的操作。

线段树与线性基合并即可。复杂度 $O(n \log n + Q \log^3 n)$。

## 三、AC 代码  

```cpp
#include<bits/stdc++.h>
typedef long long ll;
using namespace std;
#define N 40010
#define P 28
#define mid ((l+r)>>1)
struct linebase{
    int bas[2+P];
    void clear(){memset(bas,0,sizeof(bas));}
    void insert(int x){
        int i;
        for(i=P;i>=0;i--){
            if(!(x&(1<<i)))continue;
            if(!bas[i]){
                bas[i]=x;
                return;
            }
            x^=bas[i];
        }
    }
}emp,t[N];
int L[N],R[N];
linebase merge(linebase a,linebase b){
    int i;
    for(i=P;i>=0;i--)if(a.bas[i])b.insert(a.bas[i]);
    return b;
}
int a[N];
void build(int p,int l,int r){
    L[p]=l;R[p]=r;
    t[p].clear();
    if(l==r){
        t[p].insert(a[l]);
        return;
    }
    build(p<<1,l,mid);
    build(p<<1|1,mid+1,r);
    t[p]=merge(t[p<<1],t[p<<1|1]);
}
linebase query(int p,int l,int r){
    if(L[p]>=l&&R[p]<=r)return t[p];
    if(!L[p]||L[p]>r||R[p]<l)return emp;
    return merge(query(p<<1,l,r),query(p<<1|1,l,r));
}
int main(){
    int i,T;
    scanf("%d",&T);
    emp.clear();
    while(T--){
        int n,q,k;
        memset(L,0,sizeof(L));
        memset(R,0,sizeof(R));
        scanf("%d%d%d",&n,&q,&k);
        k=~k;
        for(i=1;i<=n;i++){
            scanf("%d",&a[i]);
            a[i]&=k;
        }
        k=~k;
        build(1,1,n);
        while(q--){
            int l,r,ans=k;
            scanf("%d%d",&l,&r);
            linebase cur=query(1,l,r);
            for(i=P;i>=0;i--)ans=max(ans,ans^cur.bas[i]);
            printf("%d\n",ans);
        }
    }
    return 0;
}
```
