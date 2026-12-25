## 题目大意

给你一个数列 $a_n$，值域为 $[1,k]$。数值的权由排列 $p_k$ 表示，初始时 $p_i=i$。有 $q$ 次修改，每次交换 $p_x$ 和 $p_{x+1}$，你需要在每次修改后求出对 $a_n$ 按照数值的权进行冒泡排序的总次数。

## 题目分析

冒泡排序的总次数等于逆序对个数。则题目求的是带权重的逆序对个数。初始时答案就为原序列的逆序对个数。

设 $c_i$ 表示为值 $i$ 出现的次数。

交换两个权重相邻的值 $a,b$ 的权重，只需要考虑它们俩之间的逆序对变化量 $\Delta$。显然为 $a,b$ 的顺序对数减去逆序对数。当然，求出了其中一个另一个也就求出来了，因为顺序对数与逆序对数之和等于 $c_ac_b$。

很容易想到两种暴力，一种是直接双指针 $O(q(c_a+c_b))$ 求出。一种是把查询挂在 $a$ 或者 $b$ 上，然后离线对每个数求出与其它数的逆序对的数量，$O(n^2)$ 求出。考虑根号分治，设阈值为 $B$，对 $c_a,c_b\le B$ 的做第一种暴力，反之做第二种暴力。复杂度 $O(qB+\frac{n^2}{B})$，根据基本不懂式，$B$ 取 $\sqrt{\frac{n^2}{q}}$ 时有理论最快复杂度 $O(n\sqrt{q})$。

实测发现 $B=90$ 时跑得飞快！

```cpp
#include<bits/stdc++.h>
#define ll long long
#define rep(x,y,z) for(int x=(y);x<=(z);x++)
#define repn(x) rep(x,1,n)
#define repm(x) rep(x,1,m)
#define pb push_back
#define E(x) for(auto y:p[x])
#define pc putchar
int read(){int s=0,w=1;char c=getchar();while(c<48||c>57){if(c=='-')w=-1;c=getchar();}while(c>=48&&c<=57)s=(s<<1)+(s<<3)+c-48,c=getchar();return s*w;}
void pf(ll x){if(x<0)pc('-'),x=-x;if(x>9)pf(x/10);pc(x%10+48);}
const int N=1e5+5,M=1e6+5;
using namespace std;
vector<int>p[N];
int n=read(),k=read(),m=read(),siz=90,a[N],P[N],sz[N],t[N];
ll ans,del[M],as[N];
int get(int a,int b){
    int l=0,ans=0;
    if(!sz[a])return 0;
    E(b){
        while(l<sz[a]&&p[a][l]<y)l++;
        ans+=l;
    }
    return ans;
}
void add(int x){
    while(x<=k)t[x]++,x+=x&-x;
}
int qry(int x){
    int ans=0;
    while(x)ans+=t[x],x-=x&-x;
    return ans;
}
struct node{
    bool ty;
    int id,b;
};
vector<node>q[N];
int main(){
    repn(i)a[i]=read(),p[a[i]].pb(i);
    rep(i,1,k)P[i]=i,sz[i]=p[i].size();
    repn(i)ans+=qry(k)-qry(a[i]),add(a[i]);
    repm(i){
        int ps=read(),&x=P[ps],&y=P[ps+1];
        if(sz[x]<=siz&&sz[y]<=siz)del[i]=get(x,y)*2-sz[x]*sz[y];
        else if(sz[x]>sz[y])q[x].pb({0,i,y});
        else q[y].pb({1,i,x});
        swap(x,y);
    }
    rep(i,1,k)if(!q[i].empty()){
        int nw=0;
        rep(j,1,k)as[j]=0;
        repn(j)if(a[j]==i)nw++;
        else as[a[j]]+=nw;
        for(auto y:q[i]){
            del[y.id]=1LL*sz[y.b]*sz[i]-as[y.b]*2;
            if(!y.ty)del[y.id]*=-1;
        }
    }
    repm(i)ans+=del[i],pf(ans),pc('\n');
    return 0;
}
```
