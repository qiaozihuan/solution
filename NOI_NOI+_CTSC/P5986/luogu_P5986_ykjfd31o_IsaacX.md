## [P5986](https://www.luogu.com.cn/problem/P5986)

### 思路
每次吃比自己小的鱼中最大的一定是最优的。

称一次升级为：吃完这条鱼后能够吃到**原本吃不到**的鱼。设第 $i$ 次**升级后**吃的第一条鱼为 $x_i$。

不难发现 $W_{x_i}>\sum\limits_{j\in[1,i-2]}W_{x_j}$ ，化简得 $W_{x_i}>W_{x_{i-1}}+W{x_{i-2}}$，也就是鱼的大小的增长速度大于斐波那契数列的增长速度。

容易发现每次升级后吃掉的鱼一定构成以 $x_i$ 为右端点的一段区间。于是离散化后维护一个线段树，然后**线段树二分**暴力找区间。

复杂度 $\mathcal{O}(n\log n+q\log n\times升级次数)$，这玩意严格小于 $\mathcal{O}(n\log n+q\log n\log W)$，$W$ 为值域。

具体地，开一个 `multiset` 维护当前在集合中的鱼，这样就能方便地用 `lower_bound/upper_bound` 查找。

### 实现
由于我个人实现不好调了一天，所以把坑点写出来给大家避雷。

线段树需要维护**区间和**以及**区间推平**。由于吃过的鱼不能再被吃，所以要给已经吃掉的区间推平为 $0$。

但是询问之间互不影响，所以区间推平后需要进行**复原**。具体地，用 `map` 存下所有修改过的地址和原本的值，在询问结束后一个一个撤销回去即可。

离散化也是一大坑点，我们需要使原数组中**相同**的数在离散化后**不相同**（这样才能放在线段树上），还需要保证 3 操作中被删除的鱼**一定已在集合中**。这些只需要精细实现即可，具体参照代码。

代码的核心是 `solve` 和 `LBS` 函数，主要是我其它地方写成一坨史，但是注释还是足够的。

