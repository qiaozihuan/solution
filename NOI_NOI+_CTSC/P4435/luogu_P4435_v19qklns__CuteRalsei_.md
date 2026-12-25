省流：前缀 $\gcd$ 只有 $O(\log V)$ 个取值。

暴力是显然的，直接分治。可以做到 $O(qn\log n)$。

考虑线段树维护分治过程。在 pushup 函数里面合并。

现在问题是维护前后缀 $\gcd$。

注意到前后缀 $\gcd$ 只有 $O(\log V)$ 个取值。因此维护连续段即可。

另外显然的是，以前缀为例，当前节点的在右区间的部分的子的连续段分界点的子集。这很好理解。

于是直接做即可。

这里统计贡献我直接暴力找到两边的集合做。实际上可以双指针。

乍一看复杂度 $O(n\log n\log^3 V)$ 根本不能过。不过其实这里常数小可以过。



双指针做到 $O(n\log n\log V)$。因为求多个 $\gcd$ 可以势能分析到 $O(n\log n\log V)$。参考[讨论](https://www.luogu.com.cn/discuss/559049)。但是我不知道我的版本是否可以分析。因为出现了以下代码：

```cpp
for(auto [L1,R1,x]:lc){
    for(auto [L2,R2,y]:rc){
        if(Gcd(x,y)==1){//左端点限制在[L1,R1]，右端点限制在[L2,r]
            z.cnt+=(R1-L1+1)*(r-L2+1);
            break;
        }
    }
}
```

代码：
:::info[非双指针版本]
```cpp
#include<bits/stdc++.h>
using namespace std;
const int maxn=1e5+10;
#define int long long
int Gcd(int x,int y){return y?Gcd(y,x%y):x;}
int a[maxn];
struct node{
    bool ign=0;//ignore
    int l,r,gcd,cnt;
    map<int,int> f,g;
    node(bool x=0){ign=x;}
    friend node operator*(node x,node y){
        if(x.ign)return y;
        if(y.ign)return x;
        node z;
        int mid=x.r,l=x.l,r=y.r,gls=x.gcd,grs=y.gcd;
        z.l=l,z.r=r;
        z.gcd=Gcd(x.gcd,y.gcd);
        set<pair<int,int>> fr;
        set<pair<int,int>,greater<pair<int,int>>> gl;
        for(auto [pr,pos]:x.f)z.f[pr]=pos;//copy
        for(auto [pr,pos]:y.f){
            z.f[Gcd(gls,pr)]=max(z.f[Gcd(gls,pr)],pos);
            fr.insert({pos,pr});
        }
        for(auto [su,pos]:y.g)z.g[su]=pos;//copy
        for(auto [su,pos]:x.g){
            gl.insert({pos,su});
            if(z.g.find(Gcd(su,grs))!=z.g.end())z.g[Gcd(su,grs)]=min(z.g[Gcd(su,grs)],pos);
            else z.g[Gcd(su,grs)]=pos;
        }
        //上面f,g就计算完了。下面计算 cnt
        z.cnt=x.cnt+y.cnt;
        vector<array<int,3>> lc,rc;
        int last=mid+1,prst=mid;
        for(auto [pos,pr]:fr){
            rc.push_back({last,pos,pr});
            last=pos+1;
        }
        if(last!=r)rc.push_back({last,r,y.gcd});
        for(auto [pos,su]:gl){
            lc.push_back({pos,prst,su});
            prst=pos-1;
        }
        if(prst!=l-1)lc.push_back({l,prst,x.gcd});
        for(auto [L1,R1,x]:lc){
            for(auto [L2,R2,y]:rc){
                if(Gcd(x,y)==1){//左端点限制在[L1,R1]，右端点限制在[L2,r]
                    z.cnt+=(R1-L1+1)*(r-L2+1);
                    break;
                }
            }
        }
        return z;
    }
}t[maxn*4];
#define ls id<<1
#define rs id<<1|1
void leaf(int id,int val){//t[id].l==t[id].r
    t[id].f.clear();
    t[id].g.clear();
    t[id].f[val]=t[id].l;
    t[id].g[val]=t[id].l;
    t[id].gcd=val;
    t[id].cnt=(val==1);
}
void up(int id){
    t[id]=t[ls]*t[rs];
}
void build(int id,int l,int r){
    t[id].l=l,t[id].r=r;
    if(l==r)return leaf(id,a[l]);
    int mid=(l+r)>>1;
    build(ls,l,mid);build(rs,mid+1,r);
    up(id);
}
void update(int id,int p,int v){
    if(t[id].l>p||p>t[id].r)return;
    if(t[id].l==t[id].r)return leaf(id,v);
    update(ls,p,v);update(rs,p,v);
    up(id);
}
node query(int id,int l,int r){
    if(t[id].l>r||l>t[id].r)return node(1);
    if(l<=t[id].l&&t[id].r<=r)return t[id];
    return query(ls,l,r)*query(rs,l,r);
}
int count(int len){return (len+1)*len/2;}
#define endl '\n'
signed main(){
    ios::sync_with_stdio(0);cin.tie(0);
    freopen("resonance.in","r",stdin);
    freopen("resonance.out","w",stdout);
    int n,q;
    cin>>n>>q;
    for(int i=1;i<=n;i++)cin>>a[i];
    build(1,1,n);
    while(q--){
        int opt,x,y;
        cin>>opt>>x>>y;
        if(opt==1)update(1,x,y);
        else cout<<count(y-x+1)-query(1,x,y).cnt<<endl;
    }
    return 0;
}
```
:::

:::info[双指针版本]
```cpp
#include<bits/stdc++.h>
using namespace std;
const int maxn=1e5+10;
#define int long long
int Gcd(int x,int y){return y?Gcd(y,x%y):x;}
int a[maxn];
struct node{
    bool ign=0;//ignore
    int l,r,gcd,cnt;
    map<int,int> f,g;
    node(bool x=0){ign=x;}
    friend node operator*(node x,node y){
        if(x.ign)return y;
        if(y.ign)return x;
        node z;
        int mid=x.r,l=x.l,r=y.r,gls=x.gcd,grs=y.gcd;
        z.l=l,z.r=r;
        z.gcd=Gcd(x.gcd,y.gcd);
        set<pair<int,int>> fr;
        set<pair<int,int>,greater<pair<int,int>>> gl;
        for(auto [pr,pos]:x.f)z.f[pr]=pos;//copy
        for(auto [pr,pos]:y.f){
            z.f[Gcd(gls,pr)]=max(z.f[Gcd(gls,pr)],pos);
            fr.insert({pos,pr});
        }
        for(auto [su,pos]:y.g)z.g[su]=pos;//copy
        for(auto [su,pos]:x.g){
            gl.insert({pos,su});
            if(z.g.find(Gcd(su,grs))!=z.g.end())z.g[Gcd(su,grs)]=min(z.g[Gcd(su,grs)],pos);
            else z.g[Gcd(su,grs)]=pos;
        }
        //上面f,g就计算完了。下面计算 cnt
        z.cnt=x.cnt+y.cnt;
        vector<array<int,3>> lc,rc;
        int last=mid+1,prst=mid;
        for(auto [pos,pr]:fr){
            rc.push_back({last,pos,pr});
            last=pos+1;
        }
        if(last!=r)rc.push_back({last,r,y.gcd});
        for(auto [pos,su]:gl){
            lc.push_back({pos,prst,su});
            prst=pos-1;
        }
        if(prst!=l-1)lc.push_back({l,prst,x.gcd});
        int cur=0;
        reverse(lc.begin(),lc.end());
        for(auto [L1,R1,x]:lc){
            for(int i=cur;i<rc.size();i++){
                cur=i;
                auto [L2,R2,y]=rc[i];
                if(Gcd(x,y)==1){//左端点限制在[L1,R1]，右端点限制在[L2,r]
                    z.cnt+=(R1-L1+1)*(r-L2+1);
                    break;
                }
            }
        }
        return z;
    }
}t[maxn*4];
#define ls id<<1
#define rs id<<1|1
void leaf(int id,int val){//t[id].l==t[id].r
    t[id].f.clear();
    t[id].g.clear();
    t[id].f[val]=t[id].l;
    t[id].g[val]=t[id].l;
    t[id].gcd=val;
    t[id].cnt=(val==1);
}
void up(int id){
    t[id]=t[ls]*t[rs];
}
void build(int id,int l,int r){
    t[id].l=l,t[id].r=r;
    if(l==r)return leaf(id,a[l]);
    int mid=(l+r)>>1;
    build(ls,l,mid);build(rs,mid+1,r);
    up(id);
}
void update(int id,int p,int v){
    if(t[id].l>p||p>t[id].r)return;
    if(t[id].l==t[id].r)return leaf(id,v);
    update(ls,p,v);update(rs,p,v);
    up(id);
}
node query(int id,int l,int r){
    if(t[id].l>r||l>t[id].r)return node(1);
    if(l<=t[id].l&&t[id].r<=r)return t[id];
    return query(ls,l,r)*query(rs,l,r);
}
int count(int len){return (len+1)*len/2;}
#define endl '\n'
signed main(){
    ios::sync_with_stdio(0);cin.tie(0);
    freopen("resonance.in","r",stdin);
    freopen("resonance.out","w",stdout);
    int n,q;
    cin>>n>>q;
    for(int i=1;i<=n;i++)cin>>a[i];
    build(1,1,n);
    while(q--){
        int opt,x,y;
        cin>>opt>>x>>y;
        if(opt==1)update(1,x,y);
        else cout<<count(y-x+1)-query(1,x,y).cnt<<endl;
    }
    return 0;
}
```
:::
