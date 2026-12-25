# 题解
## 题意
一次操作可以把一个字符变成字母表相邻字符，求把字符串修改成**非降序字符串**的最小总操作次数。
支持单点修改，每次修改后输出最小代价。

字符 $x\to y$ 的代价是 $|x-y|$，题目等价于：给定序列 $a_1,a_2,\dots,a_n$，求非降序列 $b_1\le b_2\le \dots \le b_n$，最小化 $\sum |a_i-b_i|$。
单点修改 $a_p$，每次输出这个最小总和。

> 结论：
> $$\min_{b_1\le b_2\le\dots\le b_n}\sum|a_i-b_i|=\sum_{k=0}^{25} f_k(a)$$
> 其中 $f_k(a)$ 表示：把序列映射成 $01$ 序列，$a_i>k$ 则为 $1$，否则为 $0$；求将此 $01$ 序列改成非降序列的最小改动次数。
> $01$ 序列改成非降的最小代价就是：分割点左边全 $0$，右边全 $1$，最小翻转数量，可用线段树维护区间答案。

## 思路
1. 对每一个 $k\in[0,25]$（对应 $26$ 个字母），单独建一棵线段树。
   对于位置 $i$，若 $s_i>k$，值为 $1$；否则为$0$。
   对 $01$ 序列，求变成非降的最少翻转次数，记为 $op_k$。
2. 答案就是 $\sum\limits_{k=0}^{25} op_k$。
3. 线段树节点维护两个信息：
   - $\text{num}$：区间内 $1$ 的个数。
   - $\text{op}$：该区间 $01$ 序列变成非降的最小翻转次数。
   合并左右儿子：设右区间长度 $rs$，
   $$op = \min(op_l + rs-num_r,\ op_r + num_l)$$
   含义：要么左区间已经合法，把右区间全部翻成 $0$；要么右区间已经合法，把左区间全部翻成 $1$。
4. 修改操作：单点改字符，遍历 $k=0\dots25$，更新每棵线段树该位置的值，重新统计 $\sum op_k$。

## 代码
```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define space putchar(' ')
#define endl putchar('\n')
//#define file
inline int read();
inline void write(int x);
const int INF=0x3f3f3f3f3f3f3f3f;
const int N=1e5+10;

int n,q;
string s;
int num[26][N<<2],op[26][N<<2];

void up(int bi,int i,int rs) {
    num[bi][i]=num[bi][i<<1]+num[bi][i<<1|1];
    op[bi][i]=min(op[bi][i<<1]+rs-num[bi][i<<1|1],op[bi][i<<1|1]+num[bi][i<<1]);
}

void build(int bi,int l,int r,int i) {
    if(l==r) {
        num[bi][i]=(s[l]-'a'<=bi?0:1);
        return;
    }
    int mid=(l+r)>>1;
    build(bi,l,mid,i<<1);
    build(bi,mid+1,r,i<<1|1);
    up(bi,i,r-mid);
}

int query() {
    int ans=0;
    for(int i=0;i<26;++i)
        ans+=op[i][1];
    return ans;
}

void update(int jobl,char jobv,int bi,int l,int r,int i) {
    if(l==r) {
        num[bi][i]=(jobv-'a'<=bi?0:1);
        return;
    }
    int mid=(l+r)>>1;
    if(jobl<=mid) update(jobl,jobv,bi,l,mid,i<<1);
    else update(jobl,jobv,bi,mid+1,r,i<<1|1);
    up(bi,i,r-mid);
}

signed main() {
#ifdef file
    freopen("lock.in","r",stdin);
    freopen("lock.out","w",stdout);
#endif
    cin>>s;
    n=s.size();
    s=" "+s;
    for(int i=0;i<26;++i)
        build(i,1,n,1);
    write(query());
    endl;
    q=read();
    for(int i=1;i<=q;++i) {
        int pos=read();
        char c;
        cin>>c;
        for(int j=0;j<26;++j)
            update(pos,c,j,1,n,1);
        s[pos]=c;
        write(query());
        endl;
    }
    return 0;
}

inline int read() {
    int x=0,f=1;
    char ch=getchar();
    while(ch<'0'||ch>'9') {
        if(ch=='-') f=-1;
        ch=getchar();
    }
    while(ch>='0'&&ch<='9') {
        x=x*10+ch-'0';
        ch=getchar();
    }
    return x*f;
}

inline void write(int x) {
    if(x<0) putchar('-'),x=-x;
    if(x>9) write(x/10);
    putchar(x%10+'0');
}
```
