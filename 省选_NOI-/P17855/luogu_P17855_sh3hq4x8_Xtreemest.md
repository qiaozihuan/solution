声明：本题解做法并非线性，仅供参考。

完全不会正解做法。

***

首先，“森林”的意义为滚木，因为完全可以把 $0$ 当成节点，并令 $a_0=0$，则所有点操作均取到 $0$ 的链。正确性显然。

因此，需要快速维护每一个被插入的链中没被取出的最大值，每次取出就删去这个最大值。

于是实现快速查询一点到根路径上的 $k$ 大值，再用堆维护即可。

对于求 $k$ 大值，注意到值域 $V$ 与 $m$ 同阶，于是按节点编号从小到大建可持久化线段树。

每个节点维护区间内元素个数。查询第 $k$ 大时，从值域右半部分开始统计元素个数，若右侧元素数不少于 $k$，则进入右侧；否则减去右侧数量后进入左侧。这样单次查询复杂度为 $O(\log V)$。具体的，因为在枚举 $i$ 时 $fa_i$ 已求出，因此更新时 $rt_i=update(fa_i,a_i)$。

:::info[code]
```cpp
int update(int p,int l,int r,int x){
    if(l==r){
        int old=0;
        if(p>lb) old=lf[p-lb];
        int idx=++ltot;
        lf[idx]=old+1;
        return lb+idx;
    }
    int u=++tot;
   __builtin_memcpy(mem+u*15,mem+p*15,16);
    ss(u,gs(p)+1);
    int len=(r-l+1)>>2;
    int m1=l+len-1;
    if(x<=m1){
        sc(u,0,update(gc(p,0),l,m1,x));
    }else if(x<=m1+len){
        sc(u,1,update(gc(p,1),m1+1,m1+len,x));
    }else if(x<=m1+2*len){
        sc(u,2,update(gc(p,2),m1+len+1,m1+2*len,x));
    }else{
        sc(u,3,update(gc(p,3),m1+2*len+1,r,x));
    }
    return u;
}
int query(int u,int l,int r,int k){
    if(l==r) return l;
    int len=(r-l+1)>>2;
    int m1=l+len-1;
    int c3=gc(u,3);
    int s3=gs(c3);
    if(k<=s3) return query(c3,m1+2*len+1,r,k);
    k-=s3;
    int c2=gc(u,2);
    int s2=gs(c2);
    if(k<=s2) return query(c2,m1+len+1,m1+2*len,k);
    k-=s2;
    int c1=gc(u,1);
    int s1=gs(c1);
    if(k<=s1) return query(c1,m1+1,m1+len,k);
    k-=s1;
    int c0=gc(u,0);
    return query(c0,l,m1,k);
}
```

码风致歉，$gc,gs,sc$ 为写入优化。
:::

对于大根堆，记录一个最大值，与这个最大值的 `1 x` 操作编号，再记录这个编号已取出的个数，每次弹出计算并再插入更新后的该编号。

因此得到了 $O((m+n)\log V+n\log n)$ 的做法。

而空间为 $O(m\log V)$，显然不可行，于是下面是一些奇技淫巧。

注意到线段树的存储为瓶颈，而第 $k$ 大的查询显然为单路径，考虑层数优化，将线段树改为四叉，每一层将区间四等分，又由于维护的数很小，考虑压位，将所有子节点信息压成约 $120$ 位，对于堆存的值同理压位，于是空间调用减半。同时，对于叶子节点只存储计数，并用位运算优化写入。

于是内存优化到 $O(15m\log_4 V)$，可能更多。

评测机波动就过了。
