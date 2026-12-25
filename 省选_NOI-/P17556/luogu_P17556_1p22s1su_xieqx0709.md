`60pts` 遗憾离场，原因是喜欢用 `map<string,int>`。

### 题意
~~自己去看。~~

### 思路
我们先设 $b$ 为 $a$ 去重后字符串集，$b$ 中字符串个数为 $n$，$sum_i$ 为 $a$ 中字符串 $b_i$ 的个数，$l_i$ 为字符串 $b_i$ 的长度，$m$ 为字符串 $k$ 的长度。

首先 `dp` 是必然的。

我们设 $dp_{i,0/1}$ 表示我们决定了 $x$ 的后 $i$ 位，这 $i$ 位是否小于 $k$ 的后 $i$ 位的方案数（这里 `是` 为 `0`，`否` 为 `1`）。

显然应该从小到大转移。然后对于每个 $i<m$，我们枚举 $b_j$，意为把字符串 $b_j$ 接在第 $i$ 位之后，即从后往前数第 $i+1$ 位到 $i+l_j$ 位上。

设 $b_j$ 为字符串 $s$，$k$ 从后往前数第 $i+1$ 位到 $i+l_j$ 位为 $t$，则：

- 若 $s < t$，则前 $i$ 位的不用考虑，前 $i+l_j$ 位也小于 $k$ 的前 $i+l_j$ 位了。有 $dp_{i+l_j,0}=dp_{i+l_j,0}+(dp_{i,0}+dp_{i,1}) \times sum_j$。

- 若 $s = t$，则大小关系全看前 $i$ 位。有 $dp_{i+l_j,0}=dp_{i+l_j,0}+dp_{i,0} \times sum_j$，然后若 $i+l_j < m$，有 $dp_{i+l_j,1}=dp_{i+l_j,1}+dp_{i,1} \times sum_j$。

- 若 $s > t$，且 $i+l_j < m$，有 $dp_{i+l_j,1}=dp_{i+l_j,1}+(dp_{i,0}+dp_{i,1}) \times sum_j$。

转移途中判断开头那一位是否为 $0$，然后统计答案就行。

### 代码（60pts）
```cpp
#include<bits/stdc++.h>
// #define int long long
#define ull unsigned long long
#define double long double
#define endl '\n'
#define pb push_back
#define gc() getchar()
#define is isdigit
#define swap(_1_,_2_) _1_^=_2_^=_1_^=_2_
#define dou(___) cout<<fixed<<setprecision(___)
#define use_rng mt19937 rng(time(0))
#define now_time (1e3*clock()/CLOCKS_PER_SEC)
using namespace std;
char buf[100001],*_1_=buf,*_2_=buf;
#define getchar() (_1_==_2_&&(_2_=(_1_=buf)+fread(buf,1,100000,stdin),_1_==_2_)?EOF:*_1_++)
inline int rd(){int p=0;bool f=0;char c=gc();while(!is(c)&&c!=45){if(c==EOF)return 0;c=gc();}
if(c==45)f=1,c=gc();while(is(c))p=(p<<3)+(p<<1)+(c^48),c=gc();return f?-p:p;}
#undef getchar()
const int inf=LLONG_MAX>>1;
//↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↭↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔
const int mod=998244353;
int n,m,_,dp[10005][2],l[2005],ans;
string k,a[2005];
unordered_map<string,int> t;
inline void add(int &x,const int y){x+=y;if(x>=mod)x-=mod;}
inline string la(const int x,const int y){return k.substr(m-x-y,x);}
inline int cmp(const string x,const string y)
{
    int len=x.size();
    for(int i=0;i<len;i++)
    {
        if(x[i]<y[i])return -1;
        if(x[i]>y[i])return 1;
    }
    return 0;
}
//↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↭↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔
signed main(){
    ios_base::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    cin>>n>>k,m=k.size();
    for(int i=1;i<=n;i++)
    {
        string x;cin>>x;
        if(t.find(x)==t.end())a[++_]=x,l[_]=x.size();
        t[x]++;
    }
    n=_;
    for(int i=1;i<=n;i++)
        if(l[i]<m||(l[i]==m&&a[i]<k))add(dp[l[i]][a[i]>=la(l[i],0)],t[a[i]]),add(ans,t[a[i]]);
    for(int i=1;i<m;i++)
    {
        int xx=dp[i][0]+dp[i][1];if(xx>=mod)xx-=mod;
        for(int j=1;j<=n;j++)
            if(a[j]=="0")
            {
                int f=cmp(a[j],la(l[j],i)),cnt=t[a[j]];
                if(f==-1)add(dp[i+l[j]][0],1ll*xx*cnt%mod);
                else if(!f)
                {
                    if(i+l[j]<m)add(dp[i+l[j]][1],1ll*dp[i][1]*cnt%mod);
                    add(dp[i+l[j]][0],1ll*dp[i][0]*cnt%mod);
                }
                else if(i+l[j]<m)add(dp[i+l[j]][1],1ll*xx*cnt%mod);
            }
            else{
                if(i+l[j]>m)continue;
                int f=cmp(a[j],la(l[j],i)),cnt=t[a[j]];
                if(f==-1)add(dp[i+l[j]][0],1ll*xx*cnt%mod),add(ans,1ll*xx*cnt%mod);
                else if(!f)
                {
                    if(i+l[j]<m)add(dp[i+l[j]][1],1ll*dp[i][1]*cnt%mod),add(ans,1ll*dp[i][1]*cnt%mod);
                    add(dp[i+l[j]][0],1ll*dp[i][0]*cnt%mod),add(ans,1ll*dp[i][0]*cnt%mod);
                }
                else if(i+l[j]<m)add(dp[i+l[j]][1],1ll*xx*cnt%mod),add(ans,1ll*xx*cnt%mod);
            }
    }
    cout<<ans;
    return 0;
}
```

