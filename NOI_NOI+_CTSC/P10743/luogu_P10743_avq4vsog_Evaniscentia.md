[题目传送门](https://www.luogu.com.cn/problem/P10743)。

## 思路

不妨假设区间 $[l,r]$ 存在一种划分使得 $\mathrm{OR}_{i\in S_1} a_i=\mathrm{AND}_{i\in S_2}a_i=x$，令 $k=\mathrm{popcount}(x)$，那么很显然区间内 $\mathrm{popcount}$ 小于 $k$ 的数都在 $S_1$（或集合）里，大于 $k$ 的数都在 $S_2$（与集合）里，等于 $k$ 的可以随便分配。

不妨对于每个 $k$，用线段树维护区间中 $\mathrm{popcount}$ 恰好为 $k$ 的数的按位或和按位与，在询问中枚举每个 $k$，并求出对应的或集合和与集合，判断是否相等即可，注意区间内 $\mathrm{popcount}$ 恰好为 $k$ 的数只有一种。

时间复杂度 $\mathcal O (q\log n\log V)$。


```cpp
#include <bits/stdc++.h>
#define ll long long
using namespace std;

const int Maxn=1e5+7;
int n,Q;
int a[Maxn],b[Maxn];
int q0[32],q1[32],c0[32],c1[32],s0[32],s1[32],t[32];

struct TREE{
    int l,r;
    int vA,vO,c;
}tree[31][Maxn<<2];

inline int OR(int x,int y){
    if(x==-1 or y==-1) return x+y+1;
    return x|y;
}
inline int AND(int x,int y){
    if(x==-1 or y==-1) return x+y+1;
    return x&y;
}
inline void pushup(int wh,int node){
    tree[wh][node].vA=AND(tree[wh][node<<1].vA,tree[wh][node<<1|1].vA);
    tree[wh][node].vO=OR(tree[wh][node<<1].vO,tree[wh][node<<1|1].vO);
    tree[wh][node].c=tree[wh][node<<1].c+tree[wh][node<<1|1].c;
}
void buildtree(int wh,int node,int l,int r){
    tree[wh][node].l=l,tree[wh][node].r=r;
    if(l==r){
        tree[wh][node].vA=tree[wh][node].vO=b[l];
        tree[wh][node].c=(b[l]>=0);
        return ;
    }
    int mid=l+r>>1;
    buildtree(wh,node<<1,l,mid);
    buildtree(wh,node<<1|1,mid+1,r);
    pushup(wh,node);
}
TREE query(int wh,int node,int l,int r){
    if(tree[wh][node].l>=l and tree[wh][node].r<=r) return tree[wh][node];
    int mid=tree[wh][node].l+tree[wh][node].r>>1,ret0=-1,ret1=-1,ret2=0;
    if(l<=mid){
        TREE s=query(wh,node<<1,l,r);
        ret0=OR(ret0,s.vO),ret1=AND(ret1,s.vA),ret2+=s.c;
    }
    if(r>mid){
        TREE s=query(wh,node<<1|1,l,r);
        ret0=OR(ret0,s.vO),ret1=AND(ret1,s.vA),ret2+=s.c;
    }
    return (TREE){0,0,ret1,ret0,ret2};
}

int main(){
    scanf("%d%d",&n,&Q);
    for(int i=1;i<=n;i++) scanf("%d",&a[i]);
    for(int i=0;i<=30;i++){
        for(int j=1;j<=n;j++){
            if(__builtin_popcount(a[j])==i) b[j]=a[j];
            else b[j]=-1;
        }
        buildtree(i,1,1,n);
    }
    while(Q--){
        int l,r;
        scanf("%d%d",&l,&r);
        for(int i=0;i<=30;i++){
            TREE s=query(i,1,l,r);
            q0[i]=s0[i]=s.vO,q1[i]=s1[i]=s.vA,c0[i]=s.c,c1[i]=s.c,t[i]=s.c;
        }

        bool tag=0;
       
        for(int i=1;i<=30;i++) q0[i]=OR(q0[i],q0[i-1]),c0[i]+=c0[i-1];
        for(int i=29;~i;i--) q1[i]=AND(q1[i],q1[i+1]),c1[i]+=c1[i+1];


        for(int i=0;i<=30;i++){
            if(c0[i] and c1[i+1] and q0[i]==q1[i+1]) tag=1;
            if(q0[i]==q1[i] and t[i]>=2 and s0[i]==s1[i]) tag=1;
        } 
            
        if(tag) puts("YES");
        else puts("NO");
    }

    return 0;
}

```
