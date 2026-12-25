难度虚高，而且感觉有原。（[老套的 trick](https://www.luogu.com.cn/problem/P5610)）

首先对于不同质数本题约束相互独立，考虑分开处理。对每个质数，维护它的倍数集合，总大小是 $\mathcal O(n \omega(V))$ 的。然后单次修改就涉及到 $\mathcal O(\omega(V))$ 次添加、删除操作。

我们考虑一个质数 $p$，它有两个倍数 $A_i,A_j$。那显然 $\forall [i,j] \subseteq [X,X+k-1]$ 的区间都不合法了。

> 称如上关系为“点对 $(i,j)$ 支配区间 $[X,X+k-1]$”。

由于 $j-i$ 越小不合法区间数量越多，所以我们只需考虑相邻两个倍数构成的支配点对即可。

维护 $i$ 左侧最近不互质位置 $L_i$，如果 $i-L_i<k$ 则 $[\max(1,i-k+1),L_i]$ 的起始位置不合法，打上一层 tag。

具体维护方法，我们可以 $\mathcal O(\omega(V))$ 枚举 $p \mid A_i$ 并找到对应倍数集合的前驱，取 max 即可。

最后我们要求有多少位置的 tag 是正数，这显然可以用线段树维护。复杂度 $\mathcal O((n+m)\omega(V)\log n)$。

:::success[未卡常代码，3.70s]
```cpp
#include<bits/stdc++.h>
#define ls x<<1
#define rs x<<1|1
using namespace std;

const int V=100005;
int n,k,m;
vector<int>v,l,mn(V);
set<int>pos[V];
void init(){
    for(int i=2;i<V;i++)if(mn[i]==0)
        for(int j=i;j<V;j+=i)if(mn[j]==0)mn[j]=i;
}

vector<int>gets(int x){
    vector<int>fac;
    while(x>1){
        int p=mn[x];
        fac.push_back(p);
        while(x%p==0)x/=p;
    }
    return fac;
}

struct node{int cnt,len;}t[400005];

void upd(int x,int l,int r,int L,int R,int v){
    if(L<=l&&r<=R)t[x].cnt+=v;else{
    	int mid=l+r>>1;
    	if(L<=mid)upd(ls,l,mid,L,R,v);
    	if(R>mid)upd(rs,mid+1,r,L,R,v);
	}
    if(t[x].cnt>0)t[x].len=r-l+1;
    else if(l==r)t[x].len=0;
    else t[x].len=t[ls].len+t[rs].len;
}

void modify(int i,int typ){
    if(l[i]==0)return;
    int L=max(1,i-k+1),r=min(l[i],n-k+1);
    if(L<=r)upd(1,1,n-k+1,L,r,typ);
}

int calc(int i){
    int res=0;
    for(int p:gets(v[i])){
        auto it=pos[p].find(i);
        if(it!=pos[p].begin())res=max(res,*(--it));
    }
    return res;
}

inline void solve(){
    v.assign(n+1,0);
    l.assign(n+1,0);
    for(int i=0;i<V;i++)pos[i].clear();
    for(int i=1;i<400005;i++)t[i]={0,0};
    long long tot=0;
    for(int i=1;i<=n;i++){
        cin>>v[i];
        tot+=v[i];
        for(int p:gets(v[i]))pos[p].insert(i);
    }
    for(int i=1;i<=n;i++){
        l[i]=calc(i);
        modify(i,1);
    }
    cout<<t[1].len<<'\n';
    for(int i=1,a,b;i<=m;i++){
        cin>>a>>b;
        set<int>s;s.insert(a);
        for(int p:gets(v[a])){
            auto it=pos[p].upper_bound(a);
            if(it!=pos[p].end())s.insert(*it);
        }
        for(int p:gets(b)){
            auto it=pos[p].upper_bound(a);
            if(it!=pos[p].end())s.insert(*it);
        }
        for(int idx:s)modify(idx,-1);
        tot+=b-v[a];
        for(int p:gets(v[a]))pos[p].erase(a);v[a]=b;
        for(int p:gets(v[a]))pos[p].insert(a);
        for(int idx:s){
            l[idx]=calc(idx);
            modify(idx,1);
        }
        cout<<t[1].len<<'\n';
    }
    cout<<tot<<'\n';
}

int main(){
    cin.tie(0)->sync_with_stdio(false);init();
    while(cin>>n>>k>>m&&n)solve();
}
```
:::

:::success[优化代码，2.40s]
```cpp
#include<bits/stdc++.h>
#define il inline
#define pb push_back
#define ls x<<1
#define rs x<<1|1
using namespace std;

const int V=100005;
int n,k,m,LIM;
int v[V],l[V];
vector<int>f[V],pos[V];
struct node{int cnt,len;}t[400005];

il void upd(int x,int l,int r,int L,int R,int val){
    if(L<=l&&r<=R)t[x].cnt+=val;else{
        int mid=(l+r)>>1;
        if(L<=mid)upd(ls,l,mid,L,R,val);
        if(R>mid)upd(rs,mid+1,r,L,R,val);
    }
    if(t[x].cnt)t[x].len=r-l+1;
    else t[x].len=l==r?0:t[ls].len+t[rs].len;
}

il void modify(int i,int typ){
    if(!l[i])return;
    int L=max(1,i-k+1),R=min(l[i],LIM);
    if(L<=R) upd(1,1,LIM,L,R,typ);
}

il int calc(int i){
    int res=0;
    for(int p:f[v[i]]){
        auto it=lower_bound(pos[p].begin(),pos[p].end(),i);
        if(it!=pos[p].begin())res=max(res,*(it-1)); 
    }
    return res;
}

il void solve(){
    LIM=n-k+1;
    for(int i=0;i<V;i++)pos[i].clear();
    if(LIM>0)memset(t,0,sizeof(node)*((LIM<<2)+5));
    long long tot=0;
    for(int i=1;i<=n;i++){
        cin>>v[i];tot+=v[i];
        for(int p:f[v[i]])pos[p].pb(i);
    }
    for(int i=1;i<=n;i++){l[i]=calc(i);modify(i,1);}
    cout<<(LIM>0?t[1].len:0)<<'\n';
    static int S[30];
    for(int i=1,a,b;i<=m;i++){
        cin>>a>>b;
        int scnt=0;
        S[scnt++]=a;
        for(int p:f[v[a]]){
            auto it=upper_bound(pos[p].begin(),pos[p].end(),a);
            if(it!=pos[p].end())S[scnt++]=*it;
            pos[p].erase(it-1);
        }
        for(int p:f[b]){
            auto it=upper_bound(pos[p].begin(),pos[p].end(),a);
            if(it!=pos[p].end())S[scnt++]=*it;
            pos[p].insert(it,a);
        }
        sort(S,S+scnt);
        scnt=unique(S,S+scnt)-S;
        tot+=b-v[a];v[a]=b;
        for(int j=0;j<scnt;j++){
            int idx=S[j];
            modify(idx,-1);
            l[idx]=calc(idx);
            modify(idx,1);
        }
        cout<<(LIM>0?t[1].len:0)<<'\n';
    }
    cout<<tot<<'\n';
}

int main(){
    cin.tie(0)->sync_with_stdio(false);
    for(int i=2;i<V;i++)if(f[i].empty())
        for(int j=i;j<V;j+=i)f[j].pb(i);
    while(cin>>n>>k>>m&&n)solve();
}
```
:::

注意到第二篇代码 `std::vector::insert` 的复杂度并不正确，但是就是跑得比 `std::set` 快，怎么会是呢。