### 代码
```cpp
#include <bits/stdc++.h>
using namespace std;
#define N 600005
#define ll long long
#define lwb lower_bound
#define upb upper_bound
#define PLI pair<ll,int>
#define fi first
#define se second
#define inf 1e18+5
int n,q,m;
ll a[N],re[N];
struct Query{int ope;ll x,y;}Q[N];
PLI tmp[N];int bk[N];
namespace SGT
{
    unordered_map<ll*,ll>mp1;//用来撤销区间推平造成的影响
    ll tr[N<<2],cnt[N<<2],tag[N<<2];
    inline void cpy(ll *x){if(!mp1[x]) mp1[x]=*x?*x:-1;}//给线段树节点备份
    inline void push_up(int p,bool flag)
    {
        if(flag) cpy(&tr[p]),cpy(&cnt[p]);
        tr[p]=tr[p<<1]+tr[p<<1|1];
        cnt[p]=cnt[p<<1]+cnt[p<<1|1];
    }
    inline void push_tag(int p,bool flag)//flag 表示是否需要撤销
    {
        if(flag) cpy(&tag[p]),cpy(&tr[p]),cpy(&cnt[p]);
        tag[p]=1;tr[p]=cnt[p]=0;
    }
    inline void push_down(int p,bool flag)//flag 同上
    {
        if(!tag[p]) return ;
        push_tag(p<<1,flag);push_tag(p<<1|1,tag);
        if(flag) cpy(&tag[p]);tag[p]=0;
    }
    inline void build(int p,int l,int r)
    {
        if(l==r) return tr[p]=bk[l]*re[l],cnt[p]=bk[l],void();//bk[l] 表示是否初始时在集合中
        int mid=(l+r)>>1;build(p<<1,l,mid);build(p<<1|1,mid+1,r);push_up(p,0);
    }
    inline void update(int p,int l,int r,int pos,ll val)
    {
        if(l==r) return tr[p]=val,cnt[p]=!!val,void();int mid=(l+r)>>1;push_down(p,0);//修改集合时不用撤销
        if(pos<=mid) update(p<<1,l,mid,pos,val);else update(p<<1|1,mid+1,r,pos,val);push_up(p,0);
    }
    inline ll LBS(int p,int l,int r,int pos,ll &val,ll need,int &use)
    {
        if(r<=pos)
        {
            if(val+tr[p]<need||l==r)//这里把两种情况并在一起写了
            {
                val+=tr[p];use+=cnt[p];push_tag(p,1);
                return val+tr[p]<need?0:l;
            }
        }
        int mid=(l+r)>>1;push_down(p,1);
        if(pos>mid)
        {
            ll ret=LBS(p<<1|1,mid+1,r,pos,val,need,use);
            push_up(p,1);if(ret) return ret;
        }
        ll ret=LBS(p<<1,l,mid,pos,val,need,use);
        push_up(p,1);return ret;
    }
}using namespace SGT;
multiset<PLI>fish;
int solve(ll st,ll ed)
{
    ll siz=st;int ret=0;
    if(siz>=ed) return ret;//特判
    if(fish.lwb({siz,0})==fish.begin()) return -1;//特判
    while(1)
    {
        if(siz>=ed) return ret;
        ll nxt=min(ed,fish.lwb({siz,0})->fi+1);// x_i，目标鱼的大小
        int pnow=prev(fish.lwb({siz,0}))->se;// 现在能吃到的最大的鱼
        if(!LBS(1,1,m,pnow,siz,nxt,ret)) return -1;//在线段树二分的同时处理大小和数量
    }
    return -1;
}
void recover()//撤销修改
{
    for(pair<ll*,ll>i:mp1) *i.fi=i.se==-1?0:i.se;
    mp1.clear();
}
unordered_map<ll,int>mp;int idx;//辅助离散化
int main()
{
    scanf("%d",&n);
    for(int i=1;i<=n;i++)
    {
        scanf("%lld",&a[i]);
        tmp[++m]={a[i],0};
        if(!mp[a[i]]) mp[a[i]]=++idx;
    }
    sort(a+1,a+n+1);scanf("%d",&q);
    for(int i=1;i<=q;i++)
    {
        scanf("%d%lld",&Q[i].ope,&Q[i].x);
        if(Q[i].ope==1) scanf("%lld",&Q[i].y);
        if(Q[i].ope==2)
        {
            tmp[++m]={Q[i].x,0};
            if(!mp[Q[i].x]) mp[Q[i].x]=++idx;
        }
    }
    sort(tmp+1,tmp+m+1);
    for(int i=1;i<=m;i++) tmp[i].se=i;
    basic_string<int>stk[idx+1];//用来保证“3 操作中被删除的鱼一定已在集合中”
    for(int i=1;i<=n;i++)
    {
        int pos=upb(tmp+1,tmp+m+1,make_pair(a[i],0))-tmp;
        re[pos]=a[i];a[i]=pos;tmp[pos].se=0;bk[pos]=1;
        fish.insert({re[a[i]],a[i]});
        stk[mp[re[a[i]]]]+=a[i];
    }
    for(int i=1;i<=q;i++)
    {
        if(Q[i].ope==2)
        {
            int pos=upb(tmp+1,tmp+m+1,make_pair(Q[i].x,0))-tmp;
            re[pos]=Q[i].x;Q[i].x=pos;tmp[pos].se=0;
            stk[mp[re[Q[i].x]]]+=Q[i].x;
        }
        if(Q[i].ope==3)
        {
            int tt=stk[mp[Q[i].x]].back();
            stk[mp[Q[i].x]].pop_back();Q[i].x=tt;
        }
    }
    build(1,1,m);fish.insert({inf,0});
    for(int i=1;i<=q;i++)
    {
        if(Q[i].ope==1) printf("%d\n",solve(Q[i].x,Q[i].y)),recover();
        else if(Q[i].ope==2) update(1,1,m,Q[i].x,re[Q[i].x]),fish.insert({re[Q[i].x],Q[i].x});
        else update(1,1,m,Q[i].x,0),fish.erase(fish.find({re[Q[i].x],Q[i].x}));
    }
}
```
