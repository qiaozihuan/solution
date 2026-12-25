既然允许离线的话，那么按照 $x$ 从小到大排序，就变成了每次所有点权加一个正数。

假设点权不变的话有这样的一个 dp 方程：

$$dp_{u} = \sum_{v \in son_{u}} \max(dp_{v},0)$$

然后，假若 $v$ 的贡献转移到了 $u$ 我们就连边 $(u,v)$ 的话，由于权值只增不减，就是只会连边不会删边。

然后我们令 $sz_{u}$ 表示按照上面的方式连边后 $u$ 的子树大小，$val_{u}$ 表示子树权值之和，不难发现 $dp_{u} = sz_{u} \times x + val_{u}$，也就是说当 $x \geq \frac{-val_{u}}{sz_{u}}$ 的时候 $u$ 就会向其父亲连边。

考虑用一个堆维护这些东西，然后连边后会影响一条链上的值，不难发现是个链加点查，转变为点加子树查后树状数组维护。

当连边后联通块的顶端由于权值改变需要再次入堆，再次入堆后因为权值增加只会更快地出堆，因此原来已经如果堆的节点再次出堆就会发现其不是连通块的根，直接判掉即可，最后时间复杂度 $O(n \log n)$。

```cpp
#include<bits/stdc++.h>
#define lowbit(x)(x&(-x))
#define int long long
using namespace std;
namespace IO{
    const int SIZE=1<<21;
    static char ibuf[SIZE],obuf[SIZE],*iS,*iT,*oS=obuf,*oT=oS+SIZE-1;
    int qr;
    char qu[55],c;
    bool f;
    #define getchar() (IO::iS==IO::iT?(IO::iT=(IO::iS=IO::ibuf)+fread(IO::ibuf,1,IO::SIZE,stdin),(IO::iS==IO::iT?EOF:*IO::iS++)):*IO::iS++)
    #define putchar(x) *IO::oS++=x,IO::oS==IO::oT?flush():0
    #define flush() fwrite(IO::obuf,1,IO::oS-IO::obuf,stdout),IO::oS=IO::obuf
    #define puts(x) IO::Puts(x)
    template<typename T>
    inline void read(T&x){
        for(f=1,c=getchar();c<48||c>57;c=getchar())f^=c=='-';
        for(x=0;c<=57&&c>=48;c=getchar()) x=(x<<1)+(x<<3)+(c&15); 
        x=f?x:-x;
    }
    template<typename T>
    inline void write(T x){
        if(!x) putchar(48); if(x<0) putchar('-'),x=-x;
        while(x) qu[++qr]=x%10^48,x/=10;
        while(qr) putchar(qu[qr--]);
    }
    inline void Puts(const char*s){
        for(int i=0;s[i];++i)
            putchar(s[i]);
        putchar('\n');
    }
    struct Flusher_{~Flusher_(){flush();}}io_flusher_;
}
using IO::read;
using IO::write;
const int maxn = 1e6+114;
int sz[maxn],val[maxn];
int fa[maxn];
int father[maxn];
vector<int> edge[maxn];
priority_queue< pair<int,int> > S;
int a[maxn];
struct Node{
    int u,x,id;
}opt[maxn];
int answer[maxn];
inline bool cmp(Node x,Node y){
    return x.x<y.x;
}
int n,q;
int found(int u){
    return fa[u]=(fa[u]==u?u:found(fa[u]));
}
int L[maxn],R[maxn],dfncnt;
void dfs(int u){
    L[u]=++dfncnt;
    for(int i=0;i<edge[u].size();i++) dfs(edge[u][i]);
    R[u]=dfncnt;
}
int tr[maxn][2];
void add(int u,int type,int c){
    if(u==0) return ;
    while(u<=n){
        tr[u][type]+=c;
        u+=lowbit(u);
    }
}
int pre(int u,int type){
    int res=0;
    while(u>0) res+=tr[u][type],u-=lowbit(u);
    return res;
}
signed main(){
    read(n);
    read(q);
    for(int i=2;i<=n;i++) read(father[i]),edge[father[i]].push_back(i);
    for(int i=1;i<=n;i++) fa[i]=i,sz[i]=1,read(val[i]);
    dfs(1);
    for(int i=1;i<=q;i++) read(opt[i].u),read(opt[i].x),opt[i].id=i;
    sort(opt+1,opt+q+1,cmp);
    int s=opt[1].x;
    for(int i=1;i<=q;i++) opt[i].x-=s;
    for(int i=1;i<=n;i++) val[i]+=s,S.push(make_pair(-ceil(-val[i]*1.0/sz[i]),i));
    for(int i=1;i<=n;i++) add(L[i],0,sz[i]),add(L[father[i]],0,-sz[i]),add(L[i],1,val[i]),add(L[father[i]],1,-val[i]);
    for(int i=1;i<=q;i++){
        while(S.size()>0&&-S.top().first<=opt[i].x){
            int u=S.top().second;
            int w=S.top().first;
            S.pop();
            if(found(u)!=u) continue;
            if(father[u]==0) continue;
            fa[u]=found(father[u]);
            int tp=found(u);
            add(L[father[u]],0,(pre(R[u],0)-pre(L[u]-1,0)));
            add(L[father[u]],1,(pre(R[u],1)-pre(L[u]-1,1)));
            if(father[tp]!=0){
                add(L[father[tp]],0,-(pre(R[u],0)-pre(L[u]-1,0)));
                add(L[father[tp]],1,-(pre(R[u],1)-pre(L[u]-1,1)));
            }
            S.push(make_pair(-ceil(-(pre(R[tp],1)-pre(L[tp]-1,1))*1.0/(pre(R[tp],0)-pre(L[tp]-1,0))),tp));
        }
        answer[opt[i].id]=(pre(R[opt[i].u],0)-pre(L[opt[i].u]-1,0))*opt[i].x+pre(R[opt[i].u],1)-pre(L[opt[i].u]-1,1);
    }
    for(int i=1;i<=q;i++) write(answer[i]),putchar('\n');
    return 0;
}
```
