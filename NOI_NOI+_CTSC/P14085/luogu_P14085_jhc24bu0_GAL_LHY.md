#### 一些闲话

[原题传送门](https://www.luogu.com.cn/problem/P14085)、[双倍经验](https://www.luogu.com.cn/problem/P12865)。~~一下子骗两篇题解！~~

# 思路

题目要求维护一个序列进行冒泡排序，并在排序过程中计算序列的区间和。观察数据，连暴力的冒泡排序的 $O(n^2)$ 都过不去，~~十分的毒瘤~~。考虑手玩一下冒泡排序：
```
[5 3 5 2] 初始序列
[3 5 2 5] 第一次冒泡
[3 2 5 5] 第二次冒泡
[2 3 5 5] 第三次冒泡
```
观察前两个序列，可以发现一个结论：第一次冒泡后的序列中 $[1,x]$ 的和为初始序列中 $[1,x+1]$ 的前 $x$ 小的和。经过推广，可以总结冒泡排序的一个结论：第 $k$ 次冒泡后的序列中 $[1,x]$ 的和为初始序列中 $[1,x+k]$ 的前 $x$ 小的和。此时很显然可以用前缀和来做。由于需要求区间前 $k$ 小的和，我们可以把序列丢进可持久化线段树来维护，访问时所用的方法将在代码中呈现。总时间复杂度为：$O((N+Q)\log A)$（$A$ 为 $A_i$ 的最大值）。

## 代码

```cpp
#include <bits/stdc++.h>
#define U unsigned
#define C const
using namespace std;
#define out(n) putchar_unlocked(n)
inline void read(long long &x) {
	x=0;
	char y=getchar_unlocked();
	bool flag=0;
	while(y<'0' || y>'9') {
		if(y=='-')flag=1;
		y=getchar_unlocked();
	}
	while(y>='0' && y<='9') {
		x=(x<<1)+(x<<3)+(y-'0');
		y=getchar_unlocked();
	}
	if(flag)x=-x;
}
inline void write(C long long &x) {
	if(x<10)putchar_unlocked(x+'0');
	else {
		write(x/10);
		out(x%10+'0');
	}
}//本题时间要求较高，卡常有时也过不了，可能需要反复提交
const long long N=1e6+5,MAXN=1e9+5;
long long n,a[N],k,L,R,q,x,y;
struct node{
    long long root[N],lc[N*40],rc[N*40],cnt[N*40],sum[N*40],size=0,mid,__,_;
    //cnt 存储子树大小，sum 存储子树和
    inline void inser(long long &nd,long long ld,long long l,long long r,long long x){
        nd=++size;//分配空间
        lc[nd]=lc[ld];
        rc[nd]=rc[ld];
        cnt[nd]=cnt[ld]+1;
        sum[nd]=sum[ld]+x;
        if(l==r)return;
        mid=l+r>>1;
        if(x<=mid)inser(lc[nd],lc[ld],l,mid,x);
        else inser(rc[nd],rc[ld],mid+1,r,x);
    }
    inline void insert(long long x,long long id){
        inser(root[id],root[id-1],1,MAXN,x);
    }//插入
    inline long long query(long long nd,long long ld,long long l,long long r,long long k){
        if(l==r)return l*k;
        _=cnt[lc[nd]]-cnt[lc[ld]];
        __=sum[lc[nd]]-sum[lc[ld]];
        mid=l+r>>1;
        if(k<=_)return query(lc[nd],lc[ld],l,mid,k);
        else return __+query(rc[nd],rc[ld],mid+1,r,k-_);
    }
    inline long long answer(long long l,long long r,long long k,long long x,long long y){
        //本题与弱化版相比先规定了序列范围，
        //使用可持久化线段树的前缀和性质解决即可
        return query(root[min(r,y+k+l-1)],root[l-1],1,MAXN,y)-query(root[min(r,x+k+l-2)],root[l-1],1,MAXN,x-1);
    }//计算答案
}tree;
signed main() {
    read(n);read(q);
    for(long long i=1;i<=n;i++){
        read(a[i]);
        tree.insert(a[i],i);
    }
    while(q--){
        read(L);read(R);read(k);read(x);read(y);
        write(tree.answer(L,R,k,x,y));
        out('\n');
    }
    return 0;
}
```

完结撒花！
