这里选择的区间是可重的，不好考虑。考虑每个数被区间覆盖多少次。我们一定可以还原出一种可行的操作方案。设 $dp_{i,j,k}$ 表示前 $i$ 个数，操作了 $j$ 次，且最后一个数被加了 $k$ 次的答案是多少。考虑枚举第 $i-1$ 个数被加的次数 $x$。如果 $x\ge k$，那么第 $i$ 个位置没有产生新的区间；如果 $x<k$，那么第 $i$ 个位置产生了 $k-x$ 个区间，即需要 $k-x$ 次操作。
$$
dp_{i,j,k}=(a_i+k)dp_{i-1,j-\max(0,k-x),x}
$$
我们需要每次对于一段区间做这个，所以考虑矩阵优化。注意到 $j\ge k$，有用的 $(j,k)$ 最多只有 $10$ 种。构造转移矩阵 $F_i$ 是容易的，$F_{i,(j-\max(0,k-x),x),(j,k)}\leftarrow (a_i+k)$，由于不会重复，直接赋值即可。这个东西是静态的，考虑[矩阵求逆](https://www.luogu.com.cn/problem/P4783)然后前缀积。用高斯消元的方式手玩一下就知道这些矩阵一定有逆矩阵。**注意矩阵没有交换律。**
$$
\prod_{i=l}^r F_i=\prod_{i=r}^1 F_i\prod_{i=1}^{l-1}F_i^{-1}
$$
这样通过每次结合中间两项得出答案。用前缀和维护即可。

边界是 $dp_{l-1,0,0}=1$。时间复杂度 $O(10^3(n+q))$。常数较大，注意减少取模次数。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=1e5+5,mod=1e4+7;
struct node{int a[10][20];}f[N],s1[N],s2[N];
int n,q,t,id[5][5],cnt,w[N];
inline node operator * (node x,node y)
{
    node ans;memset(ans.a,0,sizeof(ans.a));
    //减少取模次数
    for(int i=0;i<cnt;i++) for(int j=0;j<cnt;ans.a[i][j]%=mod,j++) for(int k=0;k<cnt;k++)
    {
        ans.a[i][j]+=x.a[i][k]*y.a[k][j];
    }
    return ans;
}
inline int qpow(int a,int b)
{
    if(!b) return 1;
    int ans=qpow(a,b>>1);
    return ans*ans%mod*(b&1?a:1)%mod;
}
inline node inv(node x)
{
    for(int i=0;i<cnt;i++) x.a[i][i+cnt]=1;
    for(int i=0;i<cnt;i++)
    {
        int pos=-1;
        for(int j=i;j<cnt;j++) if(x.a[j][i]){pos=j;break;}
        swap(x.a[i],x.a[pos]);
        int in=qpow(x.a[i][i],mod-2);
        for(int j=i;j<2*cnt;j++) x.a[i][j]=x.a[i][j]*in%mod;
        for(int j=0;j<cnt;j++)
        {
            if(j==i) continue;
            for(int k=i+1;k<2*cnt;k++) (x.a[j][k]+=mod-x.a[i][k]*x.a[j][i]%mod)%=mod;
            x.a[j][i]=0;
        }
    }
    for(int i=0;i<cnt;i++) for(int j=0;j<cnt;j++) x.a[i][j]=x.a[i][j+cnt];
    return x;
}
int main()
{
    ios::sync_with_stdio(false);cin.tie(0);cout.tie(0);
    cin>>n>>q>>t;
    for(int i=0;i<=t;i++) for(int j=0;j<=i;j++) id[i][j]=cnt++;
    for(int i=1;i<=n;i++) cin>>w[i];
    for(int i=1;i<=n;i++)
    {
        for(int j=0;j<=t;j++) for(int k=0;k<=j;k++) for(int x=0;x<=j;x++)
        {
            f[i].a[id[j-max(0,k-x)][x]][id[j][k]]=w[i]+k;
        }
    }
    s1[1]=f[1];s2[1]=inv(f[1]);
    for(int i=2;i<=n;i++) s1[i]=f[i]*s1[i-1],s2[i]=s2[i-1]*inv(f[i]);
    while(q--)
    {
        int l,r;
        cin>>l>>r;
        node x;memset(x.a,0,sizeof(x.a));x.a[0][0]=1;//dp[l-1][0][0]=1
        x=x*(l==1?s1[r]:s1[r]*s2[l-1]);
        int ans=0;
        for(int i=0;i<=t;i++) for(int j=0;j<=i;j++) (ans+=x.a[0][id[i][j]])%=mod;
        cout<<ans<<"\n";
    }
    return 0;
}
```
