写了一发善意搜索直接通过了。

做一些转换，我们（假装）枚举完美匹配形态计算概率和，如果只有一类边那么就是每条边的贡献都是 $\frac{1}{2}$。考虑这样的贡献计算方法对二类边和三类边会算错什么，不难发现只有组内两条边同时存在时会算错贡献。但是我们可以通过如下办法修正：将组内的边先拆成单独两条，再加入两条边必须强制同时选择的，贡献为 $\frac{1}{4}$ 或者 $-\frac{1}{4}$ 的结构即可。

首先考虑一个暴力，我们对左部点做容斥，钦定禁用的左部点集合 $S$，要求在不向 $S$ 内连边的情况下选出能把右部每个点覆盖恰好一次的答案，将答案乘上 $(-1)^{|S|}$ 求和就是答案。

此时要解决的问题行如：可以用某个贡献覆盖一个点，可以用某个贡献覆盖一条边，求将所有点覆盖恰好一次的所有方案权值和（一个方案的贡献时用到的所有结构的贡献乘积）。

暴力做是 $O(2^{2 \times n})$，注意到已经差不多可以过了。所以接下来考虑对这个暴力做出一些优化。

具体地对于容斥后要解决的问题我们设一个 dp 去解决：令 $dp_{i,S}$ 表示考虑到第 $i$ 个位置，前面的位置中集合 $S$ 中的位置还等待向后匹配。注意到这个 dp 跑不满，因为必须要求 $|S| \leq n-i+1$，所以暴力转移这个 dp 即可通过此题。

为了方便写的记忆化搜索。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int mod = 1e9+7;
vector< array<int,2> > E1;//(u,v,1/2)
vector< array<int,5> > E2;//(u1,v1,u2,v2,p)
const int maxn = 15;
const int maxv = 1<<15;
int n,m;
int p[maxn];
int id[maxv];
int pE[maxn][maxn];
array<int,2> dp[maxn][maxv];
int popc[maxv];
int DP(int pos,int st,int tm){
    if(popc[st]>n-pos) return 0;
    if(pos==n) return 1;
    if(dp[pos][st][0]==tm) return dp[pos][st][1];
    dp[pos][st][1]=0;
    dp[pos][st][0]=tm;
    //放单个点
    if(p[pos]!=0) dp[pos][st][1]=(dp[pos][st][1]+DP(pos+1,st,tm)*p[pos]%mod)%mod;
    //后面再处理
    dp[pos][st][1]=(dp[pos][st][1]+DP(pos+1,st|(1<<pos),tm))%mod;
    //和前面的匹配
    int ST=st;
    while(ST>0){
        int low=(ST&(-ST));
        ST-=low;
        if(pE[pos][id[low]]!=0) dp[pos][st][1]=(dp[pos][st][1]+DP(pos+1,st-low,tm)*pE[pos][id[low]]%mod)%mod;
    }
    return dp[pos][st][1];
}
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    cin>>n>>m;
    for(int i=1;i<(1<<n);i++) popc[i]=popc[i>>1]+(i&1);
    for(int i=0;i<n;i++) id[1<<i]=i;
    for(int i=1;i<=m;i++){
        int t;
        cin>>t;
        if(t==0){
            int u,v;
            cin>>u>>v;
            u--,v--;
            E1.push_back({u,v});
        }else if(t==1){
            int u1,v1,u2,v2;
            cin>>u1>>v1>>u2>>v2;
            u1--,v1--,u2--,v2--;
            E1.push_back({u1,v1});
            E1.push_back({u2,v2});
            E2.push_back({u1,v1,u2,v2,((mod+1)/4)});
        }else{
            int u1,v1,u2,v2;
            cin>>u1>>v1>>u2>>v2;
            u1--,v1--,u2--,v2--;
            E1.push_back({u1,v1});
            E1.push_back({u2,v2});
            E2.push_back({u1,v1,u2,v2,(mod-((mod+1)/4))});
        }
    }
    for(int i=0;i<n;i++){
        for(int S=0;S<(1<<n);S++) dp[i][S][0]=-1;
    }
    int ans=0;
    for(int S=0;S<(1<<n);S++){
        //禁用 S 集合内的右部点，系数为 (-1)^|S|
        memset(p,0,sizeof(p));
        memset(pE,0,sizeof(pE));
        for(array<int,2> now:E1){
            if((1<<now[1])&S) continue;
            p[now[0]]=(p[now[0]]+(mod+1)/2)%mod;
        }
        for(array<int,5> now:E2){
            if((1<<now[1])&S) continue;
            if((1<<now[3])&S) continue;
            if(now[0]==now[2]) continue;
            pE[now[0]][now[2]]=(pE[now[0]][now[2]]+now[4])%mod;
            pE[now[2]][now[0]]=(pE[now[2]][now[0]]+now[4])%mod;
        }
        ans=(ans+((popc[S]&1)?(mod-1):1)*DP(0,0,S)%mod)%mod;
    }
    for(int i=1;i<=n;i++) ans=ans*2%mod;
    cout<<ans<<"\n";
    return 0;   
}
```
