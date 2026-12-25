给出一个 $r \times c$ 的图，可以选择若干个 $1$ 的位置。  
要求这些选择的位置之间不构成四连通的连通块，也不与地图中的 $2$ 构成四连通的连通块。  
问，最多选的位置的个数是多少，已经选出这么多位置的方案数是多少。

---

因为有 $r\cdot c \le 400$，所以得出结论 $\min(r,c) \le 20$。  
又由于 $\min(r,c)\le 20$，考虑状压 dp。

我们先旋转地图，使宽度 $m=\min(r,c)$，长度 $n=\max(r,c)$。然后把 $0$ 和 $2$ 以及 $2$ 的四连通相邻位置标记为不可选。

接着设 $mp_i$ 表示第 $i$ 行哪些列可以选。如果第 $j$ 列可以选，则 $mp_i$ 的第 $j-1$ 位为 $1$。  
同时，设行内合法状态集合为 $st$。  
$st$ 之内的每个 $mask$ 满足 $(mask \& (mask \ll 1))=0$，也就是行内没有左右相邻的 $1$。

设 $dp[i][mask]$ 表示处理到第 $i$ 行，且第 $i$ 行选择状态为 $mask$ 时，**最多**能选择的位置数量。  
然后设 $f[i][mask]$ 表示在 $dp[i][mask]$ 达到最大值时，对应的**方案数**。  
最终答案就是遍历第 $n$ 行的所有合法状态，取最大的 $dp[n][mask]$，并累加对应的 $f[n][mask]$。

**初始化** $dp[0][0]\leftarrow 0$ 和 $f[0][0]\leftarrow 1$，并令其余位置 $dp[0][mask]\leftarrow-\infty,f[0][mask]\leftarrow 0$。

对于每一行 $i$，枚举当前行合法状态 $mask\in st$，要求 $(mask \& \sim mp_i)=0$，即，只能选择允许选择的位置。  
然后再枚举上一行状态 $s1\in st$，要求 $(s1 \& mask)=0$，即，上下行之中不能有相邻的 $1$ 被选中。

记新增的位置数量为 $add=\operatorname{popcount}(mask)$。

此时分**两种**情况。  
若 $dp[i-1][s1]+add>dp[i][mask]$，则更新 $dp[i][mask]\leftarrow dp[i-1][s1]+add$，同时令 $f[i][mask]\leftarrow f[i-1][s1]$。  
若 $dp[i-1][s1]+add=dp[i][mask]$，则保持 $dp[i][mask]$ 不变，并累加方案数，即 $f[i][mask]\leftarrow f[i][mask]+f[i-1][s1]$

综合起来就是得到如下转移方程：

$$
dp[i][mask]=\max_{s1\in st,\ (s1\&mask)=0}
(dp[i-1][s1]+\operatorname{popcount}(mask))
$$

$$
f[i][mask]=
\sum_{\substack{s1\in st,\ (s1\&mask)=0\\
dp[i-1][s1]+\operatorname{popcount}(mask)=dp[i][mask]}}
f[i-1][s1]
$$

最后计算答案，得到：

$$
max\_sum=\max_{mask\in st}dp[n][mask]\\
\  \\
cnt\_ways=
\sum_{\substack{mask\in st\\
dp[n][mask]=max\_sum}}
f[n][mask]
$$

输出 $max\_sum$ 和 $cnt\_ways$，其中方案数要对 $998244353$ 取模，这就是答案。

实际实现时，我们可以使用滚动数组 $dp[i\&1][mask]$ 和 $f[i\&1][mask]$ 来降低空间。

---

:::info[示例代码]

```cpp line-numbers
#include<bits/stdc++.h>
using namespace std;
using ll = long long;
const ll mod = 998244353;

int R,C,I[405][405],J[405][405];
int n,m,mp[405];
ll dp[2][1<<20],f[2][1<<20];
vector<int>st;
int main(){
 ios::sync_with_stdio(0);
 cin.tie(0);cout.tie(0);
 cin>>R>>C;
 for(int i=1;i<=R;i++){
  string s;cin>>s;
  for(int j=1;j<=C;j++)
   if(s[j-1]=='1')I[i][j]=1;
   else if(s[j-1]=='2')I[i][j]=2;
 }
 if(R<C){
  for(int i=1;i<=R;i++)
   for(int j=1;j<=C;j++)
    J[C-j+1][i]=I[i][j];
  swap(R,C);
  for(int i=1;i<=R;i++)
   for(int j=1;j<=C;j++)
    I[i][j]=J[i][j];
 }
 n=R,m=C;
 for(int i=1;i<=n;i++)
  for(int j=1;j<=m;j++)
   J[i][j]=1;
 for(int i=1;i<=n;i++)
  for(int j=1;j<=m;j++)
   if(I[i][j]==2)
    J[i][j]=J[i+1][j]=J[i-1][j]=J[i][j+1]=J[i][j-1]&=0;
   else if(I[i][j]==1)J[i][j]&=1;
   else J[i][j]&=0;
 for(int i=1;i<=n;i++)
  for(int j=1;j<=m;j++)
   I[i][j]=J[i][j];
 for(int i=1;i<=n;i++)
  for(int j=1;j<=m;j++)
   if(I[i][j]==1)mp[i]|=(1<<(j-1));
 for(int s=0;s<(1<<m);s++)
  if((s&(s<<1))==0)st.push_back(s);
 memset(dp,-0x3f,sizeof dp);
 memset(f,0,sizeof f);
 dp[0][0]=0;f[0][0]=1;
 for(int i=1;i<=n;i++){
  int now=i&1,lst=i-1&1;
  memset(dp[now],-0x3f,sizeof dp[now]);
  memset(f[now],0,sizeof f[now]);
  for(int mask:st)if((mask&~mp[i])==0)
   for(int s1:st)if((s1&mask)==0){
    int add=popcount((unsigned int)mask);
    if(dp[now][mask]<dp[lst][s1]+add)
     dp[now][mask]=dp[lst][s1]+add,f[now][mask]=f[lst][s1]%mod;
    else if(dp[now][mask]==dp[lst][s1]+add)
     (f[now][mask]+=f[lst][s1])%=mod;
   }
 }
 ll max_sum=0,cnt_ways=0;
 for(int s:st){
  if(max_sum<dp[n&1][s])
   max_sum=dp[n&1][s],cnt_ways=f[n&1][s]%mod;
  else if(max_sum==dp[n&1][s])
   (cnt_ways+=f[n&1][s])%=mod;
 }
 cout<<max_sum<<" "<<cnt_ways;
 return 0;
}
```

:::
