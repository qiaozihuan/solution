参拜远古东方题，好想变强，好想出题啊……

## Hint

如果每个颜色分开做怎么做？

$k$ 比较小。

可以离线

## Solution

接下来是我自己想的做法和思维过程。

观察数据范围，应该是 $O(n\log ?)$ 的东西。颜色的询问一般要莫队，或者维护 $pre$，但是这里 $pre$ 行不通，莫队也只能 $O(n\sqrt{m})$。

怎么办? $k$ 很小有什么性质？如果把颜色 $x$ 的元素拿出来，那么就会要求区间包含的这个颜色元素个数在一个区间里。具体地，一共有 $cnt[x]$ 个元素，区间里有 $i$ 个，则 $|i-(cnt[x]-i)|\leq k$

$$|2i-cnt[x]|\leq k$$

$$-k \leq 2i-cnt[x]\leq k$$

$$\frac{\max(-k+cnt[x],2)}{2} \leq i\leq \frac{k+cnt[x]}{2}$$

满足这个限制的区间，如果让左端点增加，可行右端点的取值是区间，不断向右滑动。右端点的区间就比较段，可以找到 $O(nk)$ 个关键区间，对于询问二维数点去贡献。

$k$ 比较大呢？那么发现 $cnt[i]\leq k$ 的颜色 $i$ 一定全部贡献。考虑的颜色就比较少。

如果直接这样分治还是要带根号，继续发现性质，把前面的观察都扬弃。

离线之后扫描线，发现对于右端点递增，合法左端点肯定是一段区间。这个更新的次数，对于颜色 $i$ 就是 $cnt[i]$，一共就是 $O(n)$。

用数据结构线段树来维护这个过程就可以做到 $O((n+q)\log n)$ 与 $k$ 无关。

~~那我白想那么多了，但是魔理沙可爱~~

```
#include<bits/stdc++.h>
using namespace std;
bool bg_memory;
chrono::_V2::system_clock::time_point bg_clock,en_clock;
void debugTime(){
    en_clock=chrono::high_resolution_clock::now();
    auto duration_clock=chrono::duration_cast<chrono::microseconds>(en_clock-bg_clock);
    double duration_count=duration_clock.count()*0.001;
    cerr<<"Time:"<<duration_count<<"ms"<<endl;
}
namespace GENSOKYO{
template<typename T>
void read(T &a){
    char c;a=0;int f=1;
    while(!isdigit(c=getchar()))if(c=='-')f=-1;
    do a=a*10+c-'0';
    while(isdigit(c=getchar()));
    a*=f;
}
template<typename T>
void write(T a){
    if(a<0)putchar('-'),a=-a;
    if(a>=10)write(a/10);
    putchar('0'+a%10);
}
char GC(){
    char c=getchar();
    while(c<=32)c=getchar();
    return c;
}
template<typename T1,typename T2>
void chmin(T1 &x,T2 y){if(x>y)x=y;}
template<typename T1,typename T2>
void chmax(T1 &x,T2 y){if(x<y)x=y;}
typedef long long ll;
typedef long double ld;
typedef unsigned long long ull;
typedef unsigned int ui;
typedef pair<int,int> PII;
typedef pair<ll,int> PLI;
typedef __int128 lll;
mt19937 rng(chrono::system_clock::now().time_since_epoch().count());
int RRand(int n){return (ull)rng()*n>>32;}
int RRand(int l,int r){return l+RRand(r-l+1);}
void gskinit(){
}
int n,m,K;
const int MAXN=1000010;
int a[MAXN],id[MAXN];
vector<int> pos[MAXN];
int L[MAXN],R[MAXN];
int oans[MAXN];
vector<pair<int,int>> qs[MAXN];
namespace FWK{
int a[MAXN];
int lowbit(int x){return x&-x;}
void upd(int x,int v){for(;x<=n;x+=lowbit(x))a[x]+=v;}
void upd(int l,int r,int v){upd(l,v);upd(r+1,-v);}
int qry(int x){int res=0;for(;x;x-=lowbit(x))res+=a[x];return res;}
}
pair<int,int> c[1000010];
void main(){
    read(n),read(m),read(K);
    for(int i=1;i<=n;++i)read(a[i]),pos[a[i]].emplace_back(i),id[i]=pos[a[i]].size();
    for(int i=1;i<=1000000;++i){
        L[i]=max((int)pos[i].size()-K,2)+1>>1;
        R[i]=min((int)pos[i].size()+K,2*(int)pos[i].size())>>1;
        c[i]={-1,-1};
    }
    for(int i=1,l,r;i<=m;++i){
        read(l),read(r);
        qs[r].emplace_back(l,i);
    }
    for(int i=1;i<=n;++i){
        if(L[a[i]]<=R[a[i]]){
            if(c[a[i]].first!=-1){
                FWK::upd(c[a[i]].first,c[a[i]].second,-1);
            }
            int Lid=max(id[i]-R[a[i]]+1,1),Rid=id[i]-L[a[i]]+1;
            if(Lid<=Rid){
                c[a[i]].first=Lid==1?1:pos[a[i]][Lid-2]+1;
                c[a[i]].second=pos[a[i]][Rid-1];
                if(c[a[i]].first>c[a[i]].second)c[a[i]]={-1,-1};
            }else c[a[i]]={-1,-1};
            if(c[a[i]].first!=-1){
                FWK::upd(c[a[i]].first,c[a[i]].second,1);
            }
        }
        for(auto x:qs[i])
            oans[x.second]=FWK::qry(x.first);
    }
    for(int i=1;i<=m;++i)printf("%d\n",oans[i]);
}
}
bool en_memory;
signed main(){
    bg_clock=chrono::high_resolution_clock::now();
    GENSOKYO::gskinit();
    int T=1;//cin>>T;
    while(T--)GENSOKYO::main();
    // debugTime();
    double memory_used=(&en_memory-&bg_memory)/1024.0/1024;
    // cerr<<"Memory: "<<memory_used<<"MB"<<endl;
    return 0;
}
```
