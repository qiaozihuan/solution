# P5310 [Ynoi2011] 遥远的过去

### 前言

本篇题解对于思路的表述偏**代数**，如果你对于**感性理解**的描述无法对齐脑电波的话可以看看（逃。

这里给出**带标记无旋 treap 且不用 map** 的常数~较小~做法。

### 猜测方向

看到排名不难想到哈希，这点比较显然。

然后考虑大概方向咋样，~~随便分析一下~~发现处理 $A_{i,\dots,i+m-1}(1\le i\le n-m+1)$ 这个的哈希值，开个桶存一下，然后对所有的询问也处理出他们的哈希值，在桶里面查对应的值就好了。

> 别急，后面讲怎么把桶改掉。

### 设计哈希

考虑如下设计方法（一般都这么弄）：
$$
H(A)=\sum_{i=1}^{|A|}rk_i\cdot b^{|A|-i}\pmod P
$$
其中：

* $rk_i$：表示 $A_i$ 在当前序列的排名。
* $b$：随机的底数。
* $P$：模数，取任意大质数。

### 修改变化

原题涉及到修改值以及删除/插入值。

#### 修改

对于修改，假设是 $A_x$ 修改成 $y$，不难发现，它会影响若干个 $A_i$，使其的排名变化增加 $\Delta\in\{-1,1\}$。

简单分讨一下，如果 $A_x<y$，则对于 $S=\{i\mid i\ne x,A_i\in(A_x,y)\}$ 中的元素 $i$，$rk_i-1\to rk_i$，反之亦然。

