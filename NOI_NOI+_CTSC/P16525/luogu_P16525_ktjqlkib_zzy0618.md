先看对于一个 $a$ 如何计算 $f(a)$。

考虑到如果操作了最小值会引来后面的一大堆麻烦，并且会使得 $p\gets p-1$，所以不操作最小值一定是不劣的，所以目标是使所有 $a_i$ 变为最小值 $p$。

区间操作比较难受，转成差分数组 $b_i=a_i-a_{i-1}$。

- 操作一，$b_l\gets b_l-1$，$b_{r+1}\gets b_{r+1}+1$。
- 操作二，$b_k\gets b_k-1$，$b_{n+1}\gets b_{n+1}+1$，显然后者不用考虑。
- 操作三，$b_1\gets b_1-1$，$b_{k+1}\gets b_{k+1}+1$。

也就是我们可以免费使 $b_i\gets b_i-1$，可以免费 $a_1-p$ 次使 $b_i\gets b_i+1$，剩下的加法就要钱了。所以答案：

$$\begin{aligned}
 f(a)&=\max(0,p-a_1+\sum_{i=1}^n\max(0,-b_i))-p \\
     &=\max(0,p-a_1+\sum_{i=1}^{n-1}\max(0,a_i-a_{i+1}))-p
\end{aligned}$$

考虑到后者 $\sum_{i=1}^{n-1}\max(0,a_i-a_{i+1})$ 是所有下降部分的总和，前者 $a_1-p$ 只是下降的一段，所以后者大于后者。

$$f(a)=-a_1+\sum_{i=1}^{n-1}\max(0,a_i-a_{i+1})$$

再看如何算答案，贡献拆开来，$-a_1$ 的贡献为：

$$(\sum_{i=0}^{v_l} i)(\prod_{i=l+1}^r(v_i+1))=\frac{v_l(v_l+1)\prod_{i=l+1}^r(v_i+1)}2$$

对于一组相邻的 $x=v_i$，$y=v_{i+1}$，首先 $y\gets \min(x,y)$，显然 $y>x$ 的部分没有贡献。现在我们 $x\ge y$，分别枚举 $a_i$ 及 $a_{i+1}<a_i$ 的数量；$a_{i+1}$ 及 $a_i>a_{i+1}$ 的数量。

$$\begin{aligned}
g_i&=\sum_{i=0}^yi^2+\sum_{i=y+1}^xi(y+1)-\sum_{i=0}^yi(x-i)\\
&=2\sum_{i=0}^yi^2+(y+1)\sum_{i=y+1}^xi-x\sum_{i=0}^yi\\
&=\frac{y(y+1)(2y+1)}{3}+\frac{(y+1)(x-y)(x+y+1)}2-\frac{xy(y+1)}{2}
\end{aligned}$$

推到这里就不向下合并了，反正是一个 $O(1)$ 算的式子。$\max(0,a_i-a_{i+1})$ 的贡献为：

$$(\prod_{i=l}^r (v_i+1))(\sum_{i=l}^{r-1}\frac{g_i}{(v_i+1)(v_{i+1}+1)})$$

总和来看，我们需要两棵树：

一棵树区间赋值，区间查询 $(v_i+1)$ 的积，顺带可以单点求 $v_i$。

一棵树区间赋值，区间查 $\frac{g_{i}}{(v_i+1)(v_{i+1}+1)}$ 的和，注意到只有 $l,r$ 边界会要特殊处理，其余赋值是一样的。

复杂度 $O(n\log n)$，不仔细分析了。