然后你发现你获得了 `60pts` 的高分，原因是比较字符串大小太困难了，导致你跑得很慢。

想要快速比较字符串大小，你肯定会想到哈希。

把 `cmp` 函数换成哈希和二分比较就行，时间复杂度 $\mathcal{O}(n \times m \times \log l_i)$。

~~你会发现你还是跑得很慢，像我赛时一样~~，你需要把 `dp` 中的 `map` 给换掉，并说一句“我再也不用 map 了！！！”。

### 代码
```cpp
#include<bits/stdc++.h>
// #define int long long
#define ull unsigned int
#define double long double
#define endl '\n'
#define pb push_back
#define gc() getchar()
#define is isdigit
#define swap(_1_,_2_) _1_^=_2_^=_1_^=_2_
#define dou(___) cout<<fixed<<setprecision(___)
#define use_rng mt19937 rng(time(0))
#define now_time (1e3*clock()/CLOCKS_PER_SEC)
using namespace std;
char buf[100001],*_1_=buf,*_2_=buf;
#define getchar() (_1_==_2_&&(_2_=(_1_=buf)+fread(buf,1,100000,stdin),_1_==_2_)?EOF:*_1_++)
inline int rd(){int p=0;bool f=0;char c=gc();while(!is(c)&&c!=45){if(c==EOF)return 0;c=gc();}
if(c==45)f=1,c=gc();while(is(c))p=(p<<3)+(p<<1)+(c^48),c=gc();return f?-p:p;}
#undef getchar()
const int inf=LLONG_MAX>>1;
//↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↭↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔
const int mod=998244353;
const ull B=57;
int n,m,_,dp[10005][2],l[2005],sum[2005],ans;
string k,a[2005];
map<ull,int> t;
ull h[10005],p[10005],hh[2005][1005];
inline void add(int &x,const int y){x+=y;if(x>=mod)x-=mod;}
inline string la(const int x,const int y){return k.substr(m-x-y,x);}
inline ull get_h(const string s)
{
    int len=s.size();ull x=0;
    for(int i=0;i<len;i++)
        x=x*B+s[i];
    return x;
}
inline ull get(const int l,const int r){return h[r+1]-h[l]*p[r-l+1];}
inline int cmp(const int id,const int x)
{
    int len=l[id],l=0,r=len,xx=0;
    while(l<=r)
    {
        int mid=l+r>>1;
        if(mid==0)l=mid+1,xx=0;
        else if(x+mid-1>=m)r=mid-1;
        else if(hh[id][mid]==get(x,x+mid-1))l=mid+1,xx=mid;
        else r=mid-1;
    }
    if(xx==len)return 0;
    return a[id][xx]<k[x+xx]?-1:1;
}
//↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↭↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔
signed main(){
    ios_base::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    cin>>n>>k,m=k.size();
    for(int i=1;i<=n;i++)
    {
        string x;cin>>x;ull xx=get_h(x);
        if(!t[xx])a[++_]=x,l[_]=x.size();
        t[xx]++;
    }
    n=_,p[0]=1;
    for(int i=0;i<m;i++)
        h[i+1]=h[i]*B+k[i],p[i+1]=p[i]*B;
    for(int i=1;i<=n;i++)
        for(int j=0;j<=l[i];j++)
            hh[i][j]=(!j?0:hh[i][j-1]*B+a[i][j-1]);
    for(int i=1;i<=n;i++)
    {
        if(l[i]<m||(l[i]==m&&a[i]<k))add(dp[l[i]][a[i]>=la(l[i],0)],t[hh[i][l[i]]]),add(ans,t[hh[i][l[i]]]);
        sum[i]=t[hh[i][l[i]]];
    }
    for(int i=1;i<m;i++)
    {
        int xx=dp[i][0]+dp[i][1];if(xx>=mod)xx-=mod;
        for(int j=1;j<=n;j++)
            if(a[j]=="0")
            {
                if(i+l[j]>m)continue;
                int f=cmp(j,m-i-l[j]),cnt=sum[j];
                if(f==-1)add(dp[i+l[j]][0],1ll*xx*cnt%mod);
                else if(!f)
                {
                    if(i+l[j]<m)add(dp[i+l[j]][1],1ll*dp[i][1]*cnt%mod);
                    add(dp[i+l[j]][0],1ll*dp[i][0]*cnt%mod);
                }
                else if(i+l[j]<m)add(dp[i+l[j]][1],1ll*xx*cnt%mod);
            }
            else{
                if(i+l[j]>m)continue;
                int f=cmp(j,m-i-l[j]),cnt=sum[j];
                if(f==-1)add(dp[i+l[j]][0],1ll*xx*cnt%mod),add(ans,1ll*xx*cnt%mod);
                else if(!f)
                {
                    if(i+l[j]<m)add(dp[i+l[j]][1],1ll*dp[i][1]*cnt%mod),add(ans,1ll*dp[i][1]*cnt%mod);
                    add(dp[i+l[j]][0],1ll*dp[i][0]*cnt%mod),add(ans,1ll*dp[i][0]*cnt%mod);
                }
                else if(i+l[j]<m)add(dp[i+l[j]][1],1ll*xx*cnt%mod),add(ans,1ll*xx*cnt%mod);
            }
    }
    cout<<ans;
    return 0;
}
```
