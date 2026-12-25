转化问题，设 $f(x)$ 表示让 $\le x$ 的都在 $[1,x]$，$>x$ 的都在 $[x+1,n]$，需要进行到第几级操作，那么就是求 $\min f(x)$。

枚举一个 $x$，考虑此时如何求解，转化为 01 序列，相当于让序列变为 `0000111`。

那么实际上是依次交换前 $x$ 个中最小的 $1$ 和后 $n-x$ 个中最大的 $0$.

设就只关心前 $x$ 个中最后一个 $>x$ 的数在 $i$， 后 $n-x$ 个数中第一个 $\le x$ 的数在 $j$，$f(x)=j-i$。

如何求解 $i,j$？

最暴力的就是用线段树维护前缀/后缀值为 $p$ 的点对应的 $q$，每次查询一个前缀最大值/后缀最小值，从前往后/从后往前扫，依次加入每个点，时间为 $\mathcal{O}(n\log n)$。

发现是单点查询，前后缀询问，上 BIT 说不定可以过，但本着对数据范围的尊重，还是想 $\mathcal{O}(n)$ 的做法。

以 $i$ 的求解为例，发现若有 $a_u<a_v,u<v$，对于所有 $\ge i$ 的 $x$，你无论如何都不会用到 $v$ 充当 $i$。

注意，只有当 $p_i> i$ 的时候，才可能入栈。

那么维护一个单调栈即可，$j$ 的求解类似。

很好奇为啥题解区都是链表。

```c++
#include<bits/stdc++.h>
#define ull unsigned long long
#define ll long long
#define p_b push_back
#define m_p make_pair
#define pii pair<int,int>
#define fi first
#define se second
#define ls k<<1
#define rs k<<1|1
#define mid ((l+r)>>1)
#define gcd __gcd
#define lowbit(x) (x&(-x))
using namespace std;
int rd(){
    int x=0,f=1; char ch=getchar();
    for(;ch<'0'||ch>'9';ch=getchar())if (ch=='-') f=-1;
    for(;ch>='0'&&ch<='9';ch=getchar())x=(x<<1)+(x<<3)+(ch^48);
    return x*f;
}
void write(int x){
    if(x>9) write(x/10);
    putchar('0'+x%10);
}
const int N=4e6+5,INF=0x3f3f3f3f;
stack<int> sta;
int n,p[N],f[N];
void solve(){
    n=rd();for(int i=1;i<=n;i++)p[i]=rd(),f[i]=INF;
    while(!sta.empty()) sta.pop();
    for(int i=1;i<=n;i++){
        while(!sta.empty()&&p[sta.top()]<=i) sta.pop();
        if(p[i]>i){
            while(!sta.empty()&&p[sta.top()]<p[i])sta.pop();
            sta.push(i);
        }
        if(!sta.empty())f[i]=-sta.top();
    }
    while(!sta.empty()) sta.pop();
    for(int i=n;i>=1;i--){
        while(!sta.empty()&&p[sta.top()]>i) sta.pop();
        if(!sta.empty())f[i]+=sta.top();
        if(p[i]<=i){
            while(!sta.empty()&&p[sta.top()]>p[i])sta.pop();
            sta.push(i);
        }
    }
    int ans=INF;for(int i=1;i<=n;i++) ans=min(ans,f[i]);
    if(ans==INF) puts("0");
    else printf("%d\n",n-ans);
}

int main(){
    int T=rd();
    while(T--) solve();
    return 0;
}
```
