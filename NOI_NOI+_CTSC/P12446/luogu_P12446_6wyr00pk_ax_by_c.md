首先考虑最大值，即要求出笛卡尔树，要么是从上到下要么是从左到右，这里考虑从左到右。

本质就是单调栈，发现可以询问栈顶到当前元素的区间来比较它们的大小，于是用 $2n$ 次询问就可以求出笛卡尔树信息了。

考虑次大值，只需要比较最大值两侧最大值哪个更大。由于通过单调栈已经可以求出每个值左侧第一个比它大的，考虑求出每个值左侧第二个比它大的。

手玩一下容易发现，可以对于单调栈中相邻两个元素，维护它们之间的第二层单调栈。新加元素时被弹掉的元素就会进入第二层，然后弹不动了之后去对应的第二层弹即可。

这样就可以在 $4n$ 次询问内求出要的信息，那么将右侧最大值左侧第二个比它大的位置与左侧最大值比较即可得出答案，以上过程均容易说明正确性。

```cpp
#include<bits/stdc++.h>
#define rep(i,l,r) for(int qwp=(r),i=(l);i<=qwp;i++)
#define per(i,r,l) for(int qwp=(l),i=(r);i>=qwp;i--)
#define pb push_back
#define pob pop_back
#define SZ(x) (int)((x).size())
using namespace std;
typedef vector<int> arr;
constexpr int N=512+5;
inline int ask(int l,int r){
    cout<<"? "<<l<<' '<<r<<endl;
    int p;cin>>p;return p;
}
int n,q;arr stk,STK[N];int l1[N],l2[N];
inline int mxp(int l,int r){while(l<=l1[r])r=l1[r];return r;}
inline int query(int l,int r){
    int m=mxp(l,r);if(m==l)return mxp(l+1,r);if(m==r)return mxp(l,r-1);
    int p=mxp(l,m-1),q=mxp(m+1,r);return l2[q]<p?q:p;
}
int main(){
    cin>>n;
    rep(i,1,n){
        while(!stk.empty()&&ask(stk.back(),i)==stk.back())STK[i].pb(stk.back()),stk.pob();
        if(stk.empty())l1[i]=0;
        else{
            l1[i]=stk.back();auto &s=STK[l1[i]];
            while(!s.empty()&&ask(s.back(),i)==i)s.pob();
            l2[i]=s.empty()?(SZ(stk)==1?0:stk[SZ(stk)-2]):s.back();
        }
        stk.pb(i),reverse(STK[i].begin(),STK[i].end());
    }
    cout<<"!"<<endl;
    cin>>q;while(q--){int l,r;cin>>l>>r;cout<<query(l,r)<<endl;}
    return 0;
}
/*
ulimit -s 1048576
g++ -O2 -std=c++14 -static A.cpp -o %;size %;time ./% < A.in > A.out
*/
```
