### 阶

若 $\gcd(a,p)=1$，则 $a^{\varphi(p)}\equiv 1\pmod p$。

因此存在最小的正整数 $n$（即 $n$ 的上界是 $\varphi(p)$）使得 $a^n\equiv 1\pmod p$，$n$ 称为 $a$ 模 $m$ 的阶。记作 $n=\delta(a)$。

一些性质：

> 若 $a^k\equiv1$，则 $\delta(a)|k$。
> 
> 反证：若 $r=k\bmod \delta(a),r\neq 0$，则 $a^r\equiv 1$ 且 $r<\delta(a)$，与定义矛盾。

其它性质和证明可参考 [OI-wiki](https://oi-wiki.org/math/number-theory/primitive-root/)。

### 原根

定义 $m$ 的原根为满足 $\gcd(g,m)=1,\delta(g)=\varphi(m)$ 的数，可以理解为 $\delta(g)$ 顶到了可能的上界。

#### 求一个数的原根

[模板题链接](https://www.luogu.com.cn/problem/P6091)

原根的一些性质：

* 只有形如 $2,4,p^k,2\times p^k$（$p$ 为奇质数，$k$ 为正整数）的数才有原根。
* 一个数的最小原根大约是 $O(n^{0.25})$ 级别的。

假设找到了最小原根 $g$，则有若 $\gcd(k,\varphi(p))=1$，则 $\delta(g^k)=\delta(g)=\varphi(p)$，因此只要找出最小的原根即可。

对于一个 $g$，假设其不是原根，则存在一个小于 $\varphi(p)$ 的数 $k$ 也满足 $g^k\equiv 1$。根据阶的性质，$k|\varphi(p)$，因此只要有任意一个的真因子满足 $g^k\equiv 1$ 则其不是原根，且若一个因子不满足其倍数也不满足。

只需要枚举 $\varphi(p)$ 的质因子，判断 $\frac{\varphi(p)}{x}$ 是否满足条件即可。因为这些数覆盖了所有真因子的倍数，只要这些数满足说明所有真因子都应该不满足。

线性筛预处理，时间复杂度约为 $O(n^{0.25}\log n)$。

```cpp
const int N=1000005;
vector<int>pr;
bool np[N],isr[N];
int mnp[N],phi[N];
// 线性筛出存在原根的数
il void init(int n){
    phi[1]=1,mnp[1]=1;
    forto(i,2,n){
        if(!np[i]){
            pr.eb(i),mnp[i]=i,phi[i]=i-1;
            if(i!=2){
                for(ll j=i;j<=n;j*=i){
                    isr[j]=1;
                    if((j<<1)<=n)isr[j<<1]=1;
                }
            }
        }
        for(int j:pr){
            if(i*j>n)break;
            np[i*j]=1,mnp[i*j]=j;
            if(i%j==0){phi[i*j]=phi[i]*j;break;}
            phi[i*j]=phi[i]*phi[j];
        }
    }
}

il ll fpow(ll x,int n,int p){
    ll a=1;while(n){if(n&1)a=a*x%p;x=x*x%p,n>>=1;}return a;
}

// 找最小原根
il int getroot(int p){
    if(p==2||p==4)return p-1;
    else if(!isr[p])return -1;
    vector<int>vp;
    int x=phi[p],c;
    while(x!=1){
        vp.eb(mnp[x]),c=mnp[x];
        while(mnp[x]==c)x/=c;
    }
    for(x=1;;x++)if(__gcd(x,p)==1){
        bool fg=1;
        for(int y:vp){
            if(fpow(x,phi[p]/y,p)==1){fg=0;break;}
        }
        if(fg)return x;
    }
}

il vector<int>getroot(int p){
    int r=getminroot(p);
    if(r==-1)return {};
    vector<int>ans;
    for(int i=1,x=r;i<=phi[p];i++){
        if(__gcd(i,phi[p])==1)ans.eb(x);
        x=1ll*x*r%p;
    }
    sort(ans.begin(),ans.end());
    return ans;
}
```

### 离散对数

与对数类似，对于一个质数 $p$ 和其原根 $g$，定义 $a$ 的离散对数 $k$ 满足 $g^k\equiv a\pmod p$。

下文不严谨地将离散对数直接记为 $k=\log a$。

离散对数有一些与对数相似的性质：

* $\log 1=0,\log g=1$
* $\log ab\equiv\log a+\log b\pmod{\varphi(p)}$
* $a\equiv b \leftrightarrow \log a=\log b$

接下来将介绍求离散对数的几种方法。

### BSGS / 单个数离散对数

[模板题链接](https://www.luogu.com.cn/problem/P3846)

BSGS，即大步小步算法，可以做到单次查询 $O(\sqrt p)$。

考虑求 $g^k\equiv a\pmod p$，将 $k$ 分解为 $k=i\cdot B-j\ (0\le j<B)$，则原式变为：

$$g^{i\cdot B-j}\equiv a$$

进行变形：

$${(g^B)}^i\equiv a\cdot g^j$$

发现 $i,j$ 两个变量相对独立，可以分别求出。

考虑预处理出所有 $B$ 个 $a\cdot g^j$，则假如我们知道了 ${(g^B)}^i$ 即可 $O(1)$ 通过哈希表求出 $j$。

枚举 $\frac{p}{B}$ 个 $i$，如果找到了符合条件的 $j$ 说明 $k=i\cdot B-j$ 即为一组合法解。取 $B=\sqrt p$ 得到上述复杂度。

```cpp
unordered_map<int,int>BSGS_mp;
il int BSGS(int g,int p,int a){
    BSGS_mp.clear();
    int B=sqrt(p)+1,v=1,pw=fpow(g,B,p);
    forv(i,B)BSGS_mp[1ll*a*v%p]=i,v=1ll*v*g%p;
    v=pw;
    forto(i,1,p/B+1){
        if(BSGS_mp.count(v))return i*B-BSGS_mp[v];
        v=1ll*v*pw%p;
    }
    return -1;
}
```

一个接下来会用到的优化：

发现每次询问都要重新预处理，但是如果在 $g,p$ 固定的情况下我们可以再次对式子变形：

$${(g^B)}^i\cdot a^{-1}\equiv g^j$$

这样预处理出的表与 $a$ 无关。要求是 $\gcd(a,p)=1$。

### 预处理 BSGS / 多次询问离散对数

[模板题链接](https://www.luogu.com.cn/problem/solution/P11175)

考虑有 $q$ 次询问，直接 BSGS，平衡块长后复杂度为 $O(\sqrt{qp})$，$q$ 较大时无法接受。

考虑预处理出 $\le A$ 的离散对数值。假设已经预处理好了这些值，对于一个较大的值，考虑拆开对数使其规模减小。

假设要求 $\log x\ (x>A)$，由 $p=ix+j$ 可得 $x=\frac{p-j}i$。考虑 $\log(p-j)$ 实际上等于什么，发现即为满足 $g^k\equiv p-j\equiv -j$。同理可发现 $\log$ 内加减若干 $p$ 结果不变。因此：

$$\log(p-j)\equiv \log(pj-j)\equiv \log((p-1)j)\equiv \log(p-1)+\log j$$

注意 $\log$ 的同余是在模 $\varphi(p)$ 的情况下。

则有：

$$\log x\equiv \log\left(\frac{p-j}i\right)\equiv \log(p-j)-\log i\equiv\log(p-1)+\log j-\log i$$

由于 $\log(p-1)$ 已知，且 $i=\left\lfloor\frac{p}{x}\right\rfloor\le \left\lfloor\frac{p}{A}\right\rfloor$，因此我们取 $A=\sqrt p+1$，这样 $i$ 就是我们已知的了。只剩下 $j$ 需要递归下去求，但 $j\in[0,x)$，仍然可能很大。

考虑从另一边构造一个相似的形式 $p=(i+1)x-(x-j)$，同理可得：

$$\log x\equiv\log\left(\frac{p+(x-j)}{i+1}\right)\equiv\log(x-j)-\log(i+1)$$

注意到如果分别按照这两个式子展开，子问题的大小是 $j$ 和 $x-j$ 的，考虑选择较小的一边，则每次递归下去问题规模必然减小一半。当 $x\le A$ 时查表回答。这样单次询问的复杂度就为 $O(\log p)$。

但是我们还有一个问题没有解决：即如何预处理出 $\le A$ 的所有数的离散对数。如果对每个数跑一遍 BSGS 复杂度是 $O(A\sqrt p)=O(p)$ 的，还是无法接受。

考虑继续利用对数的性质处理，由于 $\log ab\equiv\log a+\log b$，因此我们只需要找出所有质数的 $\log$ 值，合数的值可以线性筛得到。

要找出的质数约有 $O(\frac{A}{\log A})=O(\frac{\sqrt p}{\log p})$ 个。只需要对这些数跑 BSGS 即可。设预处理的块长为 $B$，则总复杂度为 $O(B+\frac{p\sqrt p}{B\log p})$，取 $B=\frac{p^{0.75}}{\log^{0.5}p}$ 时最优。$p$ 在 $10^9$ 级别时不考虑常数大概只需要 $10^6$ 次操作。

总复杂度 $O(\frac{p^{0.75}}{\log^{0.5}p}+q\log p)$。

```cpp
namespace BSGS{
    int g,p,A,B,pwg;
    unordered_map<int,int>mp;
    il int bsgs(int x){
        int v=fpow(x,p-2,p);
        forto(i,1,p/B+1){
            v=1ll*v*pwg%p;
            if(mp.count(v))return i*B-mp[v];
        }
        return -1;
    }
    const int N=40005;
    vector<int>pr;
    bool np[N];
    int lg[N],mxv;
    il void init(int _g,int _p){
        g=_g,p=_p,A=sqrt(p)+1,B=(int)(pow(p,0.75)/sqrt(log(p)))+1;
        mp.clear(),pwg=fpow(g,B,p);;
        int v=1;
        forv(i,B)mp[v]=i,v=1ll*v*g%p;
        mxv=bsgs(p-1),lg[1]=0;
        forto(i,2,A){
            if(!np[i])pr.eb(i),lg[i]=bsgs(i);
            for(int j:pr){
                if(i*j>A)break;
                np[i*j]=1,lg[i*j]=(lg[i]+lg[j])%(p-1);
                if(i%j==0)break;
            }
        }
    }
    il int qry(int x){
        if(x<=A)return lg[x];
        int i=p/x,j=p%x;
        if(j<x-j)return ((mxv+qry(j))%(p-1)-qry(i)+p-1)%(p-1);
        else return (qry(x-j)-qry(i+1)+p-1)%(p-1);
    }
}
```
