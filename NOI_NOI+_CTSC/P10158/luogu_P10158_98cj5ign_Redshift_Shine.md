# [LSOT-2](https://www.luogu.com.cn/problem/P10158) 笼中鸟

## 题面

题面已经很底层了，真的。信我。

## 思路

显然操作 $1$ 和 $3$ 都是基本线段树操作，不会的请出门右转[线段树模板题1](https://www.luogu.com.cn/problem/P3372) 。

此处重点讲操作 $4$ ，因为出题人十分好心地允许第二个操作 $O(\sum (r-l) n\log n)$ 暴力（（（

实际上，我们可以将操作四的区间裁剪交换看作是交换**线段树上的几个节点**。

这个结论可以感性理解，因为在懒标记不存在的情况下，每一个线段树节点及其子树所存信息是相互独立的，可以进行方便的裁剪/连接。

显然，为了实现这个操作，我们不能使用 $2k(+1)$ 式静态线段树，需要动态开点以方便操作，具体如下：

```c++
struct st{
    ll val,tag;
    int lft,rgt;
}tr[N*20];
```

`lft` 和 `rgt` 分别代表该节点的左右节点。

如果一个节点**完全**处在在我们想要切换的区间内，直接利用引用切换两节点编号即可。

否则，**下传懒标记**，因为结论建立在我们所裁剪的节点的任何一个父亲都没有懒标记的条件之下。

核心代码如下。

```c++
void split(int& x,int& y,int l,int r,int lb,int rb){
    if(l>=lb and r<=rb){
        swp(x,y);
        return;
    }
    psh(x,l,r),psh(y,l,r);
    int mid=(l+r)>>1;
    if(lb<=mid)split(tr[x].lft,tr[y].lft,l,mid,lb,rb);
    if(rb>mid)split(tr[x].rgt,tr[y].rgt,mid+1,r,lb,rb);
    grb(x),grb(y);
}
```

~~这代码早在首 A 者半个小时前写完，结果因为懒标记下传多写了个 $1$ 痛失首A。呜呜呜~~
