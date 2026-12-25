## 0

只会两个 log 无脑做法，输完了。

## 1

（先大概考虑一下暴力贪心咋做，记还没删去的左边的树为 $L_i$，右边的树为 $R_i$，每次找 $\max\{a_i-a_{L_i}-b_i,a_{R_i}-a_i-b_i\}$，如果它大于等于零就可以删掉。也就是对于固定的区间，能够删掉哪些树是固定的。）

套路地离线，对 $r$ 扫描线，记此时的右端点为 $i$。

发现当 $i$ 固定时，一个位置 $j$（$1\le j\le i$）能否被删掉，关于左端点 $l$ 是有单调性的，当 $l$ 小于某个数的时候 $j$ 一定能够删去 $j$，否则一定不能删去。

感性理解一下，左端点越小，就越有可能在左边空出更大的地，并且如果对于 $l$ 已经能够删掉 $j$ 了，对于 $l-1$ 也一定能够删掉它。

记 $f_j$ 为当 $l\le f_j$ 时能够删去 $j$，区间 $[l,r]$ 的答案即为 $i=r$ 时的 $\sum_{l\le j\le r}[f_j\ge l]$。

## 2

我们尝试发掘 $f_j$ 的性质（显然 $f_j\le j$）：

当 $i$（右端点）增大时，对于一个 $j$，$f_j$ 一定不会减小。进一步地，$f_j$ 至多只有两个取值，其中一个为 $j$。

$i$ 右移的这个过程对于 $j$ 来说可能是，刚开始只能向左边倒，直到 $i$ 到达某个位置后，$j$ 可以向右边倒了；并且向左边的情况里 $f_j$ 不变，向右倒的情况里 $f_j=j$。

于是所有 $f_j$ 的修改次数为 $O(n)$，所以求出来 $i$ 右移时哪些 $f_j$ 可以向右倒了，把它们变成 $j$ 的复杂度可能是可以接受的。

容易发现右端点的 $f_i=\min_{a_i-b_i+1\le a_k\le a_i}f_k$，二分 $k$ 求区间最小值即可。

考虑 $f_j$ 能够向右倒的条件：

一个是 $a_j+b_j\le a_{i+1}$，显然需要足够的空地。

另一个，记 $g_j=\min_{j\le k\le i}f_k$，即 $f_j$ 的后缀最小值，需要满足的是 $g_{j+1}>j$，（事实上因为 $f_{j+1}\le j+1$，这个条件相当于 $g_{j+1}=j+1$），即需要删掉 $j$ 后面的所有树，并且删掉它们不需要先删掉 $j$。

使用线段树维护这个两个信息：

因为 $a_{i+1}$ 递增，对 $a_j+b_j$ 建小根堆，不断找满足第一个条件的 $j$，在线段树中激活 $j+1$；

线段树每次找出激活的点中 $g_j-j$ 的最大值，如果它等于零，就令 $f_{j-1}=j-1$，并失活 $j$。

但是我们不需要真正地求 $g_j-j$ 的最大值，只需要找到 $g_j-j=0$ 的 $j$ 中最靠右的那个就够了。

考虑在线段树上维护节点区间最小值，区间内是否有 $g_j-j=0$，以及这其中最靠右的 $j$。分别记为 $p,o,w$（？）。

在 `Pushup` 的时候，如果右子树 $o=1$，可以直接继承右子树；否则考虑把右子树的 $p$ 和左子树的 $w$ 中取更小的那个，记为 $x$，然后判断 $[x,mid]$ 的最小值是否 $=x$，如果相等就把 $x$ 作为 $w$，否则 $o=0$。（左子树的，右子树的，还有本身的可能有点写得不清楚？）

正确性显然（？反正过拍了就是对的（？））。右子树没有合法的 $w$，显然 $w$ 不会比左子树的 $w$ 和右子树的 $p$ 更大。如果 $\min f_{[x,mid]}=x$，那么 $x$ 一定是最靠右的；否则 $x$ 不合法，此时一定没有合法的点，如果有，它一定在之前被取出去了（？感觉假完了），所以不需要考虑。

这里我直接每次 `Pushup` 都求了一遍区间最小值，所以变成了两个 $\log$。精细实现应该可以做到一个 $\log$。

## 3

现在只需要求出来 $\sum_{l\le j\le r}[f_j\ge l]$ 就可以了。

把询问拆成两个前缀的差分，然后所有修改和询问就变成了三维偏序，直接 cdq 分治即可。

具体地，对时间轴分治，左右两边对下标轴排序，把值丢到 BIT 里面，考虑左半边的修改对右半边的查询的影响即可。

总时间复杂度 $O(n\log^2n)$，其中因为我的写法比较猎奇（？），cdq 分治的部分拆出来了一堆点，点数可能达到了惊人的 3e6 左右。但是！卡了卡常数就过了！最慢的点 1.76s。

## 4

本来写了一坨东西，以为非常长，但是改改改竟然 4k 都不到。

