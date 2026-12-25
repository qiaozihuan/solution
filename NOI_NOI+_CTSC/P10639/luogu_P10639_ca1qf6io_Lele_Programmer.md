# P10639 题解

## 思路

吉司机线段树。

这道题不用维护历史最大和历史最小，只需要维护区间和、区间最大、区间最小、区间次大、区间次小、区间最大数量、区间最小数量，懒标记维护区间大于次大值的数字都变为什么、区间小于次小值的数字都变为什么、区间加。

于是一棵可爱的线段树就出来了：

```cpp
struct SegmentTree {
    int l,r;
    int sum,max,min;
    int cntmax,cntmin;
    int submax,submin;
    int setmax,setmin;
    int add;
} tr[N*4];
```

对于信息上传操作，先和普通的线段树一样，更新区间和和最值，然后再按照吉司机线段树的常规方法更新最大值最小值出现的次数以及次大值次小值，大概有下面几种情况：

1. 若左右最大值相等，则次大值为左次大值和右次大值的较大者。
2. 若左最大值更大，则次大值为左次大值和右最大值的较大者。
3. 若右最大值更大，则次大值为左最大值和右次大值的较大者。

最小值也是同样的道理。

于是就有了可爱的 `pushup`：

```cpp
inline void pushup(int u) {
    auto &root=tr[u],&left=tr[u<<1],&right=tr[u<<1|1];
    root.sum=left.sum+right.sum;
    root.max=max(left.max,right.max);
    root.min=min(left.min,right.min);
    if (left.max==right.max) {
        root.cntmax=left.cntmax+right.cntmax;
        root.submax=max(left.submax,right.submax);
    } else if (left.max<right.max) {
        root.cntmax=right.cntmax;
        root.submax=max(left.max,right.submax);
    } else {
        root.cntmax=left.cntmax;
        root.submax=max(left.submax,right.max);
    }
    if (left.min==right.min) {
        root.cntmin=left.cntmin+right.cntmin;
        root.submin=min(left.submin,right.submin);
    } else if (left.min<right.min) {
        root.cntmin=left.cntmin;
        root.submin=min(left.submin,right.min);
    } else {
        root.cntmin=right.cntmin;
        root.submin=min(left.min,right.submin);
    }
}
```

接下来考虑比较复杂的下传。

先看 $add$ 的下传，更新区间和、区间最大值、区间最小值、区间次大值、区间次小值以及其余三个懒标记。

```cpp
inline void pushadd(int u,int val) {
    tr[u].sum+=(tr[u].r-tr[u].l+1)*val;
    tr[u].max+=val;
    tr[u].min+=val;
    if (tr[u].setmax!=inf) tr[u].setmax+=val;
    if (tr[u].submax!=-inf) tr[u].submax+=val;
    if (tr[u].setmin!=-inf) tr[u].setmin+=val;
    if (tr[u].submin!=inf) tr[u].submin+=val;
    tr[u].add+=val;
}
```

对于将大于 $val$ 的数设为 $val$ 的懒标记 $setmax$ 的下传，如果 $val$ 比区间最大值大，那就不需要修改了，对结果没有任何影响，如果需要更改，那先更改一下区间和，还有节点的 $setmax$，然后还需要一些特判，如果区间最小值或次小值等于区间最大值，那么这里的修改还会对这两个信息产生影响，如果 $setmin$ 比 $setmax$ 还大，那就把 $setmin$ 设置为 $setmax$，最后再更改区间最大值，这里需要注意信息的更新顺序，区间最大值放在最后面更新，因为有两个特判需要用到原先的数据。当然，更新 $setmin$ 的操作道理一样。

```cpp
inline void pushsetmax(int u,int val) {
    if (val>=tr[u].max) return;
    tr[u].sum-=tr[u].cntmax*(tr[u].max-val);
    tr[u].setmax=val;
    tr[u].setmin=min(tr[u].setmin,tr[u].setmax);
    if (tr[u].submin==tr[u].max) tr[u].submin=val;
    if (tr[u].min==tr[u].max) tr[u].min=val;
    tr[u].max=val;
}

inline void pushsetmin(int u,int val) {
    if (val<=tr[u].min) return;
    tr[u].sum+=tr[u].cntmin*(val-tr[u].min);
    tr[u].setmin=val;
    tr[u].setmax=max(tr[u].setmax,tr[u].setmin);
    if (tr[u].submax==tr[u].min) tr[u].submax=val;
    if (tr[u].max==tr[u].min) tr[u].max=val;
    tr[u].min=val;
}
```

