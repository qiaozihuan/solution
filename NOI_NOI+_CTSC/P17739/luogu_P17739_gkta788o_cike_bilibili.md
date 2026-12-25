updata on 11.18：有边界写挂了没绷住，注意集合元素个数 $<2$ 时不能取次大值，虽然在一般的评测环境下也不会 RE，但还是加上了。哦对了下面那篇题解好像也挂了。

---

考虑一个局面怎么求答案，其实 $A$ 只有两种选法，要么选最大的 $a_i$ 让 $B$ 去选剩下的最大的 $b_i$，要么 $A$ 选那个最大的 $b_i$ 对应的 $a_i$，把 $B$ 的最大值堵住，然后 $B$ 去选剩下最大的 $b_i$。

我们考虑 $B$ 会去如何删点，假设当前有一个最优局面，$B$ 要去删一个点从而影响答案，首先肯定不会删自己选的那个点，因为就更劣了，然后也不会去删当前除 $A,B$ 的选点以外的点，因为不会影响答案，那么，$B$ 就只能去选 $A$ 的选点了。

那么如果选了 $A$ 的选点也更劣了怎么办呢，假设说现在选了 $A$ 会更劣，由于选那些无关的点不会影响答案，我们相当于可以将当前的操作存着，等到后面存的操作够多了再用，但是我们发现，在用的时候，还是要先填 $A$ 的选点，然后 $A$ 会选一个新点，然后再把这个点填掉，由此往复，然后发现，这样的操作等价于每一次都将 $A$ 的选点删掉，然后将答案取前缀 $\min$ 即可。

利用 `set` 维护，时间 $O(n \log n)$。

```cpp
#include <bits/stdc++.h>
#define ll long long
#define ull unsigned long long
using namespace std;
namespace Manaka_Ao{
    #define getchar() (p1==p2&&(p2=(p1=buf)+fread(buf,1,1<<20,stdin),p1==p2)?EOF:*p1++)
    char buf[1<<20],*p1=buf,*p2=buf;
    inline int read(){
        int ans=0,w=1;
        char ch=getchar();
        while(ch<48||ch>57){
           if(ch=='-')w=-1;
           ch=getchar();
        }
        while(ch>=48&&ch<=57){
           ans=(ans<<1)+(ans<<3)+ch-48;
           ch=getchar();
        }
        return w*ans;
    }
    const int N=300005;
    int n;
    int a[N],b[N];
    set<pair<int,int> >A,B;
    pair<int,int> get(){//return {pos,ans}
        if(B.size()<2)return {0,0};
        int p=A.rbegin()->second,q=B.rbegin()->second;
        if(p==q)return {p,a[p]-next(B.rbegin())->first};
        int ap=a[p]-b[q],bp=a[q]-next(B.rbegin())->first;
        if(ap>=bp)return {p,ap};
        else return {q,bp};
    }
    signed main(){
        n=read();
        for(int i=1;i<=n;i++)a[i]=read(),b[i]=read();
        for(int i=1;i<=n;i++)A.insert({a[i],i}),B.insert({b[i],i});
        pair<int,int> res=get();
        int ans=res.second,pos=res.first;
        for(int i=0;i<=n-2;i++){
            cout<<ans<<'\n';
            A.erase({a[pos],pos}),B.erase({b[pos],pos});
            res=get();
            ans=min(ans,res.second),pos=res.first;
        }
        return 0;
    }
}
signed main(){
    Manaka_Ao::main();
    return 0;
}

```
