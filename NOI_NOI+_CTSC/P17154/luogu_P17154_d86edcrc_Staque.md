糖题，感觉迟早降蓝。

看到 $k$ 很小，往这里考虑，从左往右扫右端点，维护左端点，发现新加入的这个 $a_i$ 只会影响到长度不超过 $k$ 的 $[x,a_i-1]$ 和 $[a_i+1,y]$ 两个连续段，对左端点 $[1,i-1]$ 分讨一下值域上左右两个连续段的数量，发现只有 $O(k)$ 的本质不同连续段，修改形如对区间 $[l,r]$ 长度为 $p$ 的连续段整体加，可以用树状数组和差分解决单点查询，总复杂度为 $O((n+q)k\log n)$。

注意常数问题，使用快读以提升游戏体验。

::::success[AC Code]
```cpp
#include<bits/stdc++.h>
#include<ext/pb_ds/assoc_container.hpp>
#include<ext/pb_ds/hash_policy.hpp>
bool Med;
#define u32 unsigned int
#define i64 long long
#define u64 unsigned long long
#define i128 __int128
#define ld long double
#define PII std::pair<int,int>
#define fi first
#define se second
#define il inline
#define pb push_back
#define mkp make_pair
#define inf 0x3f3f3f3f
#define inf64 0x3f3f3f3f3f3f3f3fll
#define SIZ(x) ((int)(x).size())
#define cl(x,y) memset((x),(y),sizeof((x)))
#define popcnt(x) __builtin_popcount(x);
#define rep(i,j,k) for(int (i)=(j);(i)<=(k);(i)++)
#define per(i,j,k) for(int (i)=(j);(i)>=(k);(i)--)
#define debug(...) fprintf(stderr,##__VA_ARGS__)
template<typename T,typename U>il bool gmin(T &x,const U &y){return x>y?(x=y,1):0;}
template<typename T,typename U>il bool gmax(T &x,const U &y){return x<y?(x=y,1):0;}
void Freopen(){freopen("x.in","r",stdin);freopen("x.out","w",stdout);}
template<typename T> il void read(T &x){
    char ch=getchar();x=0;bool f=0;
    while(ch<'0'||ch>'9')f|=(ch=='-'),ch=getchar();
    while(ch>='0'&&ch<='9')x=(x<<3)+(x<<1)+(ch^48),ch=getchar();
    x=f?-x:x;
}
/*----------------Code----------------*/
const int N=1000005;
int n,m,a[N];
std::vector<PII> Q[N];
PII que[35];
struct BIT{
    int t[N];
    void init(){cl(t,0);}
    void add(int x,int y){for(x++;x<N;x+=(x&-x))t[x]+=y;}
    int qry(int x){int s=0;for(x++;x;x^=(x&-x))s+=t[x];return s;}
}bit[12];
char res[N][10];
std::map<int,int> Lst;
bool Mbg;
signed main(){
    int TC;read(TC);
    while(TC--){
        std::cin>>n>>m;
        rep(i,1,n)read(a[i]);
        rep(i,1,m){
            int x,y;read(x),read(y);
            Q[y].pb({x,i});
        }
        Lst.clear();
        rep(i,0,11)bit[i].init();
        rep(i,1,n){
            int cnt=0,num=i,L=Lst[a[i]];
            per(j,a[i]-1,a[i]-11){
                gmin(num,Lst[j]==0?-inf:Lst[j]);
                if(num>0)que[++cnt]={num,j};
            }
            num=i;
            rep(j,a[i]+1,a[i]+11){
                gmin(num,Lst[j]==0?-inf:Lst[j]);
                if(num>0)que[++cnt]={num,j};
            }
            std::sort(que+1,que+1+cnt,[&](PII x,PII y){
                return x.fi>y.fi;
            });
            int re=1,l=a[i],r=a[i];
            que[cnt+1].fi=-1;
            while(1){
                if(re>cnt)break;
                int now=que[re].fi;
                while(re<=cnt&&now==que[re].fi){
                    if(que[re].se<a[i])gmin(l,que[re].se);
                    if(que[re].se>a[i])gmax(r,que[re].se);
                    re++;
                }
                int lc=re>cnt?L+1:std::max(L+1,que[re].fi+1);
                if(lc<=now){
                    if(r-a[i]<=10)bit[r-a[i]].add(lc,-1),bit[r-a[i]].add(now+1,1);
                    if(a[i]-l<=10)bit[a[i]-l].add(lc,-1),bit[a[i]-l].add(now+1,1);
                    if(r-l+1<=10)bit[r-l+1].add(lc,1),bit[r-l+1].add(now+1,-1);
                }
                if(lc<=L+1)break;
            }
            Lst[a[i]]=i;
            if(cnt>0)bit[1].add(std::max(L+1,que[1].fi+1),1),bit[1].add(i+1,-1);
            else bit[1].add(L+1,1),bit[1].add(i+1,-1);
            for(auto v:Q[i])
                rep(j,1,10)res[v.se][j-1]=('0'+(bit[j].qry(v.fi)%10));
            Q[i].clear();
        }
        rep(i,1,m){
            rep(j,0,9)putchar(res[i][j]);
            putchar('\n');
        }
    }
    debug("MEMORY:%.3lfMB\n",(&Med-&Mbg)/1048576.0);
    debug("TIME:%.3Lfs\n",(ld)(clock())/CLOCKS_PER_SEC);
}
/*

*/

```
::::
