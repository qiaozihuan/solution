# [P17131 [ICPC 2025 Shanghai R] No more regrets 题解](https://www.luogu.com.cn/problem/P17131)
## 前言
蒟蒻在看到其他 dalao 的题解后瑟瑟发抖，并写下了一篇自以为还算清晰的题解，此题解是分块题解，文章可能比较长，但是绝对很好懂。同时这也是蒟蒻的第一篇紫题题解，如果文章有误，还请大佬在评论区中指出！！！
## 前置知识：分块

分块是一种“暴力+标记”的思想：将序列分成若干**块**（每块长度约为 $\sqrt{n}$），对于**完整的块**我们打懒标记快速处理，在之后要使用该块时再处理，对于**两端不完整的块**我们直接暴力处理。这样单次操作的时间复杂度可以做到 $O(\sqrt{n})$ 或 $O(\sqrt{n}\log n)$，是标准的根号算法。

如果你对分块还不熟悉，可以先去做这些题熟悉分块：[P13976-P13984](https://www.luogu.com.cn/problem/list?type=all&keyword=%E6%95%B0%E5%88%97%E5%88%86%E5%9D%97%E5%85%A5%E9%97%A8&page=1&tag=289)

本题的查询比较特殊，无法用一个简单的区间和来表示，但依然可以用分块解决，下面就该我~~胡扯~~讲解啦。

## 题意分析

拿到一道数据结构题，应该先严肃读题（正经）。

可以观察到此题的修改操作虽然很常规，但查询却很复杂，所以容易想到此题维护块的方法是以查询为突破口的，所以让我们先不考虑修改，来看查询。

### 分析查询

查询是 $\sum_{i=l}^{r} \min_{j=l}^{i} a_j \times \max_{j=l}^{i} a_j$。  
所以如果我们从 $l$ 开始向右扫描，就只用维护一个当前的最小值 $M$ 和最大值 $X$：

- 初始时 $M = a_l$，$X = a_l$，累加 $M\times X$。
- 每次遇到一个新数 $a_i$，令 $M = \min(M, a_i)$，$X = \max(X, a_i)$，再累加 $M\times X$。

最终累加的结果就是答案，是不是一下就简单了很多。

因此，查询操作就可以看作：从区间左端点开始，用一个 **状态** $(M, X)$ 来表示当前前缀的最小值和最大值，每遇到一个新的元素就更新状态并累加乘积。  
而分块正是利用了这个“状态传递”（人话就是说你新的状态可以从上一个旧状态简单推得）的特性：如果我们能够快速计算**一个整块**在当前状态 $(M,X)$ 下对答案的**贡献**，以及走出该块后的**新状态**，就可以在整块上快速跳，零散部分暴力。所以接下来我们的工作就是维护与查询啦。

查询分析完，终于可以畅快淋漓的分块啦啦啦啦！！！

### 块内维护

停！我知道你很着急，但先别急。

我们在上一步分析知道了分块需要维护的查询信息后，我们还应设计块内到底应该怎么维护这些信息。先自己思考一下，我们要处理哪一些信息。

我们需要为每个块预处理一些**与块内元素相对顺序有关的前缀信息**。注意，这些信息都是基于块内**初始值**（也就是不考虑懒标记）计算的。

设块内有 $sz$ 个元素，下标从 $0$ 到 $sz-1$（代码中对应数组 `a[0..sz-1]`）。我们定义：

- `pmin[i]`：前 $i$ 个元素的前缀最小值。例如 `pmin[1] = a[0]`，`pmin[2] = min(a[0], a[1])`。显然 `pmin` 是**单调不增**的（因为 $pmin[k]$ 是前缀最小值，索引增加时最小值只会下降或不变）。。
- `pmax[i]`：前 $i$ 个元素的前缀最大值。它是**单调不减**的。
- `smin[i]`：`pmin[1] + pmin[2] + ... + pmin[i]`。
- `smax[i]`：`pmax[1] + pmax[2] + ... + pmax[i]`。
- `sans[i]`：`pmin[1]*pmax[1] + ... + pmin[i]*pmax[i]`。

这些数组可以在建块时以 $O(sz)$ 的时间复杂度求出（即代码中的 `build()` 函数）。

有了它们，当块有一个整体加法懒标记 $t$ 时，每一个块中的真实值就是 $a_i + t$，那么真实的前缀最小值就是 `pmin[i] + t`，真实的前缀最大值就是 `pmax[i] + t`。这样我们就可以用这些块中的数组结合懒标记 $t$ 来快速计算各种值。计算已经很方便了，接下来就应该考虑怎么去设置标记了。

### 标记设计

#### 设计标记

题目告诉我们我们需要支持两种区间修改，
所以不能只设计两种标记，要设计三种标记（皮）：

- `tg`：加法懒标记。表示块内所有元素都加上了 `tg`，但是太懒了，先不加到块上。
- `hs`：赋值标记。若 `hs==1`，表示块内所有元素都经过了赋值，变成了同一个值 `sv`，且加法标记 `tg` 此时应改为 $0$（因为赋值覆盖了之前的加法）。
- `sv`：你知道要赋值了，别忘了还要记录赋值为什么，`sv` 就是赋值的目标值，自然也只有在 `hs==1` 时才是有效的。

#### 维护标记：

你设计标记不维护，标记又有何用！！！

所以接下来我们来维护标记，题目中有两类操作，所以只用着手这两种操作的标记更改就行啦，注意只有整块都要维护时才维护懒标记哦。
1. **区间加 $v$**：
  - 若块已被整体赋值（`hs==1`），则直接 `sv+=v`（毕竟人家都已经不用加法懒标记了）。
  - 否则 `tg+=v`（这个就正常给懒标记）。
2. **区间赋值 $v$**：
  - 设置 `hs=1`，`sv=v`，`tg=0`（清除旧的加法懒标记，似乎显而易见）。

这种设计就可以保证加法标记和赋值标记不会冲突：赋值会清空加法标记；加法若遇到已赋值的块，只需修改 `sv`，因为所有元素值相同。

#### 下传标记：  
当我们需要访问块内元素的具体值时（如处理不完整块），就需要将标记真正作用到数组 `a` 上，让我们能够查询到这个块内元素的真实值。

我们在代码中用`push()`这个函数来实现这个功能，这个操作并不难，只需要让懒标记**下传到此元素**即可。`push()` 函数实现如下：
```cpp
for(i=0;i<sz;i++) a[i] = (hs ? sv : a[i]) + tg;
build();  // 重新计算 pmin,pmax 等，并清空 hs,tg（虽然比较暴力，但是时间复杂度足矣QWQ）
```
可以发现，`push()` 函数就是先根据标记更新 `a` 数组，再调用 `build()` 重建块的前缀信息，同时将标记归零。

## 具体实现
分析了这么久，是时候来看看前面的思路该怎么实现了，后面的内容可能有点难，敲个重点 QWQ。

我们还是从难一点的查询开始。
### 查询
查询分为散块查询，整块查询，还有题目要求的区间查询。

#### 散块查询：  
对于散块，我们只需要在 `push()` 后，逐个元素暴力更新最小值 `cm` 和最大值 `cx` 并累加 `cm*cx` 即可。

#### 整块查询：
我们在代码中用 `askbl(m0,x0)` 函数来实现这个操作。

此函数的作用是在给定进入该整块前的全局最小值 $m_0$ 和全局最大值 $x_0$ 后，返回：

- 该整块对答案的贡献（即该块内在考虑了 $m_0$ 和 $x_0$ 的影响后，块内各前缀的 $\min\times\max$ 之和）。
- 跑完该整块后的新全局最小值 $m_1$。
- 跑完该整块后的新全局最小值 $x_1$。

怎么看返回这三个值都有些麻烦，作者~~很聪明~~为了方便返回三个值，在代码中定义了一个结构体 `longans`：
```cpp
struct longans {
    ull a;  // 该块的贡献和
    ll b;   // 新的全局最小值
    ll c;   // 新的全局最大值
};
```

`askbl` 函数返回的就是一个 `longans`。

接下来就要思考怎么写出 `askbl` 函数了。

##### 情况 $1$：块被整体赋值
在该情况下，`hs==1`，块内的所有元素统一为 `v=sv`。

因为块内的所有值都是同一个数`sv`，所以我们很自然就可以知道，最小值只会变为 `m1=min(m0,v)`，最大值只会变为 `x1=max(x0, v)`。

至于说到该块的贡献，你已经知道最小值 `m1` 和最大值 `x1` 了，那每一个元素对整块的贡献就是 `m1*x1`，因为是整体赋值，整块贡献就是单个元素的贡献再乘上总数的 `m1*x1*sz` 啦！

##### 情况 $2$：块未被整体赋值

这个情况稍微麻烦一点，但思路还是分块那一套：先把块里的加法懒标记单独拿出来，再用之前预处理好的前缀信息快速算。

为方便后面的比较，我们把加法懒标记 `tg` 从块值里剥出来：令 `t = tg`，并定义在原来基值空间下的阈值
$$
tmin = m_0 - t,\quad tmax = x_0 - t.
$$
这样处理后，比较 $pmin[k]+t$ 与 $m_0$，就等价于比较 $pmin[k]$ 与 $tmin$；同理，比较 $pmax[k]+t$ 与 $x_0$，就等价于比较 $pmax[k]$ 与 $tmax$。本质就是：懒标记先放一边，比较的时候换成基值空间里的阈值。后面也会方便很多（算是一个小 trick 吧）。

接下来先把分界点二分出来。因为 `pmin[1..sz]` 单调不增，所以可以二分找第一个使 $pmin[p]<tmin$ 的位置 $p$；若没有这样的索引，则 $p=sz+1$。同理，`pmax[1..sz]` 单调不减，可以二分找第一个使 $pmax[q]>tmax$ 的位置 $q$；若没有则 $q=sz+1$。直观上就是：所有 $k<p$ 都有 $pmin[k]+t\ge m_0$，所有 $k<q$ 都有 $pmax[k]+t\le x_0$。

对于一个整块，它内部的前缀信息都是基于初始值预处理好的，所以我们可以直接用 `pmin`、`pmax` 这些数组，再配合 `t` 来算。接下来根据 $p,q$ 把前缀索引分成四类，分别计算贡献。定义
$$
e1 = \min(p-1,\,q-1),\quad l4 = \max(p,\,q).
$$
假设索引从 $1$ 到 $sz$，四类如下：

- **类 A**：$k=1..e1$。对于这些 $k$，同时满足 $pmin[k]+t \ge m_0$ 且 $pmax[k]+t \le x_0$。所以
  $\min(m_0,pmin[k]+t)=m_0$，$\max(pmax[k]+t,x_0)=x_0$。每个前缀贡献 $m_0\times x_0$。总贡献为
  $$
  ((e1\ge1)?(ull)e1*(ull)m_0*(ull)x_0:0).
  $$
- **类 B**：若 $q\le p-1$，则 $k=q..p-1$。这些前缀有 $pmin[k]+t \ge m_0$，但 $pmax[k]+t > x_0$，所以贡献为 $m_0\times(pmax[k]+t)$。把这些 $pmax[k]$ 的和用 `smax` 预处理求和：
  $$
  m_0\cdot\sum_{k=q}^{p-1}(pmax[k]+t)
  =m_0\cdot\big((smax[p-1]-smax[q-1])+t\cdot(p-1-q+1)\big).
  $$
- **类 C**：若 $p\le q-1$，则 $k=p..q-1$。这些前缀有 $pmin[k]+t < m_0$，但 $pmax[k]+t \le x_0$，所以贡献为 $x_0\cdot(pmin[k]+t)$：
  $$
  x_0\cdot\sum_{k=p}^{q-1}(pmin[k]+t)
  =x_0\cdot\big((smin[q-1]-smin[p-1])+t\cdot(q-1-p+1)\big).
  $$
- **类 D**：$k=l4..sz$（若 $l4\le sz$）。这些前缀同时满足 $pmin[k]+t < m_0$ 且 $pmax[k]+t > x_0$，于是每项贡献是 $(pmin[k]+t)\times(pmax[k]+t)$。展开并用预处理和来求和：
  $$
  \sum_{k=l4}^{sz}(pmin_k pmax_k)+t\sum_{k=l4}^{sz}(pmin_k+pmax_k)+t^2\cdot(sz-l4+1),
  $$
  即
  $$
  (sans[sz]-sans[l4-1])+t\big((smin[sz]-smin[l4-1])+(smax[sz]-smax[l4-1])\big)+t^2\cdot(sz-l4+1).
  $$

把上述四部分加起来就是 `tot`。代码中就是按这四类分别加和的。这里看着有四类，其实无非就是：有的前缀最小值已经比 $m_0$ 小，有的前缀最大值已经比 $x_0$ 大，分情况把该乘 $m_0$、该乘 $x_0$、以及两个都要乘的部分分别求和（是不是很简单！）。

#### 更新返回的 $m$、$x$
块的最小基值是 $pmin[sz]$，最大基值是 $pmax[sz]$（都是基值，不含 `tg`），因此实际块内最小/最大是 $pmin[sz]+t$ 与 $pmax[sz]+t$。更新为
$$
nm=\min(m_0,\;pmin[sz]+t),\quad nx=\max(x_0,\;pmax[sz]+t).
$$
返回 `{tot,nm,nx}`。

## 时间复杂度与正确性说明
两次二分各 $O(\log sz)$，其余都是常数次预处理数组的区间求和，所以总体 $O(\log sz)$。
这里能用二分和前缀和快速算，靠的是 `pmin` 单调不增、`pmax` 单调不减：`pmin` 随着前缀变长只会变小或不变，`pmax` 只会变大或不变，所以可以直接二分找分界点。

**注意代码里使用 `ull` 做最终和，利用了自然溢出，顺便就取完模了。**
## 参考代码实现

**talk is cheap,show me the code!!!**

```cpp
#include<bits/stdc++.h>
#define ull unsigned long long
#define ll long long
using namespace std;
const ll inf=500,mxn=2e5+10;
ll n,q,op,l,r,v,a[mxn];
struct longans{
	ull a;
    ll b,c;
};
struct bk{
    ll l,r,sz,sv,tg,a[inf],pmin[inf],pmax[inf],smin[inf],smax[inf];
    ull sans[inf];
    bool hs;
    void build(){
        sz=r-l+1,pmin[0]=pmax[0]=0,smin[0]=smax[0]=sans[0]=0;
        ll v;
        for(ll i=1;i<=sz;i++) v=a[i-1],pmin[i]=(i==1?v:min(pmin[i-1],v)),pmax[i]=(i==1?v:max(pmax[i-1],v)),smin[i]=smin[i-1]+(ull)pmin[i],smax[i]=smax[i-1]+(ull)pmax[i],sans[i]=sans[i-1]+(ull)pmin[i]*(ull)pmax[i];
        hs=tg=sv=0;
    }
    inline void push(){
        for(ll i=0;i<sz;i++) a[i]=(hs?sv:a[i])+tg;
        build();
    }
    inline longans askbl(ll m0,ll x0) {
        if(sz==0) return {0,m0,x0};
        if(hs){
            ll nwn=min(m0,v),nwx=max(v,x0);
            return {(ull)nwn*nwx*sz,nwn,nwx};
        }
        else{
            ll t=tg,tmin=m0-t,tmax=x0-t,p,q;
            {ll l=1,r=sz+1;
                while(l<r){
                    ll mid=(l+r)/2;
                    (pmin[mid]<tmin)?r=mid:l=mid+1;
                }
                p=l;}
            {ll l=1,r=sz+1;
                while(l<r){
                    ll mid=(l+r)/2;
                    (pmax[mid]>tmax)?r=mid:l=mid+1;
                }
                q=l;}
            ll e1=(p-1<q-1?p-1:q-1),l4=(p>q?p:q);
            ull tot=((e1>=1)?(ull)e1*(ull)m0*(ull)x0:0)+((q<=p-1)?(ull)m0*((ull)(smax[p-1]-smax[q-1])+(ull)t*(ull)(p-1-q+1)):0)+((p<=q-1)?(ull)x0*((ull)(smin[q-1]-smin[p-1])+(ull)t*(ull)(q-1-p+1)):0)+((l4<=sz)?((ull)(sans[sz]-sans[l4-1])+(ull)t*((ull)(smin[sz]-smin[l4-1])+(ull)(smax[sz]-smax[l4-1]))+(ull)t*(ull)t*(ull)(sz-l4+1)):0);
            ll nm=(m0<pmin[sz]+t?m0:pmin[sz]+t),nx=(x0>pmax[sz]+t?x0:pmax[sz]+t);
            return {tot,nm,nx};
        }
    }
};
inline void add(ll l,ll r,ll v,bk blks[],ll bsz,ll nb){
    ll bl=l/bsz,br=r/bsz;
    for(ll i=bl;i<=br;i++){
        if((i==bl)||(i==br)){
            blks[i].push();
            ll lid=(l>blks[i].l?l:blks[i].l),rid=(r<blks[i].r?r:blks[i].r);
            for(ll j=lid;j<=rid;j++) blks[i].a[j-blks[i].l]+=v;
            blks[i].build();
        }
        else (blks[i].hs)?blks[i].sv+=v:blks[i].tg+=v;
    }
    return;
}
inline void Set(ll l,ll r,ll v,bk blks[],ll bsz,ll nb){
    ll bl=l/bsz, br=r/bsz;
    for(ll i=bl;i<=br;i++){
        if((i==bl)||(i==br)){
            blks[i].push();
            ll lid=(l>blks[i].l?l:blks[i].l),rid=(r<blks[i].r?r:blks[i].r);
            for(ll j=lid;j<=rid;j++) blks[i].a[j-blks[i].l]=v;
            blks[i].build();
        }
        else blks[i].hs=1,blks[i].sv=v,blks[i].tg=0;
    }
    return;
}
inline ull qry(ll l,ll r,bk blks[],ll bsz,ll nb){
    ll cm=9e18,cx=-9e18,bl=l/bsz,br=r/bsz;
    ull ans=0;
    for(ll i=bl;i<=br;i++){
        if((i==bl)||(i==br)){
            blks[i].push();
            ll lid=(l>blks[i].l?l:blks[i].l),rid=(r<blks[i].r?r:blks[i].r);
            for(ll j=lid;j<=rid;j++){
                ll v=blks[i].a[j-blks[i].l];
                cm=(cm<v?cm:v),cx=(cx>v?cx:v),ans+=(ull)cm*(ull)cx;
            }
        }
        else{
            longans res=blks[i].askbl(cm,cx);
            ans+=res.a,cm=res.b,cx=res.c;
        }
    }
    return ans;
}
signed main(){
    ios::sync_with_stdio(0);
    cin>>n>>q;
    for(ll i=0;i<n;i++) cin>>a[i];
    ll bsz=sqrtl(n),nb=(n+bsz-1)/bsz;
    bk blks[inf];
    for(ll i=0;i<nb;i++) {
        ll l=i*bsz,r=(i==nb-1?n-1:(i+1)*bsz-1);
        blks[i].l=l,blks[i].r=r,blks[i].sz=r-l+1;
        for(ll j=0;j<blks[i].sz;j++) blks[i].a[j]=a[l+j];
        blks[i].build();
    }
    for(ll i=0;i<q;i++){
        cin>>op;
        if(op==1) cin>>l>>r>>v,l--,r--,add(l,r,v,blks,bsz,nb);
        else if(op==2) cin>>l>>r>>v,l--,r--,Set(l,r,v,blks,bsz,nb);
        else{
            cin>>l>>r,l--,r--;
            cout<<qry(l,r,blks,bsz,nb)<<"\n";
        }
    }
    return 0;
}
```
此题解因为种种原因，被搁置了许久，趁着 csp-s 刚刚考完，赶紧来把题解给补完了。文章较长，感谢管理员的审核！本文撰写不易，还是希望可以对你有帮助吼 QWQ~~

对了，如果我的讲解有问题，还请 dalao 们指出，有问题的话也可以通过私信或评论询问我哦！
