### Solution
首先一个很重要的事情是 ```REVOLVE x y D``` 操作的含义是把 $[x,y]$ 中的最后一个数放到前面，重复这个操作 $D$ 次，其实就是把 $[y-D+1,y]$ 这个区间提到前面，再往后放上 $[x,y-D]$。

看到区间反转，直接上文艺平衡树。观察六个操作，发现中间的四个都不重要。只需要在平衡树维护区间最小值和加法 tag 即可。

使用 fhq treap，考虑分裂区间 $[x,y]$。首先在 $root$ 上分裂出大小为 $y$ 的区间，再在分裂出的树上分裂**掉**大小为 $x-1$ 的区间即可。剩下的这个根就有代表这个区间。可以直接查询这个点或在上面打 tag。

注意 tag 的含义与线段树一致：**该点信息已被正确维护，子节点信息还未更新。** 所以在分裂出的根上打 tag 时注意更新这个点的信息。

插入和删除都很简单，这里不再赘述。

轮换的时候，把代表这个区间的点在分裂出大小为 $y-D-x+1$ 的区间，假设这样分出来的树是 $a,b$，那么按照 $b,a$ 的顺序合并即可。记得把 $D$ 对区间长度取模。

时间复杂度 $\mathcal{O}(n \log n)$，难点主要在于实现。
### Code
```cpp
#include<iostream>
#include<cstdio>
#define file(x) freopen(x".in","r",stdin);freopen(x".out","w",stdout);
using namespace std;
typedef long long ll;
namespace FastIO{
    template<typename T=int> T read(){
        T x=0;int f=1;char c=getchar();
        while(!isdigit(c)){if(c=='-') f=~f+1;c=getchar();}
        while(isdigit(c)){x=(x<<3)+(x<<1)+(c^48);c=getchar();}
        return x*f;
    }
    template<typename T> void write(T x){
        if(x<0){putchar('-');x=-x;}
        if(x>9) write(x/10);
        putchar(x%10+'0');
    }
    template<typename T> void Write(T x,char c='\n'){write(x);putchar(c);}
}
using namespace FastIO;
const int maxn=2e5+5;
struct node{
    int ls,rs,key,dat,Min,siz,tag1,tag2;
}t[maxn];
int tot,root,seed=17539127,n,m,v;
int rnd(){
    int ret=seed;
    seed=(seed*7+13)%1000000007;
    return ret;
}
int Random(int N=998244353){
    return 1ll*rnd()*rnd()%N+1;
}
int New(int key){
    t[++tot]=(node){0,0,key,Random(),key,1,0,0};
    return tot;
}
void pushup(int p){
    t[p].siz=t[t[p].ls].siz+t[t[p].rs].siz+1;
    t[p].Min=t[p].key;
    if(t[p].ls) t[p].Min=min(t[p].Min,t[t[p].ls].Min);
    if(t[p].rs) t[p].Min=min(t[p].Min,t[t[p].rs].Min);
}
void pushtag(int p){
    t[p].tag1^=1;
    swap(t[p].ls,t[p].rs);
}
void pushdown(int p){
    if(t[p].tag1){
        pushtag(t[p].ls);
        pushtag(t[p].rs);
        t[p].tag1=0;
    }
    if(t[p].tag2){
        t[t[p].ls].tag2+=t[p].tag2;
        t[t[p].rs].tag2+=t[p].tag2;
        t[t[p].ls].Min+=t[p].tag2;
        t[t[p].rs].Min+=t[p].tag2;
        t[t[p].ls].key+=t[p].tag2;
        t[t[p].rs].key+=t[p].tag2;
        t[p].tag2=0;
    }
}
void split(int x,int S,int &p,int &q){
    if(!x){p=q=0;return;}
    pushdown(x);
    if(t[t[x].ls].siz+1<=S){
        p=x;
        split(t[x].rs,S-t[t[x].ls].siz-1,t[x].rs,q);
    }
    else{
        q=x;
        split(t[x].ls,S,p,t[x].ls);
    }
    pushup(x);
}
int merge(int x,int y){
    if(!x||!y) return x|y;
    if(t[x].dat<t[y].dat){
        pushdown(x);
        t[x].rs=merge(t[x].rs,y);
        pushup(x);
        return x;
    }
    pushdown(y);
    t[y].ls=merge(x,t[y].ls);
    pushup(y);
    return y;
}
void out(int x){
    if(!x) return;
    pushdown(x);
    out(t[x].ls);
    printf("%d ",t[x].key);
    out(t[x].rs);
}
int main(){
    ios::sync_with_stdio(false);cin.tie(0),cout.tie(0);
    cin>>n;
    for(int i=1;i<=n;i++){
        cin>>v;
        root=merge(root,New(v));
    }
    cin>>m;
    while(m--){
        string opt;
        cin>>opt;
        if(opt=="ADD"){
            int l,r,x,y,z,k;
            cin>>l>>r>>k;
            split(root,r,x,z);
            split(x,l-1,x,y);
            t[y].Min+=k,t[y].key+=k,t[y].tag2+=k;
            root=merge(x,merge(y,z));
        }
        if(opt=="REVERSE"){
            int l,r,x,y,z;
            cin>>l>>r;
            split(root,r,x,z);
            split(x,l-1,x,y);
            pushtag(y);
            root=merge(x,merge(y,z));
        }
        if(opt=="REVOLVE"){
            int l,r,t,x,y1,y2,z;
            cin>>l>>r>>t;
            t%=(r-l+1);
            split(root,r,x,z);
            split(x,l-1,x,y1);
            split(y1,r-l+1-t,y1,y2);
            root=merge(merge(x,merge(y2,y1)),z);
        }
        if(opt=="INSERT"){
            int p,v,x,y;
            cin>>p>>v;
            split(root,p,x,y);
            root=merge(x,merge(New(v),y));
        }
        if(opt=="DELETE"){
            int p,x,y,z;
            cin>>p;
            split(root,p,x,z);
            split(x,p-1,x,y);
            root=merge(x,z);
        }
        if(opt=="MIN"){
            int l,r,x,y,z;
            cin>>l>>r;
            split(root,r,x,z);
            split(x,l-1,x,y);
            cout<<t[y].Min<<'\n';
            root=merge(x,merge(y,z));
        }
    //  out(root);
    }
    return 0;
}
```