对于一个点的信息下传需要用到的函数就只有上面三个，现在写一个来集中处理：

```cpp
inline void pushdown(int u) {
    auto &root=tr[u],&left=tr[u<<1],&right=tr[u<<1|1];
    if (root.add) {
        pushadd(u<<1,root.add);
        pushadd(u<<1|1,root.add);
        root.add=0;
    }
    if (root.setmax!=inf) {
        pushsetmax(u<<1,root.setmax);
        pushsetmax(u<<1|1,root.setmax);
        root.setmax=inf;
    }
    if (root.setmin!=-inf) {
        pushsetmin(u<<1,root.setmin);
        pushsetmin(u<<1|1,root.setmin);
        root.setmin=-inf;
    }
}
```

搭建线段树，常规操作就不再多讲了：

```cpp
inline void build(int u,int l,int r) {
    tr[u]={l,r,arr[l],arr[l],arr[l],1,1,-inf,inf,inf,-inf,0};
    if (l==r) return;
    int mid=l+r>>1;
    build(u<<1,l,mid);
    build(u<<1|1,mid+1,r);
    pushup(u);
}

```

区间加，函数里面直接调用 `pushadd` 就好：

```cpp
inline void modify_add(int u,int l,int r,int k) {
    if (tr[u].l>=l && tr[u].r<=r) {
        pushadd(u,k);
    } else {
        pushdown(u);
        int mid=tr[u].l+tr[u].r>>1;
        if (l<=mid) modify_add(u<<1,l,r,k);
        if (r>mid) modify_add(u<<1|1,l,r,k);
        pushup(u);
    }
}
```

操作 $3$，对于不需要更改的区间就跳过，如果 $k$ 卡在最大值和次大值里面才改，其它的就暴搜下去：

```cpp
inline void modify_setmax(int u,int l,int r,int k) {
    if (tr[u].max<=k) return;
    if (tr[u].l>=l && tr[u].r<=r && k>tr[u].submax) {
        if (tr[u].l!=tr[u].r) pushdown(u);
        pushsetmax(u,k);
    } else {
        pushdown(u);
        int mid=tr[u].l+tr[u].r>>1;
        if (l<=mid) modify_setmax(u<<1,l,r,k);
        if (r>mid) modify_setmax(u<<1|1,l,r,k);
        pushup(u);
    }
}
```

操作 $2$ 同理：

```cpp
inline void modify_setmin(int u,int l,int r,int k) {
    if (tr[u].min>=k) return;
    if (tr[u].l>=l && tr[u].r<=r && k<tr[u].submin) {
        if (tr[u].l!=tr[u].r) pushdown(u);
        pushsetmin(u,k);
    } else {
        pushdown(u);
        int mid=tr[u].l+tr[u].r>>1;
        if (l<=mid) modify_setmin(u<<1,l,r,k);
        if (r>mid) modify_setmin(u<<1|1,l,r,k);
        pushup(u);
    }
}
```

接下来三个查询操作就和普通的线段树差不多了，这里不详细讲解：

```cpp
inline int query_sum(int u,int l,int r) {
    if (tr[u].l>=l && tr[u].r<=r) return tr[u].sum;
    pushdown(u);
    int mid=tr[u].l+tr[u].r>>1;
    int ans=0;
    if (l<=mid) ans+=query_sum(u<<1,l,r);
    if (r>mid) ans+=query_sum(u<<1|1,l,r);
    return ans;
}

inline int query_max(int u,int l,int r) {
    if (tr[u].l>=l && tr[u].r<=r) return tr[u].max;
    pushdown(u);
    int mid=tr[u].l+tr[u].r>>1;
    int ans=-inf;
    if (l<=mid) ans=max(ans,query_max(u<<1,l,r));
    if (r>mid) ans=max(ans,query_max(u<<1|1,l,r));
    return ans;
}

inline int query_min(int u,int l,int r) {
    if (tr[u].l>=l && tr[u].r<=r) return tr[u].min;
    pushdown(u);
    int mid=tr[u].l+tr[u].r>>1;
    int ans=inf;
    if (l<=mid) ans=min(ans,query_min(u<<1,l,r));
    if (r>mid) ans=min(ans,query_min(u<<1|1,l,r));
    return ans;
}
```

