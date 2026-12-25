# 前言

感觉证明只保留最大的即可还是太吃操作了。

对于每个位置保留下一个是 `U` 或 `D` 的结果的正确性，看上去似乎是显然的，但感觉并非如此，也并没有题解去证明。故本题解给出一个证明。

# 分析

用 $0$ 表示由小向大转移（`U`），用 $1$ 表示由大向小转移（`D`）。

设 $dp_{i,0/1}$ 表示选择了位置 $i$，且下一个字符是 $0/1$ 时选出的最大长度。下面证明更短的被忽略不影响正确性。

不妨对 $(i,0)$ 研究，假设存在一个在 $i$ 处更短的解，往后延伸到长度为 $dp_{i,0}$ 时是位置 $p$。

若 $A_i>A_p$，$i$ 处一定更优，选择更多。那么 $A_i<A_p$。

设 $i$ 前驱位置是 $j$，$p$ 前驱位置是 $q$，若 $A_j<A_i\land A_q<A_p$，那么一定可以从 $j$ 向 $p$ 转移，不影响正确性。

则 $A_j>A_i\land A_q>A_p$，此时若 $A_j>A_q$，那么存在 $j\to q\to p$ 的转移，不影响正确性。则 $A_j<A_q$。

按照上述过程不断取前驱，一定会从 $p$ 取到 $i$，则有 $A_i>A_{q_1}>A_{q_2}>\cdots>A_{q_r}>A_p$，而 $A_i<A_p$，矛盾。

故更短的情况被忽略不影响正确性。实现上开 $4$ 个树状数组维护即可，注意一些 corner，复杂度 $O(n\log{n})$。

# 实现

:::info[code]
```cpp
#include<bits/stdc++.h>
using namespace std;

const int N=300005;
string SS;
int n,A[N],dp[N][2],ans;

template<typename qwq>inline qwq pmin(qwq a,qwq b){return a<b?a:b;}
template<typename qwq>inline qwq pmax(qwq a,qwq b){return a>b?a:b;}
template<typename qwq>inline void cmin(qwq &a,qwq b){(a>b)&&(a=b);}
template<typename qwq>inline void cmax(qwq &a,qwq b){(a<b)&&(a=b);}

struct BIT0{
    int tr[N],ret;
    inline void init(){memset(tr,0xf0,sizeof(tr));}
    inline void add(int p,int x){for(;p<=n;p+=p&-p) cmax(tr[p],x);}
    inline int query(int p){for(ret=-N;p;p-=p&-p) cmax(ret,tr[p]);return ret;}
}B0[2];

struct BIT1{
    int tr[N],ret;
    inline void init(){memset(tr,0xf0,sizeof(tr));}
    inline void add(int p,int x){for(;p;p-=p&-p) cmax(tr[p],x);}
    inline int query(int p){for(ret=-N;p<=n;p+=p&-p) cmax(ret,tr[p]);return ret;}
}B1[2];

int main(){
    ios::sync_with_stdio(0),cin.tie(0),cin>>n;
    for(int i=1;i<=n;i++) cin>>A[i];
    cin>>SS,SS=' '+SS+"UUU",B0[0].init();
    B0[1].init(),B1[0].init(),B1[1].init();
    for(int i=1,c=SS[1]=='D';i<=n;i++){
        dp[i][c]=1,dp[i][!c]=-N;
        cmax(dp[i][0],B0[0].query(A[i])+1);
        cmax(dp[i][0],B1[0].query(A[i])+1);
        cmax(dp[i][1],B0[1].query(A[i])+1);
        cmax(dp[i][1],B1[1].query(A[i])+1);
        if(dp[i][0]<0);
        else if(SS[dp[i][0]+1]=='U') B0[0].add(A[i],dp[i][0]);
        else B0[1].add(A[i],dp[i][0]);
        if(dp[i][1]<0);
        else if(SS[dp[i][1]+1]=='U') B1[0].add(A[i],dp[i][1]);
        else B1[1].add(A[i],dp[i][1]);
        cmax(ans,dp[i][0]),cmax(ans,dp[i][1]);
    }
    return cout<<ans-1<<'\n',0;
}
```
:::
