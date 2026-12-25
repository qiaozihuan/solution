# P17904 白沙的水族馆（normal version）题解


## 思路分析
墙 $k$ 在第 $x$ 天不会被吹倒，等价于：对任意 $1\le i\le k$，$\gcd\left(x,\dbinom{k}{i}\right)=1$。

设 $\text{lpf}(x)$ 表示 $x$ 的最小质因子：

$x=1$：$\gcd(1,*)=1$，全部墙安全，$f(1)=n$

$x\ge 2$：$f(x)=\min(n,\text{lpf}(x)-1)$

要证明：
令 $p_0=\text{lpf}(x)$。
1. 若 $k < p_0$：$p_0$ 是质数且大于 $k$，$\dbinom{k}{i}$ 的所有质因子都不超过 $k$，不可能含有 $p_0$，因此 $\gcd(x,\dbinom{k}{i})=1$，墙安全。
2. 若 $k \ge p_0$：取 $i=p_0$，$\dbinom{k}{p_0}$ 一定包含质因子 $p_0$，$\gcd(x,\dbinom{k}{p_0})\ge p_0>1$，墙被吹倒。

## AC code
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=3e7+10;
int minp[N],pr[N/10],pcnt; // minp[x] 存x的最小质因子；pr数组存筛出来的质数；pcnt是质数总数
int dp[N]; // dp[x]：第x天不会被吹倒的墙的数量，即f(x)
int M;

// 计算 min(n, lpf(x)-1)，lpf(x)为x的最小质因子
inline int calc(int x){
    int p0=0,p1=0,tmp=x;
    while(tmp>1){
        int d=minp[tmp];
        if(!p0)p0=d;
        else{p1=d;break;}
        while(tmp%d==0)tmp/=d;
    }
    int lim;
    if(!p1)lim=M;
    else lim=min(p1-1,M);
    int pi=p0,g=0;
    long long cur=1;
    while(cur<=lim){
        g+=min(pi-1,(int)(lim/cur));
        if(cur>lim/pi)break;
        cur*=pi;
    }
    return g-1;
}

int main(){
    ios::sync_with_stdio(0);cin.tie(0);
    int n,l,r;
    cin>>n>>l>>r;
    M=n+1;
    // 欧拉筛（线性筛）预处理最小质因子minp和dp数组
    for(int i=2;i<=r;i++){
        if(!minp[i]){
            minp[i]=pr[++pcnt]=i;
            dp[i]=calc(i);
        }
        for(int j=1;j<=pcnt&&1LL*pr[j]*i<=r;j++){
            int v=pr[j]*i;
            minp[v]=pr[j]; // v的最小质因子是pr[j]
            if(i%pr[j]==0){ // pr[j]是i的最小质因子，v和i最小质因子相同，直接继承dp值
                dp[v]=dp[i];
                break;
            }
            dp[v]=calc(v);
        }
    }
    dp[1]=n; 
    long long ans=0;
    // 统计[l,r]区间内每一天合法墙数量之和
    for(int i=l;i<=r;i++)ans+=dp[i];
    cout<<ans;
    return 0;
}

```

## 附

> **AI 使用说明**
> 本题解在写作完成后使用 DeepSeek 进行了润色，保证个人贡献大于 AI 贡献。
