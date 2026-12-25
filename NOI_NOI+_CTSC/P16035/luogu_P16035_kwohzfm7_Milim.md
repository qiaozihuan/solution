这题确实可以树剖和启发式合并，但是问题在于，在本题中树剖可以被替换成更简单的 dfs 序，并且直接暴力合并复杂度也是对的。

题意就是两种操作，第一种是删除给出节点的所有儿子节点，并把儿子节点的权值累加到给出节点的权值上，然后将这些被删除的点的儿子节点连到给出节点上，最后回答给出节点在操作完之后的儿子个数和权值；第二种是问给出节点当前的深度。

我们发现第一个操作~~直接暴力做就是对的，因为每个节点在操作中最多被访问两次~~可以直接启发式合并，并且第一个操作对于第二个操作的影响就是会使当前节点内所有没被删除的点的深度减一，同时被删除的点又不会被询问到，所以可以用 dfs 序将树拍到序列上，并用你喜欢的数据结构维护区间减单点查询即可。

upd 10/5：暴力做是错的，不只两次，但是改为启发式合并就对了。

::::error[暴力合并 code]
```
//by Milim uid:964876
#define int long long
namespace Rimuru{
    const int N=5e5+5;
    int n,m,w[N];
    vector<int>e[N];
    int d[N],nfd[N];
    int dfn[N],low[N],dcnt;
    void dfs(int u){
        dfn[u]=++dcnt;
        nfd[dcnt]=u;
        for(int v:e[u]){
            d[v]=d[u]+1;
            dfs(v);
        }low[u]=dcnt;
    }
    #define ls id<<1
    #define rs id<<1|1
    int tr[N<<2];
    void push_down(int id){
        if(tr[id]){
            tr[ls]+=tr[id];
            tr[rs]+=tr[id];
            tr[id]=0;
        }
    }
    void build(int id,int l,int r){
        if(l==r)return tr[id]=d[nfd[l]],void();
        int mid=l+r>>1;
        build(ls,l,mid);
        build(rs,mid+1,r);
    }
    void add(int id,int l,int r,int s,int t,int v){
        if(s>t)return ;
        if(s<=l&&r<=t)return tr[id]+=v,void();
        push_down(id);
        int mid=l+r>>1;
        if(s<=mid)add(ls,l,mid,s,t,v);
        if(mid<t) add(rs,mid+1,r,s,t,v);
    }
    int query(int id,int l,int r,int x){
        if(l==r)return tr[id];
        push_down(id);
        int mid=l+r>>1;
        if(x<=mid)return query(ls,l,mid,x);
        return query(rs,mid+1,r,x);
    }
    void Main(){
        n=read(),m=read();
        for(int i=2;i<=n;i++)e[read()].emplace_back(i);
        for(int i=1;i<=n;i++)w[i]=read();
        d[1]=1;
        dfs(1);
        build(1,1,n);
        while(m--){
            int op=read(),x=read();
            if(op==1){
                vector<int>t;
                for(int j:e[x]){
                    w[x]+=w[j];
                    for(int k:e[j])t.emplace_back(k);
                }e[x]=t;
                write(e[x].size(),-1);
                write(w[x],1);
                add(1,1,n,dfn[x]+1,low[x],-1);
            }else write(query(1,1,n,dfn[x]),1);
        }
    }
}
```
::::

::::success[启发式合并 code]
```
//by Milim uid:964876
#include<bits/stdc++.h>
using namespace std;
#define FAST true
#define FIO true
#define DEBUG false
#define break ({break;})
#define continue ({continue;})
#define return(x) ({return x;})
#define int long long
//#define int unsigned int
//#define int __int128
//#define mod
#if DEBUG
bool Memory_start;
void debug();
#endif
#if FIO
void fio(string s,int i=0,string pre=""){
    freopen(((pre+s+(i?to_string(i):""))+".in").c_str(),"r",stdin);
    freopen(((pre+s+(i?to_string(i):""))+".out").c_str(),"w",stdout);
}
#endif
#if FAST
inline int read(){
    char c=getchar();
    int ret=0,f=1;
    while(c<'0'||c>'9'){
        if(c=='-')f=-1;
        c=getchar();
    }
    while(c>='0'&&c<='9'){
        ret=ret*10+c-'0';
        c=getchar();
    }return ret*f;
}
inline void write(int x,int op=0){
    if(x<0)putchar('-'),x=-x;
    stack<char>c;
    while(x>9)c.push(x%10+'0'),x/=10;
    c.push(x%10+'0');
    while(!c.empty())putchar(c.top()),c.pop();
    if(op<0)putchar(' ');
    if(op>0)putchar('\n');
}
#endif

namespace Rimuru{
    const int N=5e5+5;
    int n,m,w[N];
    vector<int>e[N];
    int d[N],nfd[N];
    int dfn[N],low[N],dcnt;
    void dfs(int u){
        dfn[u]=++dcnt;
        nfd[dcnt]=u;
        for(int v:e[u]){
            d[v]=d[u]+1;
            dfs(v);
        }low[u]=dcnt;
    }
    #define ls id<<1
    #define rs id<<1|1
    int tr[N<<2];
    void push_down(int id){
        if(tr[id]){
            tr[ls]+=tr[id];
            tr[rs]+=tr[id];
            tr[id]=0;
        }
    }
    void build(int id,int l,int r){
        if(l==r)return tr[id]=d[nfd[l]],void();
        int mid=l+r>>1;
        build(ls,l,mid);
        build(rs,mid+1,r);
    }
    void add(int id,int l,int r,int s,int t,int v){
        if(s>t)return ;
        if(s<=l&&r<=t)return tr[id]+=v,void();
        push_down(id);
        int mid=l+r>>1;
        if(s<=mid)add(ls,l,mid,s,t,v);
        if(mid<t) add(rs,mid+1,r,s,t,v);
    }
    int query(int id,int l,int r,int x){
        if(l==r)return tr[id];
        push_down(id);
        int mid=l+r>>1;
        if(x<=mid)return query(ls,l,mid,x);
        return query(rs,mid+1,r,x);
    }
    void Main(){
        n=read(),m=read();
        for(int i=2;i<=n;i++)e[read()].emplace_back(i);
        for(int i=1;i<=n;i++)w[i]=read();
        d[1]=1;
        dfs(1);
        build(1,1,n);
        while(m--){
            int op=read(),x=read();
            if(op==1){
                vector<int>t;
                for(int j:e[x]){
                    w[x]+=w[j];
                    if(e[j].size()<t.size())for(int k:e[j])t.emplace_back(k);
                    else{
                        for(int k:t)e[j].emplace_back(k);
                        swap(t,e[j]);
                    }
                }e[x]=t;
                write(e[x].size(),-1);
                write(w[x],1);
                add(1,1,n,dfn[x]+1,low[x],-1);
            }else write(query(1,1,n,dfn[x]),1);
        }
#if DEBUG
        debug();
#endif
    }
}
signed main(){return Rimuru::Main(),0;}
#if DEBUG
bool Memory_end;
void debug(){
    cerr<<"Time: "<<clock()<<" ms\n";
    cerr<<fixed<<setprecision(6)<<"Memory: "<<abs(&Memory_start-&Memory_end)/1024.0/1024.0<<" MB";
}
#endif
```
::::
