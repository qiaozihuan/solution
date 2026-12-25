冷知识，$\mathcal{O}(n^3)$ 能过。

就是说，先枚举回文中心，那么要移动的点一定是**一开始不匹配的点**。分成左边是 $0/1$ 两类，那么一定是离中心远的 $0/1$ 匹配，离中心近的自己匹配，如图：

![无标题.png](https://cdn.luogu.com.cn/upload/image_hosting/clvovj9n.webp)

那么对于每个回文中心，每个左端点，要计算这种贡献，那么 $\mathcal{O}(n)$ 扫一遍计算，总复杂度是 $\mathcal{O}(n^3)$ 的。

具体卡常方法是对于同一些左端点贡献是一样的不要重复计算，**加 inline**，逆天洛谷评测机直接快了一秒。

$\mathcal{O}(n^3)$ 代码：

```cpp
#include <bits/stdc++.h>
// #define int long long
#define ll unsigned long long
#define maxm 500005
#define maxn 1005
#define msk cerr
#define mod 1000000007
#define inf 0x3f3f3f3f3f3f3f3fll
#define il inline
using namespace std;
int T,n,m;
ll ans;
int a[maxm];
vector<int>t[2];
il int calc(int md,int p0,int p1,vector<int>&s0,vector<int>&s1){
    int tot=0,fl=1;
    if(s0.size()-p0>s1.size()-p1)swap(s0,s1),swap(p0,p1),fl=0;
    for(int i=0;i<s0.size()-p0;i++)tot+=abs(s0[i+p0]-s1[i+p1]);
    for(int j=p1+s0.size()-p0;j<s1.size();j+=2)tot+=md-s1[j]-s1[j+1];
    if(!fl)swap(s0,s1);
    return tot;
}
signed main(){  
    ios::sync_with_stdio(0);
    cin.tie(0); cout.tie(0);
    string s;cin>>s;n=s.size();
    for(int i=1;i<=n;i++)a[i]=s[i-1]=='G';//,msk<<a[i];msk<<"\n";
    for(int i=1;i<=n;i++){//奇数
        t[0].reserve(n+1);t[1].reserve(n+1);
        int sum=0;
        int l=i-1,r=i+1;
        for(;l>=1&&r<=n;l--,r++){
            if(a[l]!=a[r])sum++,t[a[l]].push_back(l);//不匹配的个数
        }
        l++;r--;
        reverse(t[0].begin(),t[0].end());
        reverse(t[1].begin(),t[1].end());
        int p[2]={0,0};
        int re=0,vs=0;
        for(;l<r;l++,r--){
            int fl=0;
            if(t[0].size()-p[0]-(t[1].size()-p[1])&1){
                t[a[i]].push_back(i),fl=1;
                int id=t[a[i]].size();
            }
            if(!vs)re=calc(2*i,p[0],p[1],t[0],t[1]),vs=1;
            int tot=re;
            ans+=tot;
            if(fl)t[a[i]].pop_back();
            if(a[l]!=a[r]&&t[a[l]][p[a[l]]]==l)p[a[l]]++,vs=0;
        }
        vector<int>().swap(t[0]);vector<int>().swap(t[1]);
    }
    msk<<clock()/1./CLOCKS_PER_SEC<<"\n";
    for(int i=1;i<=n;i++){//偶数
        t[0].reserve(n+1);t[1].reserve(n+1);
        int sum=0;s[a[i]]++;
        vector<int>t[2];
        int l=i,r=i+1;
        for(;l>=1&&r<=n;l--,r++){
            if(a[l]!=a[r])t[a[l]].push_back(l);//不匹配的个数
        }
        l++;r--;
        reverse(t[0].begin(),t[0].end());
        reverse(t[1].begin(),t[1].end());
        int p[2]={0,0};
        int re=0,vs=0;
        for(;l<r;l++,r--){
            int fl=0,tot=0;
            if(t[0].size()-p[0]-(t[1].size()-p[1])&1)tot=-1;
            else{
                if(!vs)re=calc(2*i+1,p[0],p[1],t[0],t[1]),vs=1;
                int tot=re;
                ans+=tot;
            }
            ans+=tot;
            if(a[l]!=a[r]&&t[a[l]][p[a[l]]]==l)p[a[l]]++,vs=0;
        }
        vector<int>().swap(t[0]);vector<int>().swap(t[1]);
    }
    cout<<ans<<"\n";
    msk<<clock()/1./CLOCKS_PER_SEC;
    return 0;
}
```


优化成 $\mathcal{O}(n^2\log n)$ 也是比较简单的，拆开绝对值，用树状数组维护即可。

$\mathcal{O}(n^2\log n)$ 代码（然而比暴力还慢）：

```cpp
#include <bits/stdc++.h>
// #define int long long
#define ll long long
#define maxm 15005
#define maxn 7505
#define msk cerr
#define mod 1000000007
#define inf 0x3f3f3f3f3f3f3f3fll
#define il inline
using namespace std;
int T,n,m;
ll ans;
int a[maxn],d[maxn];
vector<int>t[2];
struct Fenwick{
    ll c[maxm],sum;
    void clear(){
        memset(c,0,sizeof(c));sum=0;
    }
    il void add(int x,int w){
        sum+=w;
        for(int i=x+n+1;i<=m;i+=i&-i)c[i]+=w;
    }
    il ll ask(int x){
        ll res=0;
        for(int i=x+n+1;i;i-=i&-i)res+=c[i];
        return res;
    }
}tr[2];
il ll calc(int p0,int p1){
    int x=p0-p1;
    ll neg=tr[0].ask(x-1)+tr[1].sum-tr[1].ask(x);
    return (tr[0].sum+tr[1].sum-2*neg)/2;
}
void solve(int md,int l,int r){
    for(int j=0;j<2;j++)t[j].clear(),tr[j].clear();
    for(;l>=1&&r<=n;l--,r++){
        if(a[l]!=a[r])t[a[l]].push_back(l);
    }
    l++;r--;
    for(int j=0;j<2;j++)reverse(t[j].begin(),t[j].end());
    int sum=0;
    for(int x=l;x<md-x;x++)if(a[x]!=a[md-x]){
        d[x]=sum; // 该点外侧原有的 0 类点数减 1 类点数
        tr[a[x]].add(d[x],md-2*x); // 存两倍距离
        sum+=(a[x]==0?1:-1);
    }
    int p[2]={0,0};
    for(;l<r;l++,r--){
        int cnt=(int)t[0].size()-p[0]+(int)t[1].size()-p[1];
        if((md&1)&&(cnt&1))ans--;
        else ans+=calc(p[0],p[1]);
        if(a[l]!=a[r]){
            int c=a[l],x=t[c][p[c]++];
            tr[c].add(d[x],-(md-2*x));
        }
    }
}
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0); cout.tie(0);
    string s;cin>>s;n=s.size();m=2*n+1;
    for(int i=1;i<=n;i++)a[i]=s[i-1]=='G';
    for(int i=1;i<=n;i++)solve(2*i,i-1,i+1);
    for(int i=1;i<n;i++)solve(2*i+1,i,i+1);
    cout<<ans<<"\n";
    return 0;
}

```
