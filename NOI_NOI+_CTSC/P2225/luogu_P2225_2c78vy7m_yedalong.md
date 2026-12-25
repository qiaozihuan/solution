[![](https://img.shields.io/badge/Luogu-P2225-blue?style=for-the-badge&logo=luogu)](https://www.luogu.com.cn/problem/P2225)

看到 $n\le 30$，显然打表是这道题最好做的方法。

怎么做？$O(2^{900})$ 直接枚举？

显然不符合实际。我们充分发挥人类智慧，当第一行确定后，后面的也可以依次推出来（依次指的是从上往下），因为当考虑第 $i$ 行第 $j$ 个数时（其中 $i>1$），一定会把 $(i-1,j)$ 给封上，因此 $(i-1,j)$ 的翻转结果就定下来了，所以 $(i,j)$ 是决定 $(i-1,j)$ 命运的一个位置，只有一种可能。全部都推出来以后再判断一下第 $n$ 行的数是否满足要求即可。

至于本质不同，显然是做哈希。但是 `map` 常数较大，我们可以尝试将 $1$ 和 $-1$ 转化为二进制数，然后开个大小巨大的 `bool` 数组直接判断，本地运行应该不会炸。

时间复杂度 $O(2^n\times n^2)$。打表时间 $1459771.531\ \text{ms}$，电脑性能比较废物，不然还能再快点的。

:::success[code]
什么？给你表？怎么可能？还是自己写一份跑吧。
:::warning[该代码为打表代码]
```cpp line-numbers
#include <bits/stdc++.h>
#pragma GCC optimize(1,2,3,"Ofast","inline")
using namespace std;
int n,ans,a[31],b[31][31],sum[31][31],t[100000005],cnt;
bool pd[536870913];
bool check(){
    memset(sum,0,sizeof sum);
    for(int i = 1;i<=n;i++) b[1][i]=a[i],sum[1][i-1]+=a[i],sum[1][i+1]+=a[i];
    for(int i = 2;i<=n;i++)
        for(int j = 1;j<=n;j++)
            b[i][j]=sum[i-1][j]%2!=b[i-1][j],sum[i][j-1]+=b[i][j],sum[i][j+1]+=b[i][j],sum[i][j]+=b[i-1][j];
    for(int i = 1;i<=n;i++) if(sum[n][i]%2!=b[n][i]) return 0;
    int tmp=0;
    for(int i = 1;i<=n;i++) tmp=(tmp<<1)+b[1][i];
    if(pd[tmp]) return 0;
    pd[tmp]=1;
    t[++cnt]=tmp;
    tmp=0;
    for(int i = n;i>=1;i--) tmp=(tmp<<1)+b[1][i];
    pd[tmp]=1;
    t[++cnt]=tmp;
    tmp=0;
    for(int i = 1;i<=n;i++) tmp=(tmp<<1)+b[i][1];
    pd[tmp]=1;
    t[++cnt]=tmp;
    tmp=0;
    for(int i = n;i>=1;i--) tmp=(tmp<<1)+b[i][1];
    pd[tmp]=1;
    t[++cnt]=tmp;
    tmp=0;
    for(int i = 1;i<=n;i++) tmp=(tmp<<1)+b[i][n];
    pd[tmp]=1;
    t[++cnt]=tmp;
    tmp=0;
    for(int i = n;i>=1;i--) tmp=(tmp<<1)+b[i][n];
    pd[tmp]=1;
    t[++cnt]=tmp;
    tmp=0;
    for(int i = 1;i<=n;i++) tmp=(tmp<<1)+b[n][i];
    pd[tmp]=1;
    t[++cnt]=tmp;
    tmp=0;
    for(int i = n;i>=1;i--) tmp=(tmp<<1)+b[n][i];
    pd[tmp]=1;
    t[++cnt]=tmp;
    return 1;
}
void dfs(int i){
	if(i>n){
        ans+=check();
        return;
    }
    a[i]=1;
    dfs(i+1);
    a[i]=0;
    dfs(i+1);
}
int main(){
    for(int i = 1;i<=30;i++){
        n=i;
        ans=0;
        while(cnt) pd[t[cnt--]]=0;
        dfs(1);
        cout<<ans<<',';
    }
	return 0;
}
