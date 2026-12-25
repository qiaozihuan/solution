Solution of P9200 「GMOI R2-T3」粒子环游

## 解题思路

难得质量不错的题！在 @JLGxy 神仙的帮助下想出了这道题的 key observation！

因为第 $n+1$ 个点插入的位置和开始位置两个变量都在变化，考虑固定枚举一个，另一个使用数据结构优化。

发现固定开始节点，$n+1$ 节点上变化的信息很多，所以考虑：固定枚举 $n+1$ 号节点，尝试使用数学推导或数据结构求得最优的开始位置。

下面是一些约定。

令 $sum_i$ 表示从起点走到节点 $i$ 一路上的电荷量代数和，即 $\sum\limits_{j=s}^i e_i$。不难发现，最后求得的答案就是：

$$
\sum\limits_{i=1}^{n+1} |sum_i|\times c_i
$$

令 $s_i$ 表示从**节点 $1$** 开始，一路走到 $i$ 的电荷量代数和。特别地，因为题目保证 $\sum e_i=0$，设起点为 $p$ 节点，当 $i\le p$ 时，$s_i$ 表示为从点 $i$ 走到 $p$ 的电荷量代数和的相反数。显然这样定义之后**数值上等价**。事实上，这里的正负是无关紧要的，详见下面解释。

我们可以将答案转化为：

$$
\sum\limits_{i=1}^{n+1} |s_i-s_p|\times c_i
$$

发现式子中的绝对值符号很难代数处理，考虑进行转换为**几何意义**。

不难发现，上述式子的几何意义就是：在数轴上，有 $n+1$ 个点，每个点有点权 $c_i$。我们要选择一个点为中心点，使得**所有点到这个中心点的加权距离和最小**。进而，我们可以将点权转化成 $c_i$ 个重复的点，使得每个点的点权都为 $1$，这样，就可以以 $\sum c_i$ 个点的代价换取考虑点权的代价。

通过上述方法消去点权，问题就变成了：在数轴上，有 $\sum c_i$ 个点，我们要选择一个中心点，使得**所有点到这个点的距离和最小**。发现这是一个初中数学问题，中心点的最优选取已经是**选位于中心的点**，即大小排序后第 $\lceil\dfrac{\sum c_i}{2}\rceil$ 个点。

考虑每次枚举 $n+1$ 点位置，我们都可以求出上面这个代数和。我们把比“中心点大的点”（称为“大点”）和“比中心点小的点”（称为“小点”）分开考虑。具体地，在考虑大点时，我们设 $sz$ 为大于中心点的点数， $idsum$ 为他们到中心点距离之和，$sum$ 表示他们在数轴上表示的数的和，$mid$ 为中心点在数轴上代表的数，这些大点的贡献为：

$$
idsum=sum-sz\times mid
$$

比中心点小的点同理统计，有

$$
idsum=sz\times mid-sum
$$

我们使用线段树维护每个位置上的点个数 $sz$ 和这些点各自下标（几何意义：数轴上表示的点）的和 $sum$。具体地，我们开值域线段树（值域后面有说明，动态开点），每个区间 $[l,r]$ 表示在数轴上区间 $[l,r]$ 内的点的信息。

我们可以先在线段树上找到大小正好在正中间的点，之后执行询问操作即可。

注意 $\sum c_i$ 的值域是 $[-2.5\times 10^{10},2.5\times 10^{10}]$，需使用动态开点线段树。

现在考虑在更改 $n+1$ 点位置时，线段树和 $s$ 数组怎样变化。当我们把 $i$ 位置上的 $n+1$ 号点和在 $i-1$ 位置上的点互换位置时，不难发现，变化的只有 $s_{i-1},s_i$ 两个数据。具体地，令 $s'$ 表示变动后的 $s$ 数组，$e'$ 表示变动后的 $e$ 数组，有

$$
\begin{cases}
s_{i-1}=s_{i-2}+e_{i-1}\\
s_i=s_{i-1}+e_i\\
s'_{i-1}=s_{i-2}+e'_{i-1}\\
s'_i=s'_{i-1}+e'_i
\end{cases}
$$

直接更改一下，记得在改之前先把线段树上的值减去，之后再加上改的值就好啦~

这样，枚举 $n+1$ 号点的位置复杂度为 $O(n)$，线段树维护信息复杂度为 $O(\log \omega)$，其中 $\omega=5\times 10^{10}$ 为值域，总时间复杂度为 $O(n\log\omega)$，空间复杂度为 $O(n\log \omega)$，带多倍常数。开 -O2 优化大约需要 850ms。

