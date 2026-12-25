容易发现 $a\otimes b=\text{True}\Longleftrightarrow a\land b=a$，下面记 $a\land b=a$ 为 $a\sube b$。（这是因为 $b$ 在二进制下 $1$ 的位置包含 $a$ 的。）

修改与询问都涉及到 $a\sube c$ 且 $c\sube b$，此时 $a\sube b$，下面都假设该条件满足，即存在这样的 $c$。不妨先考虑询问，记二元组 $(a,b)$ 为询问，$f(a,b)$ 为这个询问的答案，$x=\operatorname{popcount(a)},y=\operatorname{popcount(b)}-x$，有 $x+y\le n$。

由于 $a\sube c\sube b\Rightarrow (c-a)\sube (b-a)$，$c$ 相当于在 $a$ 的基础上，任选几个 $b$ 具有而 $a$ 没有的 $1$。如果直接枚举，时间复杂度为 $O(2^y)$。

在这里我们考虑高维前缀和，记 $S_i=\sum\limits_{j\in i}a_i$，那么询问 $(0,b)$ 的答案即为 $S_x$。我们希望能通过配凑几个 $S$，得到询问 $(a,b)$ 的答案。考虑 $p\sube a$ 且 $\operatorname{popcount}(p)=1$，有恒等式：
$$f(a,b)=f(a-p,b)-f(a-p,b-p)$$
直观理解就是 $(a-p,b)$ 中 $p$ 那一位可以任选，而 $(a-p,b-p)$ 那一位只能为 $0$，于是二者相减后那一位只能为 $1$，就变为 $(a,b)$ 的情况了。对这两个 $f$ 不断递归下去计算，时间复杂度为 $O(2^x)$。

上面我们列出两种求 $f(a,b)$ 的方法，由于 $a+b\le n$，那么 $\min(a,b)\le\frac n2$，$a,b$ 哪个小就用哪种方式求答案，总的时间复杂度为 $O(\sqrt{2^n})$。

---

对于修改，也能用类似于询问的方式做：如果 $a=\min(a,b)$，就递归下去，给 $O(2^x)$ 个 $S_i$ 打上“差分”标记，表示 $i$ 及 $i$ 的子集都要加上 $w$，标记的更新可以用高维后缀和实现；否则 $O(2^y)$ 枚举 $c$，暴力修改。但是对于每次修改，我们都重新求一边 $S$，复杂度 $O(2^nn)$，不可行。

我们又用复杂度分治的思想，将询问分成若干大小为 $B$ 的块，在每个块结束时求一次 $S$。对于一次询问，在它之前的块的修改对其贡献已经通过求 $S$ 更新到位了，现在的问题是块内的修改如何处理。枚举块内的修改，设其为 $(a',b',w)$，该询问为 $(a,b)$，则只有满足 $(a\lor a')\sube c\sube (b\land b')$ 的位置 $c$，它被修改，并且被查询。所以此修改对询问造成的贡献为 $w\cdot2^{\operatorname{popcount}((a\lor a')\oplus(b\land b'))}$。

求 $S$ 的时间复杂度为 $O(2^nn\cdot\frac qB)$，块内算贡献时间复杂度为为 $O(q(B+\sqrt{2^n}))$，取 $B=\sqrt{2^nn}$，得总的时间复杂度为 $O(q\sqrt{2^nn})$。

具体的实现参照代码。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define uint unsigned int
const int N=1<<16;
int n0,q,n,sz[N],B,cnt;
uint a[N],b[N],dt[N],sum[N];
struct node{uint x,y,z;}t[N];
void build()
{
    for(int i=0;i<n0;i++)
        for(int j=0;j<n;j++)
            if(!(j>>i&1)) b[j]+=b[j^1<<i];
    for(int i=0;i<n;i++) dt[i]+=b[i],a[i]+=dt[i],sum[i]=a[i];
    for(int i=0;i<n0;i++)
        for(int j=0;j<n;j++)
            if(j>>i&1) sum[j]+=sum[j^1<<i];
    memset(b,0,sizeof(b)),memset(dt,0,sizeof(dt));
}
void add1(uint x,uint y,uint z)
{
    if(!x){
        b[y]+=z;
        return;
    }
    uint lb=x&-x;
    add1(x^lb,y,z),add1(x^lb,y^lb,-z);
}
void add2(uint i,uint s,uint x,uint y,uint z)
{
    if(i==n0){
        dt[s]+=z;
        return;
    }
    if(!(y>>i&1)) add2(i+1,s,x,y,z);
    else{
        if(!(x>>i&1)) add2(i+1,s,x,y,z);
        add2(i+1,s^1<<i,x,y,z);
    }
}
uint ask1(uint x,uint y)
{
    if(!x) return sum[y];
    uint lb=x&-x;
    return ask1(x^lb,y)-ask1(x^lb,y^lb);
}
uint ask2(uint i,uint s,uint x,uint y)
{
    if(i==n0) return a[s];
    uint sum=0;
    if(!(y>>i&1)) sum=ask2(i+1,s,x,y);
    else{
        if(!(x>>i&1)) sum=ask2(i+1,s,x,y);
        sum+=ask2(i+1,s^1<<i,x,y);
    }
    return sum;
}
void update(uint x,uint y,uint z)
{
    t[++cnt]={x,y,z};
    if(sz[y]-sz[x]>=n0/2) add1(x,y,z);
    else add2(0,0,x,y,z);
}
uint query(uint x,uint y)
{
    uint ans=0;
    for(int i=1;i<=cnt;i++){
        if(((x|t[i].x)&(y&t[i].y))!=(x|t[i].x)) continue;
        ans+=t[i].z*(1<<sz[(x|t[i].x)^(y&t[i].y)]);
    }
    if(sz[y]-sz[x]>=n0/2) ans+=ask1(x,y);
    else ans+=ask2(0,0,x,y);
    return ans;
}
int main()
{
    cin.tie(0)->sync_with_stdio(0);
    cin>>n0>>q;
    n=1<<n0,B=sqrt(n*n0)+1;
    for(int i=1;i<n;i++) sz[i]=sz[i>>1]+(i&1);
    for(int i=0;i<n;i++) cin>>a[i];
    build();
    for(uint i=1,op,x,y,z;i<=q;i++){
        cin>>op>>x>>y;
        if(op==1){
            cin>>z;
            if((x&y)==x) update(x,y,z);
        }
        else{
            if((x&y)==x) cout<<query(x,y)<<"\n";
            else cout<<"0\n";
        }
        if(cnt>=B) build(),cnt=0;
    }
}
```
