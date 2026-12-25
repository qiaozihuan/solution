感觉不应该是紫题。

看到求期望第一时间考虑算贡献。自然而然地想到拿时间算贡献。但是这样特别难求方案，并没有很好的进展。

于是我们考虑拿一个二元组算贡献。二元组第一项就是时间，而第二项是造成这个时间的弹珠编号。当然可能有多个弹珠在同一个时间内到达原点，不妨先按时间排序，再按编号排序可以做到不重不漏。


这样我们总共有 $nm$ 种可能的状态。我们可以一次给每一种状态打上一个优先级。优先级越小，遍历到的顺序越靠前。

你发现剩下的 $m-1$ 个弹珠里面，有 $\frac{m-1}{2}$ 个弹珠优先级要小于当前优先级，剩下的 $\frac{m-1}{2}$ 要优先级大于当前的优先级。因为 $n,m$ 很小启发我们做背包。设 $dp_{i,j}$ 表示：到了第 $i$ 个弹珠，有 $j$ 个弹珠优先级要小于当前的优先级。我们设第 $i$ 个弹珠有 $cnt_i$ 种方法可以比当前优先级小，则有 $dp_{i,j}=dp_{i-1,j-1}\times cnt_i+dp_{i-1,j}\times(n-cnt_i)$，这个不难理解。

算下来是 $O(nm^3)$ 的，不优秀，考虑优化。你发现每一次重新算贡献是很浪费的。不妨考虑做一遍回退背包。时间复杂度降到 $O(nm^2)$，可以通过。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=510;
const int mod=1e9+7;
int n,m;
int Inv[N];
int ans;
map<int,int>Cnt;//用来数有几个弹珠有cnt
int cnt[N];
int a[N],b[N];
int dp[N];
struct Node{
    int s,id;
}c[N*N];
bool cmp(Node A,Node B){
    // return -a[A.s]/b[A.id]<-a[B.s]/b[B.id];
    if(-a[A.s]*b[B.id]==-a[B.s]*b[A.id])return A.id<B.id;
    return -a[A.s]*b[B.id]<-a[B.s]*b[A.id];
}
int ksm(int a,int b){
    int z=1;
    while(b){
        if(b&1)z=z*a%mod;
        a=a*a%mod;
        b>>=1;
    }
    return z;
}
int inv(int x){return ksm(x,mod-2);}
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
    cin>>n>>m;
    for(int i=1;i<=n;i++)cin>>a[i];
    for(int i=1;i<=m;i++)cin>>b[i];
    Inv[1]=1;for(int i=2;i<=n;i++)Inv[i]=Inv[mod%i]*(mod-mod/i)%mod;
    int tot=0;
    for(int i=1;i<=n;i++){
        for(int j=1;j<=m;j++){
            tot++;
            c[tot].s=i;c[tot].id=j;
        }
    }
    sort(c+1,c+tot+1,cmp);
    bool fl=0;
    for(int i=1;i<=tot;i++){
        int id=c[i].id;
        int num=Cnt.size()-(cnt[id]>0);
        if(num<m/2){//无法算贡献
            cnt[id]++;
            Cnt[id]++;
            continue;
        }
        if(!fl){
            for(int j=0;j<=m/2;j++)dp[j]=0;
            dp[0]=1;
            for(int j=1;j<=m;j++){
                if(j==id)continue;
                for(int k=m/2;k>=0;k--)dp[k]=(dp[k]*(n-cnt[j])+(k==0?0:dp[k-1]*cnt[j]))%mod;
            }
            fl=1;
        }
        ans=(ans+(-a[c[i].s])*inv(b[id])%mod*dp[m/2])%mod;
        if(i==tot)break;
        cnt[id]++;
        Cnt[id]++;
        int nxtid=c[i+1].id;
        for(int k=0;k<=m/2;k++)dp[k]=(dp[k]-(k==0?0:dp[k-1])*cnt[nxtid]%mod+mod)%mod*Inv[n-cnt[nxtid]]%mod;//回退nxtid，因为在下面不用
        for(int k=m/2;k>=0;k--)dp[k]=(dp[k]*(n-cnt[id])+(k==0?0:dp[k-1]*cnt[id]))%mod;//加上id
    }
    cout<<ans*inv(ksm(n,m))%mod<<"\n";
    cerr<<1000*clock()/CLOCKS_PER_SEC<<" ms\n";
    return 0;
}
/*
记录每个到0的时刻
枚举这个时刻
可以知道每个点：=T,<T个数,>T个数
总方案 = (<=T)取m/2个*(>=T)取(m+1)/2个-((<=T)取m/2个*(>T)取(m+1)/2个)?
=(<=T)取m/2个*((>=T)取(m+1)/2个-(>T)取(m+1)/2个)

枚举哪个点
前面m/2个满足：时间比它小，如果一样看编号
后面满足：时间比它大，如果一样看编号
dp[i][j]=dp[i-1][j-1]*cnt1[i]+dp[i-1][j]*cnt2[i]
O(nm^3)
*/
```
