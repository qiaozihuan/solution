考虑将每个半平面的“批量阅读”集合求出，将问题转化为：选出若干个集合，使得它们的并为全集。这是经典的 NP 问题，而随机化的效果也不尽人意。

但是，这是在二维平面上，题目具有了更优良的性质。例如二维平面最大团[P6900](https://www.luogu.com.cn/problem/P6900)，利用网络流可以做到 $O(n^{4.5})$。同时，随机化也根本卡不掉。

类似的，在本题也可以使用随机化。

```cpp
#include<bits/stdc++.h>
using namespace std;
using ll=long long;
using i128=__int128_t;
const int N=1e2+3,INF=0x3f3f3f3f;
const i128 I=1;
template<class T1,class T2>void ckmn(T1 &x,T2 y){if(x>y)x=y;}
struct Sub{
    ll a,b,c;
    bool ck(int x,int y){
        return a*x+b*y<=c;
    }
}a[N];
int n,m,ans=INF;
i128 s[N];
i128 all;
int id[N],cst[N];
mt19937_64 rg(random_device{}());
double rd(){return 1.0*rg()/-1llu;}
int calc(){
    int res=0;i128 now=0;
    for(int i=1;i<=n;++i){
        int x=id[i];
        if((s[x]&now)==s[x])continue;
        res+=cst[x];
        now|=s[x];
        if(now==all)break;
    }
    ckmn(ans,res);
    return res;
}
void SA(){
    const double S=3e3,T=1e-3,LOW=0.9999;
    shuffle(id+1,id+1+n,rg);
    int res=calc();
    for(double i=S;i>=T;i*=LOW){
        int x=rg()%n+1,y=rg()%n+1;
        while(x==y)x=rg()%n+1,y=rg()%n+1;
        int old=res;
        swap(id[x],id[y]);
        res=calc();
        if(res>old&&exp((old-res)/i)<rd())
            swap(id[x],id[y]),res=old;
    }
}
int main(){
    int u,v,w,x,y,z;
    ios::sync_with_stdio(0);
    cin.tie(0);cout.tie(0);
    cin>>n>>m;
    for(int i=1;i<=n;++i)
        cin>>a[i].a>>a[i].b>>a[i].c>>cst[i];
    for(int i=0;i<m;++i){
        cin>>x>>y;
        for(int j=1;j<=n;++j)
            if(a[j].ck(x,y))
                s[j]|=I<<i;
    }
    all=(I<<m)-1;
    i128 now=0;
    for(int i=1;i<=n;++i)
        now|=s[i];
    if(now!=all){puts("-1");return 0;}
    if(n==1){printf("%d\n",cst[1]);return 0;}
    iota(id+1,id+1+n,1);
    SA();SA();SA();
    printf("%d\n",ans);
    return 0;
}
```