则得出 $\Delta$：
$$
\Delta=\begin{cases}
1,\quad A_x>y\\
-1,\quad A_x<y
\end{cases}
$$
假设原序列 $A$ 经过 $A_x\to y$ 的操作之后变成现序列 $A'$，考虑两者哈希值之间的关系。
$$
H(A)=\sum_{i=1}^{|A|}rk_i\cdot b^{|A|-i}\pmod P\\
H(A')=\sum_{i=1}^{|A'|}rk'_i\cdot b^{|A'|-i}\pmod P\\
$$
显然 $|A|=|A'|$。
$$
H(A')=\sum_{i=1}^{|A|}rk'_i\cdot b^{|A|-i}\pmod P\\
$$
考虑把 $x$ 和其他位置分离开。
$$
H(A')=\Big(\sum_{i=1,\\i\ne x}^{|A|}rk'_i\cdot b^{|A|-i}\Big)+rk'_x\cdot b^{|A|-x}\pmod P\\
=\Big(\sum_{i=1,\\i\ne x}^{|A|}\big(rk_i+\Delta[i\in S]\big)\cdot b^{|A|-i}\Big)+rk'_x\cdot b^{|A|-x}\pmod P\\
=\sum_{i=1,\\i\ne x}^{|A|}rk_i\cdot b^{|A|-i}+\Delta\cdot\sum_{i\in S}b^{|A|-i}+rk'_x\cdot b^{|A|-x}\pmod P\\
=H(A)+\Delta\cdot\sum_{i\in S}b^{|A|-i}+(rk'_x-rk_x)\cdot b^{|A|-x}\pmod P
$$
你说得对，但是 $S$ 和 $rk,rk'$ 怎么快速求出来？

到这里就很显然是用**平衡树**去做了，以 $A_i$ 作为值符合 BST 性质，那么对于 $rk,rk'$，前者直接按值分裂，后者为前者修改单点值之后的平衡树上按值分裂即可。

对于 $S$ 同上，本质上是分裂出来所有的值在 $(A_x,y)$ 区间内的点，然后快速查询这颗分裂出的树上的**幂次和**。

由于涉及到幂次和，所以对于每个点再维护一下 $b^{|A|-i}$ 即可，因为实际上和单点修改有关的只有题目中的 $B$ 序列（$|B|=m$）所以维护 $b^{m-i}$。

#### 插入删除

说成大白话就是**滑动窗口**（按照题意，长度是 $m$），删头加尾，本质上和上面没啥两样，还是拿出~~人畜无害~~的序列 $A_{l,\dots r}$ 去考虑，假设其移动之后的序列是 $A'=A_{l+1,\dots,r+1}$。

> $m=r-l+1$。

$$
H(A)=\sum_{i=l}^rrk_i\cdot b^{m-(i-l+1)}\pmod P\\
H(A')=\sum_{i=l+1}^{r+1}rk'_i\cdot b^{m-(i-(l+1)+1)}\pmod P\\
=\sum_{i=l+1}^{r+1}rk'_i\cdot b^{m-(i-l)}\pmod P
$$

这个式子看起来就很像可以用 $H(A)$ 表示。
$$
H(A)=\Big(\sum_{i=l+1}^rrk_i\cdot b^{m-(i-l+1)}\Big)+rk_l\cdot b^{m-1}\pmod P\\
H(A')=\Big(\sum_{i=l+1}^rrk'_i\cdot b^{m-(i-l)}\Big)+rk'_{r+1}\cdot b^{m-(r+1-l)}\pmod P\\
=\Big(\sum_{i=l+1}^rrk'_i\cdot b^{m-(i-l)}\Big)+rk'_{r+1}\pmod P\\
=b\cdot\Big(\sum_{i=l+1}^rrk'_i\cdot b^{m-(i-l+1)}\Big)+rk'_{r+1}\pmod P
$$
这里 $rk'$ 还可以和上面一样，用 $rk$ 表示出来，具体来说和上面的方法是一样的。

若 $A_l<A_{r+1}$，则对 $S=\{i\mid A_i\in(A_l,A_{r+1}),i\in(l,r]\}$ 有影响，而 $\Delta=\begin{cases}1,\quad A_{r+1}<A_l\\-1,A_l<A_{r+1}\end{cases}$。

那么 $rk'_i=rk_i+\Delta[i\in S]$。
$$
H(A')=b\cdot\Big(\sum_{i=l+1}^r(rk_i+\Delta[i\in S])\cdot b^{m-(i-l+1)}\Big)+rk'_{r+1}\pmod P\\
=b\cdot\Big(H(A)-rk_l\cdot b^{m-1}+\Delta\cdot\sum_{i\in S}b^{m-(i-l+1)} \Big)+rk'_{r+1}\pmod P\\
=b\cdot\big(H(A)-rk_l\cdot b^{m-1}\big)+\Delta\cdot\sum_{i\in S}b^{m-(i-l)}+rk'_{r+1}\pmod P
$$
又出现了 $\sum_{i\in S}b^{m-(i-l)}$，按照刚才的方法维护就好了。

但是你发现，因为滑动窗口，我们从 $A$ 维护的 $\sum_{i\in S}b^{m-(i-l+1)}$ 变成了 $\sum_{i\in S}b^{m-(i-l)}$，相较于之前需要乘 $b$，所以还需要在平衡树上维护**乘法标记**，每次移动都下放乘法标记。

> 感性理解：窗口向右移动一格，原先窗口里面的元素相对位置会移动，排名减一。

### 代码落地

平衡树维护 $S$ 用无旋 treap 就好了，清凉好写。

对于 $b^{m-i}$ 可以预处理幂次。

然后理性分析一下，我们至多会比较 $q(n-m)$ 次，而 $n,m,q$ 都是 $10^5$ 级别，而我们的模数在 $10^9$ 左右，哈希碰撞的概率会很大，所以要**双哈希**。

那么就随机两个不同的底 $b_1,b_2$，取两个模数，按照上面的做就好了。

对于开篇提到的**桶**，用 `map<pair<int,int>,int>` 在洛谷是可以过的，但是我们还能用 `long long` 把 $b_1,b_2$ 拼起来，即 `b1<<32|b2`。

对于所有的这样的 `b1<<32|b2`，开个 `vector` 存起来，最后统一排序，查询只需要 `upper_bound(...)-lower_bound(...)`（两个指针相减）就能得出，这样能削掉一些常数。

> `map` 缓存命中率极低，而 `vector` 的内存是连续的，自然常数会降低了。

### 复杂度分析

在初始化以及询问部分都涉及到了平衡树操作，所以时间复杂度是 $\mathcal{O}((n+q)\log n)$，由于抛弃了 `map`，实际上常数会很小。

空间复杂度是 $\mathcal{O}(n+q)$。

### 代码

```cpp
il int power(int a,int b,int mod,int r=1){
    for(;b;b>>=1){
        if(b&1)r=1ll*r*a%mod;
        a=1ll*a*a%mod;
    }
    return r;
}
#define pii pair<int,int>
#define f first
#define s second
const int N=1e5+10;
const int P1=998244353,P2=1e9+7;
int B1,B2,n,m,q,pw1[N],pw2[N];
struct info{
    int ls,rs,val,sz;
    unsigned int pri;
    pii lz,pw,sumpw;
    info(){}
    info(int _ls,int _rs,unsigned int _pri,int _val,int _sz,
            pii _pw,pii _sumpw,pii _lz){
        ls=_ls,rs=_rs,pri=_pri,val=_val,sz=_sz,pw=_pw,sumpw=_sumpw,lz=_lz;
    }
};
struct DS{
    info tr[N<<2];
    int tot=0,rt=0;
    il int newnode(int v,int i){
        pii pr={pw1[m-i],pw2[m-i]},e={1,1};
        tr[++tot]={0,0,rng(),v,1,pr,pr,e};
        return tot;
    }
    il void up(int x){
        tr[x].sz=tr[tr[x].ls].sz+tr[tr[x].rs].sz+1;
        tr[x].sumpw.f=(1ll*tr[tr[x].ls].sumpw.f+tr[tr[x].rs].sumpw.f+tr[x].pw.f)%P1;
        tr[x].sumpw.s=(1ll*tr[tr[x].ls].sumpw.s+tr[tr[x].rs].sumpw.s+tr[x].pw.s)%P2;
    }
    il void sett(int x,pii lz){
        if(!x)return;
        tr[x].lz.f=1ll*tr[x].lz.f*lz.f%P1;
        tr[x].lz.s=1ll*tr[x].lz.s*lz.s%P2;
        tr[x].pw.f=1ll*tr[x].pw.f*lz.f%P1;
        tr[x].pw.s=1ll*tr[x].pw.s*lz.s%P2;
        tr[x].sumpw.f=1ll*tr[x].sumpw.f*lz.f%P1;
        tr[x].sumpw.s=1ll*tr[x].sumpw.s*lz.s%P2;
    }
    il void down(int x){
        if(tr[x].lz==(pii){1,1})return;
        sett(tr[x].ls,tr[x].lz),sett(tr[x].rs,tr[x].lz);
        tr[x].lz={1,1};
    }
    il void spl_lt(int &x,int &y,int node,int v){
        if(!node){x=y=0;return;}
        down(node);
        if(tr[node].val<v)x=node,spl_lt(tr[node].rs,y,tr[node].rs,v),up(x);
        else y=node,spl_lt(x,tr[node].ls,tr[node].ls,v),up(y);
    }
    il void spl_le(int &x,int &y,int node,int v){
        if(!node){x=y=0;return;}
        down(node);
        if(tr[node].val<=v)x=node,spl_le(tr[node].rs,y,tr[node].rs,v),up(x);
        else y=node,spl_le(x,tr[node].ls,tr[node].ls,v),up(y);
    }
    il int merge(int x,int y){
        if(!x||!y)return x|y;
        if(tr[x].pri<tr[y].pri){
            down(x);
            tr[x].rs=merge(tr[x].rs,y);
            up(x);
            return x;
        }
        down(y);
        tr[y].ls=merge(x,tr[y].ls);
        up(y);
        return y;
    }
    il void s3(int node,int v,int &a,int &b,int &c){
        spl_le(a,c,node,v),spl_lt(a,b,a,v);
    }
    il void ins(int v,int i){
        int lt=0,gt=0;
        spl_lt(lt,gt,rt,v);
        int eq=newnode(v,i);
        rt=merge(merge(lt,eq),gt);
    }
    il void del(int v){
        int lt=0,eq=0,gt=0;
        s3(rt,v,lt,eq,gt);
        rt=merge(lt,gt);
    }
    il int rk(int v){
        int lt=0,ge=0;
        spl_lt(lt,ge,rt,v);
        int res=tr[lt].sz+1;
        rt=merge(lt,ge);
        return res;
    }
    il pii gethash(int vl,int vr){
        int le=0,mid=0,ge=0;
        spl_le(le,mid,rt,vl);
        spl_lt(mid,ge,mid,vr);
        pii res=tr[mid].sumpw;
        rt=merge(merge(le,mid),ge);
        return res;
    }
}A,B;
int a[N],b[N];
pii lst;
il ll to(int x,int y){
    return (ll)x<<32|y;
}
vector<ll>mp;
il void calc(int rkl,int rkr,int delta,pii sum){
    //这里得到的sum是移动之前的结果，想要得到式子里面的东西需要*=b
    int t1=(lst.f-1ll*pw1[m-1]*rkl%P1)%P1;
    if(t1<0)t1+=P1;
    t1=(1ll*t1+1ll*delta*sum.f%P1)%P1;
    if(t1<0)t1+=P1;
    t1=1ll*B1*t1%P1;
    t1=(1ll*t1+1ll*rkr%P1)%P1;
    int t2=(lst.s-1ll*pw2[m-1]*rkl%P2)%P2;
    if(t2<0)t2+=P2;
    t2=(1ll*t2+1ll*delta*sum.s%P2)%P2;
    if(t2<0)t2+=P2;
    t2=1ll*B2*t2%P2;
    t2=(1ll*t2+1ll*rkr%P2)%P2;
    mp.pb(to(t1,t2));
    lst={t1,t2};
}

il void Main(){
    cin>>n>>m>>q;
    for(int i=1;i<=n;i++)cin>>a[i];
    for(int i=1;i<=m;i++)cin>>b[i];
    for(int i=1;i<=m;i++)B.ins(b[i],i);
    int HB1=0,HB2=0;
    for(int i=1;i<=m;i++){
        HB1=(1ll*HB1+1ll*B.rk(b[i])*pw1[m-i]%P1)%P1;
        HB2=(1ll*HB2+1ll*B.rk(b[i])*pw2[m-i]%P2)%P2;
    }
    for(int i=1;i<=m;i++){
        A.ins(a[i],i);
    }
    int HA1=0,HA2=0;
    for(int i=1;i<=m;i++){
        HA1=(1ll*HA1+1ll*A.rk(a[i])*pw1[m-i]%P1)%P1;
        HA2=(1ll*HA2+1ll*A.rk(a[i])*pw2[m-i]%P2)%P2;
    }
    lst={HA1,HA2};
    mp.pb(to(lst.f,lst.s));
    for(int i=1;i<=n-m;i++){
        int r1=i+m;
        int rkl=A.rk(a[i]);
        int l=min(a[i],a[r1]),r=max(a[i],a[r1]);
        int delta;
        if(a[i]<a[r1])delta=-1;
        else delta=1;
        pii sum=A.gethash(l,r);
        A.del(a[i]);
        int rkr=A.rk(a[r1]);
        calc(rkl,rkr,delta,sum);
        A.sett(A.rt,{B1,B2});
        A.ins(a[r1],m);
    }
    sort(all(mp));
    for(int i=1;i<=q;i++){
        int pos,c,delta;
        cin>>pos>>c;
        if(b[pos]<c)delta=-1;
        else delta=1;
        int l=min(b[pos],c),r=max(b[pos],c),rkp=B.rk(b[pos]);
        int Pw1=pw1[m-pos],Pw2=pw2[m-pos];
        pii qry=B.gethash(l,r);
        B.del(b[pos]);
        b[pos]=c;
        B.ins(c,pos);
        int rkc=B.rk(c);
        int add1=(1ll*delta*qry.f%P1+1ll*(rkc-rkp)*Pw1%P1)%P1;
        if(add1<0)add1+=P1;
        int add2=(1ll*delta*qry.s%P2+1ll*(rkc-rkp)*Pw2%P2)%P2;
        if(add2<0)add2+=P2;
        HB1=(HB1+add1)%P1,HB2=(HB2+add2)%P2;
        ll val=to(HB1,HB2);
        cout<<upper_bound(all(mp),val)-lower_bound(all(mp),val)<<'\n';
    }
}

signed main(){
    ios::sync_with_stdio(false),cin.tie(nullptr);
    B1=rnd(1,N-1),B2=rnd(1,N-1);
    pw1[0]=pw2[0]=1;
    for(int i=1;i<N;i++)pw1[i]=1ll*pw1[i-1]*B1%P1;
    for(int i=1;i<N;i++)pw2[i]=1ll*pw2[i-1]*B2%P2;
    //  int t;cin>>t;while(t--)
    Main();
    return 0;
}
```

### 后记

因为 `spl` 传参传反且~~眼瞎没看见~~调试了 3h...... 呵呵呵。