:::info[代码]
```cpp
#include<bits/stdc++.h>
constexpr int rSiz=1<<21;
char rBuf[rSiz],*p1=rBuf,*p2=rBuf;
#define gc() (p1==p2&&(p2=(p1=rBuf)+fread(rBuf,1,rSiz,stdin),p1==p2)?EOF:*p1++)
template<class T>void rd(T&x){
	char ch=gc();
	for(;ch<'0'||ch>'9';ch=gc());
	for(x=0;ch>='0'&&ch<='9';ch=gc())
		x=(x<<1)+(x<<3)+(ch^48);
}
constexpr int _=5e5+5,inf=1e9;
int n,m,q,a[_],b[_],ans[_];
std::vector<std::pair<int,int> >c[_];
std::priority_queue<std::pair<int,int> >qu;
struct query{int i,x,p,o,v;}d[_<<3],e[_<<3];
#define mid ((l+r)>>1)
namespace S{
    bool h[_];
    struct node{int val,mx,pos;}t[_<<2];
    void Bld(int x,int l,int r){
        t[x]={n+1,0,l};if(l==r)return;
        Bld(x<<1,l,mid);Bld(x<<1|1,mid+1,r);
    }
    int Qry(int x,int l,int r,int L,int R){
        if(L<=l&&r<=R)return t[x].val;
        int val=_;
        if(L<=mid)val=Qry(x<<1,l,mid,L,R);
        if(R>mid)val=std::min(val,Qry(x<<1|1,mid+1,r,L,R));
        return val;
    }
    void Pup(int x,int l,int r){
        t[x].val=std::min(t[x<<1].val,t[x<<1|1].val);
        t[x].mx=0;
        if(t[x<<1|1].mx)t[x].mx=1,t[x].pos=t[x<<1|1].pos;
        else if(t[x<<1].mx){
            int p=std::min(t[x<<1|1].val,t[x<<1].pos);
            if(l<=p&&h[p]){
                int v=Qry(x<<1,l,mid,p,mid);
                if(v==p)t[x].mx=1,t[x].pos=p;
            }
        }
    }
    void Chg(int x,int l,int r,int w,int v){
        if(l==r){
            if(t[x].val&&t[x].val<=n)d[++m]={0,w,t[x].val,1,-1};
            if(v)d[++m]={0,w,v,1,1};
            t[x].val=v;t[x].mx=0;
            if(h[l]&&v==l)t[x].mx=1;
            return;
        }
        if(w<=mid)Chg(x<<1,l,mid,w,v);
        else Chg(x<<1|1,mid+1,r,w,v);
        Pup(x,l,r);
    }
    void Upd(int x,int l,int r,int w,int v){
        if(l==r){
            if(v&&t[x].val==l)t[x].mx=1;
            else t[x].mx=0;
            h[l]=v;return;
        }
        if(w<=mid)Upd(x<<1,l,mid,w,v);
        else Upd(x<<1|1,mid+1,r,w,v);
        Pup(x,l,r);
    }
}
namespace C{
    int t[_];
    void Chg(int x,int v){for(;x;x-=x&-x)t[x]+=v;}
    int Qry(int x){int v=0;for(;x<=n;x+=x&-x)v+=t[x];return v;}
    void Clr(int x){for(;x;x-=x&-x)t[x]=0;}
    void solve(int l,int r){
        if(l==r)return;
        solve(l,mid);solve(mid+1,r);
        for(int i=l,j=mid+1;j<=r;++j){
            for(;i<=mid&&d[i].x<=d[j].x;++i)if(d[i].o&1)Chg(d[i].p,d[i].v);
            if(~d[j].o&1)ans[d[j].i]+=Qry(d[j].p)*d[j].v;
        }
        for(int i=l;i<=mid;++i)if(d[i].o&1)Clr(d[i].p);
        int x=l,y=mid+1,i=l;
        for(;x<=mid&&y<=r;){
            if(d[x].x<d[y].x)e[i++]=d[x++];
            else e[i++]=d[y++];
        }
        for(;x<=mid;)e[i++]=d[x++];
        for(;y<=r;)e[i++]=d[y++];
        for(int i=l;i<=r;++i)d[i]=e[i];
    }
}
int main(){
	rd(n),rd(q);
	for(int i=1;i<=n;++i)rd(a[i]),rd(b[i]);
	for(int i=1,l,r;i<=q;++i)rd(l),rd(r),c[r].push_back({l,i});
	a[0]=a[1];a[n+1]=a[n];
    S::Bld(1,1,n);
	for(int i=1;i<=n;++i){
        int j=std::lower_bound(a,a+n+2,a[i]-b[i]+1)-a;
        if(a[i]+b[i]<=a[i+1]||a[i]-b[i]>=a[i-1])S::Chg(1,1,n,i,i);
        else if(j&&j<i){
            int v=S::Qry(1,1,n,j,i-1);
            S::Chg(1,1,n,i,v);
        }
        else S::Chg(1,1,n,i,0);
		qu.push({-(a[i]+b[i]),i});
		for(int p;!qu.empty()&&-qu.top().first<=a[i+1];){
			p=qu.top().second;qu.pop();
            S::Upd(1,1,n,p+1,1);
		}
		for(;S::t[1].mx;){
			int p=S::t[1].pos;
            S::Upd(1,1,n,p,0);
            S::Chg(1,1,n,p-1,p-1);
		}
		for(std::pair<int,int>pr:c[i]){
            int p=pr.first,o=pr.second;
            d[++m]={o,p-1,p,2,-1};
            d[++m]={o,i,p,2,1};
        }
	}
    // for(int i=1;i<=m;++i){
    //     if(d[i].o&1)printf("C %d %d %d\n",d[i].x,d[i].p,d[i].v);
    //     else printf("Q %d %d %d %d\n",d[i].i,d[i].x,d[i].p,d[i].v);
    // }
    C::solve(1,m);
    for(int i=1;i<=q;++i)printf("%d\n",ans[i]);
}
```
:::
