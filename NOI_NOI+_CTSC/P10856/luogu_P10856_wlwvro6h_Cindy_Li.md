对于颜色段，可以用 $(cl,cr,cnt)$ 三元组维护区间信息，支持合并。

显然操作一有结合律，于是转化为给定 $(l,r,x)$，找出 $a_{l\oplus x},\dots,a_{r\oplus x}$，求颜色段。

异或问题容易想到 01trie，异或 $1$ 就是交换左右子树。注意到 $n=2^k$，直接建线段树就是 01trie 结构。

经过一定的手玩和观察，可以发现：对于一个长为 $len=2^j$ 的线段树节点，异或 $x\in [0,len-1]$ 时是内部顺序变，异或 $x\ge len$ 时会整体变到同层的另一个节点上。

于是对于每个节点只需维护 $len$ 个版本的信息。

到这里，一种写法是直接在线段树上维护 $len$ 个三元组，查询时再考虑是否交换左右区间等。

我写的是另外一种，用主席树直接维护 $n$ 种序列的形态，查询更加简单。

具体的，考虑新增 $x$ 的版本，注意到第一次交换左右儿子是在最高位，而下面的子树信息和 $x\oplus highbit(x)$ 是一样的，就不需要继续递归。

这样每个节点仍然只有 $len$ 个版本，每层的版本总数是 $n$，空间复杂度 $O(n\log n)$，时间复杂度 $O((n+m)\log n)$。

```c++
const int N=(1<<18)+5,M=N*19;
int a[N];
namespace seg{
    int rt[N];
    int ls[M],rs[M];
    struct data{
        int cl,cr,ct;
        inline data operator+(const data &b)const{
            return {cl,b.cr,ct+b.ct-(cr==b.cl)};
        }
    }info[M];
    int tot;
    inline void pushup(int x){info[x]=info[ls[x]]+info[rs[x]];}
    inline int build(int l,int r){
        int x=++tot;
        if(l==r) return info[x]={a[l],a[l],1},x;
        int mid=(l+r)>>1;
        ls[x]=build(l,mid);
        rs[x]=build(mid+1,r);
        return pushup(x),x;
    }
    inline void upd(int &x,int y,int l,int r,int v){
        x=++tot;
        int len=r-l+1;
        if(v&(len>>1)) ls[x]=rs[y],rs[x]=ls[y];
        else {
            int mid=(l+r)>>1;
            upd(ls[x],ls[y],l,mid,v);
            upd(rs[x],rs[y],mid+1,r,v);
        }
        return pushup(x);
    }
    inline data que(int x,int l,int r,int s,int t){
        if(l>=s && r<=t) return info[x];
        int mid=(l+r)>>1;
        if(s>mid) return que(rs[x],mid+1,r,s,t);
        if(t<=mid) return que(ls[x],l,mid,s,t);
        return que(ls[x],l,mid,s,t)+que(rs[x],mid+1,r,s,t);
    }
}
using namespace seg;
int T,n,m,lst;
inline int get(int x){
    return x^(T*lst);
}
int main(){
    read(T),read(n),read(m);n=1<<n;
    lst=0;
    rep(i,0,n-1) read(a[i]);
    rt[0]=build(0,n-1);
    rep(i,1,n-1) {
        int k=31-__builtin_clz(i);
        upd(rt[i],rt[i^(1<<k)],0,n-1,i);
    }
    int nwx=0;
    rep(i,1,m){
        int o;read(o);
        if(o==1){
            int x;read(x);x=get(x);
            nwx^=x;
        }else{
            int l,r,x;read(l),read(r);
            l=get(l),r=get(r);
            if(l>r) swap(l,r);
            printf("%d\n",lst=que(rt[nwx],0,n-1,l,r).ct);
        }
    }
    return 0;
}
```
