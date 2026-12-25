## 前言

转化有点意思，但是转化后非常无聊的 DS。

## Solution

首先，将询问转化为可以花费 $\gcd(\{a_l,a_{l+1},\ldots,a_r \})$ 的代价得知 $pre_r-pre_{l-1}$ 的值。

所以每次询问我们就可以得到一个 $pre_x$ 和 $pre_y$ 的关系式。（$x,y\in[0,n]$）

根据这个关系式，我们知道其中一个值，就可以知道另一个。而再加入第三个值，同样可以知一推二。

我们发现这是一个连通性状物。

仔细思考一下，我们发现询问一对已经知道关系的值显然不优。

因此原问题转化为求 $n+1$ 个点的完全图的 MST，$i$ 和 $j$（$i\lt j$）两点之间的边权为 $\gcd(\{a_{i+1},a_{i+2},\ldots,a_{j} \})$。

---

有一个比较显然的性质是，固定一个 $i$ 时，从 $i$ 开始向左右延伸的 $\gcd$ 单调不升。

因此根据 Prim 算法的思想，可知点 $i$ 要么连 $0$，要么连 $n$。

那么相应的，就有 $0$ 和 $n$ 之间一定有边。

---

不难注意到，前缀 $\gcd$ 单调不升，后缀 $\gcd$ 单调不降。

故必定存在一个位置，使这个位置前的所有点都连向 $n$，这个位置之后的所有点都连向 $0$。

每次修改后在线段树上二分这个位置，问题变成求前缀 $\gcd$ 的前缀和与后缀 $\gcd$ 的后缀和。

显然，前缀 $\gcd$ 只有 $O(\log V)$ 种不同的取值，朴素每次二分寻找连续段计算是四只 $\log$。

或者反过来，多开两个线段树维护前缀 $\gcd$ 和后缀 $\gcd$，每次更新是四只 $\log$。

如果你的常数比较小，这两个做法说不定能过。

---

有一种极小常数的分治方法，可以计算 $f(x)$ 在一个区间上的所有值。这个方法适用于满足以下性质的 $f(x)$：

- 单调不升或单调不降。
- 不同的数的种类数的上界较小。
- 能够在可接受的时间内计算单个 $f(x)$。

每次进行分治时，检查当前分治两端的值是否相等。

若相等，直接返回；否则向两边递归。

如果对已经计算过的 $f(x)$ 加上记忆化还能进一步减小常数。

这个复杂度我不太会分析，我猜测是三只 $\log$。但是这个东西跑的飞快，加上朴素的快读目前能卡进最优解第四。

## Code

一个可以使用类似的分治做法的题：[P14719](https://www.luogu.com.cn/problem/P14719)。

:::info[代码]
```cpp
#include<bits/stdc++.h>
#define inf 0x3f3f3f3f
#define infll 0x3f3f3f3f3f3f3f3fll
using namespace std;

#ifdef ONLINE_JUDGE
#define getchar getchar_unlocked
#define putchar putchar_unlocked
#endif

template <typename Tp> static inline void read(Tp&x){
    int f=1;x=0;char c=getchar();
    while(c<'0'||c>'9') f=(c=='-'?-f:f),c=getchar();
    while(c>='0'&&c<='9') x=(x<<1)+(x<<3)+(c^48),c=getchar();
    x*=f;
}
template <typename Tp,typename...Ts> static inline void read(Tp&x,Ts&...Args){read(x),read(Args...);}

template <typename Tp> static inline void print(Tp x){
    if(x<0) putchar('-'),x=-x;
    if(x<=9) putchar(x^48);
    else print(x/10),putchar((x%10)^48);
}
template <typename Tp,typename...Ts> static inline void print(Tp x,Ts ...Args){print(x),putchar('\n'),print(Args...);}

class segmenttree{
    private:
        struct node{
            int l,r;
            int v;
        }t[400010];

    public:
        void pushup(int p){
            t[p].v=__gcd(t[p<<1].v,t[p<<1|1].v);
        }

        void build(int l,int r,int *a,int p=1){
            t[p]={l,r,0};
            if(l==r) return t[p].v=a[l],void();
            int mid=(l+r)>>1;
            build(l,mid,a,p<<1);
            build(mid+1,r,a,p<<1|1);
            pushup(p);
        }

        void modify(int x,int v,int p=1){
            if(t[p].l==t[p].r) return t[p].v=v,void();
            int mid=(t[p].l+t[p].r)>>1;
            if(x<=mid) modify(x,v,p<<1);
            else modify(x,v,p<<1|1);
            pushup(p);
        }
        
        int query(int l,int r,int p=1){
            if(l<=t[p].l&&t[p].r<=r) return t[p].v;
            int mid=(t[p].l+t[p].r)>>1;
            int res=0;
            if(l<=mid) res=__gcd(res,query(l,r,p<<1));
            if(r>mid) res=__gcd(res,query(l,r,p<<1|1));
            return res;
        }

        int getpos(int pre=0,int suf=0,int p=1){
            if(t[p].l==t[p].r) return t[p].l;
            int mpre=__gcd(pre,t[p<<1].v);
            int msuf=__gcd(suf,t[p<<1|1].v);
            if(mpre<=msuf) return getpos(pre,msuf,p<<1);
            else return getpos(mpre,suf,p<<1|1);
        }
}segt;

int n,q;
int a[100010];

int mem[100010];
vector<int> tmp;

int getgcd_pre(int x){
    if(mem[x]) return mem[x];
    return tmp.push_back(x),mem[x]=segt.query(1,x);
}

long long solve_pre(int l,int r){
    if(getgcd_pre(l)==getgcd_pre(r)) return 1ll*mem[l]*(r-l+1);
    int mid=(l+r)>>1;
    long long ans=solve_pre(l,mid)+solve_pre(mid+1,r);
    return ans;
}

int getgcd_suf(int x){
    if(mem[x]) return mem[x];
    return tmp.push_back(x),mem[x]=segt.query(x,n);
}

long long solve_suf(int l,int r){
    if(getgcd_suf(l)==getgcd_suf(r)) return 1ll*mem[l]*(r-l+1);
    int mid=(l+r)>>1;
    long long ans=solve_suf(l,mid)+solve_suf(mid+1,r);
    return ans;
}

void undo(){for(int x:tmp) mem[x]=0;tmp.clear();}

long long calc(){
    int pos=segt.getpos();
    long long ans=0;
    ans+=solve_suf(1,pos);
    undo();
    ans+=solve_pre(pos,n);
    undo();
    return ans-segt.query(1,n);
}

int main(){
    read(n,q);
    for(int i=1;i<=n;i++) read(a[i]);
    segt.build(1,n,a);

    print(calc());putchar(0xa);
    while(q--){
        int x,v;read(x,v);
        segt.modify(x,v);
        print(calc());putchar(0xa);
    }
    
    # ifdef TakanashiHoshino
    cerr<<"\nUsed time: "<<clock()*1.0/CLOCKS_PER_SEC<<"s.\n";
    # endif
    return 0;
}
```
:::