这里有一个注意点，线段树维护的信息中的 $setmax$ 应该初始化为正无穷，$setmin$ 应初始化为负无穷，虽然在代码 `pushsetmin` 和 `pushsetmax` 中显而易见 $setmax$ 只会一直取更大值 而 $setmin$ 只会一直取更小值，但是，如果我们将 $setmax$ 和 $setmin$ 分别初始为负无穷和正无穷的话，就说明将小于正无穷的数字全都变成正无穷，大于负无穷的数全都变为负无穷，这显然出现了矛盾，而且，当你为它们进行错误的初始化后，调用了 `pushsetmin` 和 `pushsetmax` 其中一者，那么其中一个变量会设置为 $val$，然后下一行的判定一定为真，然后再更新另一个变量为 $val$，就使得区间中所有的数字都设置为 $val$，这显然不对。

## 代码

```cpp
#include <bits/stdc++.h>

#define int long long

using namespace std;

namespace IO {
    inline void read(int &a) {
        int sym=1,num=0;
        char c=getchar();
        while (c<'0' || c>'9') {
            if (c=='-') {
                sym=-1;
        }
        c=getchar();
        }
        while (c>='0' && c<='9') {
            num=num*10+c-'0';
            c=getchar();
        }
        a=sym*num;
    }
    inline void write(int a) {
        if (a<0) {
            putchar('-');
            a*=-1;
        }
        if (a>=10) {
            write(a/10);
        }
        putchar(a%10+'0');
    }
}

using IO::read;

const int N=500005;
const int inf=9e18;

int n,m;
int arr[N];

struct SegmentTree {
    int l,r;
    int sum,max,min;
    int cntmax,cntmin;
    int submax,submin;
    int setmax,setmin;
    int add;
} tr[N*4];

inline void pushup(int u) {
    auto &root=tr[u],&left=tr[u<<1],&right=tr[u<<1|1];
    root.sum=left.sum+right.sum;
    root.max=max(left.max,right.max);
    root.min=min(left.min,right.min);
    if (left.max==right.max) {
        root.cntmax=left.cntmax+right.cntmax;
        root.submax=max(left.submax,right.submax);
    } else if (left.max<right.max) {
        root.cntmax=right.cntmax;
        root.submax=max(left.max,right.submax);
    } else {
        root.cntmax=left.cntmax;
        root.submax=max(left.submax,right.max);
    }
    if (left.min==right.min) {
        root.cntmin=left.cntmin+right.cntmin;
        root.submin=min(left.submin,right.submin);
    } else if (left.min<right.min) {
        root.cntmin=left.cntmin;
        root.submin=min(left.submin,right.min);
    } else {
        root.cntmin=right.cntmin;
        root.submin=min(left.min,right.submin);
    }
}

inline void pushsetmax(int u,int val) {
    if (val>=tr[u].max) return;
    tr[u].sum-=tr[u].cntmax*(tr[u].max-val);
    tr[u].setmax=val;
    tr[u].setmin=min(tr[u].setmin,tr[u].setmax);
    if (tr[u].submin==tr[u].max) tr[u].submin=val;
    if (tr[u].min==tr[u].max) tr[u].min=val;
    tr[u].max=val;
}

inline void pushsetmin(int u,int val) {
    if (val<=tr[u].min) return;
    tr[u].sum+=tr[u].cntmin*(val-tr[u].min);
    tr[u].setmin=val;
    tr[u].setmax=max(tr[u].setmax,tr[u].setmin);
    if (tr[u].submax==tr[u].min) tr[u].submax=val;
    if (tr[u].max==tr[u].min) tr[u].max=val;
    tr[u].min=val;
}

inline void pushadd(int u,int val) {
    tr[u].sum+=(tr[u].r-tr[u].l+1)*val;
    tr[u].max+=val;
    tr[u].min+=val;
    if (tr[u].setmax!=inf) tr[u].setmax+=val;
    if (tr[u].submax!=-inf) tr[u].submax+=val;
    if (tr[u].setmin!=-inf) tr[u].setmin+=val;
    if (tr[u].submin!=inf) tr[u].submin+=val;
    tr[u].add+=val;
}

inline void pushdown(int u) {
    auto &root=tr[u],&left=tr[u<<1],&right=tr[u<<1|1];
    if (root.add) {
        pushadd(u<<1,root.add);
        pushadd(u<<1|1,root.add);
        root.add=0;
    }
    if (root.setmax!=inf) {
        pushsetmax(u<<1,root.setmax);
        pushsetmax(u<<1|1,root.setmax);
        root.setmax=inf;
    }
    if (root.setmin!=-inf) {
        pushsetmin(u<<1,root.setmin);
        pushsetmin(u<<1|1,root.setmin);
        root.setmin=-inf;
    }
}

inline void build(int u,int l,int r) {
    tr[u]={l,r,arr[l],arr[l],arr[l],1,1,-inf,inf,inf,-inf,0};
    if (l==r) return;
    int mid=l+r>>1;
    build(u<<1,l,mid);
    build(u<<1|1,mid+1,r);
    pushup(u);
}

inline void modify_add(int u,int l,int r,int k) {
    if (tr[u].l>=l && tr[u].r<=r) {
        pushadd(u,k);
    } else {
        pushdown(u);
        int mid=tr[u].l+tr[u].r>>1;
        if (l<=mid) modify_add(u<<1,l,r,k);
        if (r>mid) modify_add(u<<1|1,l,r,k);
        pushup(u);
    }
}

inline void modify_setmax(int u,int l,int r,int k) {
    if (tr[u].max<=k) return;
    if (tr[u].l>=l && tr[u].r<=r && k>tr[u].submax) {
        if (tr[u].l!=tr[u].r) pushdown(u);
        pushsetmax(u,k);
    } else {
        pushdown(u);
        int mid=tr[u].l+tr[u].r>>1;
        if (l<=mid) modify_setmax(u<<1,l,r,k);
        if (r>mid) modify_setmax(u<<1|1,l,r,k);
        pushup(u);
    }
}

inline void modify_setmin(int u,int l,int r,int k) {
    if (tr[u].min>=k) return;
    if (tr[u].l>=l && tr[u].r<=r && k<tr[u].submin) {
        if (tr[u].l!=tr[u].r) pushdown(u);
        pushsetmin(u,k);
    } else {
        pushdown(u);
        int mid=tr[u].l+tr[u].r>>1;
        if (l<=mid) modify_setmin(u<<1,l,r,k);
        if (r>mid) modify_setmin(u<<1|1,l,r,k);
        pushup(u);
    }
}

inline int query_sum(int u,int l,int r) {
    if (tr[u].l>=l && tr[u].r<=r) return tr[u].sum;
    pushdown(u);
    int mid=tr[u].l+tr[u].r>>1;
    int ans=0;
    if (l<=mid) ans+=query_sum(u<<1,l,r);
    if (r>mid) ans+=query_sum(u<<1|1,l,r);
    return ans;
}

inline int query_max(int u,int l,int r) {
    if (tr[u].l>=l && tr[u].r<=r) return tr[u].max;
    pushdown(u);
    int mid=tr[u].l+tr[u].r>>1;
    int ans=-inf;
    if (l<=mid) ans=max(ans,query_max(u<<1,l,r));
    if (r>mid) ans=max(ans,query_max(u<<1|1,l,r));
    return ans;
}

inline int query_min(int u,int l,int r) {
    if (tr[u].l>=l && tr[u].r<=r) return tr[u].min;
    pushdown(u);
    int mid=tr[u].l+tr[u].r>>1;
    int ans=inf;
    if (l<=mid) ans=min(ans,query_min(u<<1,l,r));
    if (r>mid) ans=min(ans,query_min(u<<1|1,l,r));
    return ans;
}

signed main() {
    read(n);
    for (int i=1;i<=n;++i) {
        read(arr[i]);
    }
    build(1,1,n);
    read(m);
    while (m--) {
        int op,l,r;
        read(op); read(l); read(r);
        if (op==1) {
            int x;
            read(x);
            modify_add(1,l,r,x);
        } else if (op==2) {
            int x;
            read(x);
            modify_setmin(1,l,r,x);
        } else if (op==3) {
            int x;
            read(x);
            modify_setmax(1,l,r,x);
        } else if (op==4) {
            int ans=query_sum(1,l,r);
            printf("%lld\n",ans);
        } else if (op==5) {
            int ans=query_max(1,l,r);
            printf("%lld\n",ans);
        } else {
            int ans=query_min(1,l,r);
            printf("%lld\n",ans);
        }
    }
    return 0;
}
```

注意开 `long long`，有点卡常，虽然不开快读可以差几毫秒刚好过，但是还是做点优化吧，这份代码参考了 OI-Wiki，不过在代码实现的过程中，一些小细节有所不同，仅供参考。
