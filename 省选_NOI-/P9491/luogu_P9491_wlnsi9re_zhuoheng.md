某 noip 模拟赛 T3。场上由于最后才来看这道题导致没时间打完离散化和树状数组。并不理解为什么能被放在 T3。

---

首先写一个暴力。按照题目意思模拟。$q=0$ 部分的暴力对我们有一定的提示。             
我们发现某个集合的每个数和其他某个集合配对，且对答案产生贡献，只有在两个集合里小于它的数不超过 $m$。

于是我们可以先对每个集合排序。这样我们就能知道同集合内每个数的排名。设数 $x$ 在集合内的排名为 $k$。则只要其他集合只要满足排名为 $m-k$ 的数大于 $x$，对答案的贡献即为 $x$。                       

于是答案就可以通过排序处理二分查询得到。这个做法可以通过 40 的分数。                
但是这样的答案的形式并不好维护。因为无法快速计算出一个集合的贡献。我们前面计算贡献是基于计算总体的。我们会缺失小于 $m-k$ 部分的贡献。        

少了啥就加啥！我们直接把这一部分的贡献加上就好了。这样每个数的贡献会被算两次。但是我们就可以直接使用离散化和树状数组维护少于某个数的前缀和，和大于某个数的个数。              

可能有人会问了，这玩意离散化貌似会爆吧。但实际上我们只关心列之间的数值大小关系，所以对每一列单独离散化即可。                  
最后时间复杂度是 $O((n+q)m\log (n+q))$。              
```cpp
#include<bits/stdc++.h>
#define ll long long
#define pii pair<int,int>
#define pil pair<int,ll>
#define e_b emplace_back
#define p_b push_back
#define fir first
#define sec second
#define gc getchar
#define ios ios::sync_with_stdio(0),cin.tie(0)
using namespace std;
const int N=1e4+5,M=105;
int s[N][M],a[M][N<<1];
int n,m,q,qx[N],qr[N][M],le[M];
int ct[M][N<<1];
ll t[M][N<<1];
void add(int j,int i,int c,ll k){for(;i<=le[j];i+=i&-i)ct[j][i]+=c,t[j][i]+=k;}
pil qry(int j,int i){int c=0;ll re=0;for(;i;i-=i&-i)c+=ct[j][i],re+=t[j][i];return{c,re};}
__int128 calc(int i){
    __int128 re=0;
    for(int j=1;j<=m;j++){
        if(j<=m/2)re-=2ll*s[i][j];
        int x=m-j+1,k=s[i][j];
        int p=upper_bound(a[x]+1,a[x]+le[x]+1,k)-a[x]-1;
        re+=1ll*k*(n-qry(x,p).fir);
        p=lower_bound(a[j]+1,a[j]+le[j]+1,s[i][m-j+1])-a[j]-1;
        re+=qry(j,p).sec;
    }
    return re;
}
void solve(){
    cin>>n>>m>>q;
    for(int i=1;i<=n;i++){
        for(int j=1;j<=m;j++)cin>>s[i][j];
        sort(s[i]+1,s[i]+m+1);
        for(int j=1;j<=m;j++)a[j][i]=s[i][j];
    }
    for(int p=1;p<=q;p++){
        cin>>qx[p];
        for(int i=1;i<=m;i++)cin>>qr[p][i];
        sort(qr[p]+1,qr[p]+m+1);
        for(int i=1;i<=m;i++)a[i][p+n]=qr[p][i];
    }
    for(int j=1;j<=m;j++){
        sort(a[j]+1,a[j]+n+q+1);
        le[j]=unique(a[j]+1,a[j]+n+q+1)-a[j]-1;
    }
    for(int i=1;i<=n;i++)
        for(int j=1;j<=m;j++){
            int p=lower_bound(a[j]+1,a[j]+le[j]+1,s[i][j])-a[j];
            add(j,p,1,s[i][j]);
        }
    __int128 ans=0;
    for(int i=1;i<=n;i++)ans+=calc(i);
    ans/=2;cout<<(ll)ans<<'\n';
    for(int p=1;p<=q;p++){
        int x=qx[p];
        ans-=calc(x);
        for(int j=1;j<=m;j++){
            int q=lower_bound(a[j]+1,a[j]+le[j]+1,s[x][j])-a[j];
            add(j,q,-1,-s[x][j]);
        }
        for(int j=1;j<=m;j++){
            s[x][j]=qr[p][j];
            int q=lower_bound(a[j]+1,a[j]+le[j]+1,s[x][j])-a[j];
            add(j,q,1,s[x][j]);
        }
        ans+=calc(x);cout<<(ll)ans<<'\n';
    }
}
int main(){
    ios;solve();
}
```
