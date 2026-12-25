### 题意
给你 $n$ 张卡的能量 $a_i$，$m$ 条关系 $u_i,v_i$，每条关系使得点对 $x=u_i,y=v_i$ 的价值为 $a_{u_i} \times a_{v_i}$。

有 $q$ 条询问，问存在关系 $u_{l_i},v_{l_i}$ 至 $u_{r_i},v_{r_i}$，随机选择点对 $x,y$ 获得的价值期望值是多少。

### 思路
无脑。

可以使用回滚莫队和并查集解决，每次合并并查集时维护好当前的价值和即可。

$w_x$ 代表 $x$ 以下所有点的能量和，$now$ 为目前的价值和（我的代码里没去重所以是两倍。总共有 $\frac{n  \times (n-1)}{2}$中情况，但因为重复统计价值和，因此最终答案是乘以 $n \times (n-1)$ 的逆元）。

设要将并查集 $y$ 合并入 $x$，则 $w_x$ 加上 $w_y$，$now$ 分别减去原先 $x,y$ 中的卡两两配对的代价和，再加上合并后 $x$ 中的卡两两配对的代价和（具体为 `now+=(w[x]+w[y])^2-w[x]^2-w[y]^2`）。

可以用栈记录合并操作，方便撤销。

总时间复杂度 $\mathcal{O}(n \times \sqrt n \times \log n)$。

最后注意 $1 \le m \le 2n$。

然后没了。

### 代码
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
const int mod=1e9+7,K=317;
int n,m,T,a[100005],b[200005],ans[100005],now,inv;
struct Node{int l,r,id;}q[100005];
struct node{int u,v;}e[200005];
inline int ksm(int a,int b){int s=1;while(b){if(b&1)s=1ll*s*a%mod;a=1ll*a*a%mod,b>>=1;}return s;}
inline bool cmp(const Node xx,const Node yy){return b[xx.l]!=b[yy.l]?xx.l<yy.l:xx.r<yy.r;}
struct DSU{
    int fa[100005],sz[100005],w[100005];stack<pair<int,int>> s;
    inline void init(){for(int i=1;i<=n;i++)fa[i]=i,sz[i]=1,w[i]=a[i];}
    inline int find(const int x){return x!=fa[x]?find(fa[x]):fa[x];}
    inline void merge(int x,int y,const int op)
    {
        x=find(x),y=find(y);if(x==y){s.push({0,0});return;}
        if(sz[x]<sz[y])swap(x,y);if(op)s.push({x,y});
        now=((now-1ll*w[x]*w[x]-1ll*w[y]*w[y])%mod+mod)%mod;
        sz[x]+=sz[y],fa[y]=x,w[x]=(w[x]+w[y])%mod,now=(now+1ll*w[x]*w[x])%mod;
    }
    inline void del()
    {
        auto [x,y]=s.top();s.pop();if(!x||!y)return;
        sz[x]-=sz[y],fa[y]=y,w[x]=(w[x]-w[y]+mod)%mod;
    }
}T1,T2;
//↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↭↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔↔
signed main(){
    ios_base::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    n=rd(),m=rd(),T=rd(),inv=ksm(1ll*n*(n-1)%mod,mod-2);
    for(int i=1;i<=n;i++)
        a[i]=rd();
    for(int i=1;i<=m;i++)
        e[i]={rd(),rd()},b[i]=(i-1)/K+1;
    for(int i=1;i<=T;i++)
        q[i]={rd(),rd(),i};
    T1.init(),T2.init(),sort(q+1,q+T+1,cmp);
    for(int i=1,j=1,l,r,tt;i<=b[m];i++)
    {
        tt=r=min(i*K,m),l=r+1,now=0;
        while(b[q[j].l]==i)
        {
            auto [ll,rr,id]=q[j++];
            if(b[ll]==b[rr])
            {
                int xx=now;now=0;
                for(int k=ll;k<=rr;k++)
                    T2.merge(e[k].u,e[k].v,1);
                ans[id]=now,now=xx;
                for(int k=ll;k<=rr;k++)
                    T2.del();
                continue;
            }
            while(r<rr)r++,T1.merge(e[r].u,e[r].v,0);
            int xx=now,l_=l;
            while(l>ll)l--,T1.merge(e[l].u,e[l].v,1);
            ans[id]=now,now=xx;
            while(l<l_)l++,T1.del();
        }
        T1.init();
    }
    for(int i=1;i<=T;i++)
        cout<<1ll*ans[i]*inv%mod<<endl;
    return 0;
}
```
