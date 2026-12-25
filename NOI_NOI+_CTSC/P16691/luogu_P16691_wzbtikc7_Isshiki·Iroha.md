## 思路

看到这种东西：

$$
F(x,d)={A_u\mid u\in subtree(x),dep_u=d}
$$

本质上就是问一个子树里面某一层的权值可重集合。

如果真的拿 multiset 去比较肯定寄，所以考虑给每个权值随机一个哈希值。一个可重集合的哈希就定义成里面所有元素哈希值的。

也就是说：

$$
hash(F(x,d))=\sum_{u\in subtree(x),dep_u=d} val(A_u)
$$

这样两个集合一样，哈希一定一样；集合不一样，哈希撞的概率很小。为了~~稳一点~~，用了双 hash。

然后题目问的是：

> 有多少个 $(a,b)$ 满足 $F(a,b)=F(x,d)$，且 $(a,b)\ne(x,d)$。

所以我们只要统计所有 $(a,b)$ 对应哈希的出现次数。询问答案就是：$cnt_{hash(F(x,d))}-1$。

减一是为了去掉自己。

## 查询一个 $F(x,d)$ 的哈希

先对整棵树做 DFS 序。

节点 $x$ 的子树在 DFS 序上是一个连续区间 $[dfn_x,dfn_x+siz_x-1]$。

然后对于每一个深度 $d$，把这一层的所有点按 DFS 序存下来：

令集合 $V_d=\{u|dep_u=d\}$。

再对这一层做哈希前缀和。

这样查询 $F(x,d)$ 的时候，只要在 $V_d$ 里面二分找出落在 $x$ 子树区间里的那一段，然后前缀和相减即可。

复杂度是 $O(\log n)$。

## 怎么统计所有 $(a,b)$ 的哈希

暴力枚举所有 $(a,b)$ 是不行的，因为最多有 $n\times D$ 个，退化链的时候是 $10^{10}$ 级别。

这里换个角度：固定一个深度 $d$。

只考虑这一层的点。对于任意一个节点 $x$，$F(x,d)$ 就是 $x$ 子树中包含的这一层点的集合。

在 DFS 序上看，就是这一层点中的一个连续段。

如果我们只拿出深度为 $d$ 的所有点，再把它们两两相邻的 LCA 加进去，就能建出一棵虚树。

在这棵虚树上，每一个虚树点 $u$ 对应的子树哈希就是原树里 $F(u,d)$ 的哈希。

但是还有一些原树节点没有出现在虚树里，怎么办？

假设虚树上某个点 $u$ 的父亲是 $p$。那么原树路径上从 $p$ 的儿子方向到 $u$ 这一段里的所有点，它们在深度 $d$ 上得到的集合都是一样的，也就是虚树节点 $u$ 对应的集合。

数量就是：$dep_u-dep_p$。

如果 $u$ 没有虚树父亲，那么贡献数量是：$dep_u$ 。

于是对于虚树上的每个点 $u$，把它的哈希加入全局 cnt，次数加上这一段长度即可。

这样每一层的复杂度和这一层点数、LCA 数量同阶。所有深度加起来就是 $O(n\log n)$ 级别。

## 空集

还有一种情况是空集。

所有合法二元组一共有：$n\times D$。

我们在虚树中统计到的都是非空集合。设非空数量为 $non$，那么空集数量就是：$n\times D-non$。

空集哈希记成 $\emptyset=(0,0)$，最后令 $cnt_{\emptyset} = n\times D-non$。


## 复杂度

每层建虚树，所有点总共出现一次，相邻 LCA 总数也是同阶。

复杂度大概是：$O(n\log n+q\log n)$。