呜呜呜。可能并没有讲得很明白，可以参考一下代码和注释喵！

## 参考代码

```cpp
#include<iostream>
#include<cstdio>
using namespace std;
#define MAXN 250005
#define Max 25000000000
#define ls tree[p].lson
#define rs tree[p].rson
typedef long long ll;
typedef pair<ll,ll> pll;
int n,root;
ll c[MAXN],e[MAXN],s[MAXN],sumc,ans=__INT64_MAX__;
pll operator+(pll x,pll y){
    return {x.first+y.first,x.second+y.second};
}
namespace sgt{
    struct node{
        int lson,rson;
        ll sz,sum;
    }tree[MAXN*50];//空间记得开大，动态开点
    int tot=0;
    void update(int p){//上传信息
        tree[p].sz=tree[p].sum=0;
        if(ls){
            tree[p].sz+=tree[ls].sz;
            tree[p].sum+=tree[ls].sum;
        }
        if(rs){
            tree[p].sz+=tree[rs].sz;
            tree[p].sum+=tree[rs].sum;
        }
    }
    void modify(int &p,ll l,ll r,ll goal,ll k){//修改操作，在 goal 位置加上 k 个点
        if(!p) p=++tot;
        if(l==r){
            tree[p].sz+=k;
            tree[p].sum+=1ll*k*l;
            return;
        }
        ll mid=(l+r)>>1;
        if(goal<=mid) modify(ls,l,mid,goal,k);
        else modify(rs,mid+1,r,goal,k);
        update(p);
    }
    pll query(int p,ll l,ll r,ll ql,ll qr){//询问操作，pair 中第一项为 sz，第二项为 sum
        if(!p) return {0,0};
        if(ql<=l&&qr>=r) return {tree[p].sz,tree[p].sum};
        ll mid=(l+r)>>1;
        pll ans={0,0};
        if(ql<=mid) ans=ans+query(ls,l,mid,ql,qr);
        if(qr>mid) ans=ans+query(rs,mid+1,r,ql,qr);
        return ans;
    }
    ll findmid(int p,ll l,ll r,ll k){//找第 k 小
        if(!p) return 0;
        if(l==r) return l;
        ll mid=(l+r)>>1;
        if(tree[ls].sz>=k) return findmid(ls,l,mid,k);
        return findmid(rs,mid+1,r,k-tree[ls].sz);
    }
}
inline int read(){
    int w=0,f=1;
    char ch=getchar();
    while(!isdigit(ch)){
        if(ch=='-') f=-1;
        ch=getchar();
    }
    while(isdigit(ch)){
        w=w*10+ch-'0';
        ch=getchar();
    }
    return w*f;
}
int main(){
    n=read();
    for(int i=1;i<=n+1;i++){
        c[i]=read();
        sumc+=c[i];
    }
    for(int i=1;i<=n;i++){
        e[i]=read();
        e[n+1]-=e[i];
    }
    for(int i=1;i<=n+1;i++) s[i]=s[i-1]+e[i];//计算 s 数组
    for(int i=1;i<=n+1;i++){
        sgt::modify(root,-Max,Max,s[i],c[i]);//预处理，先把信息放进去
    }
    for(int i=n+1;i;i--){
        ll l=sgt::findmid(root,-Max,Max,(sumc+1)/2);//找到中心点所表示的数
        pll ar=sgt::query(root,-Max,Max,l+1,Max);//找到在中心点左侧的信息
        pll al=sgt::query(root,-Max,Max,-Max,l-1);//右侧
        ll cnt=ar.second-ar.first*l+al.first*l-al.second;//计算当前位置的答案
        ans=min(ans,cnt);//答案取最小值
        if(i>1){//更改 n+1 号点的位置
            sgt::modify(root,-Max,Max,s[i],-c[i]);//先撤销原信息
            sgt::modify(root,-Max,Max,s[i-1],-c[i-1]);
            swap(e[i],e[i-1]);//交换和更改信息
            swap(c[i],c[i-1]);
            s[i-1]=s[i-2]+e[i-1];
            s[i]=s[i-1]+e[i];
            sgt::modify(root,-Max,Max,s[i],c[i]);//加上更改后的信息
            sgt::modify(root,-Max,Max,s[i-1],c[i-1]);
        }
    }
    printf("%lld",ans);
    return 0;
}
```
