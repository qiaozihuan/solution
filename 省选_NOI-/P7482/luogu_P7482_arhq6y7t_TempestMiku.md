# [不条理狂诗曲](https://www.luogu.com.cn/problem/P7482)

## 题目大意

定义 $f(l, r)$ 表示从 $a$ 序列的区间 $[l, r]$ 选择若干不相邻的数的和的最大值。 

求 $\displaystyle \left[ \sum_{l = 1}^{n} \sum_{r = l}^{n} f(l, r) \right] \bmod ({10}^9 + 7)$。


## 思路


这道题需要用到序列分治。


对于一段区间 $l \sim r$，我们找出 $mid$，然后统计跨过 $mid$ 的区间答案，这样我们就能把 $n^2$ 的复杂度变成 $nlogn$。


定义 $f_{i,\left[0/1\right]}$，$f_{i,0}$ 代表不选择 $mid$ 左区间最大的和，$f_{i,1}$ 代表选择 $mid$ 左区间最大的和。


定义 $g_{i,\left[0/1\right]}$，$g_{i,0}$ 代表不选择 $mid+1$ 右区间最大的和，$g_{i,1}$ 代表选择 $mid+1$ 右区间最大的和。


我们先求出 $f$ 和 $g$。


然后面临一个问题。


假设 $i$ 表示左区间的指针，$j$ 表示右区间的指针。



- 如果没有选择 $mid$，那就可以选 $mid+1$ 也可以不选 $mid+1$。



$$f_{i,0}+\max{\{g_{j,0},g_{j,1}\}}$$



- 如果我们选择了 $mid$，那就不能选择 $mid+1$。



$$f_{i,1}+g_{j,0}$$



- 当 $f_{i,0}+\max{\{g_{j,0},g_{j,1}\}}>f_{i,1}+g_{j,0}$ 的时候我们选择前者，否则选择后者。



$$f_{i,0}+\max{\{g_{j,0},g_{j,1}\}}>f_{i,1}+g_{j,0}$$



$$f_{i,0}+\max{\{g_{j,0},g_{j,1}\}}-g_{j,0}>f_{i,1}$$



$$f_{i,0}+\max{\{0,g_{j,1}-g_{j,0}\}}>f_{i,1}$$



$$\max{\{0,g_{j,1}-g_{j,0}\}}>f_{i,1}-f_{i,0}$$



化简到如果 $\max{\{0,g_{j,1}-g_{j,0}\}}>f_{i,1}-f_{i,0}$ 的时候我们选择 $f_{i,0}+\max\{g_{j,0},g_{j,1}\}$，否则选择 $f_{i,1}+g_{j,0}$。



然后我们把左侧的 $f_{i,0}+\max\{g_{j,0},g_{j,1}\}$ 变成 $f_{i,0}+\max\{0,g_{j,1}-g_{j,0}\}+g_{j,0}$。



左侧和右侧都有 $g_{j,0}$ 的贡献，所以这个贡献一定会有，我们直接加上。



- 接下来我们记录一个 $cf_{i}$ 的值表示 $f_{i,1}-f_{i,0}$，一个 $cg_i$ 的值表示 $\max\{0,g_{i,1}-g_{i,0}\}$。


 
那么上面式子变成：


$$ans = \begin{cases}  
f_{i,0}+cg_j+g_{j,0} & cg_j> cf_i \\  
f_{i,1}+g_{j,0} & cg_j\le cf_i \\  
\end{cases}$$


$$ans = g_{j,0}+\begin{cases}  
f_{i,0}+cg_j & cg_j> cf_i \\  
f_{i,1} & cg_j\le cf_i \\  
\end{cases}$$


$$ans = g_{j,0}+f_{i,0}+\begin{cases}  
cg_j & cg_j> cf_i \\  
f_{i,1}-f_{i,0} & cg_j\le cf_i \\  
\end{cases}$$



$$ans = g_{j,0}+f_{i,0}+\begin{cases}  
cg_j & cg_j> cf_i \\  
cf_i & cg_j\le cf_i \\  
\end{cases}$$



那么问题就简单了，我们先统计出 $g_{j,0}+f_{i,0}$ 的贡献。



然后把 $cf$ 和 $cg$ 升序排序。



设 $ll$ 是左区间的指针，$rr$ 是右区间的指针。



对于每个 $cf_i$，从 $l$ 到 $mid$ 移动指针 $ll$ 的时候，我们不断将 $rr$ 指针向右移动，在 $rr$ 满足 $cg_j\le cf_i$ 的时候，我们就算 $cf_i$ 的贡献，否则就算 $cg_j$ 的贡献。



在代码中实现是：
```cpp
int rr=mid;
for(register int ll=l;ll<=mid;ll++){
    while(cg[rr+1]<=cf[ll]&&rr<r){
        rr++;
        Avantgarde=(Avantgarde+cg[rr]*(ll-l))%mod;
    }
    Avantgarde=(Avantgarde+cf[ll]*(rr-mid))%mod;
}
```
关于怎么计算 $cg_j$：上一个左指针即 $ll-1$ 的时候最大的右指针 $+1$ 的位置正好是 $cg_{rr}>cf_{ll-1}$ 的位置，那么在这个左指针即 $ll$ 的时候，需要统计区间 $(ll-1)-l+1=ll-l$ 次。所以是 $cg_{rr}\times (ll-l)$，在跳出之后 $rr$ 的位置正好是统计 $cf$ 的位置，再统计即可。


