平衡树有交合并。

将询问离线下来，转换为在 $l$ 位置加入 $x$，在 $r$ 位置取出 $x$。每一个位置先加入一些点，然后进行修改，再删除一些点。

维护一棵平衡树。

对于加点操作，需要记录点的编号，方便后面的删除操作。

对于修改操作，将平衡树按 $\left\lfloor\dfrac{k}{2}\right\rfloor$ 位置分裂，对左侧区间加，区间乘 $-1$，区间翻转，然后和右半段有交合并。

对于删除操作，找到点的编号，从上到下推懒标记，即可得到点权。

需要注意的是，平衡树有交合并时节点点权不能重复，否则时间复杂度无法得到保证。设 $n,m$ 同阶，势能分析可得总时间复杂度是 $O(n\log^2 n)$。

实现：由于删除相同点权操作的原因，用 FHQ-Treap 会比 WBLT 好写一百万倍。不过由于 lxl 的数据比较水，WBLT 不删除相同点权也可以通过。

:::success[WBLT（时间复杂度不正确）]
```cpp
#include<bits/stdc++.h>
#define For(i,j,k) for(int i=(j);i<=(k);i++)
#define dFor(i,j,k) for(int i=(j);i>=(k);i--)
using namespace std;
#define MAXN 200005
#define inf (1ll<<60)
int n,m;
long long a[MAXN];
int l[MAXN],r[MAXN];
long long x[MAXN];
int id[MAXN];
long long ans[MAXN];
int cnt=0;
struct Que{
    int pos,id,op;
}q[MAXN*2];
struct Node{
    int ls,rs,fa,sz,mul,rev;
    long long val,add,max,min;
}tr[MAXN*2];
int st[MAXN*2],top=0,tot=0;
inline int getnode(){
    if(top) return st[top--];
    else return ++tot;
}
inline int New(long long x){
    int c=getnode();
    tr[c].ls=tr[c].rs=tr[c].fa=0;
    tr[c].sz=1;
    tr[c].val=tr[c].max=tr[c].min=x;
    tr[c].rev=0;
    tr[c].mul=1;
    tr[c].add=0;
    return c;
}
inline void Update(int c){
    tr[c].sz=tr[tr[c].ls].sz+tr[tr[c].rs].sz;
    tr[c].max=max(tr[tr[c].ls].max,tr[tr[c].rs].max);
    tr[c].min=min(tr[tr[c].ls].min,tr[tr[c].rs].min);
    if(tr[c].ls) tr[tr[c].ls].fa=c;
    if(tr[c].rs) tr[tr[c].rs].fa=c;
}
inline void Mul(int c,int k){
    if(!c) return ;
    tr[c].mul*=k;
    tr[c].add*=k;
    tr[c].max*=k;
    tr[c].min*=k;
    if(tr[c].max<tr[c].min){
        swap(tr[c].max,tr[c].min);
    }
    if(tr[c].val!=inf){
        tr[c].val*=k;
    }
}
inline void Add(int c,long long k){
    if(!c) return ;
    tr[c].add+=k;
    tr[c].max+=k;
    tr[c].min+=k;
    if(tr[c].val!=inf){
        tr[c].val+=k;
    }
}
inline void Rev(int c){
    if(!c) return ;
    swap(tr[c].ls,tr[c].rs);
    tr[c].rev^=1;
}
inline void Down(int c){
    if(tr[c].mul!=1){
        Mul(tr[c].ls,tr[c].mul);
        Mul(tr[c].rs,tr[c].mul);
        tr[c].mul=1;
    }
    if(tr[c].add!=0){
        Add(tr[c].ls,tr[c].add);
        Add(tr[c].rs,tr[c].add);
        tr[c].add=0;
    }
    if(tr[c].rev){
        Rev(tr[c].ls);
        Rev(tr[c].rs);
        tr[c].rev=0;
    }
}
inline int Join(int x,int y){
    int c=New(inf);
    tr[c].ls=x;tr[c].rs=y;
    Update(c);
    return c;
}
const double alpha=1-sqrt(2)/2,delta=alpha/(1-alpha);
int Merge(int x,int y){
    if(!x) return y;
    if(!y) return x;
    if(tr[x].sz>=delta*tr[y].sz&&tr[y].sz>=delta*tr[x].sz){
        return Join(x,y);
    }
    if(tr[x].sz<=tr[y].sz){
        Down(y);
        int ls=tr[y].ls,rs=tr[y].rs;
        st[++top]=y;
        if(tr[rs].sz>=alpha*(tr[x].sz+tr[y].sz)){
            return Merge(Merge(x,ls),rs);
        }
        Down(ls);
        int lsls=tr[ls].ls,lsrs=tr[ls].rs;
        st[++top]=ls;
        return Merge(Merge(x,lsls),Merge(lsrs,rs));
    }else{
        Down(x);
        int ls=tr[x].ls,rs=tr[x].rs;
        st[++top]=x;
        if(tr[ls].sz>=alpha*(tr[x].sz+tr[y].sz)){
            return Merge(ls,Merge(rs,y));
        }
        Down(rs);
        int rsls=tr[rs].ls,rsrs=tr[rs].rs;
        st[++top]=rs;
        return Merge(Merge(ls,rsls),Merge(rsrs,y));
    }
}
void Split(int c,long long k,int &x,int &y){
    if(!c){
        x=0;y=0;
        return ;
    }
    if(k<tr[c].min){
        x=0;y=c;
        return ;
    }
    if(k>=tr[c].max){
        x=c;y=0;
        return ;
    }
    Down(c);
    int ls=tr[c].ls,rs=tr[c].rs;
    st[++top]=c;
    if(k<tr[ls].max){
        Split(ls,k,x,y);
        y=Merge(y,rs);
    }else{
        Split(rs,k,x,y);
        x=Merge(ls,x);
    }
}
int Insert(int &rt,long long k){
    int x,y;
    Split(rt,k,x,y);
    int c=New(k);
    rt=Merge(Merge(x,c),y);
    if(rt) tr[rt].fa=0;
    return c;
}
void Insert(int &rt,long long k,int c){
    int x,y;
    Split(rt,k,x,y);
    rt=Merge(Merge(x,c),y);
    if(rt) tr[rt].fa=0;
}
int MERGE(int x,int y){
    if(!x) return y;
    if(!y) return x;
    if(tr[x].max<=tr[y].min){
        return Merge(x,y);
    }
    if(tr[y].max<=tr[x].min){
        return Merge(y,x);
    }
    if(tr[x].sz<tr[y].sz) swap(x,y);
    if(tr[y].sz==1){
        Insert(x,tr[y].val,y);
        return x;
    }
    Down(x);
    int ls=tr[x].ls,rs=tr[x].rs;
    int a,b;
    Split(y,tr[ls].max,a,b);
    st[++top]=x;
    return Merge(MERGE(ls,a),MERGE(rs,b));
}
void Apply(int &rt,long long k){
    int x,y;
    Split(rt,k>>1,x,y);
    Mul(x,-1);Add(x,k);Rev(x);
    rt=MERGE(x,y);
    if(rt) tr[rt].fa=0;
}
void Push(int c){
    if(tr[c].fa) Push(tr[c].fa);
    Down(c);
}
long long Delete(int &rt,int c){
    Push(c);
    long long ans=tr[c].val;
    int p=tr[c].fa;
    st[++top]=c;
    if(!p){
        rt=0;
        return ans;
    }
    rt=(tr[p].ls==c?tr[p].rs:tr[p].ls);
    int now=p;
    while(tr[now].fa){
        int fa=tr[now].fa;
        if(tr[fa].ls==now){
            rt=Merge(rt,tr[fa].rs);
        }else{
            rt=Merge(tr[fa].ls,rt);
        }
        st[++top]=now;
        now=fa;
    }
    st[++top]=now;
    if(rt) tr[rt].fa=0;
    return ans;
}
int main(){
    ios::sync_with_stdio(0);
    cin.tie(0);
    tr[0].max=-inf;
    tr[0].min=inf;
    tr[0].mul=1;
    cin>>n>>m;
    For(i,1,n){
        cin>>a[i];
    }
    For(i,1,m){
        cin>>x[i]>>l[i]>>r[i];
        q[++cnt]={l[i],i,1};
        q[++cnt]={r[i],i,-1};
    }
    sort(q+1,q+cnt+1,[&](const Que &x,const Que &y){
        if(x.pos!=y.pos) return x.pos<y.pos;
        else return x.op>y.op;
    });
    int rt=0;
    int now=1;
    For(i,1,n){
        while(now<=cnt&&q[now].pos==i&&q[now].op==1){
            id[q[now].id]=Insert(rt,x[q[now].id]);
            now++;
        }
        Apply(rt,a[i]);
        while(now<=cnt&&q[now].pos==i&&q[now].op==-1){
            ans[q[now].id]=Delete(rt,id[q[now].id]);
            now++;
        }
    }
    For(i,1,m){
        cout<<ans[i]<<'\n';
    }
    return 0;
}
```
:::
:::success[FHQ-Treap（时间复杂度正确）]
```cpp
#include<bits/stdc++.h>
#define For(i,j,k) for(int i=(j);i<=(k);i++)
#define dFor(i,j,k) for(int i=(j);i>=(k);i--)
using namespace std;
#define MAXN 200005
int n,m;
long long a[MAXN],x[MAXN];
int l[MAXN],r[MAXN];
struct Que{
    int pos,id,op;
}q[MAXN*2];
long long ans[MAXN];
int cnt=0;
int id[MAXN],fa[MAXN];
int find(int x){
    if(fa[x]==x) return x;
    else return fa[x]=find(fa[x]);
}
inline void Unoin(int x,int y){
    x=find(x);y=find(y);
    fa[x]=y;
}
struct Node{
    int ls,rs,fa,pri;
    long long val,add;
    bool rev;
}tr[MAXN];
random_device rd;
mt19937 Rand(rd());
int tot=0;
inline int New(long long x){
    int c=++tot;
    tr[c].val=x;
    tr[c].pri=Rand();
    return c;
}
inline void Update(int c){
    tr[tr[c].ls].fa=c;
    tr[tr[c].rs].fa=c;
}
inline void Add(int c,long long k){
    if(!c) return ;
    tr[c].val+=k;
    tr[c].add+=k;
}
inline void Rev(int c){
    if(!c) return ;
    tr[c].val=-tr[c].val;
    tr[c].add=-tr[c].add;
    swap(tr[c].ls,tr[c].rs);
    tr[c].rev^=1;
}
inline void Down(int c){
    if(tr[c].rev){
        Rev(tr[c].ls);
        Rev(tr[c].rs);
        tr[c].rev=0;
    }
    if(tr[c].add!=0){
        Add(tr[c].ls,tr[c].add);
        Add(tr[c].rs,tr[c].add);
        tr[c].add=0;
    }
}
int Merge(int x,int y){
    if(!x) return y;
    if(!y) return x;
    if(tr[x].pri<tr[y].pri){
        Down(x);
        tr[x].rs=Merge(tr[x].rs,y);
        Update(x);
        return x;
    }else{
        Down(y);
        tr[y].ls=Merge(x,tr[y].ls);
        Update(y);
        return y;
    }
}
void Split(int c,long long k,int &x,int &y){
    if(!c){
        x=y=0;
        return ;
    }
    Down(c);
    if(tr[c].val<=k){
        x=c;
        Split(tr[c].rs,k,tr[c].rs,y);
    }else{
        y=c;
        Split(tr[c].ls,k,x,tr[c].ls);
    }
    Update(c);
}
void dfs(int c,int f){
    if(!c) return ;
    Unoin(c,f);
    dfs(tr[c].ls,f);
    dfs(tr[c].rs,f);
}
int MERGE(int x,int y){
    if(!x) return y;
    if(!y) return x;
    if(tr[x].pri>tr[y].pri) swap(x,y);
    Down(x);
    int a,b,c;
    Split(y,tr[x].val-1,a,b);
    Split(b,tr[x].val,b,c);
    dfs(b,x);
    tr[x].ls=MERGE(tr[x].ls,a);
    tr[x].rs=MERGE(tr[x].rs,c);
    Update(x);
    return x;
}
int rt=0;
inline int Insert(long long k){
    int x,y;
    Split(rt,k,x,y);
    int c=New(k);
    rt=Merge(Merge(x,c),y);
    return c;
}
void Push(int x){
    if(tr[x].fa) Push(tr[x].fa);
    Down(x);
}
inline long long Query(int c){
    Push(c);
    return tr[c].val;
}
inline void Apply(long long k){
    int x,y;
    Split(rt,k>>1,x,y);
    Rev(x);Add(x,k);
    rt=MERGE(x,y);
}
int main(){
    ios::sync_with_stdio(0);
    cin.tie(0);
    cin>>n>>m;
    For(i,1,n){
        cin>>a[i];
    }
    For(i,1,m){
        cin>>x[i]>>l[i]>>r[i];
        q[++cnt]={l[i],i,1};
        q[++cnt]={r[i],i,-1};
    }
    sort(q+1,q+cnt+1,[&](const Que &x,const Que &y){
        if(x.pos!=y.pos) return x.pos<y.pos;
        else return x.op>y.op;
    });
    For(i,1,m){
        fa[i]=i;
    }
    int now=1;
    For(i,1,n){
        while(now<=cnt&&q[now].pos==i&&q[now].op==1){
            id[q[now].id]=Insert(x[q[now].id]);
            now++;
        }
        Apply(a[i]);
        while(now<=cnt&&q[now].pos==i&&q[now].op==-1){
            ans[q[now].id]=Query(find(id[q[now].id]));
            now++;
        }
    }
    For(i,1,m){
        cout<<ans[i]<<'\n';
    }
    return 0;
}
```
:::
