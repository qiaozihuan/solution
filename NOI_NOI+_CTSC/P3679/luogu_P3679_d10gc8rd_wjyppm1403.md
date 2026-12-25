呃呃。

注意到 $n,m\le 20$，考虑状压选取的点集合，但是我们只能状压一个不能状压另一个，如果直接做将会达到 $O(nm 2^{2n})$ 无法通过，复杂度启示 $O(n^22^n)$ 也就是说我们只能状压一个点集，考虑到我们还没有分析性质，分析性质。

现在的问题就是我们只能状压二分图中一部的点集，考虑到上面算法的瓶颈在于我们必须知道我们和哪些点匹配了。联想到 Hall 定理可以帮助我们在只有点集合大小的情况下完成匹配，题目要求就是两个选取出来的点集 $A'$ 和 $B'$ 有完美匹配，但是点集合大小我们只能知道一个集合的大小，如何推出是否有完美匹配呢？

考虑拆分法，由于二分图两部点之间是独立的，我们只需要算一部的选取点集合所有点匹配（如果存在无法匹配我们可以去掉，这个状态在之后一定会枚举到），注意到题目只要求一个匹配覆盖即可而不是点集之间的匹配，那么也就是说点集合我们只需要满足完美匹配即可，只要满足完美匹配我们就可以和右部点选择的点集两两配对组成答案。

那么根据 Hall 定理不难发现一个题目限制的性质：由于点集要求全部都选。而对于左部点集 $A'$ 和右部点集 $B'$，只要两者 $A'$ 和 $B'$ 都对其能够到达的点完美匹配即可满足两者必定存在一个匹配覆盖。即两个合法点集合的配对就能够满足题目限制。

考虑证明必要性：显然若有覆盖 $A\cup B$ 的匹配，显然能分别覆盖 $A$ 和 $B$。充分性：$A$ 与覆盖 $B$ 的匹配，则对任意 $S\subseteq A\cup B$ 都满足 Hall 条件（因为 $S$ 来自两侧，邻居落在不同的两侧，不会重叠），从而存在匹配覆盖 $A\cup B$。

那么只需要状压点集合即可，分别状压，将合法方案存储下来，最后统计答案的时候用二分求出有多少个合法点即可，时间复杂度 $O(n^2 2^n+m^2 2^m)$。


```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
constexpr int MN=21;
int n,m,t,sa[1<<MN],sb[1<<MN],va[1<<MN],vb[1<<MN],cnt[1<<MN],f[1<<MN],ans;
vector<int> ansa,ansb;

int lowbit(int x){
    return x&(-x);
}

signed main(){
    cin>>n>>m;
    for(int i=1;i<=n;i++){
        for(int j=1;j<=m;j++){
            int qwq;
            char x;
            cin>>x;
            qwq=(x=='1');
            sa[1<<(i-1)]|=qwq<<(j-1);
            sb[1<<(j-1)]|=qwq<<(i-1);
        }
    }
    for(int i=0;i<n;i++){
        cin>>va[1<<i];
    }
    for(int i=0;i<n;i++){
        cin>>vb[1<<i];
    }
    for(int i=0;i<(1<<20);i++){
        int lb=lowbit(i);
        cnt[i]=cnt[i>>1]+(i&1);
        if(i!=lb){
            va[i]=va[i-lb]+va[lb];
            sa[i]=sa[i-lb]|sa[lb];
            vb[i]=vb[i-lb]+vb[lb];
            sb[i]=sb[i-lb]|sb[lb];
        }
    }
    for(int i=0;i<(1<<n);i++){
        f[i]=1;
        for(int j=0;j<n;j++){
            if(i>>j&1) f[i]&=f[i^(1<<j)];
        }
        f[i]&=cnt[i]<=cnt[sa[i]];
        if(f[i]) ansa.push_back(va[i]); 
    }
    for(int i=0;i<(1<<m);i++){
        f[i]=1;
        for(int j=0;j<m;j++){
            if(i>>j&1) f[i]&=f[i^(1<<j)];
        }
        f[i]&=cnt[i]<=cnt[sb[i]];
        if(f[i]) ansb.push_back(vb[i]); 
    }
    cin>>t;
    sort(ansb.begin(),ansb.end());
    for(auto p:ansa){
        ans+=ansb.end()-lower_bound(ansb.begin(),ansb.end(),t-p);
    }
    cout<<ans;

    

    return 0;
}
```
