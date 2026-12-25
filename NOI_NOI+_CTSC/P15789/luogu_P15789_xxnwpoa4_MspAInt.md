为什么这道题在 [JAG 精选](https://www.luogu.com.cn/training/1135258#problems)中？难度并没有紫，也没那么精选，即使是和题单里的前几道题相比。

重述题意：用可重集 $a$ 生成 $2^n$ 个结果，表示其每个子集 $S$ 的 $\lfloor\log_B s\rfloor=f(S)$，在仅得知所有这些结果时，有多少种下标排列方式可能是有序的。

首先相等的数不可能区分。

考虑区分两个数 $X,Y$ 的方法。如果对于任意不包含它们俩的集合 $S$，都有 $f(S\cup\{X\})=f(S\cup\{Y\})$，它们不可区分。否则，存在 $i$ 使得 $s+x<B^i\le s+y$，即要求背包在一段区间内有解。这件事可以通过退背包然后求方案数前缀和判定，需要双哈希。

不可区分相当于划分若干个等价类，每个等价类有 $\dfrac1{cnt!}$ 的贡献。由于两个数相差越少越难区分，一个等价类是一个连续段，因此只需判定 $i,i+1$ 是否可区分。

总复杂度 $\Theta(n^2V)$，确定性算法的话可以用缺一分治。

:::success
```cpp
#include<bits/stdc++.h>
using namespace std;

const int N=3e2+10,M=N*1500,P=998244353,mod[2]={(int)1e9+9,993244853};
int n,m,a[N],f[2][M],pw[20],inv[N];

int qpow(int x,int y){
    int z=1;
    while(y){
        if(y&1)z=1llu*z*x%P;
        y>>=1;x=1llu*x*x%P;
    }
    return z;
}
void add(int o,int &x,int y){if((x+=y)>=mod[o])x-=mod[o];}

void solve(){
    scanf("%d%d",&n,&m);
    int s=0;
    for(int i=1;i<=n;i++){
        scanf("%d",&a[i]);
        s+=a[i];
        for(int o=0;o<2;o++)for(int k=s;k>=a[i];k--)add(o,f[o][k],f[o][k-a[i]]);
    }
    int K;
    for(int i=1;i<20;i++)if((pw[i]=pw[i-1]*m)>s){K=i;break;}
    int las=0,ans=1;
    for(int i=1;i<n;i++){
        if(a[i]==a[i+1]){continue;}
        for(int o=0;o<2;o++){
            for(int k=a[i];k<=s;k++)add(o,f[o][k],mod[o]-f[o][k-a[i]]);
            for(int k=a[i+1];k<=s-a[i];k++)add(o,f[o][k],mod[o]-f[o][k-a[i+1]]);
        }
        s-=a[i]+a[i+1];
        for(int o=0;o<2;o++)for(int k=1;k<=s;k++)add(o,f[o][k],f[o][k-1]);
        bool flg=0;
        for(int k=1;k<=K&&!flg;k++){
            int l=pw[k]-a[i+1]-1,r=pw[k]-a[i]-1;
            for(int o=0;o<2;o++)if((r<0?0:f[o][min(r,s)])^(l<0?0:f[o][min(l,s)]))flg=1;
        }
        if(flg)ans=1llu*ans*inv[i-las]%P,las=i;
        for(int o=0;o<2;o++)for(int k=s;k>=1;k--)add(o,f[o][k],mod[o]-f[o][k-1]);
        s+=a[i]+a[i+1];
        for(int o=0;o<2;o++){
            for(int k=s-a[i];k>=a[i+1];k--)add(o,f[o][k],f[o][k-a[i+1]]);
            for(int k=s;k>=a[i];k--)add(o,f[o][k],f[o][k-a[i]]);
        }
    }
    for(int o=0;o<2;o++)for(int i=1;i<=s;i++)f[o][i]=0;
    printf("%d\n",1llu*ans*inv[n-las]%P);
}

signed main(){
    // freopen("a.in","r",stdin);
    // freopen("a.out","w",stdout);
    int T;scanf("%d",&T);
    f[0][0]=f[1][0]=pw[0]=inv[0]=1;
    for(int i=1;i<=300;i++)inv[i]=1llu*inv[i-1]*qpow(i,P-2)%P;
    while(T--)solve();
    return 0;
}
```
:::

有趣的是，这题第二个点就卡掉了单模 998244353 或 1e9+7。
