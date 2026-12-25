这题题面很抽象，$l,r(l<r)$ 之间能看到的定义是：中间没有一个点 $p$，满足 $slope(l,r)<slope(p,r)$ 其中，$slope$ 求的是两点的斜率。因为题目要求任意区间的答案，然后异或起来。我们可以枚举当前区间 $[l,r]$ 考虑如何求答案。
对于当前区间 $[l,r]$，右端点 $r$ 肯定是要放将军的，不然没人能看到第 $r$ 个点。

我们可以从右往左枚举区间右端点, 再枚举左端点。我们维护当前右端点 $r$ 最远能看到的左端点的编号 $p$。定义 $dp[l,r]$ 表示区间 $[l,r]$ 的答案。

那么就有：$dp[l][r]=\min{(dp[l][p],dp[l][p-1])+dp[p+1][r]}$；也就是一定要在 $p$ 点和 $p-1$ 点再放一个将军因为 $p$ 号点看不到的话，肯定是被 $p+1$ 号点挡住了，那么可以考虑在这两个点放一个，看哪个更优因为不一定放在 $p$ 号点能看到更多，可以自己画图感受一下。

## CODE

```cpp
#include<bits/stdc++.h>
using namespace std;
void read(int &xx){
    register char ch=getchar();
    register int ans=0;
    char t=0;
    while(!isdigit(ch))t|=ch=='-',ch=getchar/*_unlocked*/();
    while(isdigit(ch))ans=(ans<<3)+(ans<<1)+(ch^48),ch=getchar/*_unlocked*/();
    xx=t?-ans:ans;
    return ;
}
void write(int x){
    if(x<0){
        putchar('-');
        x*=-1;
    }
    char wr[18];
    register int cnt=1;
    if(x==0){
        putchar('0');
        putchar('\n');
        return ;
    }
    while(x){
        wr[cnt++]=x%10+'0';
        x/=10;
    }
    for(cnt--;cnt;cnt--){
        putchar(wr[cnt]);
    }
    putchar('\n');
    return;
}
const int maxn=5005;
int dp[maxn][maxn],a[maxn],n;
long double slope(int l,int r){return (long double)(a[r]-a[l])/(r-l);}
int main(){
    int ans=0;
    read(n);
    for(int i=1;i<=n;i++)read(a[i]);
    for(int i=1;i<=n;i++){
        dp[i][i]=1;
        ans^=1;
        int sum=1,p=0;
        for(int j=i-1;j>=1;j--){
            if(!p||slope(p,i)>slope(j,i))sum+=min(dp[j+1][p-1],dp[j+1][p]),p=j;
            ans^=(dp[j][i]=sum+min(dp[j][p-1],dp[j][p]));
        }
    }
    write(ans);
    return 0;
}
```
