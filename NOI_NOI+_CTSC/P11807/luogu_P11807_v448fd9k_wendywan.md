# 题解：P11807 [PA 2017] 抄作业

[link](https://www.luogu.com.cn/problem/P11807)

> 说句闲话，为什么楼上说是板子题啊
>
> 这题奇奇怪怪的分治做法似乎会超时（暂无实现成功案例），劝退一波人吧。

***注**：这篇题解会讲的比较细致清楚，如果闲啰嗦请移步楼上巨佬的文章。*

---

# $\textup{Description}$

给出长度为 $N$ 的初始序列，$m - 1$ 次将位置 $p$ 的值修改为 $x$。

问将所有历史版本按照序列字典序排序后的顺序编号。

---

# $\textup{Solution}$

**首先**，发现字典序排序考虑通过暴力存储并且直接排序喜提暴力分。

暴力存储还是算了，但是我们可以考虑排序如何比较。

由于是多个版本，容易想到[**可持久化线段树**](https://oiwiki.org/ds/persistent-seg/)进行存储以优化空间。

> 这里不会的话力推[这篇文章](https://www.luogu.com.cn/article/msg8gky6)，我是看这篇学会的。

对于每个节点，使用 $x$ 在叶子时存储原数列的值。

**接着**，考虑如何比较两个数列。

但是暴力直接判断数列是否相同或者字典序大小太劣啊。

欸？

你看，我们不是用了可持久化线段树了吗，那就顺便存储一下**哈希值**用于比较两个序列是否相同吧。

如何比较？

个人觉得这里真的非常巧妙呢！

考虑**二分**，每次递归查询两个序列的子区间的时候，先将序列劈成两半，然后优先比较一下左区间的大小。

因为是字典序嘛，靠前越大，所以如果前半部分通过判断哈希发现相等，就判断一下后半部分字典序实现二分递归。

这样到最后就能精准返回叶子的比较大小了，相等也可以处理咯。

**最后**，我们简短重述以及讲一下实现。

也就是给每个区间生成哈希值，然后类似二分地判断序列字典序。

二分时需要用到哈希去判区间相不相同，以将复杂度降下来。

判处字典序之后直接排序即可。

**注意**，此处哈希我就被卡了，如果有几个点错了注意改改函数和模数哦。

---

# $\textup{Code}$

具体板子就不注解了，不懂回板子~~将就着~~看吧。

[AC 记录](https://www.luogu.com.cn/record/241782405)。

```cpp line-numbers
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int MAXN = 5e5 + 5;
const int MOD = 998244353;
const int base = 249;
int N, M;
int a[MAXN], poww[MAXN], root[MAXN], b[MAXN];
void init(){//预处理哈希+编号
    poww[0] = 1;
    for( int i = 1; i < MAXN; i ++ )
        poww[i] = ( poww[i - 1] * base ) % MOD;
    for( int i = 1; i <= M; i ++ )
        b[i] = i;
}

struct Prestree{
    int ls, rs, x, hsh;//记录左右儿子编号 序列的值 哈希值
}tr[MAXN * 40];

int tot = 0;
void upd( int p ){
    tr[p].hsh = ( tr[tr[p].ls].hsh + tr[tr[p].rs].hsh ) % MOD;
}//我们这里哈希能直接加主要是因为值与区间权重无关

void build( int &p, int l, int r ){
    p = ++ tot;
    if( l == r ){
        tr[p].x = a[l];
        tr[p].hsh = ( a[l] * poww[N - l] ) % MOD;//赋值当前哈希位置
        return;
    }
    int mid = ( l + r ) >> 1;
    build( tr[p].ls, l, mid );
    build( tr[p].rs, mid + 1, r );
    upd( p );
    tr[p].x = 0;//只有到叶子才有值
}
//在pre的基础上将pos改为val，计入p中
void mdf( int & p, int pre, int l, int r, int pos, int x ){
    p = ++ tot;
    tr[p] = tr[pre];
    if( l == r ){
        tr[p].x = x;
        tr[p].hsh = ( x * poww[N - l] ) % MOD;
        return;
    }

    int mid = ( l + r ) >> 1;
    if( pos <= mid )
        mdf( tr[p].ls, tr[pre].ls, l, mid, pos, x );
    else 
        mdf( tr[p].rs, tr[pre].rs, mid + 1, r, pos, x );
    upd( p );
}

//比较两个序列的字典序（其根为 rt1 rt2）
//当返回0为相同，1为小于（顺序）关系，-1为大于（逆序）关系
int query( int rt1, int rt2, int l, int r ){
    if( l == r ){
        if( tr[rt1].x == tr[rt2].x ) return 0;
        else return ( tr[rt1].x < tr[rt2].x ? 1 : -1 );
    }
    int mid = ( l + r ) >> 1;
    //这里竟然有二分？？？
    //就是说，这两个序列的被劈开了左右两部分
    //其中，由于左边字典序更高一些，就先查左边，利用hash快速判断是否相同
    //否则跑到右边去找不同
    //好巧妙啊
    if( tr[tr[rt1].ls].hsh != tr[tr[rt2].ls].hsh )
        return query( tr[rt1].ls, tr[rt2].ls, l, mid );
    else
        return query( tr[rt1].rs, tr[rt2].rs, mid + 1, r );
}

bool cmp( int u, int v ){
    int now = query( root[u], root[v], 1, N );
    return ( !now ? u < v : now == 1 );//sort的判断
}

signed main(){
    // freopen( "sort.in", "r", stdin );
    // freopen( "sort.out", "w", stdout );
    cin >> N >> M;
    for( int i = 1; i <= N; i ++ ){
        cin >> a[i];
    }
	init(); 
    build( root[1], 1, N );//初始化建树
    //至于为什么需要建：因为此处初始数组不是0
    //而为什么像第k小数这种题不用建树 -> 因为那是每一次都插入，初始其实还是0
    
    for( int i = 2; i <= M; i ++ ){
        int x, y;
        cin >> x >> y;
        mdf( root[i], root[i - 1], 1, N, x, y );//每次插入新版本
    }
    sort( b + 1, b + M + 1, cmp );//进行排序
    for( int i = 1; i <= M; i ++ ){
        cout << b[i] << " ";//输出
    }
    return 0;
}

```
---

# $\textup{Last}$

管理员审核辛苦了，如果您有什么看不懂、~~我太弱了所以~~讲错了的地方，请您在评论区指出或[找我](https://www.luogu.com.cn/user/1357680)，我会一定解答并且修改本题解。

如果您觉得写的还不错，那可以留个赞吗?

QWQ。

谢谢你看到这里~
