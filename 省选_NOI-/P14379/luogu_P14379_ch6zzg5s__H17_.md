## 题目分析

根据 ChA 的策略，我们非常容易想到 $\operatorname{mex}$ 函数，不妨把所有数全都减去一。

考虑先求原问题，修改通常不会很困难。

原问题相当于求有多少区间可以分成两半，使得这两半的 $\operatorname{mex}$ 不同。

我们观察这样的区间的性质：如果这个区间没有 $0$ 那怎么拆分两半的 $\operatorname{mex}$ 应该都是 $0$。如果这个区间有 $0$，除非两端都是 $0$，否则一定可以让一边没有 $0$。如果两端都是 $0$，如果有一个 $1$，那一定可以构造 $\operatorname{mex}_l=2,\operatorname{mex}_r=1$，否则两半 $\operatorname{mex}$ 一定都是 $1$。

综上，不能造成贡献的区间是如下中的一种：
1. 不存在 $0$；
2. 两端都是 $0$ 且有 $1$。

动态维护的话所以开两个 `set` 维护非 $0$ 颜色段和非 $1$ 颜色段，修改的时候算一下贡献的变化就行。

时间复杂度 $O(n+q\log n)$。

## 代码

```cpp
#include<bits/stdc++.h>
#define not1 H17_AK_NOIP
#define int long long
using namespace std;
constexpr int N=1e6+1;
int n,q,a[N],cnt[N],ans;
set<pair<int,int> >not0,not1;
void add(int x,int k){
    #define lowbit(x) ((x)&(-(x)))
    for(;x<=n;x+=lowbit(x))
        cnt[x]+=k;
    return;
    #undef lowbit
}
int qry(int x){
    #define lowbit(x) ((x)&(-(x)))
    int ret=0;
    for(;x;x-=lowbit(x))
        ret+=cnt[x];
    return ret;
    #undef lowbit
}
int qry(int l,int r){
    if(l>r)
        return 0;
    return qry(r)-qry(l-1);
}
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(nullptr),cout.tie(nullptr);
    cin>>n>>q;
    for(int i=1;i<=n;i++){
        cin>>a[i];
        a[i]--;
        if(!a[i])
            add(i,1);
    }
    auto getseg=[](int len)->int{
        return len*(len+1)/2;
    };
    for(int i=1,lst=1;i<=n+1;i++){
        if((i==n+1||a[i]==0)){
            if(lst!=i){
                not0.insert({lst,i-1});
                ans+=getseg(i-lst);
            }
            lst=i+1;
        }
    }
    for(int i=1,lst=1;i<=n+1;i++){
        if((i==n+1||a[i]==1)){
            if(lst!=i){
                not1.insert({lst,i-1});
                ans+=getseg(qry(lst,i-1));
            }
            lst=i+1;
        }
    }
    for(int pos,val;q;--q){
        cin>>pos>>val;
        val--;
        if(a[pos]==val){
            cout<<getseg(n)-ans<<'\n';
            continue;
        }
        if(a[pos]==1){
            int l=pos,r=pos,vl=0,vr=0;
            auto it=not1.upper_bound({pos,0});
            if(it!=not1.end()&&(it->first)==r+1){
                r=(it->second),vr=qry(it->first,it->second);
                it=not1.erase(it);
            }
            if(it!=not1.begin()&&((--it)->second)==l-1){
                l=(it->first),vl=qry(it->first,it->second);
                not1.erase(it);
            }
            not1.insert({l,r});
            ans+=vl*vr;
        }
        if(val==1){
            auto it=(--not1.lower_bound({pos+1,0}));
            auto[l,r]=(*it);
            ans-=qry(l,pos)*qry(pos,r);
            not1.erase(it);
            if(l!=pos)
                not1.insert({l,pos-1});
            if(pos!=r)
                not1.insert({pos+1,r});
        }
        if(a[pos]==0){
            int l=pos,r=pos,vl=0,vr=0;
            auto it=not0.upper_bound({pos,0});
            if(it!=not0.end()&&(it->first)==r+1){
                r=(it->second),vr=(it->second)-(it->first)+1;
                it=not0.erase(it);
            }
            if(it!=not0.begin()&&((--it)->second)==l-1){
                l=(it->first),vl=(it->second)-(it->first)+1;
                not0.erase(it);
            }
            not0.insert({l,r});
            ans+=(vl+1)*(vr+1);
            it=not1.lower_bound({pos+1,0});
            if((it--)!=not1.begin()&&(it->first)<=pos&&pos<=(it->second))
                ans-=qry(it->first,it->second);
        }
        if(val==0){
            auto it=(--not0.lower_bound({pos+1,0}));
            auto[l,r]=(*it);
            ans-=(pos-l+1)*(r-pos+1);
            not0.erase(it);
            if(l!=pos)
                not0.insert({l,pos-1});
            if(pos!=r)
                not0.insert({pos+1,r});
            it=(--not1.lower_bound({pos+1,0}));
            ans+=qry(it->first,it->second)+1;
        }
        if(!a[pos])
            add(pos,-1);
        a[pos]=val;
        if(!a[pos])
            add(pos,1);
        cout<<getseg(n)-ans<<'\n';
    }
    return 0;
}
```
