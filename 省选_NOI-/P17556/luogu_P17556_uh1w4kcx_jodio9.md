简要题意：给出 $n$ 个自然数，问多少种拼数方法可以拼出一个没有前导零且小于 $k$ 的数（一个数能用多次）。

注：需要注意的一点是，拼出相同的数也可以是不同方案，$p$ 数组不同即可。

题目启发我们分类统计方案数。位数比 $k$ 少的数一定比 $k$ 小，对于这类方案直接 dp 出拼出某位数的方案数即可。另外定义一个不考虑前导零的 dp 数组为 $g$ 数组。

对于位数一样的拼数，其一定在前若干位与 $k$ 一致，并在下一位小于 $k$ 的这一位，计这一位为特殊点。

我们可以枚举给出的每个 $A_i$ 和它在拼数中的位置 $j$（需要讨论前导零）使得特殊点在 $A_i$ 中，设 $f_x$ 为恰好拼出 $k$ 的前 $x$ 位数的方案数，则该二元组 $(i,j)$ 对的贡献为 $f_{j-1}\times g_{\lvert k \rvert-i-\lvert A_i \rvert -1}$。$f$ 数组也可以 dp 求出。

这样贡献的数量是 $n\lvert k \rvert$ 级别的，需要一种方法使得这 $n\lvert k \rvert$ 次比较 $A_i$ 与 $k$ 的这一段的总复杂度不超过 $O(n\lvert k \rvert)$。回顾比大小的定义，当前面若干个数完全相同，下一位数不同时，这一位数决定两数大小。因此，只要求出二者的公共前缀，就能直接比第一个不同的那位数，如果这一段的 $k$ 小于 $A_i$ 即可统计贡献。由于二者的长度相等，可以把 $k$ 的 $[j,j+\lvert A_i \rvert -1]$ 段看作从 $j$ 开始的后缀。问题转化成用 $O(nk)$ 的时间复杂度求出 $n$ 个字符串与 $k$ 的所有后缀的最长公共前缀，使用 Z 函数板子即可解决。

编码时对于考虑前导零和不考虑前导零的数组可以合并成一个。不考虑前导零编码然后统计时做个前缀和并枚举合法开头即可。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define mx(x,y) ((x>y)?(x):(y))
#define mn(x,y) ((x<y)?(x):(y))
#define gc getchar_unlocked
#define pc putchar_unlocked
typedef long long ll;
inline void write(ll x){
    x<0?x=-x,pc('-'):0;static short st[20],top(0);
    do st[++top]=x%10,x/=10;while(x);
    while(top)pc(st[top--]|48);
}
const int mod=998244353;
int n,l[2005],z[1005],L;
string k,s[2005];
short f[2005][10005];
ll ans,g[10005],p[10005],dp[10005];
bool can[2005];
signed main(){
    ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
    cin>>n>>k;
    L=k.length();
    for(int i=1;i<=n;++i)cin>>s[i],l[i]=s[i].length();
    if(L==1){
        for(int i=1;i<=n;++i)
            if(l[i]==1&&s[i]<k)ans++;
        write(ans%mod);return 0;
    }
    p[0]=g[0]=1;
    for(int i=1;i<L;++i){
        for(int j=1;j<=n;++j)
            if(i>=l[j])
                g[i]+=g[i-l[j]],g[i]=g[i]>=mod?g[i]-mod:g[i];
        p[i]=p[i-1]+g[i],p[i]=p[i]>=mod?p[i]-mod:p[i];
    }
    for(int i=1;i<=n;++i){
        if(s[i]!="0"&&L-l[i]>0)ans=(ans+p[L-l[i]-1])%mod;
        if(s[i]=="0")ans++,ans=ans>=mod?ans-mod:ans;
    }
    for(int v=1;v<=n;++v){
        if(l[v]>L)continue;
        can[v]=1;
        int m=z[1]=l[v];
        for(int i=2,l=0,r=0;i<=m;++i){
            if(i<=r&&z[i-l+1]<r-i+1)z[i]=z[i-l+1];
            else{
                z[i]=mx(0,r-i+1);
                while(i+z[i]<=m&&s[v][z[i]]==s[v][i+z[i]-1])++z[i];
            }
            if(i+z[i]-1>r)l=i,r=i+z[i]-1;
        }
        for(int i=1,l=0,r=0;i<=L;++i){
            if(i<=r&&z[i-l+1]<r-i+1)f[v][i]=z[i-l+1];
            else{
                f[v][i]=mx(0,r-i+1);
                while(i+f[v][i]<=L&&k[i+f[v][i]-1]==s[v][f[v][i]])++f[v][i];
            }
            if(i+f[v][i]-1>r)l=i,r=i+f[v][i]-1;
        }
    }
    dp[0]=1;
    for(int i=0;i<L;++i){
        if(!dp[i])continue;
        for(int j=1;j<=n;++j){
            if(can[j]&&(i!=0||s[j]!="0")&&i+l[j]<=L){
                if(f[j][i+1]==l[j])dp[i+l[j]]+=dp[i],dp[i+l[j]]%=mod;
                else if(s[j][f[j][i+1]]<k[i+f[j][i+1]])ans=ans+(1ll*dp[i]*g[L-i-l[j]]%mod),ans=ans>=mod?ans-mod:ans;
            }
        }
    }
    write(ans%mod);
    return 0;
}
```
