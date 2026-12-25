# Solution

先简单分析一下题目，相当于 A（为了方便用 A 和 B 表示 Aurora 和 Bianca）希望 B 获得的饼干尽可能的少，B 希望自己获得的饼干尽可能的多。

假设不考虑 A 操作，那么 B 会选择他能选择的所有方案中最终饼干最多的，但是显然 A 不希望这样，因此她将 $X$ 选为 B 获得最大值时的那个 $Y$，那么此时 B 只能获得次大值。

可以非常显然的列出一个 dp 方程：设 $f_i$ 表示操作若干次只剩下了 $i\sim n$ 的饼干，**之后** B 能获得的最多饼干数目，有转移 $f_i$ 为所有 $j\in[i+1,n+1]$ 的 $f_{j}+a_{j-1}$ 的次大值，表示 B 这次操作取了 $j$ 这个位置的饼干，前面全部给了 A。

那么我们只需要维护一下后缀的对应的最大值和次大值即可做到 $\mathcal{O}(nq)$ 做这道题。

继续优化，会发现 $1\le a_i \le 50$，可以从这方面入手。

注意到每次操作相当于给次大值加上 $a_i$，不过 $a_i$ 又不大，可以维护最大值和次大值的差，设为 $x$，那么相当于每增加一个数 $k$，有 $x \leftarrow |x-k|$。可以用线段树维护。对于每一个节点维护 $pre_x$ 表示最初为 $x$，经过内部的点后会得到什么值，pushup 是简单的。

时间复杂度 $\mathcal{O}(NV+QV\log N)$。

# Code

```cpp
#include<bits/stdc++.h>
#define IOS cin.tie(0),cout.tie(0),ios::sync_with_stdio(0)
#define ll long long
#define db double
#define pb push_back
#define eb emplace_back
#define MS(x,y) memset(x,y,sizeof(x))
#define MC(x,y) memcpy(x,y,sizeof(x))
#define PLL pair<ll,ll>
#define PII pair<int,int>
//#define Tp template<typename T>
//#define Ts template<typename T,typename ...args>
#define lb(x) ((x)&(-x))
using namespace std;
const int N=1e5+20,M=1e5+20;
const ll INF=1ll<<60,mod=998244353;
namespace H_H{
    int n,q,a[N],sum;
    struct Tree{
        int l,r;
        unsigned char pre[55];
        inline void tag(int x){
            for(int i=0;i<=50;i++) pre[i]=abs(i-x);
        }
        #define l(p) t[p].l
        #define r(p) t[p].r
        #define pre(p,x) t[p].pre[x]
    }t[N<<2];
    void up(int p){
        for(int i=0;i<=50;i++){
            pre(p,i)=pre(p<<1,pre(p<<1|1,i));
        }
    }
    void Build(int p,int l,int r){
        l(p)=l,r(p)=r;
        if(l==r) return t[p].tag(a[l]);
        int mid=(l+r)>>1;
        Build(p<<1,l,mid);Build(p<<1|1,mid+1,r);
        up(p);
    }
    void update(int p,int x,int d){
        if(l(p)==r(p)) return t[p].tag(d);
        int mid=(l(p)+r(p))>>1;
        if(x<=mid) update(p<<1,x,d);
        else update(p<<1|1,x,d);
        up(p);
    }
    int get(){
        return (sum-pre(1,0))>>1;
    }
    int main(){
        cin>>n>>q;
        for(int i=1;i<=n;i++) cin>>a[i],sum+=a[i];
        Build(1,1,n);
        cout<<get()<<"\n";
        for(int i=1,id,x;i<=q;i++){
            cin>>id>>x;id++;
            sum+=x-a[id];a[id]=x;
            update(1,id,x);
            cout<<get()<<"\n";
        }
        return 0;
    }
}
int main(){ 
    freopen("1.in","r",stdin);
    freopen("1.out","w",stdout);
    IOS;H_H::main();
    return 0;
}
```
