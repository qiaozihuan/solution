某段话还是挺有文采的。

某个人还是挺不会调的。

------------

显然答案就是所有会被操作的数之和。

考虑对于一位置一旦操作过，左右两个都不会被操作。

所以在一个单调的序列里操作的位置奇偶性相同。

把整个序列根据若干个断点（比两边都大或都小）分成若干个单调的序列，断点位置可以用 set 维护，树状数组维护每个序列内与最大值同奇偶的位置的和。

相邻两个数相同的情况统一归入小于或者大于即可。

这样就得到了答案。

考虑对于 $x$ 的修改操作最多增加或删除 $x-1,x,x+1$ 三个断点，最多影响到左右各两个单调序列（即 $x-1,x+1$ 原为断点，修改后不是断点）。

运用一开始统计答案的方法重构左右各两个单调序列，并增加删除断点即可。

复杂度 $\operatorname{O}(n\log n)$。

------------

细节很多，总结下：

- 各种边界，建议在维护断点的 set 中放入 $0,n+1$，遍历 set 的时候也注意。

- 相同的情况统一归入小于或者大于，其实就是判断是否是断点的时候，一边带等号一边不带。

- 判断序列升降的时候也要注意，相等时先改前面的。

- 修改一个位置的值，既在数组中修改，又要改树状数组。

- 注意统计时把断点算入前一个序列还是后一个。

- 与上一条结合，特判断点比两边小且只与算入他的那个序列的最大位置同奇偶（不算的那个不同奇偶），此时不包含他的序列将他删过了，不需要包含的序列再删。

- 与上一条结合，若不算断点的序列不在重构的区间中，也要特判。因为可能修改后算入一侧的奇偶改变了。

------------

自己想的，但是有同一思路的，不过还是放个代码吧。

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const ll maxn=1e5+26;
ll n,q,a[maxn],x,y,xx,yy,l,r,ans,lst;
set<ll> st;//断点
inline ll lowbit(register ll x){
    return x&-x;
}
namespace Sherry_BiTre{
    ll T[2][maxn];
    inline void Modify(ll op,ll p,ll val){
        while(p<=n){
            T[op][p]+=val;
            p+=lowbit(p);
        }
        return ;
    }
    inline ll Query(ll op,ll l,ll r){
        ll ans=0;
        while(r>0){
            ans+=T[op][r];
            r-=lowbit(r);
        }
        while(l>0){
            ans-=T[op][l];
            l-=lowbit(l);
        }
        return ans;
    }
}
using namespace Sherry_BiTre;
inline void Check(ll x){
    if(x<1||x>n)
        return ;
    if((a[x]>a[x-1])==(a[x]>=a[x+1]))
        st.insert(x);
    else
        st.erase(x);
    return ;
}
inline void Calc(auto l,auto r,ll op){
    lst=0;
    if(l!=st.begin())
        lst=*l-*prev(l);
    for(auto i=l;i!=r;i++){
        x=*i;
        y=*next(i);
        ans+=Query(a[y]>a[x]?(y&1):(x&1),x-1,y-1)*op;
        if((lst&1)&&a[y]>a[x]&&(x&1)==(y&1))
            ans-=a[x]*op;
        lst=y-x;
    }
    return ;
}
int main(){
    scanf("%lld",&n);
    for(ll i=1;i<=n;i++){
        scanf("%lld",&a[i]);
        Modify(i&1,i,a[i]);
    }
    st.insert(0);
    st.insert(n+1);
    for(ll i=1;i<=n;i++)
        Check(i);
    Calc(st.begin(),prev(st.end()),1);
    scanf("%lld",&q);
    while(q--){
        scanf("%lld%lld",&xx,&yy);
        auto l=st.lower_bound(xx),r=st.upper_bound(xx);
        if(l!=st.begin()){
            l--;
            if(l!=st.begin())
                l--;
        }
        if(r==st.end())
            r--;
        else if(next(r)!=st.end()){
            r++;
            if(next(r)!=st.end())
                r++;
        }
        Calc(l,r,-1);
        Modify(xx&1,xx,yy-a[xx]);
        a[xx]=yy;
        Check(xx);
        Check(xx-1);
        Check(xx+1);
        Calc(l,r,1);
        printf("%lld\n",ans);
        // for(auto k=st.begin();k!=st.end();k++)
        //     printf("%lld ",*k);
        // puts("");
    }
    return 0;
}
```
