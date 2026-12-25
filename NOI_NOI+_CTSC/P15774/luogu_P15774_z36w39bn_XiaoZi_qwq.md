发现限制中“父亲出现在儿子前”其实就是树的拓扑序。“求树的一个权值最小的拓扑序”这类问题有一个常见的思路：每一次取出当前权值最小的节点，将它和它的父亲合并，表示将**它表示的序列**放在**父亲合并前序列**的末尾（这里不仅是信息合并，边信息也要合并，类似于缩点）；如果没有父亲或父亲被删了，那么就统计这个点的信息，然后将这个点删掉。于是只需要考虑两个问题：怎么比较两个节点权值大小、怎么合并。

排序是简单的，对于两个节点 $u,v$，记 $u$ 代表的序列为 $A$，$v$ 代表的序列为 $B$，若 $AB$ 的逆序对数小于 $BA$ 的逆序对数，那么 $u$ 比 $v$ 小；合并也是简单的，直接维护序列中 $0$ 和 $1$ 的个数和当前序列中的逆序对数。于是就有 $O((n+m)\log n)$ 单次询问的做法：模拟上述做法，然后统计时就用一个初始为空的序列与之合并。

注意到其实每次询问中，全局树（初始给定的那个）和询问树的**合并操作**是完全独立的，只有在信息统计时会有不同树节点的合并。那么考虑统计信息的另一种方法：将需要统计的节点统一放到一个序列，然后将序列按升序排序，最后从前往后合并。两种方法显然等价。那么这样就可以将所有需要统计信息的节点放入一颗平衡树，预处理全局树的节点，每次询问就将对应节点插入，询问完删除即可。

总时间复杂度 $O((n+\sum m)\log n)$。