```cpp
#include<bits/stdc++.h>
#define int long long
#define ls (p<<1)
#define rs (p<<1|1)
#define mid ((l+r)>>1)
using namespace std;
const int N=2e5+5,P=1e9+7;
const int I2=500000004,I3=333333336;
int n,q,v[N],a[N];
void add(int&x,int y){if((x+=y)>=P)x-=P;}
void del(int&x,int y){if((x-=y)<0)x+=P;}
int qp(int x,int y){
    int res=1;
    for(;y;y>>=1,x=x*x%P)
        if(y&1)res=x*res%P;
    return res;
}int calc(int x,int y){
    int ans=0,I=qp(x+1,P-2)*qp(y+1,P-2)%P;y=min(x,y);
    add(ans,y*(y+1)%P*(y+y+1)%P*I3%P);
    add(ans,(y+1)*(x-y)%P*(x+y+1)%P*I2%P);
    del(ans,x*(y+1)%P*y%P*I2%P);
    return ans*I%P;
}struct Tree1{
    int h[N<<2],s[N<<2],t[N<<2];
    void up(int p){s[p]=s[ls]*s[rs]%P;}
    void mt(int p,int v){t[p]=v,s[p]=qp(v,h[p]);}
    void down(int p){if(~t[p])mt(ls,t[p]),mt(rs,t[p]),t[p]=-1;}
    void bd(int p,int l,int r,int*a){
        t[p]=-1,h[p]=r-l+1;if(l==r){s[p]=a[l];return;}
        bd(ls,l,mid,a),bd(rs,mid+1,r,a),up(p);
    }void upd(int p,int l,int r,int L,int R,int v){
        if(L<=l&&r<=R)return mt(p,v);
        down(p);if(L<=mid)upd(ls,l,mid,L,R,v);
        if(mid<R)upd(rs,mid+1,r,L,R,v);up(p);
    }int ask(int p,int l,int r,int L,int R){
        if(L<=l&&r<=R)return s[p];
        int res=1;down(p);
        if(L<=mid)res=res*ask(ls,l,mid,L,R)%P;
        if(mid<R)res=res*ask(rs,mid+1,r,L,R)%P;
        return res;
    }
}t1;
struct Tree2{
    int h[N<<2],s[N<<2],t[N<<2];
    void up(int p){s[p]=(s[ls]+s[rs])%P;}
    void mt(int p,int v){t[p]=v,s[p]=1ll*h[p]*v%P;}
    void down(int p){if(~t[p])mt(ls,t[p]),mt(rs,t[p]),t[p]=-1;}
    void bd(int p,int l,int r,int*a){
        t[p]=-1,h[p]=r-l+1;if(l==r){s[p]=a[l];return;}
        bd(ls,l,mid,a),bd(rs,mid+1,r,a),up(p);
    }void upd(int p,int l,int r,int L,int R,int v){
        if(L<=l&&r<=R)return mt(p,v);
        down(p);if(L<=mid)upd(ls,l,mid,L,R,v);
        if(mid<R)upd(rs,mid+1,r,L,R,v);up(p);
    }int ask(int p,int l,int r,int L,int R){
        if(L<=l&&r<=R)return s[p];
        int res=0;down(p);
        if(L<=mid)add(res,ask(ls,l,mid,L,R));
        if(mid<R)add(res,ask(rs,mid+1,r,L,R));
        return res;
    }
}t2;
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    cin>>n>>q;
    for(int i=1;i<=n;++i)
        cin>>v[i],a[i]=v[i]+1;
    t1.bd(1,1,n,a);
    for(int i=1;i<n;++i)
        a[i]=calc(v[i],v[i+1]);
    t2.bd(1,1,n-1,a);
    for(int op,l,r,x;q;--q){
        cin>>op>>l>>r;
        if(op==1){
            cin>>x;          
            t1.upd(1,1,n,l,r,x+1);
            t2.upd(1,1,n-1,l,r-1,calc(x,x));
            if(l!=1)
                t2.upd(1,1,n-1,l-1,l-1,calc(t1.ask(1,1,n,l-1,l-1)-1,x));
            if(r!=n)
                t2.upd(1,1,n-1,r,r,calc(x,t1.ask(1,1,n,r+1,r+1)-1));
        }else{
            int f=t1.ask(1,1,n,l+1,r),g=t1.ask(1,1,n,l,l)-1;
            int ans=t1.ask(1,1,n,l,r)*t2.ask(1,1,n-1,l,r-1)%P;
            del(ans,g*(g+1)%P*I2%P*f%P),cout<<ans<<'\n';
        }
    }
    return 0;
}
```
