## 题意

> 给定二维平面上 $n$ 个点，每个点有 $1\sim k$ 中的一种颜色；你需要选择一个四条边都平行于坐标轴的矩形，使得矩形的下边界与 $x$ 轴重合，且矩形中的所有点的颜色集合大小小于 $k$，求满足条件的矩形中的点的数量的最大值。
>
> $1\le k\le n\le 2\times 10^5$，$1\le x_i,y_i\le 10^9$。

## 解法

由于矩形是 3-side 的，不妨把所有点按照 $y$ 轴排序，然后按照一层层点考虑。钦定矩形的上边界与当前考虑的层相同，考虑维护 $f_i$ 表示当矩形左边界在 $x=i$ 上时，右边界最远能到 $x=f_i$ 上，显然当 $i$ 增大时 $f_i$ 单调不降。注意到维护这个信息很容易支持从当前点集中删去一个点：

![](https://cdn.luogu.com.cn/upload/image_hosting/481eos3c.png)

假设我们要删去图中颜色为 $c$ 的点 $p$，而底下的区间表示若干个 $[i,f_i]$。如果说当前要删的点中有另一个没被删、与当前点 $x$ 坐标相同、颜色相同，那么删去 $p$ 对 $f$ 无影响；否则我们找到 $c$ 颜色的前驱后继（不一定要 $y$ 坐标相同，只要没被删就行），那么对于图中橙色区间，由于它们包含 $p$ 的同色后继所以删去 $p$ 对这些 $f$ 无影响；对于紫色区间，它们的左端点都在 $(p\text{ 的同色前驱},p]$ 中，那么 $p$ 是这些区间里唯一一个颜色为 $c$ 的，删去它就可以使这些紫色区间的右端点全部到达 $p$ 的同色后继的前一个位置；对于橙色区间与黄色同理，它们已经包含了 $c$ 颜色的另一个点所以删去 $p$ 对它们也无影响。

所以删除一个点的维护方法就是：找到所有 $j$，满足 $j$ 在 $p$ 和它的前驱之间、$f_j$ 在 $p$ 和它的后继之间，由于 $f_i$ 单调不降所以 $j$ 一定是一个区间，对于这些 $j$ 都有 $f_j\gets p\text{ 的后继}-1$。

那考虑先把所有点都加入点集（最初的 $f$ 可以用桶维护每个颜色出现次数，然后双指针求），然后按照 $y$ 坐标从大到小一层层删点。那怎么维护答案呢？首先求一个区间中点的数量可以树状数组维护，那么我们考虑在删掉一层点 $S$ 时，先更新树状数组、把 $S$ 在树状数组中的贡献删掉，然后再去更新 $f$；更新 $f$ 时假设把所有 $j\in[L,R]$ 令 $f_j\gets t$，那么显然只有这些区间可能会对答案有更优的贡献，我们贪心取 $[L,t]$ 这个区间更新答案即可，而先更新树状数组就可以使得此时算出的答案不会算多。

同色的前驱后继可以用 multiset 维护，$f$ 的更新用线段树区间推平，找 $j$ 的合法区间时线段树上二分即可，总复杂度 $O(n\log n)$。

注意多测清空时每个数组的清空范围！

```cpp
#include<bits/stdc++.h>
bool MemoryST;using namespace std;
typedef long long ll;
#define mk make_pair
#define open(x) freopen(#x".in","r",stdin),freopen(#x".out","w",stdout)
#define lowbit(x) ((x)&(-(x)))
#define lson l,mid,rt<<1
#define rson mid+1,r,rt<<1|1
#define BCNT __builtin_popcount
#define cost_time (1e3*clock()/CLOCKS_PER_SEC)<<"ms"
#define cost_space (abs(&MemoryST-&MemoryED)/1024.0/1024.0)<<"MB"
const int inf=0x3f3f3f3f;
const ll linf=1e18;
mt19937 rnd(random_device{}());
template<typename T>void chkmax(T&x,T y){x=max(x,y);}
template<typename T>void chkmin(T&x,T y){x=min(x,y);}
template<typename T>T abs(T x){return(x<0)?-x:x;}
// #if(defined(_WIN32)||defined(_WIN64))
// #define fread _fread_nolock
// #define fwrite _fwrite_nolock
// #else
// #define fread fread_unlocked
// #define fwrite fwrite_unlocked
// #endif
#define SuperIO
namespace FastIO_SuperGetcharPutchar{
    const int LENGTH=1<<21;
    char ibuf[LENGTH],obuf[LENGTH],*p1,*p2,*p3=obuf,*p4=obuf+LENGTH-1; 
    inline void sp_flush(){fwrite(obuf,1,p3-obuf,stdout),p3=obuf;}
    inline char sp_getchar(){
        if(p1==p2){
            p2=(p1=ibuf)+fread(ibuf,1,LENGTH,stdin);
            return p1==p2?EOF:*p1++;
        } return *p1++;
    } inline void sp_putchar(const char &x){*p3++=x;if(p3==p4)sp_flush();}
    struct FLUSH{~FLUSH(){sp_flush();}}HSULF;
}
#define getchar FastIO_SuperGetcharPutchar::sp_getchar
#define putchar FastIO_SuperGetcharPutchar::sp_putchar
#ifndef SuperIO
    #if(defined(_WIN32)||defined(_WIN64))
    #define getchar _getchar_nolock
    #define putchar _putchar_nolock
    #else
    #define getchar getchar_unlocked
    #define putchar putchar_unlocked
    #endif
#endif
namespace FastIO_Plus{
    inline int read(){
        char c=getchar();int f=1;for(;c<'0'||c>'9';c=getchar())if(c=='-')f=-f;
        int s=0;for(;c>='0'&&c<='9';c=getchar())s=(s<<1)+(s<<3)+(c^48);
        return s*f;
    }inline ll lread(){
        char c=getchar();int f=1;for(;c<'0'||c>'9';c=getchar())if(c=='-')f=-f;
        ll s=0;for(;c>='0'&&c<='9';c=getchar())s=(s<<1)+(s<<3)+(c^48);
        return s*f;
    }inline void read(char&c){c=getchar();}
#ifndef SuperIO
    inline void read(float&x){scanf("%f",&x);}
    inline void read(double&x){scanf("%lf",&x);}
    inline void read(long double&x){scanf("%Lf",&x);}
#endif
    inline void read(char*s){
        int n=0;for(char c=getchar();c!=EOF&&c!='\n'&&c!=' ';c=getchar())s[n++]=c;
        s[n]='\0';
    }template<typename T>inline void read(T&x){
        char c=getchar();T f=T(1);
        for(;c<'0'||c>'9';c=getchar())if(c=='-')f=T(-1);
        for(x=T(0);c>='0'&&c<='9';c=getchar())x=(x<<1)+(x<<3)+(c^48);x=f*x;
    }template<typename T,typename...Arp>inline void read(T&x,Arp&...arp){read(x),read(arp...);}
    const int LENGTH=(1<<7);char stk[LENGTH];int top;
    inline void write(const char&c){putchar(c);}
    inline void write(const char*s){int len=strlen(s);for(register int i=0;i<len;i++)putchar(s[i]);}
    template<typename T>inline void write(T val){
        if(val==0)return putchar('0'),void(0);
        if(val<0)putchar('-'),val=-val;
        for(top=0;val>0;stk[top++]=val%10+'0',val/=10);
        for(;top;putchar(stk[--top]));
    }template<typename T,typename...Arp>inline void write(T x,Arp...arp){write(x),write(arp...);}
}using namespace FastIO_Plus;
const int maxn=2e5+5;
int n,m,cnt[maxn],val[maxn],V,trs[maxn];pair<pair<int,int>,int>a[maxn];
vector<int>rec[maxn];struct Node{int lft,rgt,col;}T[maxn<<2];inline void update(int rt){T[rt].lft=T[rt<<1].lft,T[rt].rgt=T[rt<<1|1].rgt;}
void build(int l,int r,int rt){
    T[rt].col=-1;if(l==r)return T[rt].lft=T[rt].rgt=trs[l],void(0);
    int mid=(l+r)>>1;build(lson),build(rson),update(rt);
}multiset<int>pos[maxn];
inline void color(int rt,int k){T[rt].lft=T[rt].rgt=T[rt].col=k;}
inline void pushcol(int rt){
    if(T[rt].col!=-1)color(rt<<1,T[rt].col),color(rt<<1|1,T[rt].col),T[rt].col=-1;
}
int find1(int l,int r,int rt,int nowl,int nowr,int lim){
    if(T[rt].lft>=lim)return -1;
    if(nowl<=l&&r<=nowr){
        while(l<r){
            int mid=(l+r)>>1;pushcol(rt);
            (T[rt<<1|1].lft<lim)?(l=mid+1,rt=rt<<1|1):(r=mid,rt<<=1);
        }return l;
    }int mid=(l+r)>>1;pushcol(rt);if(nowl>mid)return find1(rson,nowl,nowr,lim);if(mid>=nowr)return find1(lson,nowl,nowr,lim);
    int res=find1(rson,nowl,nowr,lim);return res==-1?find1(lson,nowl,nowr,lim):res;
}
void modify(int l,int r,int rt,int nowl,int nowr,int k){
    if(nowl<=l&&r<=nowr)return color(rt,k);
    int mid=(l+r)>>1;pushcol(rt);
    if(nowl<=mid)modify(lson,nowl,nowr,k);
    if(mid<nowr)modify(rson,nowl,nowr,k);
    update(rt);
}int b[maxn];inline void add(int i,int k){for(;i<=V;i+=lowbit(i))b[i]+=k;}inline int ask(int i){int res=0;for(;i;i-=lowbit(i))res+=b[i];return res;}
bool MemoryED;int main(){
    for(int testcase=read();testcase;testcase--){
        read(n,m);for(int i=1;i<=n;i++)read(a[i].first.second,a[i].first.first,a[i].second),val[i]=a[i].first.second;
        if(m==1){puts("1");continue;}
        sort(val+1,val+n+1),V=unique(val+1,val+n+1)-val-1;for(int i=1;i<=V;i++)rec[i].clear();for(int i=1;i<=m;i++)cnt[i]=0;
        for(int i=1;i<=n;i++)a[i].first.second=lower_bound(val+1,val+V+1,a[i].first.second)-val;
        sort(a+1,a+n+1);for(int i=1;i<=n;i++)add(a[i].first.second,1),rec[a[i].first.second].push_back(i),pos[a[i].second].insert(a[i].first.second);
        int ans=0;for(int l=V,r=V,tot=0;l;l--){
            for(int i:rec[l])cnt[a[i].second]++,tot+=(cnt[a[i].second]==1);
            for(;tot>=m;r--)for(int j:rec[r])cnt[a[j].second]--,tot-=(cnt[a[j].second]==0);
            trs[l]=r,chkmax(ans,ask(r)-ask(l-1));
        }build(1,V,1);
        for(int l=n,r=n;l;l=r){
            for(int rr=r;rr&&a[rr].first.first==a[l].first.first;rr--)add(a[rr].first.second,-1);
            for(int x,col;r&&a[r].first.first==a[l].first.first;r--){
                x=a[r].first.second,col=a[r].second,pos[col].erase(pos[col].find(x));
                if(pos[col].find(x)==pos[col].end()){
                    int pre=(pos[col].empty()||x<*pos[col].begin()?0:*prev(pos[col].lower_bound(x))),suf=(pos[col].empty()||x>*pos[col].rbegin()?V+1:*pos[col].upper_bound(x));
                    int R=find1(1,V,1,pre+1,x,suf);if(R==-1)continue;
                    chkmax(ans,ask(suf-1)-ask(pre)),modify(1,V,1,pre+1,R,suf-1);
                }
            }
        }printf("%d\n",ans);
    }
    return 0;
} 
```