```cpp
#include<bits/stdc++.h>
#define inf 0x3f3f3f3f
#define Inf (1ll<<60)
#define For(i,s,t) for(int i=s;i<=t;++i)
#define Down(i,s,t) for(int i=s;i>=t;--i)
#define ls ch[i][0]
#define rs ch[i][1]
#define lowbit(x) ((x)&(-(x)))
#define End {printf("NO\n");exit(0);}
using namespace std;
typedef long long ll;
typedef unsigned long long ull;
typedef pair<int,int> pii;
inline void ckmx(int &x,int y){x=(x>y)?x:y;}
inline void ckmn(int &x,int y){x=(x<y)?x:y;}
inline void ckmx(ll &x,ll y){x=(x>y)?x:y;}
inline void ckmn(ll &x,ll y){x=(x<y)?x:y;}
inline int min(int x,int y){return x<y?x:y;}
inline int max(int x,int y){return x>y?x:y;}
inline ll min(ll x,ll y){return x<y?x:y;}
inline ll max(ll x,ll y){return x>y?x:y;}
char buf[1<<20],*p1,*p2;
#define gc() (p1 == p2 ? (p2 = buf + fread(p1 = buf, 1, 1 << 20, stdin), p1 == p2 ? EOF : *p1++) : *p1++)
#define read() ({\
    int x = 0, f = 1;\
    char c = gc();\
    while(c < '0' || c > '9') f = (c == '-') ? -1 : 1, c = gc();\
    while(c >= '0' && c <= '9') x = x * 10 + (c & 15), c = gc();\
    f * x;\
})
void write(int x){
    if(x>=10) write(x/10);
    putchar(x%10+'0');
}
const int N=2e5+100,M=20*N,mod=998244353;
inline int bmod(int x){return x>=mod ? x-mod : x;}
inline void add(int &x,int y){x=bmod(x+y);}
inline int qpow(int x,int y){
    int res=1;
    for(;y;y>>=1,x=1ull*x*x%mod)
        if(y&1)
            res=1ull*x*res%mod;
    return res;
}
int n;
struct Node{
    int t,u,c0,c1;
    ll ans;
    bool operator <(const Node x) const{
        return 1ull*c1*x.c0<1ull*c0*x.c1 || (1ull*c1*x.c0==1ull*c0*x.c1 && u<x.u);
    }
    bool operator <=(const Node x) const{
        return 1ull*c1*x.c0<=1ull*c0*x.c1;
    }
    bool operator >(const Node x) const{
        return 1ull*c1*x.c0>1ull*c0*x.c1 || (1ull*c1*x.c0==1ull*c0*x.c1 && u>x.u);
    }
    bool operator >=(const Node x) const{
        return 1ull*c1*x.c0>=1ull*c0*x.c1;
    }
    bool operator ==(const Node x) const{
        return u==x.u && c0==x.c0 && c1==x.c1 && ans==x.ans && t==x.t;
    }
    Node operator +(const Node x) const{
        return Node{t,u,c0+x.c0,c1+x.c1,ans+x.ans+1ll*c1*x.c0};
    }
};
bool cmp(Node x,Node y){
    if(x.t!=y.t) return x<y;
    return x.u<y.u;
}
bool cmp1(Node x,Node y){
    if(x.t!=y.t) return x<=y;
    return x.u<=y.u;
}
mt19937 rnd(time(0));
Node val[M],nw[M];
int ch[M][2],rd[M],sz[M],cnt_node;
void push_up(int i){
    sz[i]=sz[ls]+1+sz[rs];
    if(ls)
        nw[i]=nw[ls]+val[i];
    else
        nw[i]=val[i];
    if(rs) nw[i]=nw[i]+nw[rs];
}
void split(int i,int& x,int& y,Node k){
    if(!i){
        x=y=0;
        return;
    }
    if(cmp1(val[i],k))
        x=i,split(rs,ch[x][1],y,k),push_up(x);
    else
        y=i,split(ls,x,ch[y][0],k),push_up(y);
}
void split1(int i,int& x,int& y,int k){
    if(!i){
        x=y=0;
        return;
    }
    if(sz[ls]<k)
        x=i,split1(rs,ch[x][1],y,k-sz[ls]-1),push_up(x);
    else
        y=i,split1(ls,x,ch[y][0],k),push_up(y);
}
int merge(int x,int y){
    if(!x || !y) return x|y;
    if(rd[x]>rd[y]){
        // ch[x][0]=merge(ch[x][0],ch[y][0]);
        ch[x][1]=merge(ch[x][1],y);
        push_up(x);
        return x;
    }
    ch[y][0]=merge(x,ch[y][0]);
    // ch[y][1]=merge(ch[x][1],ch[y][1]);
    push_up(y);
    return y;
}
int newnode(Node x){
    ++cnt_node;
    rd[cnt_node]=rnd(),sz[cnt_node]=1;
    val[cnt_node]=nw[cnt_node]=x;
    return cnt_node;
}
void ins(int &rt,Node x){
    int rt1,rt2;
    split(rt,rt1,rt2,x);
    rt=merge(rt1,merge(newnode(x),rt2));
}
void del(int &rt,Node x){
    int rt1,rt2,rt3;
    split(rt,rt2,rt3,x);
    split1(rt2,rt1,rt2,sz[rt2]-1);
    assert(val[rt2]==x);
    rt=merge(rt1,rt3);
}
int p[N],v[N],f[N];
bool vis[N];
Node sta[N];
set<Node> s;
int find(int x){return f[x]==x ? x : (f[x]=find(f[x]));}
vector<Node> pt;
void solve(int ct,int tp){
    int Rt=0,pri=0;
    s.clear(),pt.clear();
    For(i,1,ct) sta[i]=Node{tp,i,(v[i]==0),(v[i]==1),0},s.insert(sta[i]);
    For(i,0,ct+1) f[i]=i,vis[i]=0;
    vis[0]=1;
    while(!s.empty()){
        auto it=s.begin();
        Node Nw=(*it);s.erase(it);
        int fa=find(p[Nw.u]);
        if(!vis[fa]){
            f[Nw.u]=fa;
            assert(s.find(sta[fa])!=s.end());
            s.erase(s.find(sta[fa]));
            sta[fa]=sta[fa]+Nw;
            s.insert(sta[fa]);
        }
        else{
            // cerr<<"??\n";
            vis[Nw.u]=1;
            Nw.u=++pri;
            pt.push_back(Nw);
        }
    }
}
void dfs(int i,int fa){
    if(ls) dfs(ls,i);
    printf("%d %d %d %d %d %d %d\n",i,ls,rs,val[i].t,val[i].c0,val[i].c1,val[i].ans);
    if(rs) dfs(rs,i);
}
int main()
{
    n=read();
    For(i,2,n) p[i]=read();
    For(i,1,n) v[i]=read();
    solve(n,0);
    int rt=0;
    for(auto x: pt)
        ins(rt,x);
    cerr<<"! "<<nw[rt].ans<<'\n';
    int T=read();
    ll lst=0;
    while(T--){
        pt.clear();
        n=read();
        For(i,2,n) p[i]=read();
        For(i,1,n) v[i]=read(),v[i]=((qpow(lst,i)+v[i])&1);
        solve(n,1);
        for(auto x: pt)
            ins(rt,x);
        // dfs(rt,0);
        printf("%lld\n",(lst=nw[rt].ans));
        lst%=mod;
        for(auto x : pt)
            del(rt,x);
    }
    return 0;
}
```