## 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
using lll = __int128;
using ll = long long;
using ull = unsigned long long;
using ld = long double;
using db = double;
namespace Mashiro {
    char buf[1<<18],*p1=buf,*p2=buf;
    inline int getc() {
        return p1==p2&&(p2=(p1=buf)+fread(buf,1,1<<18,stdin),p1==p2)?EOF:*p1++;
    }
    template<typename T>inline void read(T& x) {
        x=0;int f=1;
        char ch=getc();
        while(!isdigit(ch)){if(ch=='-')f=~f+1;ch=getc();}
        while (isdigit (ch)) {x=(x<<3)+(x<<1)+(ch^48);ch=getc();}
        x*=f;
    }
    template <typename T,typename... Args> inline void read(T& x, Args&... args) {
        read(x);
        read(args...);
    }
    char buffer[1<<18];int p11=-1;const int p22=(1<<18)-1;
    inline void flush() {fwrite(buffer,1,p11+1,stdout),p11=-1;}
    inline void putc(const char &x) {if (p11==p22) flush();buffer[++p11]=x;}
    template<typename T>inline void write(T x) {
        static int buf[40],top=0;
        if(x<0)putc('-'),x=~x+1;
        while(x)buf[++top]=x%10,x/=10;
        if(top==0)buf[++top]=0;
        while (top) putc(buf[top--]^48);
        putc(' ');
        flush();
     }
     template <typename T,typename... Args> inline void write(T x, Args... args) {
         write(x);
         write(args...);
     }
}
using namespace Mashiro;
namespace Misaka{//Debug
    auto seed=std::chrono::system_clock::now().time_since_epoch().count();
    std::mt19937 rnd(seed);
    template<typename T>T random(T l, T r) {// [-INTMAX,INTMAX]
    	return std::uniform_int_distribution<T>(l,r)(rnd); 
    }
    template<typename ItType>inline void Array_Print(ItType __first,ItType __end){
        for(ItType it=__first;it!=__end;++it)write(*it);
        putc('\n');
    }
    #define Time(T) while((double)clock()/CLOCKS_PER_SEC<T) 
    #define Pause cout<<endl;system("pause");
}
const int N=100005;
const int V=100005;
const int B=18;
struct H{
    ull x,y;
};
inline H operator+(H a,H b){
    return H{a.x+b.x,a.y+b.y};
}
inline H operator-(H a,H b){
    return H{a.x-b.x,a.y-b.y};
}
inline bool operator==(const H &a,const H &b){
    return a.x==b.x&&a.y==b.y;
}
struct Hash{
    size_t operator()(const H &a)const{
        return a.x^(a.y+0x9e3779b97f4a7c15ull+(a.x<<6)+(a.x>>2));
    }
};
int n,q,D,tot;
int a[N],dep[N],dfn[N],siz[N],fa[N][B+1];
vector<int>g[N],v[N];
vector<pair<int,int> >qu[N];
H w[V],qh[N];
ll ans[N],non;
unordered_map<H,ll,Hash>cnt;
ull getull(){
    ull x=Misaka::rnd();
    ull y=Misaka::rnd();
    return (x<<32)^y;
}
void dfs(int x,int f){
    dfn[x]=++tot;
    siz[x]=1;
    fa[x][0]=f;
    dep[x]=dep[f]+1;
    D=max(D,dep[x]);
    v[dep[x]].push_back(x);
    for(int i(1);i<=B;++i)fa[x][i]=fa[fa[x][i-1]][i-1];
    for(int i(0);i<(int)g[x].size();++i){
        int y=g[x][i];
        if(y==f)continue;
        dfs(y,x);
        siz[x]+=siz[y];
    }
}
inline bool cmp(int x,int y){
    return dfn[x]<dfn[y];
}
inline bool anc(int x,int y){
    return dfn[x]<=dfn[y]&&dfn[y]<=dfn[x]+siz[x]-1;
}
int lca(int x,int y){
    if(dep[x]<dep[y])swap(x,y);
    for(int i(B);i>=0;--i)if(dep[fa[x][i]]>=dep[y])x=fa[x][i];
    if(x==y)return x;
    for(int i(B);i>=0;--i)if(fa[x][i]!=fa[y][i])x=fa[x][i],y=fa[y][i];
    return fa[x][0];
}
void solve(){
    read(n,q);
    for(int i(1);i<=n;++i)read(a[i]);
    for(int i(1);i<V;++i)w[i]=H{getull(),getull()};
    for(int i(1);i<n;++i){
        int x,y;
        read(x,y);
        g[x].push_back(y);
        g[y].push_back(x);
    }
    dfs(1,0);
    for(int i(1);i<=q;++i){
        int x,d;
        read(x,d);
        qu[d].push_back({x,i});
    }
    cnt.reserve(n*40);
    for(int d(1);d<=D;++d){
        vector<int> &s=v[d];
        int k=s.size();
        vector<H>pre(k+1);
        for(int i(0);i<k;++i)pre[i+1]=pre[i]+w[a[s[i]]];
        for(int i(0);i<(int)qu[d].size();++i){
            int x=qu[d][i].first,id=qu[d][i].second;
            int L=dfn[x],R=dfn[x]+siz[x]-1;
            int l=lower_bound(s.begin(),s.end(),L,[](int x,int y){return dfn[x]<y;})-s.begin();
            int r=upper_bound(s.begin(),s.end(),R,[](int y,int x){return y<dfn[x];})-s.begin();
            qh[id]=pre[r]-pre[l];
        }
        vector<int>t=s;
        for(int i(1);i<k;++i)t.push_back(lca(s[i-1],s[i]));
        sort(t.begin(),t.end(),cmp);
        t.erase(unique(t.begin(),t.end()),t.end());
        int m=t.size();
        vector<int>p(m),st;
        unordered_map<int,int>id;
        id.reserve(m*2);
        for(int i(0);i<m;++i)id[t[i]]=i;
        for(int i(0);i<m;++i){
            int x=t[i];
            while(!st.empty()&&!anc(st.back(),x))st.pop_back();
            if(!st.empty())p[i]=st.back();
            st.push_back(x);
        }
        vector<H>h(m);
        for(int i(0);i<m;++i)if(dep[t[i]]==d)h[i]=w[a[t[i]]];
        for(int i(m-1);i>=0;--i){
            if(p[i]){
                int j=id[p[i]];
                h[j]=h[j]+h[i];
            }
        }
        for(int i(0);i<m;++i){
            ll c=p[i]?dep[t[i]]-dep[p[i]]:dep[t[i]];
            cnt[h[i]]+=c;
            non+=c;
        }
    }
    cnt[H{0,0}]=(ll)n*D-non;
    for(int i(1);i<=q;++i)ans[i]=cnt[qh[i]]-1;
    for(int i(1);i<=q;++i)write(ans[i]),putc('\n');
    return ;
}
int T=1;
int main(){
    while(T--){
        solve();
    }
    return 0;
}
```
