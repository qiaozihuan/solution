先单独分析一下这两个操作，它们都形似对于树上一个特殊的“前缀”或“后缀”作加减，这启发我们考虑差分。

设 $d_u=a_u-a_{fa_u}$，你会发现子树加相当于把 $a_1$ 或某个 $d_u$ 加一，如果我们先做完所有到根减的操作，那这个局面有解当且仅当 $\forall u,a_u \le 0 \wedge d_u \le 0$。

由于每次操作后所有 $d_u$ 要么不变要么增加，因此做太多操作一定是很劣的，并且这也限制了我们能做的操作数量，这个限制与孩子节点的权值有关，并且好像很能递推，于是我们从下往上考虑一个节点能否利用孩子子树内的操作变得合法。

具体地，我们设 $g_u$ 表示自最多还可以操作当前节点子树的叶子多少次并保证子树内仍然合法，设 $f_u$ 表示当前节点的子树里已经操作了多少次，可以得到：

- 对于于叶子节点，$g_u=\inf$，$f_u=\max(0,a_u)$。

- 对于非叶子节点，我们先令 $g_u \leftarrow \sum_{v\in son_u} g_v$，$f_u$ 可以通过孩子的信息进行二分，你需要保证操作后仍然有 $d_v \le 0$，最后如果有 $a_u \ge 0$，再消耗 $a_u$ 的代价将其减为 0 即可。

如果在过程中出现孩子大于祖先或者不够减的情况就是不合法，一些细节可以参照代码（代码可能写的稍显抽象/wul）。


```cpp

#include<bits/stdc++.h>

#define ll long long
#define pi pair<ll,ll>
#define vi vector<ll>
#define cpy(x,y,s) memcpy(x,y,sizeof(x[0])*(s))
#define mset(x,v,s) memset(x,v,sizeof(x[0])*(s))
#define all(x) begin(x),end(x)
#define fi first
#define se second
#define mp make_pair
#define pb push_back
#define ary array
#define IL inline

#define mod 998244353
#define N 1000005
#define inf 1e14

using namespace std;
ll read(){
    ll x=0,f=1;char ch=getchar();
    while(ch<'0' || ch>'9')f=(ch=='-'?-1:f),ch=getchar();
    while(ch>='0' && ch<='9')x=(x<<1)+(x<<3)+(ch^48),ch=getchar();
    return x*f;
}
void write(ll x){
    if(x<0)x=-x,putchar('-');
    if(x/10)write(x/10);
    putchar(x%10+'0');
}

vi e[N];
ll flag=0,done[N],a[N],ok[N];

void dfs(ll x,ll fa){
    vi S;
    for(auto v:e[x]){
        dfs(v,x),S.pb(a[v]),done[x]+=done[v],a[x]-=done[v];
    }
    if(flag)return;
    sort(all(S),[](ll x,ll y){return x>y;});
    if(!S.size()){
        if(a[x]>0){
            done[x]=a[x];a[x]=0;ok[x]=-1;return;
        }
        return ok[x]=-1,void();
    }
    if(S[0]>a[x])return flag=1,void();
    if(S.size()==1){
        ll v=e[x][0];
        if(a[x]<=0)return ok[x]=ok[v],void();
        if(ok[v]!=-1 && a[x]>ok[v])return flag=1,void();
        ok[x]=(ok[v]==-1?-1:ok[v]-a[x]);done[x]+=a[x];a[x]=0;
        return;
    }
    ll l=0,r=inf;
    while(l<r){
        ll mid=(l+r+1)>>1;
        ll flag2=1,must=0,ava=0;
        for(auto v:e[x]){
            if(ok[v]!=-1 && a[x]-mid<a[v]-ok[v]){flag2=0;break;}
            if(a[v]>a[x]-mid)must+=a[v]-(a[x]-mid);
            ava=(ok[v]==-1 || ava==-1?-1:ava+a[x]-mid-(a[v]-ok[v]));
        }
        if(!flag2){r=mid-1;continue;}
        if(mid<must){r=mid-1;continue;}
        if(ava!=-1 && mid>must+ava){r=mid-1;continue;}
        l=mid;
    }
    ok[x]=(l==inf?-1:l);
    if(a[x]<0)return;
    if(ok[x]!=-1 && ok[x]<a[x])return flag=1,void();
    if(ok[x]!=-1)ok[x]-=a[x];
    done[x]+=a[x];a[x]=0;
}

void solve(){
    ll n=read();flag=0;
    for(ll i=2;i<=n;i++){
        ll x=read();e[x].pb(i);
    }
    for(ll i=1;i<=n;i++)a[i]=read();
    dfs(1,0);
    if(flag)printf("Shuiniao\n");
    else printf("Huoyu\n");
    for(ll i=1;i<=n;i++)e[i].clear(),done[i]=ok[i]=a[i]=0;
}

int main(){
    #ifdef EAST_CLOUD
    freopen("a.in","r",stdin);
    freopen("a.out","w",stdout);
    #endif

    ll id=read();
    ll T=read();while(T--)solve();
    return 0;
}
//cerr<<fabs(&Med-&Mbe)/1048576.0<<"MB\n";
//cerr<<"\n"<<clock()*1.0/CLOCKS_PER_SEC*1000<<"ms\n";
```
