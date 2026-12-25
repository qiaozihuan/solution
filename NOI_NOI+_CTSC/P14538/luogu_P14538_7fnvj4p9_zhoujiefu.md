模拟赛题。除了最后一步都想到了。

猜数题大概率要通过某些办法删掉一半的数。考虑二分。枚举每个数，对序列下表二分。然而这样做只能做到 $O(n\log n)$ 次询问，没前途。

考虑类似于分治的结构。维护当前可能成为答案的下标集合和数值集合。考虑枚举每一个数，查询下标前一半和后一半。如果都出现了，那它就是答案。否则，答案一定在坐标或右边。如果哪边的下标集合和数值集合大小不同，那就在这一侧递归下去，因为答案在数值中贡献了一次，但是在下标中贡献了两次。

然而这样只能做到 $T(n)=2n+T(n/2)$，也就是 $4n$ 次询问。考虑优化。因为只有一个数出现两次，我们可以只询问一侧，如果这一侧已经大小不同，直接递归下去，否则再查询另一侧。这样的话，如果答案在左侧，我们每层只需要 $n$ 次询问。结合随机化，每次把下标集合随机一下，可以做到 $80$ 分左右。

发现左边需要的询问比较少。我们考虑平衡层数和每层询问数。让左边分到全部下标的 $\frac{3}{5}$，就可以通过了。
```cpp
#include<bits/stdc++.h>
#define pii pair<int,int>
#define fi first
#define se second
#define rep(i,a,b) for(int i=a;i<=b;++i)
#define per(i,a,b) for(int i=a;i>=b;--i)
#define debug(x) cerr<<#x<<'='<<x<<'\n'
using namespace std;
mt19937 rnd(19208176),Rnd(time(0));
bool chiedi(vector<int> S, int x);
inline int solve(vector<int>pos,vector<int>val){
    shuffle(pos.begin(),pos.end(),rnd);
    shuffle(val.begin(),val.end(),Rnd);
    vector<int>pl,pr;
    for(int i=0;i<pos.size()*6/10;++i) pl.push_back(pos[i]);
    for(int i=pos.size()*6/10;i<pos.size();++i) pr.push_back(pos[i]);
    vector<int>vl,vr;
    for(int x:val){
        if(chiedi(pl,x)) vl.push_back(x);
        else vr.push_back(x);
    }
    if(pl.size()!=vl.size()) return solve(pl,vl);
    else{
        for(int x:vl) if(chiedi(pr,x)) return x;
        return solve(pr,vr);
    }
}
int delibera(int n){
    vector<int>pos,val;
    rep(i,0,n) pos.push_back(i);
    rep(i,0,n-1) val.push_back(i);
    return solve(pos,val);
}
/*
g++ delete.cpp -c -O2 -std=c++14 -lm
g++ del.cpp -c -O2 -std=c++14 -lm
g++ delete.o del.o -o delete
T(n)=2n+T(n/2)
*/
```
