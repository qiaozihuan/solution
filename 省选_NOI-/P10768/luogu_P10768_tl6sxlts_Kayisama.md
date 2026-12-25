这题本质神秘构造吧...我认为不需要讲部分分了，我们直接说正解。

我们观察到要求边权和最小，很容易就能联想到最小生成树，所以我们可以先求出最小生成树，然后再往上面加边。

本题的最小生成树不用 Prim 或者 Boruvka，我们直接分类讨论一下如何连边即可：
1. 对于正数，如果存在负数肯定是选择最小的负数，否则选择最小的正数。由此可以得到我们连边一定往最小的数字连即可。
2. 对于负数，如果存在正数肯定连最大的正数，否则连最大的负数。由此可以得到我们连边一定往最大的数字连即可。

综上，我们直接得到了这张图的最小生成树。

然后我们考虑如何加边。考虑到最优的加边等价于选择前 $m-(n-1)$ 小个边加入图中，而对于一个数，他连出的边是随着选择的那个点权的单调变化而单调的，所以我们直接使用多路归并即可。

总复杂度 $O(m\log n)$，于是这题就做完了...吗？

我们没考虑重边的情况，具体的，$(u,v)$ 和 $(v,u)$ 显然是一条边。我们事实上只要在前面每一次连边的时候都加一个判重，如果边重复就视为无效连边即可，由于每条边最多会重复一次（边的两端点交换），所以复杂度并不会发生变化。

给出代码：
```cpp
#include <bits/stdc++.h>
using namespace std;
namespace MySpace{
    #define lowbit(x) (x&(-x))
    #define sqrt sqrtl
    #ifdef ONLINE_JUDGE
    #define getchar getchar_unlocked
    #endif
    #define whileu(p) while (p--)
    #define forl(a,b,c) for (auto a=b;a<=c;a=a+1)
    inline void read() {}
    template <typename T, typename... R>
    inline void read(T &x,R &... oth){
        x=0;T f=1;
        char c=getchar();
        while(c<'0' || c>'9') {
            if(c=='-') f=-1;
            c=getchar();
        }
        while(c>='0' && c<='9') x=(x<<1)+(x<<3)+(c&15),c=getchar();
        x*=f;
        read(oth...);
        return;
    }
    template<typename T>
    T qpow(T a,T n,T p){
        T res=1;a%=p;
        while (n){
            if (n&1) res=1ll*res*a%p;
            a=1ll*a*a%p;
            n>>=1;
        }
        return res;
    }
    template<typename T>
    T gcd(T a,T b){return (b>0?gcd(b,a%b):a);}
    template<typename T>
    T exgcd(T a,T b,T& x,T& y){
        if (b<=0ll){
            x=1ll,y=0ll;
            return a;
        }
        T d=exgcd(b,a%b,y,x);
        y-=(a/b)*x;
        return d;
    }
    template<typename T>
    T inv(T a,T p){
        if (a==1) return 1ll;
        T x,y;
        if (exgcd(a,p,x,y)!=1ll) return -1ll;
        else return (x+p)%p;
    }
}
using namespace MySpace;
//const int INF=0x66CCFF66;
#define int long long
const int maxn=1e6+5;
int n,m;
using pii=pair<int,int>;
struct node{
    int id;
    int v;
    friend bool operator<(node a,node b){//按照大小排序
        return a.v<b.v;
    }
}a[maxn];
vector<pii> e;
int ans;//边权和
int ptr[maxn];//每个点未尝试连边中最小那个的终点
priority_queue<pii,vector<pii>,greater<pii>> q;
unordered_set<int> s;
void ins(int u,int v){//往集合里加入这条边，用于判重
    u=a[u].id;v=a[v].id;
    if (u>v) swap(u,v);
    s.insert(u*1e8+v);
    return;
}
bool chk(int u,int v){//判定这条边是否重复
    u=a[u].id;v=a[v].id;
    if (u>v) swap(u,v);
    return !s.count(u*1e8+v);
}
void cnt(int u,int v){//尝试建立(u,v)边
    if (chk(u,v) && u!=v){
        e.push_back({a[u].id,a[v].id});
        ins(u,v);
        ans+=a[u].v*a[v].v;
        m--;
    }
    return;
}
signed main(){
    read(n,m);
    if (n==1) return printf("0"),0;
    for (int i=1;i<=n;i++) read(a[i].v),a[i].id=i;
    sort(a+1,a+1+n);//按照点权排序，方便连边
    for (int i=1;a[i].v<0 && i<=n;i++) cnt(i,n);//负权连最大
    for (int i=n;a[i].v>=0 && i;i--) cnt(i,1);//正权连最小
    for (int i=1;i<=n;i++) {
        if (a[i].v>=0) ptr[i]=2,q.push({a[i].v*a[2].v,i});//正权从前往后越来越大
        else ptr[i]=n-1,q.push({a[i].v*a[n-1].v,i});//负权从后往前越来越大
    }
    while (m && !q.empty()){
        int cur=q.top().second;q.pop();
        cnt(cur,ptr[cur]);
        if (a[cur].v>=0) ptr[cur]++;
        else ptr[cur]--;
        if (ptr[cur]<=0 || ptr[cur]>n) continue;//如果这个点能尝试的边已经尝试完毕，则不再向堆中加入这个点
        q.push({a[cur].v*a[ptr[cur]].v,cur});
    }
    //输出答案
    printf("%lld\n",ans);
    for (auto i:e) printf("%lld %lld\n",i.first,i.second);
    return 0;
}







```
