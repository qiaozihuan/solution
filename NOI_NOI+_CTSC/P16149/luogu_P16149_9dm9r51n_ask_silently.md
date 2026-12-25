## 思路

### 寻找性质

有一个比较有趣的性质是总有一个点所连的出边颜色均相同，否则我任选一边出发，每次选择与上个边颜色不同的边走，一定能走到走过的边，不符合每一个简单环存在两条相邻的边颜色相同。在原图中找到该点，将该点删去，仍能找到新的满足该条件的点。于是我们预处理出每个点的时间戳和出边颜色，时间戳就是其是第几个被删去的。

### 转化题意

则对于一个点集 $S$ 来说，$f(S)$ 即其选出最多的点使得这些点的出边颜色均相同，同时还可以选择一个时间戳比其都大的点不需要满足出边颜色限制，这是由于时间戳最大的点在这些点中没有主动连边。

### 设计 dp

设计 dp 状态为 $dp_i$ 表示 $f(S)=i$ 的方案数。每次 dp 一个时间戳的前缀点，然后枚举所有颜色，枚举前面所有颜色的最大值 $pre\_mx$，枚举当前颜色能选多少点 $now$，则有 $dp_{\max(pre\_mx,now+1)} \leftarrow dp_{pre\_mx} \times \binom{col}{now}$，$col$ 即当前颜色总点数，$+1$ 是可以选下一个时间戳的点，统计答案即可。初值为 $dp_1=1$，这是由于开始就可以选下一个时间戳的点当作答案。

## AcCode

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
#define INT_MAX (int)(1e18)

const int N=310;
const int mod=1e9+7;

int n;
int dp[N],v[N][N],sum[N][N],num[N],col[N],colv[N];

inline int read(){
    int x=0,f=1;char ch=getchar();
    while(ch<'0'||ch>'9'){if(ch=='-')f=-1;ch=getchar();}
    while(ch>='0'&&ch<='9')x=(x<<3)+(x<<1)+(ch^48),ch=getchar();
    return x*f;
}

queue<int> q;

bool mk[N];

void Init(){
    for(int i=1;i<=n;i++)
        if(num[i]==1){q.push(i),mk[i]=true;break;}
    int len=0;
    while(!q.empty()){
        int x=q.front();q.pop(),len++;
        bool flag=false;
        for(int i=1;i<=n;i++){
            if(mk[i]) continue;
            sum[i][v[x][i]]--,colv[len]=v[x][i];
            if(!sum[i][v[x][i]]) num[i]--;
            if(num[i]==1&&!flag) flag=true,mk[i]=true,q.push(i);
        }
    }
}

void add(int &x,int y){x=(x+y)%mod;}

int fact[N],invf[N];

int ksm(int x,int y){
    int res=1;
    while(y){
        if(y&1) res=res*x%mod;
        x=x*x%mod;y>>=1;
    }
    return res;
}

int C(int x,int y){
    return fact[x]*invf[x-y]%mod*invf[y]%mod;
}

void init(){
    fact[0]=1;
    for(int i=1;i<=n;i++) fact[i]=fact[i-1]*i%mod;
    invf[n]=ksm(fact[n],mod-2);
    for(int i=n-1;i>=0;i--) invf[i]=invf[i+1]*(i+1)%mod;
}

signed main(){
    n=read();init();
    for(int i=1;i<=n;i++){
        for(int j=1;j<=n;j++){
            v[i][j]=read();
            if(!v[i][j]) continue;
            sum[i][v[i][j]]++;
            if(sum[i][v[i][j]]==1) num[i]++;
        }
    }
    Init();
    int ans=1;
    for(int i=1;i<=n;i++){
        for(int j=1;j<=n;j++) add(ans,j*dp[j]%mod);
        memset(dp,0,sizeof(dp));
        dp[1]=1,col[colv[i]]++;
        for(int j=1;j<=300;j++){
            for(int lasm=i+1;lasm>=1;lasm--){
                for(int l=col[j];l>=lasm;l--)
                    add(dp[l+1],dp[lasm]*C(col[j],l)%mod);
                int summ=0;
                for(int l=min(lasm-1,col[j]);l>=0;l--)
                    add(summ,C(col[j],l));
                dp[lasm]=dp[lasm]*summ%mod;
            }
        }
    }
    cout<<ans<<"\n";
    return 0;
}
```
