没啥好说的，出题人给了一个假的数据范围，出题人您吉祥。

首先我们可以假定 $n>m$，如果 $m>n$，可以交换 $S,T$，然后每个字符串翻转，这样可以证明是等价的。

我们设 $k=\dfrac 1 2 (n+m)$。

我们先把 $T$ 所有的字符串的哈希值的出现次数压到一个 `map` 中。

那么我们对于每一个 $S$ 中的字符串 $S_i$，我们提取前 $k$ 个字符，然后利用哈希求出每一种循环移位的哈希值。

对于每一种哈希值，第一步是判重，就是有没有其他的循环长得和你一样，防止重复统计。

第二步是看 $[k+1,n]$ 这一部分的哈希值，然后我们就能推出后面要加什么字符串才能和前面循环移位的 $[1,k]$ 的字符串等价。

知道了需要放的哈希值，直接去 `map` 那里调用出现次数就行了。

我写了一个双哈希，主要是为了过那个民间的加强版。

```cpp
#include<bits/stdc++.h>
#define LL long long
#define pb push_back
#define pLL pair<LL,LL>
#define fir first
#define sec second
using namespace std;
const LL N=1e6+5;
// const LL K;
const LL M=1e6+5;
const LL P=1331,P2=1331;
const LL mod=1e9+9,mod2=1e9+9;
LL A,B,n,m,pre[M],pre2[M],pw[2*M],pw2[2*M],ans;
unordered_map<LL,LL>ma;
string S[N],C[N],tmp[N];
LL gt(LL l,LL r)
{
    return (pre[r]-pre[l-1]*pw[r-l+1]%mod+mod)%mod;
}
LL gt2(LL l,LL r)
{
    return (pre2[r]-pre2[l-1]*pw2[r-l+1]%mod2+mod2)%mod2;
}
int main()
{
    scanf("%lld%lld%lld%lld",&A,&B,&n,&m);
    pw[0]=1,pw2[0]=1;
    for(int i=1;i<=n+m;i++)pw[i]=pw[i-1]*P%mod,pw2[i]=pw2[i-1]*P2%mod2;
    for(int i=1;i<=A;i++)
    {
        cin>>S[i];
    }
    for(int i=1;i<=B;i++)
    {
        cin>>C[i];
    }
    if(m>n)
    {
        for(int i=1;i<=A;i++)reverse(S[i].begin(),S[i].end());
        for(int i=1;i<=B;i++)reverse(C[i].begin(),C[i].end());
        for(int i=1;i<=B;i++)tmp[i]=C[i];
        for(int i=1;i<=A;i++)C[i]=S[i];       
        for(int i=1;i<=B;i++)S[i]=tmp[i];
        swap(A,B),swap(n,m);
        // for(itn )
    }
    for(int i=1;i<=A;i++)S[i]=' '+S[i];
    for(int i=1;i<=B;i++)C[i]=' '+C[i];
    
    for(int i=1;i<=B;i++)
    {
        LL cnt=0,cnt2=0;
        for(int j=1;j<=m;j++)
        {
            cnt=(cnt*P%mod+C[i][j]-'a')%mod;
            cnt2=(cnt2*P2%mod2+C[i][j]-'a')%mod2;
        }
        ma[cnt*P+cnt2]++;
    }
    LL k=(n+m)/2;
    for(int i=1;i<=A;i++)
    {
        LL Suf=0,Suf2=0,Suflen=k-m;
        for(int j=k+1;j<=n;j++)
        {
            Suf=(Suf*P%mod+S[i][j]-'a')%mod;
            Suf2=(Suf2*P2%mod2+S[i][j]-'a')%mod2;
        }
        Suf=Suf*pw[m]%mod;
        Suf2=Suf2*pw2[m]%mod2;
        for(int j=1;j<=k;j++)
        {
            pre[j]=(pre[j-1]*P%mod+S[i][j]-'a')%mod;
            pre2[j]=(pre2[j-1]*P2%mod2+S[i][j]-'a')%mod2;
        }
        unordered_map<LL,LL>hav;
        for(int j=1;j<=k;j++)
        {
            LL hsh=(pre[j]+gt(j+1,k)*pw[j]%mod)%mod;
            LL hsh2=(pre2[j]+gt2(j+1,k)*pw2[j]%mod2)%mod2;
            if(hav.count(hsh*P+hsh2))continue;
           // cout<<hsh<<' '<<Suf<<endl;
            hav[hsh*P+hsh2]++;
            LL t1=(hsh-Suf+mod)%mod;
            LL t2=(hsh2-Suf2+mod2)%mod2;
            ans+=ma[t1*P+t2];
        }
    }
    printf("%lld",ans);
}
//RP++
```
