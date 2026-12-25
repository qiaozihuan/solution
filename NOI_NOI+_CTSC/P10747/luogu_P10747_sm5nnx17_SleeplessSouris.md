一拍脑袋题。

首先要读对题！操作的顺序是任意的。~~点名【数据删除】~~

假设我们偷了 $i$ 的钱，并用 $j$ 抵消仇恨，那么会贡献 $m_i-p_j$ 块钱（可能是负数）。如果我们交换 $i,j$ 的操作，会贡献 $m_j-p_i$。那么我们发现当 $m_i-p_j<m_j-p_i$ 的时候，应当交换 $i,j$ 的操作，这样保持偷到的人家数量相同且剩下的钱更多。

由这个调整，发现我们一定会将所有人家 $m_i+p_i$ 从小到大排序，从一个分界点分开，在前缀中选择 $p_i$ 前 $k$ 小的用来取消仇恨，在后缀中选择 $m_i$ 前 $k$ 大的偷窃（$k$ 是自己选择的，即为答案）。容易发现答案具有单调性，所有可以二分 $k$，现在问题变为求出前缀 / 后缀 $k$ 大 / 小，直接对顶堆即可。时间复杂度 $\mathcal O(n\log^2n)$。

```cpp
#include<bits/stdc++.h>
typedef long long ll;
typedef long double ld;
typedef unsigned long long ull;
#define pii pair<ll,ll>
#define rep(i,a,b) for(ll i=(a);i<=(b);++i)
#define per(i,a,b) for(ll i=(a);i>=(b);--i)
using namespace std;
bool Mbe;
ll read(){
    ll x=0,f=1;char ch=getchar();
    while(ch<'0'||ch>'9'){if(ch=='-')f=-1;ch=getchar();}
    while(ch>='0'&&ch<='9'){x=x*10+ch-'0';ch=getchar();}
    return x*f;
}
void write(ll x){
    if(x<0)putchar('-'),x=-x;
    if(x>9)write(x/10);
    putchar(x%10+'0');
}
const ll N=2e5+9;
ll n,a[N],b[N],id[N],pre[N],suf[N];
bool chk(ll mid){
    priority_queue<ll,vector<ll>,greater<ll> >q1;
    ll sum=0;
    rep(j,1,n){
        ll i=id[j];
        if((ll)q1.size()<mid)sum+=a[i],q1.push(a[i]);
        else{
            ll v=q1.top();
            if(v<a[i])sum+=a[i]-v,q1.pop(),q1.push(a[i]);
        }
        pre[j]=sum;
    }
    priority_queue<ll>q2;
    sum=0;
    per(j,n,1){
        ll i=id[j];
        if((ll)q2.size()<mid)sum+=b[i],q2.push(b[i]);
        else{
            ll v=q2.top();
            if(v>b[i])sum+=b[i]-v,q2.pop(),q2.push(b[i]);
        }
        suf[j]=sum;
    }
    rep(i,1,n){
        if(i>=mid&&n-i>=mid){
            if(pre[i]-suf[i+1]>=0)return 1;
        }
    }
    return 0;
}
bool Med;
int main(){
    cerr<<fabs(&Med-&Mbe)/1048576.0<<"MB\n";
    n=read();
    rep(i,1,n)a[i]=read();
    rep(i,1,n)b[i]=read();
    iota(id+1,id+n+1,1);
    sort(id+1,id+n+1,[&](ll x,ll y){
        return a[x]+b[x]>a[y]+b[y];
    });
    ll l=1,r=n/2,ans=0;
    while(l<=r){
        ll mid=(l+r)>>1;
        if(chk(mid))ans=mid,l=mid+1;
        else r=mid-1;
    }
    write(ans);
    cerr<<"\n"<<clock()*1.0/CLOCKS_PER_SEC*1000<<"ms\n";
    return 0;
}
```
