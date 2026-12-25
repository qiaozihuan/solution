这个题两个版本做法基本上没关系。       

首先不难想到一个状态设计。定义一个状态 $f(x,y)$ 表示当前两人各自的位置，存花费。   

接着可以发现若我们顺序处理每个事件，那么实际上状态中有一维一定是当前事件坐标。所以状态可以转化成 $f(x,i)$。   
有两种转移的情况：

1. 当前处理事件 $i$ 的人继续处理下一个事件。

$$f(x,i+1)=f(x,i)+|t_{i+1}-t_i|$$

2. 由上一个事件不操作的人处理下一个事件。

$$f(i,i+1)=\min_x(f(x,i)+|t_{i+1}-x|)$$

转移过程中可以把后一位滚动掉。

然后第一种情况是对所有的 $f(x)$ 都加上同一个数。可以打一个全局 $tag$ 处理。而第二种情况要求我们快速求出 $\min_x(f(x,i)+|t_{i+1}-x|)$。            

有一点点像单调队列优化的形式，但是有个绝对值符号不好处理。考虑用线段树，这样子可以把绝对值变成两种值，即一正一负，然后查询的时候根据当前要到达的坐标进行查询。注意要加上一个负的 $tag$。           
```cpp
#include<bits/stdc++.h>
#define ll long long
#define il inline
#define pii pair<int,int>
#define e_b emplace_back
#define p_b push_back
#define fir first
#define sec second
#define gc getchar
#define ios ios::sync_with_stdio(0),cin.tie(0)
#define int ll
using namespace std;
const int N=3e5+10,mod=1e9+7;
const ll inf=1e18;
int T=1,n;
ll f[N],t[N],tg,a[N],rk[N];
struct node{ll b,s;node(){b=s=inf;}}tr[N<<2];//b=f(x)-x,s=f(x)+x
void pp(int p){tr[p].b=min(tr[p<<1].b,tr[p<<1|1].b),tr[p].s=min(tr[p<<1].s,tr[p<<1|1].s);}
void upd(int p,int l,int r,int x,int k){
    if(l==r){tr[p].b=k-a[l],tr[p].s=k+a[l];return;}
    int mid=l+r>>1;
    if(x<=mid)upd(p<<1,l,mid,x,k);
    else upd(p<<1|1,mid+1,r,x,k);
    pp(p);
}
ll query(int p,int l,int r,int x,int y,bool op){
    if(x<=l&&r<=y)return op?tr[p].b:tr[p].s;
    int mid=l+r>>1;ll re=inf;
    if(x<=mid)re=query(p<<1,l,mid,x,y,op);
    if(y>mid)re=min(re,query(p<<1|1,mid+1,r,x,y,op));
    return re;
}
void solve(){
    cin>>n;
    cin>>t[1]>>t[2];tg=0;
    for(int i=1;i<=n+5;i++)f[i]=inf;
    n+=2,a[1]=t[1],a[2]=t[2];
    for(int i=3;i<=n;i++)cin>>t[i],a[i]=t[i];
    sort(a+1,a+n+1);
    for(int i=1;i<=n;i++)rk[i]=lower_bound(a+1,a+n+1,t[i])-a;//cout<<rk[i]<<' ';
    //cout<<'\n';
    f[1]=0;upd(1,1,n,rk[1],0);
    for(int i=3;i<=n;i++){
        //cout<<i<<' ';
        tg+=abs(t[i]-t[i-1]);
        ll ntg=abs(t[i]-t[i-1]);
        ll y=t[i],ry=rk[i];
        ll nk=query(1,1,n,1,ry,1)+y;
        nk=min(nk,query(1,1,n,ry,n,0)-y);
        //cout<<query(1,1,n,1,ry-1,1)<<' '<<query(1,1,n,ry+1,n,0)-y<<' ';
        f[i-1]=min(f[i-1],nk-ntg);
        //cout<<f[i-1]+tg<<'\n';
        upd(1,1,n,rk[i-1],f[i-1]);
    }
    ll ans=inf;
    for(int i=1;i<=n;i++)ans=min(ans,f[i]+tg);//cout<<f[i]+tg<<' ';
    cout<<ans;
}
signed main(){
    ios;solve();
}
```
