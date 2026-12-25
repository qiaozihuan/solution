**[传送门](https://www.luogu.com.cn/problem/P14438)**

# P14438 [JOISC 2013] 切割蛋糕 / Cake

提供一种用线段树的 $O(N \log N)$ 做法，感谢 @[Zhoujinpeng](luogu://user/1256156) 巨佬讲解的思路。

## 题意

有一个由 $N$ 块蛋糕组成的圆形蛋糕，第 $i$ 块蛋糕大小为 $A_i$，$A_i$ 互不相同。

JOI 和 IOI 按如下规则分配蛋糕：

1. 首先由 JOI 从 $N$ 块中选择 $1$ 块取走；

2. 之后从 IOI 开始，IOI 和 JOI 轮流取剩余蛋糕；

3. 每次只能取“至少有一侧相邻蛋糕块已经被取走”的蛋糕块；

4. 若当前有多块可选，则取其中大小最大的一块。

对于每一个可能的初始选择 $i$，求 JOI 最终取得的蛋糕块大小之和。

## 思路

原问题是在环上的，所以我们先考虑原问题的简化版，也就是在序列上的情况。

如果我们钦定序列上的一个点为起点，那么先考虑一边，我们把这一边的序列离起点从近到远按前缀最小值来分成几块（遇到值比当前前缀最小值小的就分为新的一块），每一块的最小值记为这一块的键值，另一边也做同样的操作。接着把左右两个方向的所有块，按照块的键值从大到小依次拼接，就是除开起点后的取走顺序。

:::info[证明]
假设现在左右分别有两个块，键值为 $x,y$，且 $x > y$。
1. 首先 $x$ 块的第一个比 $y$ 块的第一个大，取走 $x$ 块的第一个。

2. 根据划分的定义，$x$ 块的其他部分一定比第一个大，所以依次取完 $x$ 块。

3. 若 $x$ 块下一个的块键值大于 $y$ 的键值，那么回到最初的情况；反之则与上面同理的取完 $y$ 块。
:::

知道了取走顺序后，显然可以用值域线段树维护每一块的交错和（因为他们是错开取的），然后在拼接合并交错和，最后当前根节点的交错和就是这个起点的答案。

现在知道怎么较为快速的求解一个起点的答案后，考虑到整个序列上。可以发现如果从左到右扫过这个序列，那么左边的块显然是可以在扫的过程中在线维护的；右边的块则可以先从右到左先预处理一遍，然后用数据结构记录每一个位置对前缀最小块的影响，然后在扫的过程中撤销之前的影响即可。

序列的情况处理完了，那么在环上的的情况也比较简单，分为两种情况：

1. 起点不为最小值：那么在取的过程中如果最小值可选时，因为要求先取最大的一边，那么肯定会先把另外一边取完，最后才取最小值。

2. 起点为最小值：和其他情况不太一样，直接跑 $O(N)$ 暴力即可。

那么最后实现时只需要把最小值放到序列首，按顺时针方向将其他的放到序列上，分情况处理即可。

排序和离散化是 $O(N \log N)$ 的，左侧每个块最多操作一次，右侧每个块最多操作两次，线段树修改 $O(\log N)$，所以总复杂度是 $O(N \log N)$。

## 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
int n,a[300001],b[300001],minn=1e10,pos,sum,ans[300001],anss[300001],mp[300001],rk[300001],rkk[300001];
struct did
{
    int len,diff;
    friend did merge(did x,did y)
    {
        return {x.len+y.len,x.diff+((x.len&1)?-1:1)*y.diff};
    }
}l[300001],r[300001];//每个块的信息
vector<int> son[300001];
deque<int> ql,qr;
int len[300001<<2],dif[300001<<2];
void pushup(int p)
{
    len[p]=len[2*p]+len[2*p+1];
    dif[p]=dif[2*p]+((len[2*p]&1)?-1:1)*dif[2*p+1];
}
void update(int l,int r,int p,int x,int le,int di)
{
    if(l==r)
    {
        len[p]=le;
        dif[p]=di;
        return;
    }
    #define mid ((l+r)>>1)
    if(x<=mid)
        update(l,mid,2*p,x,le,di);
    else
        update(mid+1,r,2*p+1,x,le,di);
    pushup(p);
}
int init()//最小值时 O(N) 暴力
{
    int l=n,r=2,ans=a[1];
    for(int i=1;i<n;i++)
    {
        if(i%2==0)
            ans+=max(a[l],a[r]);
        if(a[l]>a[r])
            l--;
        else
            r++;
    }
    return ans;
}
signed main()
{
	ios::sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);
    cin>>n;
    for(int i=1;i<=n;i++)
    {    
        cin>>b[i];
        sum+=b[i];
        if(minn>b[i])
            minn=b[i],pos=i;
        rk[i]=i;
    }
    for(int i=1;i<=n;i++)
    {
        int j=(pos+i-2)%n+1;
        a[i]=b[j];
        mp[i]=j;
    }
    ans[1]=init();
    sort(rk+1,rk+1+n,[](int x,int y){return a[x]>a[y];});
    for(int i=1;i<=n;i++)
        rkk[rk[i]]=i;
    for(int i=n;i>=3;i--)//预处理右边的块
    {
        did now={1,a[i]};
        while(!qr.empty()&&a[qr.front()]>a[i])
        {
            son[i].push_back(qr.front());//记录影响
            now=merge(now,r[qr.front()]);
            qr.pop_front();
        }
        r[i]=now;
        qr.push_front(i);
    }
    for(int i:qr)
        update(1,n,1,rkk[i],r[i].len,r[i].diff);
    for(int i=2;i<n;i++)
    {
        did an=merge((did){1,a[i]},(did){len[1],dif[1]}),now={1,a[i]};
        an=merge(an,(did){1,a[1]});
        ans[i]=(sum+an.diff)/2;//求得当前答案
        while(!ql.empty()&&a[ql.front()]>a[i])//在线维护
        {
            update(1,n,1,rkk[ql.front()],0,0);
            now=merge(now,l[ql.front()]);
            ql.pop_front();
        }
        l[i]=now;
        ql.push_front(i);
        update(1,n,1,rkk[i],l[i].len,l[i].diff);
        update(1,n,1,rkk[i+1],0,0);//撤销影响
        for(int j:son[i+1])
            update(1,n,1,rkk[j],r[j].len,r[j].diff);//撤销影响
    }
    did an=merge((did){1,a[n]},(did){len[1],dif[1]});
    an=merge(an,(did){1,a[1]});
    ans[n]=(sum+an.diff)/2;
    for(int i=1;i<=n;i++)
        anss[mp[i]]=ans[i];
    for(int i=1;i<=n;i++)
        cout<<anss[i]<<'\n';
	return 0;
}
```
