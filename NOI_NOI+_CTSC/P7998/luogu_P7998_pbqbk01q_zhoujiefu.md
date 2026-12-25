首先要有一个观察：如果已经确定一个区间 $[l,r]$，那么一定不会问超过这个范围。因为交互库会选择一端然后告诉你在除了这一端以外的部分然后你就浪费了一次询问。

所以你有一个做法：每次都询问当前区间 $[l,r]$，根据回答调整当前区间。这个做法的代价约为 $\sum \frac{1}{i}=\ln n$，可以拿到 $41$ 分。
::::success[$41$ 分代码]
```cpp
while(l<=r){
    if(l==r){cout<<"! "<<l<<endl;return 0;}
    pii p=ask(l,r);
    if(p.se==1){cout<<"! "<<p.fi<<endl;return 0;}
    if(!p.se) l=p.fi+1;
    else r=p.fi-1;
}
```
::::
想想怎么优化。发现有的时候我们不一定要问整个区间。我们可以在两边截相同长度不要，只问中间。我们不太清楚问多长，所以我们随机化，随机一个合法的长度问。没有刻意调参，可以做到 $68$ 分。
::::success[$68$ 分代码]
```cpp
mt19937 rnd(19260817);
inline pii ask(int l,int r){
    assert(l<=r);
    cout<<"? "<<l<<' '<<r<<endl;
    int x,y;
    cin>>x>>y;
    return {x,y};
}
inline int getrnd(int l,int r){
    return l+rnd()%(r-l+1);
}
signed main(){
    cin>>n;
    int l=1,r=n;
    if(n==1){cout<<"! 1"<<endl;return 0;}
    pii x=ask(1,n);
    if(x.se==1){cout<<"! "<<x.fi<<endl;return 0;}
    else if(!x.se) l=x.fi+1;
    else r=x.fi-1;
    while(l<=r){
        if(l==r){cout<<"! "<<l<<endl;return 0;}
        int mid=(l+r)>>1;
        int x=min(mid-l,r-mid),k=getrnd(0,x);
        pii p=ask(l+k,r-k);
        if(p.se==1){cout<<"! "<<p.fi<<endl;return 0;}
        if(!p.se) l=p.fi+1;
        else r=p.fi-1;
    }
    return 0;
}
```
::::
发现问题的关键在于求这个长度。考虑 dp。设 $f_i$ 表示长度为 $i$ 的区间问出来具体在哪的最小代价，$dp_i$ 表示从哪里转移。则
$$
f_i=\min_{1\le l\le r\le i} f_j+f_{\max(r-1,i-l)}
$$
这是一个 $O(n^3)$ 的 dp，但是它可以确保你的每一个决策都是最优的，可以 **AC** 前 $5$ 个点。
::::success[$50$ 分代码]
```cpp
rep(i,2,n){
    f[i]=2e9;
    rep(l,1,i){
        rep(r,l,i){
            if(1.0/(r-l+1)+f[max(r-1,i-l)]<f[i]){
                f[i]=1.0/(r-l+1)+f[max(r-1,i-l)];
                dp[i]={l,r};
            }
        }
    }
}
// rep(i,1,n) cout<<fixed<<setprecision(8)<<f[i]<<' ';cout<<"\n\n";
// rep(i,1,n) cout<<dp[i].fi<<' '<<dp[i].se<<'\n';
while(l<=r){
    if(l==r){cout<<"! "<<l<<endl;return 0;}
    pii p=ask(l+dp[r-l+1].fi-1,l+dp[r-l+1].se-1);
    if(p.se==1){cout<<"! "<<p.fi<<endl;return 0;}
    if(!p.se) l=p.fi+1;
    else r=p.fi-1;
}
```
::::
我们发现没有利用好刚刚发现的性质：一定是从中间问，而不会使一边多，一边少。所以中心使确定的，我们只需要枚举长度就能完成转移。这样是 $O(n^2)$ 的 dp，可以 **AC** 前 $7$ 个点。
::::success[$70$ 分代码]
```
rep(i,2,n){
    f[i]=2e9;
    rep(j,1,i-1){
        int mid=(i+1)/2,l=mid-j/2,r=mid+(j+1)/2;
        if(1.0/(r-l+1)+f[max(r-1,i-l)]<f[i]){
            f[i]=1.0/(r-l+1)+f[max(r-1,i-l)];
            dp[i]={l,r};
        }
    }
}
```
::::
考虑进一步优化这个 dp。钦定 $r-1=i-l$，此时得到
$$
f_i=\min_{\lfloor\frac{i}{2}\rfloor\le j<i}f_j+\frac{1}{2j-i+2}
$$
同时解出 $r=j+1,l=i-j$
注意到 dp 的转移时满足决策单调性的。我们使用二分和单调队列维护合法的决策点，进行转移。求出 dp 后，我们用 dp 的信息确定最优的询问区间即可。
::::success[AC Code]
```cpp
#include<bits/stdc++.h>
#define ll long long
#define i128 __int128
#define ull unsigned long long
#define ui unsigned int
#define pii pair<int,int>
#define pll pair<ll,ll>
#define pull pair<ull,ull>
#define db double
#define ld long double
#define fi first
#define se second
#define rep(i,a,b) for(int i=a;i<=b;++i)
#define per(i,a,b) for(int i=a;i>=b;--i)
#define debug(x) cerr<<#x<<'='<<x<<'\n'
using namespace std;
int n;
mt19937 rnd(19260817);
const int N=1e5+5;
inline pii ask(int l,int r){
    assert(l<=r);
    cout<<"? "<<l<<' '<<r<<endl;
    int x,y;
    cin>>x>>y;
    return {x,y};
}
inline int getrnd(int l,int r){
    return l+rnd()%(r-l+1);
}
ld f[N];
int dp[N];
struct node{
    int j,l,r;//j是[l,r]的决策点
}q[N];
int hd,tl;
inline ld val(int i,int j){
    return f[i]+1.0/(2*i-j+2);
}
signed main(){
    cin>>n;
    int l=1,r=n;
    if(n==1){cout<<"! 1"<<endl;return 0;}
    q[tl++]={0,1,1};f[0]=-1;
    ld mx=0;
    rep(i,1,n){
        while(hd<tl&&(q[hd].j<i/2||q[hd].r<i)) ++hd;
        f[i]=f[q[hd].j]+1.0/(2*q[hd].j-i+2),dp[i]=q[hd].j;
        // debug(f[i]),debug(dp[i]);
        int st=i+1,ed=min(n,2*i+1);
        while(hd<tl){
            node t=q[tl-1];
            if(t.r<st){--tl;continue;}
            if(t.l>ed) break;
            int l=max(t.l,st),r=min(t.r,ed),p=r+1,l1=l,r1=r;
            while(l<=r){
                int mid=(l+r)>>1;
                if(val(i,mid)<val(t.j,mid)) p=mid,r=mid-1;
                else l=mid+1;
            }
            if(p==l1){--tl;continue;}
            else if(p<=r1){q[tl-1].r=p-1,q[tl++]={i,p,ed};break;}
            else{
                if(t.r<ed) q[tl++]={i,t.r+1,ed};
                break;
            }
        }
        if(hd==tl) q[tl++]={i,st,ed};
        mx=max(mx,f[i]);
    }
    assert(mx<=1.9813035);
    // cout<<"f[n]="<<fixed<<setprecision(12)<<f[100000]<<'\n';
    while(l<=r){
        if(l==r){cout<<"! "<<l<<endl;return 0;}
        int mid=(l+r)>>1;
        pii p=ask(r-dp[r-l+1],l+dp[r-l+1]);
        if(p.se==1){cout<<"! "<<p.fi<<endl;return 0;}
        if(!p.se) l=p.fi+1;
        else r=p.fi-1;
    }
    return 0;
}

```

::::
