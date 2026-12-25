由于值域很小，使用 bitset 维护信息。

离线查询矩形信息并，考虑对 $x$ 猫树分治对 $y$ 用线段树。

信息合并复杂度 $O(\frac{n}{w})$，线段树更新整列复杂度 $O(\frac{n^2}{w})$，每列被更新 $O(\log n)$ 次，单次查询合并 $O(\log n)$ 次，总复杂度 $O(\frac{(n^2+q)n\log n}{w})$，空间复杂度 $O(\frac{(n+q)n}{w})$。

进行适当剪枝，线段树区间极小时暴力更新，即可取得当前最优解。

:::success[点击查看参考代码]
```cpp
#include<bits/stdc++.h>
#define TIME chrono::duration_cast<chrono::milliseconds>(chrono::high_resolution_clock::now().time_since_epoch()).count()
#define rep(i,l,r) for(int qwp=(r),i=(l);i<=qwp;i++)
#define per(i,r,l) for(int qwp=(l),i=(r);i>=qwp;i--)
#define pb push_back
using namespace std;
namespace ax_by_c{
constexpr int N=2005;
constexpr int Q=5e5+5;
constexpr int B=8;
inline int frint(){int n=0;char c=getchar();while(c<'0'||'9'<c)c=getchar();while('0'<=c&&c<='9')n=n*10+c-48,c=getchar();return n;}
inline void wrint(int x){if(x>9)wrint(x/10);putchar(x%10+48);}
int n,a[N][N];
int q;bitset<N>res[Q];
struct DS1{
    bitset<N>tr[N*4];
    inline void pu(int u){tr[u]=tr[u<<1]|tr[u<<1|1];}
    void clr(int u,int l,int r){tr[u]=0;if(l==r)return ;int mid=l+((r-l)>>1);clr(u<<1,l,mid),clr(u<<1|1,mid+1,r);}
    void upd2(int u,int l,int r,int p){rep(j,l,r)tr[u][a[p][j]]=1;if(l!=r){int mid=l+((r-l)>>1);upd2(u<<1,l,mid,p),upd2(u<<1|1,mid+1,r,p);}}
    void upd(int u,int l,int r,int p){if(r-l<B)return upd2(u,l,r,p);int mid=l+((r-l)>>1);upd(u<<1,l,mid,p),upd(u<<1|1,mid+1,r,p),pu(u);}
    void Q(int u,int l,int r,int ql,int qr,int t){if(ql<=l&&r<=qr)return (void)(res[t]|=tr[u]);int mid=l+((r-l)>>1);if(ql<=mid)Q(u<<1,l,mid,ql,qr,t);if(mid+1<=qr)Q(u<<1|1,mid+1,r,ql,qr,t);}
}tr;
struct node{int xl,xr,yl,yr,t;};vector<node>vec[N*4];
void ins(int u,int l,int r,int ql,int qr,node z){int mid=l+((r-l)>>1);if((ql<=mid&&mid+1<=qr)||l==r)return (void)(vec[u].pb(z));if(ql<=mid)ins(u<<1,l,mid,ql,qr,z);if(mid+1<=qr)ins(u<<1|1,mid+1,r,ql,qr,z);}
inline bool cmpxl(const node &p,const node &q){return p.xl>q.xl;}inline bool cmpxr(const node &p,const node &q){return p.xr<q.xr;}
void cdq(int u,int l,int r){
    int mid=l+((r-l)>>1);
    if(!vec[u].empty()){
        sort(vec[u].begin(),vec[u].end(),cmpxl),tr.clr(1,1,n);
        for(int i=mid,j=0;i>=l&&j<vec[u].size();i--){tr.upd(1,1,n,i);while(j<vec[u].size()&&vec[u][j].xl==i)tr.Q(1,1,n,vec[u][j].yl,vec[u][j].yr,vec[u][j].t),j++;}
        sort(vec[u].begin(),vec[u].end(),cmpxr),tr.clr(1,1,n);
        for(int i=mid+1,j=0;i<=r&&j<vec[u].size();i++){tr.upd(1,1,n,i);while(j<vec[u].size()&&vec[u][j].xr==i)tr.Q(1,1,n,vec[u][j].yl,vec[u][j].yr,vec[u][j].t),j++;}
    }
    if(l!=r)cdq(u<<1,l,mid),cdq(u<<1|1,mid+1,r);
}
void main(){
    n=frint();rep(i,1,n)rep(j,1,n)a[i][j]=frint();
    q=frint();rep(_,1,q){
        int xl,xr,yl,yr;xl=frint(),xr=frint(),yl=frint(),yr=frint();
        ins(1,1,n,xl,xr,{xl,xr,yl,yr,_});
    }
    cdq(1,1,n);
    rep(_,1,q)wrint(res[_].count()),putchar('\n');
}
}
int main(){
    // freopen("genshin.in","r",stdin);
    // freopen("genshin.out","w",stdout);
    auto _Tst=TIME;
    ax_by_c::main();
    auto _Ted=TIME;
    cerr<<"\nTIME:"<<_Ted-_Tst<<'\n';
    return 0;
}
/*
ulimit -s 524288
g++ -O2 -std=c++14 -static A.cpp -o A.exe
g++ -O2 -std=c++14 -fsanitize=address,leak,undefined A.cpp -o A.exe
./A.exe
*/
```
:::