[单调指针练习题](https://www.luogu.com.cn/problem/AT_abc321_d)


### 代码

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
namespace Testify{
    inline int read(){
        int f(1),x(0);
        char ch=getchar();
        for(;!isdigit(ch);ch=getchar()) if(ch=='-') f=-1;
        for(;isdigit(ch);ch=getchar()) x=(x<<1)+(x<<3)+(ch^48);
        return f*x;
    }
    inline void Write(int x){
        if(x>9) Write(x/10);
        putchar(x%10+48);
    }
    inline void write(int x){
        if(x<0) putchar('-'),x=-x;
        Write(x);
        putchar('\n');
    }
}
using namespace Testify;
int n,m;
const int N=1e5+5;
int a[N],maxn[N],minn[N],sum[N],sumcheng[N];
int Avantgarde=0;
const int mod=1e9+7;
int dp[N][2],f[N][2],g[N][2];
//f是左区间，g是右区间
//f_i,0代表不选择mid左区间最大的和，f_i,1代表选择mid左区间最大的和
//g_i,0代表不选择mid+1右区间最大的和，g_i,1代表选择mid+1右区间最大的和
int cf[N],cg[N];
//作差的数组
inline void fenzhi(int l,int r){
    if(l==r){
		Avantgarde=(Avantgarde+a[l])%mod;
        return ;
    }
    int mid=(l+r)>>1;
    fenzhi(l,mid);
    fenzhi(mid+1,r);
    /*   
        下面是找f[i][0]和g[i][0]の操作，
        即mid不选，那么我们需要初始化保证mid不选。
        dp初始化dp[mid][1]=INT_MIN这样的话mid肯定选不到
        因为这样的话dp[mid-1][0]只能从max(dp[mid][0],dp[mid][1])转移过来，即0。
                                                                            */
    for(register int i=l;i<=r;i++){
        dp[i][0]=dp[i][1]=0;//清空
    }    
    dp[mid][0]=0;
    dp[mid][1]=INT_MIN;
    f[mid][0]=0;
    for(register int i=mid-1;i>=l;i--){
        dp[i][0]=max(dp[i+1][0],dp[i+1][1]);//
        dp[i][1]=dp[i+1][0]+a[i];
        f[i][0]=max(dp[i][0],dp[i][1]);
    }
    dp[mid+1][0]=0;
    dp[mid+1][1]=INT_MIN;
    g[mid+1][0]=0;
    for(register int i=mid+2;i<=r;i++){
        dp[i][0]=max(dp[i-1][0],dp[i-1][1]);
        dp[i][1]=dp[i-1][0]+a[i];
        g[i][0]=max(dp[i][0],dp[i][1]);
    }
    /*   
        下面是找f[i][1]和g[i][1]の操作，
        即mid不选，那么我们需要初始化保证mid选。
        dp初始化dp[mid][0]=INT_MIN,dp[mid][1]=s[mid]
        这样的话mid肯定选得到
                                                                            */
    for(register int i=l;i<=r;i++){
        dp[i][0]=dp[i][1]=0;
    }
    dp[mid][0]=INT_MIN;
    dp[mid][1]=a[mid];
    f[mid][1]=a[mid];
    for(register int i=mid-1;i>=l;i--){
        dp[i][0]=max(dp[i+1][0],dp[i+1][1]);//
        dp[i][1]=dp[i+1][0]+a[i];
        f[i][1]=max(dp[i][0],dp[i][1]);
    }
    dp[mid+1][0]=INT_MIN;
    dp[mid+1][1]=a[mid+1];
    g[mid+1][1]=a[mid+1];
    for(register int i=mid+2;i<=r;i++){
        dp[i][0]=max(dp[i-1][0],dp[i-1][1]);
        dp[i][1]=dp[i-1][0]+a[i];
        g[i][1]=max(dp[i][0],dp[i][1]);
    }
    /*               分界线                    */
    for(register int i=l;i<=mid;i++){
        cf[i]=f[i][1]-f[i][0];
        Avantgarde=(Avantgarde+(f[i][0]*(r-mid))%mod)%mod;
    }
    for(register int i=mid+1;i<=r;i++){
        cg[i]=max(g[i][1]-g[i][0],0ll);
        Avantgarde=(Avantgarde+(g[i][0]*(mid-l+1)))%mod;
    }
    /*                                  */
    stable_sort(cf+l,cf+mid+1);
    stable_sort(cg+mid+1,cg+r+1);

    int rr=mid;
    for(register int ll=l;ll<=mid;ll++){
        while(cg[rr+1]<=cf[ll]&&rr<r){
            rr++;
            Avantgarde=(Avantgarde+cg[rr]*(ll-l))%mod;
        }
        Avantgarde=(Avantgarde+cf[ll]*(rr-mid))%mod;
    }
    for(register int i=rr+1;i<=r;i++){
        Avantgarde=(Avantgarde+cg[i]*(mid-l+1))%mod;
    }
    return ;
}
signed main(void){
    n=read();
    for(register int i=1;i<=n;i++){
        a[i]=read();
    }
    fenzhi(1,n);
    write(Avantgarde);
    return 0;
}
```
