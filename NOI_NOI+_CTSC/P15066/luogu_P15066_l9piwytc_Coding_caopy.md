### **此题解提供一种在线做法，且因为笔者只会写线段树，所以这篇题解只有线段树。**

之所以有这篇题解 感谢[cool_milo](https://www.luogu.com.cn/user/254688)，他在我写了一道青题题解后的原话是‘但是下次能不能做点难题’，感谢[hsy1012](https://www.luogu.com.cn/user/4847)，她说做题不要先看题解，于是[Bob1108](https://www.luogu.com.cn/user/981437)说那不就是随机跳题么，然后我就随机跳到了这道题，又因为[lique00](https://www.luogu.com.cn/user/1794650)对我的线段树爱好启蒙和对离线做法的唾弃让我发现了在线做法并投稿（os:这玩意能发出去么）。

注：以下的题解中，`lhs` 指 左区间， `rhs` 指右区间。

### 读题，然后破防

看到题的第一瞬间：给定区间 $[l,r]$ 求 $\operatorname{sum}[l;r]* \operatorname{gcd}[l;r]$ ，这不是线段树板子题么，怎么评紫？？？ 

定睛一看 ，找出所有对 ($tl;tr$) 中 $\operatorname{sum}[tl;tr] \times \operatorname{gcd}[tl;tr]$ 的最大值，哦莫，废了。

~~笔者跑了，完结撒花（不是）。~~

### 线段树の解析

首先此题暴力必然一定不可做，于是我们考虑一些特殊的性质。又发现我们需要查找的其实是 $\operatorname{sum}*\gcd$ 而区间和其实性质显然，所以考虑 $\gcd$ 的性质。

当 $\gcd$ 发生变化时，新 $\gcd$ 至少会除以 $2$ ，所以不同 $\gcd$ 的数量最多为 $ O(\log$ $\max_{1 \le i \le n} a_i)$ 。

前文又提到，笔者只会写线段树，所以我们考虑线段树怎么实现。

#### 线段树节点维护什么

我现在毫不犹豫的告诉你，可以直接砍出答案！

对于线段树中的一个节点 tree_node ，设它代表区间 `[L,R]`，首先它必然需要维护以下信息：

```cpp
int gc;
ll sum,ans;
```

分别表示整个区间 `[L,R]` 的 $\gcd$ ，$\operatorname{sum}$ ，以及该区间所有子区间的最大值。

然后为了方便，另外还维护两个状态数组：

```cpp
struct node{//只是为了数组造出来的结构体
    int gc;ll sum;
    node(int _gc=0,ll _sum=0):gc(_gc),sum(_sum){}
};

.......

std::vector<node>pre,suf;
```

详细解释下这两个啥意思，也是本代码的核心。

`pre` 表示当前区间所有前缀的状态。

我们设一个状态：`(gc,sum)` 为存在一个前缀使得
它的 $\gcd$ 为 `gc` ； 所有 $\gcd$ 等于 `gc` 的前缀中，最大的区间和为 `sum`。

`suf` 表示当前区间所有后缀的状态，和前缀同理。

我们前文已经提到，$\gcd$ 的变化数是至多 $ O(\log$ $\max_{1 \le i \le n} a_i)$ 的，因为我们要维护的是 $\operatorname{sum}[tl;tr] \times \operatorname{gcd}[tl;tr]$ 的最大值，且有 $\forall a_i>0$ 。所以显然的，对于相同的 $\gcd$ 状态，保留较大的区间和与选择更长的区间是等价的。

于是使用 `push_node` 完成这个操作，代码如下。

```cpp
inline void push_node(std::vector<node>&v,int ng,ll s){
    if(!v.empty()&&v.back().gc==ng)//只查back是因为同 gcd 的状态会连续出现
      v.back().sum=std::max(v.back().sum,s);
    else v.push_back({ng,s});
}
```
#### 线段树节点如何合并

不就一个 `pushup` 简单相加么？哎，原来使用了重载运算符，哎，原来`operator+` 写了怎么多！！！！

刚刚我们维护了区间的前缀和后缀，所以合并是具有**方向性**的，一定要注意（调了很久，我，自己造的样例过不去的屑）。

$\gcd$ 是好维护的，区间和也是好维护的，这个应该显然。

区间的答案 ans 也不是非常难，如果做过其他线段树逆天 `pushup` 题都应该知道比较套路，左区间，左右交，右区间取 $\max$ 这样水。左右区间直接继承，左右交就需要稍微操作下，因为我们维护了后缀和前缀，所以其实任何一个左右交区间，都可以表示为`lhs的一个后缀 + rhs的一个前缀` ，又因为 $\gcd$ 其实很快，所以直接暴力枚举 `lhs.suf 和 rhs.pre`算答案就行。

前后缀个人认为稍麻烦，但是思路和 ans 类似。

我们知道新区间的前缀有两种类型。

1. 前缀完全位于左区间，此时直接继承左区间的前缀状态
2. 前缀覆盖整个左区间，并延伸到右区间，此时前缀可以表示为```lhs + rhs的一个前缀```，枚举并进行操作。

代码如下。

```cpp
for(auto x:rhs.pre)
    res.push_node(res.pre,gcd(gc,x.gc),sum+x.sum);
```

后缀就与前缀完全对称了，后缀完全位于右区间或覆盖整个右区间并延伸到左区间，代码也差不多。


#### 线段树的建树和查询

这个比较套路吧，和普通的线段树其实差不多捏。只是注意 `build` 内部初始值的设置以及因为合并具有方向性，必须使用`lhs+rhs`，以及判一下左右区间是否有，不然可能出现奇怪的问题。


#### 线段树复杂度分析

设每个前缀或后缀中的状态数量为 $K$ 。

设 $V=\max_{1 \le i \le n} a_i$

由 $\gcd$ 的性质可知 $K=O(\log V)$ ,因此一次节点合并需要 $O(K^2)$,所以线段树建树复杂度为 $O(n \log^2 V)$

一次查询最多合并 $O(\log n)$ 个节点，因此单次查询复杂度为 $O(\log n$ $\log^2 V)$ .

总复杂度 $O(n\log^2 V+ q\log n\log^2 V)$ ，但跑起来还是很快的，~~重点是它在线啊！！！~~

哎，真正の完结撒花，喵喵喵，还有不懂的看看代码吧。

### AC code

```cpp
//忠誠老實
//為民而流血，為己而流淚，鄭洞囯將軍
//C++17 O2 2.95KB 6.55s 94.44MB
//by:coding_caopy 
#include<bits/stdc++.h>
typedef long long ll;
const int N=2e5+5;
namespace IO{ //lique00神经快读
    #define CH getchar_unlocked
    #define PUT putchar_unlocked
    template<typename T>
    inline T read(){
        T f=1,x=0;
        char c=CH();
        while(c<'0'||c>'9'){
            if(c=='-')f=-1;
            c=CH();}
        while(c>='0'&&c<='9'){
            x=(x<<1)+(x<<3)+(c^'0');
            c=CH();}
        return f*x;
    }
    template<typename T>
    inline void write(T x){
        if(x==0){PUT('0');return;}
        if(x<0){PUT('-');x=-x;}
        int sta[40],top=0;
        while(x){
            sta[top++]=x%10;
            x/=10;}
        while(top)PUT(sta[--top]+'0');
    }
    template<typename T>
    inline void print(T x){
        write(x);
        PUT('\n');
    }
}
using namespace IO;
int n,q;
int a[N];
inline int gcd(int a,int b){return b?gcd(b,a%b):a;}
struct node{//朴实无华的node
    int gc;ll sum;
    node(int _gc=0,ll _sum=0):gc(_gc),sum(_sum){}//置空
};
struct tr_node{//朴实有华的线段树节点
    int gc;
    ll sum,ans;
    std::vector<node>pre,suf;
    tr_node():gc(0),sum(0),ans(0){}//置空
    inline void push_node(std::vector<node>&v,int ng,ll s){
      if(!v.empty()&&v.back().gc==ng)
        v.back().sum=std::max(v.back().sum,s);//相同gcd长度加起来
        else v.push_back({ng,s}); //不同的再开一个新节点}
    tr_node operator+(const tr_node &rhs)const{
    //此节点本身为左区间，执行合并操作，其实应该也可以扔pushup里，看个人习惯
        tr_node res;
        res.gc=gcd(gc,rhs.gc);
        res.sum=sum+rhs.sum;
        res.ans=std::max(ans,rhs.ans);//左右区间选
        for(auto x:suf)//左右交选
            for(auto y:rhs.pre)res.ans=std::max(res.ans,1LL*gcd(x.gc,y.gc)*(x.sum+y.sum)); 
        //处理前缀
        res.pre.reserve(pre.size()+rhs.pre.size());
        for(auto x:pre)res.push_node(res.pre,x.gc,x.sum);
        for(auto x:rhs.pre)res.push_node(res.pre,gcd(gc,x.gc),sum+x.sum);
        //处理后缀
        res.suf.reserve(suf.size()+rhs.suf.size());
        for(auto x:rhs.suf)res.push_node(res.suf,x.gc,x.sum);
        for(auto x:suf)res.push_node(res.suf,gcd(x.gc,rhs.gc),x.sum+rhs.sum);
        return res;
    }
};
struct Segment_Tree{
    int sz;
    tr_node tr[N<<2];
    void pushup(int p){tr[p]=tr[p<<1]+tr[p<<1|1];}
    void build_tr_node(int p,int l){//朴实无华的节点预处理，应该很好懂
        tr[p].gc=a[l];
        tr[p].sum=a[l];
        tr[p].ans=1LL*a[l]*a[l];
        tr[p].pre.push_back(node(a[l],a[l]));
        tr[p].suf.push_back(node(a[l],a[l])); }
    void build(int p,int l,int r){
        if(l==r){build_tr_node(p,l);return;}
        int mid=(l+r)>>1;
        build(p<<1,l,mid);build(p<<1|1,mid+1,r);
        pushup(p); 
    }//朴实无华的建树
    tr_node query(int p,int l,int r,int ql,int qr){//查询
        if(ql<=l&&r<=qr)return tr[p];
        int mid=(l+r)>>1;
        if(qr<=mid)return query(p<<1,l,mid,ql,qr);
        else if(ql>mid)return query(p<<1|1,mid+1,r,ql,qr);
        else return query(p<<1,l,mid,ql,qr)+query(p<<1|1,mid+1,r,ql,qr);
    }//朴实无华的query，但是如果有区间没有就不要贡献！！！
}sgt;
int main(){
    n=read<int>();q=read<int>();sgt.sz=n;
    for(int i=1;i<=n;i++)a[i]=read<int>();
    sgt.build(1,1,n);
    while(q--){ //朴实无华的在线
        int l=read<int>(),r=read<int>();
        print<ll>(sgt.query(1,1,n,l,r).ans);
    }
    return 0;
}
```
