当前最优解，没有刻意卡常，不需要使用线段树，只需要并查集和 ODT。

首先我们可以在 $\Theta(n\log n+n\alpha(n))$ 的时间复杂度内求出 $a$ 数组的值。具体地，对操作按 $x$ 从大到小排序，用 P2391 白雪皑皑的序列并查集套路去做。

假设 $a=\operatorname{sol}(1,n),b=\operatorname{sol}(l,r)$，容易观察到 $\forall i,b_i\leq a_i$，原因显然。而一次操作也不会让 $b$ 中的元素值下降。

故对于一个左端点 $l$，合法的右端点 $r$ 一定构成一段后缀。令 $g_i$ 表示以 $i$ 为左端点时，这个后缀的开头。显然 $g_i$ 也是单调不降的。

显然求出 $g$ 就能求出 $f$，考虑怎么求 $g$。

考虑枚举一个值 $v$，把 $a_i=v$ 的值全部取出来，然后把 $x_i=v$ 的操作也全部取出来（如果这个操作没有包含任何 $a_i=v$ 的下标 $i$ 就不管）。这样合法的区间必须经过一个取出来的 $x_i=v$ 的操作。

至于怎么求答案，可以考虑 ODT 上维护颜色段，颜色段存的颜色为操作编号。求答案做个前缀 $\min$ 即可。

具体实现可以参考代码：

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
#define fr first
#define sc second
#define pii pair<int,int>
#define fo(i,l,r) for(int i=l;i<=r;i++)
#define ro(i,r,l) for(int i=r;i>=l;i--)
const int N=1e6+5;
int n,m,a[N],f[N];
struct Opt{
    int l,r,x;
    bool operator<(Opt _)const{
        return x>_.x;
    }
}op[N];
vector<Opt>e;
vector<int>ve[N];
struct Seg{
    int l,r,x;
    bool operator<(Seg _)const{
        return r<_.l;
    }
};
set<Seg>st[N];
namespace DSU{
    int fa[N];
    int find(int x){
        if (fa[x]==x)
            return x;
        return fa[x]=find(fa[x]);
    }
    void merge(int x,int y){
        x=find(x),y=find(y);
        if (x==y)
            return;
        fa[x]=y;
    }
}
using namespace DSU;
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
    cin>>n>>m;
    fo(i,1,m){
        int l,r,x;
        cin>>l>>r>>x;
        op[i]={l,r,x};
        e.push_back({l,r,x});
    }
    sort(e.begin(),e.end());
    fo(i,1,n+1)
        fa[i]=i;
    for (auto i:e){
        int l=i.l,r=i.r,x=i.x;
        l=find(l);
        while (l<=r){
            a[l]=x;
            merge(l,l+1);
            l=find(l+1);
        }
    }
    fo(i,1,n)
        ve[a[i]].push_back(i);
    fo(i,1,m)
        if (ve[i].size())
            st[i].insert({0,(int)ve[i].size()-1,m+1});
    e.clear();
    ro(i,m,1){
        int l=op[i].l,r=op[i].r,x=op[i].x;
        int L=lower_bound(ve[x].begin(),ve[x].end(),l)-ve[x].begin();
        int R=upper_bound(ve[x].begin(),ve[x].end(),r)-ve[x].begin()-1;
        if (L>R||!ve[x].size())
            continue;
        auto it=st[x].find({L,L,0});
        if (it!=st[x].end()){
            int _l=it->l,_r=it->r,_x=it->x;
            st[x].erase(it);
            if (_l<L)
                st[x].insert({_l,L-1,_x});
            st[x].insert({L,_r,_x});
        }
        it=st[x].find({R,R,0});
        if (it!=st[x].end()){
            int _l=it->l,_r=it->r,_x=it->x;
            st[x].erase(it);
            if (R<_r)
                st[x].insert({R+1,_r,_x});
            st[x].insert({_l,R,_x});
        }
        it=st[x].find({L,L,0});
        while (it!=st[x].end()&&it->l<=R){
            f[i+1]=max(f[i+1],it->x);
            it=st[x].erase(it);
        }
        st[x].insert({L,R,i});
    }
    fo(i,1,m){
        f[i]=max(f[i],i);
        for (auto j:st[i])
            f[1]=max(f[1],j.x);
    }
    fo(i,1,m)
        f[i]=max(f[i],f[i-1]);
    int rs1=0,rs2=0,rs3=0;
    fo(i,1,m){
        f[i]=m+1-f[i];
        rs1+=f[i];
        rs2^=f[i]*i;
        rs3+=f[i]*i;
    }
    cout<<rs1%(1ll<<32)<<' '<<rs2%(1ll<<32)<<' '<<rs3%(1ll<<32)<<'\n';
    return 0;
}
```
