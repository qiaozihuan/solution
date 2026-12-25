前言：在一个单 $\log$ 都需要卡常的题目中，你该如何用双 $\log$ 通过？

首先博弈题需要推导必胜性质，我们发现如果一个区间是博胜利，那么对于任意弈选的数字，博都要能通过其后面可以选择的数字异或起来把弈选的数字给抵消掉。形式化的说，博能够获胜当且仅当 **对于区间中每个弈可以选择的数字，都要能被它开始的后缀中博可以选择的数字通过异或得到。** 这启发着我们需要使用线性基判断，直接做就是 $O(n^2\log V)$ 的复杂度，可以拿到 30 分。

稍微观察一下可以发现，对于弈可以选择的数字，让博不能够表示出这个数字的右端点是从他开始的一段区间。如果我们能求出最小的 $R_x$ 表示 $a_i$ 能被 $[i,R_x]$ 中博可以选择的数字抵消，那么对于一个右端点 $r$，弈必胜的区间左端点是一段前缀，具体的说 $l\le \max\{R_x|x\le r <R_x\}$ 的 $[l,r]$，弈都能获胜。这样的原因也很简单，$x$ 不能被 $[x,r]$ 中博可以选择的数字表示。

所以对于合法区间的维护是很容易的，你可以在扫描 $r$ 的过程中用一个可删堆动态维护 $\max\{R_x|x\le r <R_x \}$，然后用线段树维护答案。

现在唯一的问题是如何求出 $R_x$，也就是最小的 $R_x$ 使得$a_i$ 能被 $[i,R_x]$ 中博可以选择的数字抵消。我们可以二分这个 $R_x$，然后在后缀线性基中查询是否能够被表示。这样虽然时间复杂度是 $O(n\log n\log V+q\log n)$ 的，但是常数很小跑不满，最后也没怎么卡常就过了。

展示最劣解：


```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
int n,q;
namespace rd
{
    using ul=unsigned long long;
    using ui=unsigned int;
    ui Ans,ans;
    ul Sd,Cnt;
    ul Rd(){Sd^=Sd<<19,Sd^=Sd>>12,Sd^=Sd<<29;return Sd^=++Cnt;}
    inline void GetA(ll &a){a=Rd()%((1ull<<60)-2)+1;}
    inline void GetLR(int &l,int &r){
        l=Rd()%n+1,r=Rd()%n+1;
        if(l>r)swap(l,r);
    }
}
const int N=5e5+10;
ll a[N];
char b[N];
struct node
{
    ll c[60];
    int t[60];
    inline void insert(ll x,int id)
    {
        for(register int i=59;i>=0;i--)
        {
            if(x>>i&1^1) continue;
            if(!c[i])
            {
                c[i]=x,t[i]=id;
                return ;
            }
            else if(t[i]>id) swap(c[i],x),swap(t[i],id);
            x^=c[i];
        }
    }
    inline bool check(ll x,int r)
    {
        for(register int i=59;i>=0;i--)
        {
            if(x>>i&1^1) continue;
            if(!c[i]||t[i]>r) return 0;
            x^=c[i];
        }
        return 1;
    }
    inline void clear(){memset(c,0,sizeof(c));}
}T;
ll ans[3*N];
vector<pair<int,int> > ask[N];
vector<int> del[N];
struct PQ
{
    priority_queue<int> p,q;
    inline void push(int x){p.push(x);}
    inline void pop(int x){q.push(x);}
    inline int top()
    {
        while(p.size()&&q.size()&&p.top()==q.top()) p.pop(),q.pop();
        return p.top();
    }
    inline bool empty()
    {
        while(p.size()&&q.size()&&p.top()==q.top()) p.pop(),q.pop();
        return p.empty();
    }
}p;
struct Segment
{
    ll t[N<<2],tag[N<<2];
    inline void pushdown(int x,int l,int r)
    {
        if(!tag[x]) return ;
        int mid=(l+r)>>1;
        tag[x<<1]+=tag[x],tag[x<<1|1]+=tag[x];
        t[x<<1]+=tag[x]*(mid-l+1),t[x<<1|1]+=tag[x]*(r-mid);
        tag[x]=0;
    }
    void upd(int x,int l,int r,int L,int R,int v)
    {
        if(L<=l&&r<=R) t[x]+=1ll*v*(r-l+1),tag[x]+=v;
        else
        {
            pushdown(x,l,r);
            int mid=(l+r)>>1;
            if(L<=mid) upd(x<<1,l,mid,L,R,v);
            if(mid+1<=R) upd(x<<1|1,mid+1,r,L,R,v);
            t[x]=t[x<<1]+t[x<<1|1];
        }
    }
    ll query(int x,int l,int r,int L,int R)
    {
        if(L<=l&&r<=R) return t[x];
        else
        {
            pushdown(x,l,r);
            int mid=(l+r)>>1;
            ll k=0;
            if(L<=mid) k+=query(x<<1,l,mid,L,R);
            if(mid+1<=R) k+=query(x<<1|1,mid+1,r,L,R);
            return k;
        }
    }
}S;
signed main()
{
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
    cin>>n>>q>>rd::Sd;
    for(register int i=1;i<=n;i++) cin>>b[i];
    for(register int i=1;i<=n;i++)   
    {
        if(rd::Sd) rd::GetA(a[i]);
        else cin>>a[i];
    }
    for(register int i=1;i<=q;i++)
    {
        int l,r;
        if(rd::Sd) rd::GetLR(l,r);
        else 
        {
            cin>>l>>r;
            if(l>r) swap(l,r);
        }
        ask[r].push_back(make_pair(l,i));
    }
    for(register int i=n;i;i--)
    {
        if(b[i]=='1') 
        {
            int l=i+1,r=n,ans=n+1;
            while(l<=r)
            {
                int mid=(l+r)>>1;
                if(T.check(a[i],mid)) ans=mid,r=mid-1;
                else l=mid+1;
            }
            del[ans].push_back(i);
        }
        else T.insert(a[i],i); 
    }
    for(register int i=1;i<=n;i++)
    {
        if(b[i]=='1') p.push(i);
        for(register int j:del[i]) p.pop(j);
        if(!p.empty()) S.upd(1,1,n,1,p.top(),1);
        for(pair<int,int> j:ask[i]) ans[j.second]=S.query(1,1,n,j.first,i);
    }
    if(rd::Sd)
    {
        unsigned sum=0;
        for(register int i=1;i<=q;i++) sum^=1ll*i*ans[i];
        cout<<sum;
    }
    else 
        for(register int i=1;i<=q;i++) cout<<ans[i]<<'\n';
	return 0;
}

```
