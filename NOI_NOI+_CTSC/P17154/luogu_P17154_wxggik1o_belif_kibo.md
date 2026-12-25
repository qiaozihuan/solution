很好的莫队模板题
---

前置芝士：[莫队](https://oi-wiki.org/misc/mo-algo/)，[离散化](https://oi-wiki.org/misc/discrete/)

可供练习：[P2709（莫队板子）](https://www.luogu.com.cn/problem/P2709)，[B3694（离散化模板）](https://www.luogu.com.cn/problem/B3694)

---

### 题意：  
输入一个长度为 $n$ 的序列，**值域很大**，$m$ 组查询，每次查询区间 $[l,r]$ 在 $k=1\sim10$ 时满足以下条件的 $x$ 的个数：

1、$[x,x+k-1]$ 中的每一个整数都在 $[l,r]$ 中出现。  

2、$x-1$ 和 $x+k$ 不在 $[l,r]$ 中出现。

---
### 翻译：  

记某一次查询中 $k=i$ 时的答案为 $ans[i]$。

根据题意，每次询问将 $[l,r]$ 中的元素放置在数轴上，则得到若干连续子段，记某个子段的长度为 $i$。

+ 若 $i>10$，则该子段对答案不产生贡献。

+ 若 $i\le10$，则该子段对 $ans[i]$ 产生 $1$ 的贡献。

---
### 思路：  
每次查询时将区间 $[l,r]$ 排序，顺序枚举每个数值意义上的连续子段并记录对答案的贡献，时间复杂度为 $O(q(n\log(n)+n))$，显然会超时。

发现该算法最大的问题在于，每次查询时都要重新对序列进行重新排序和枚举，于是考虑离线。

注意到本题时限为惊人的 $30s$，于是莫队进入考虑范畴。

---
### 实现：  

使用莫队，维护序列上的一个区间 $[L,R]$，将 $[L,R]$ 中的元素放置在数轴上，统计此时数字 $i$ 出现的次数 $num[i]$。

添加一个数字 $x$ 时，若 $x$ 原先不在区间内，即 $num[x]=0$，则考虑以下情况：

+ 若存在数轴上 $x$ 左侧的连续子段 $[l,x-1]$ 满足 $num[l\sim x-1]!=0$，且该连续子段长度不大于 $10$,则应在答案中剔除该子段的贡献，即 $ans[x-l]$ 减 $1$。
+ 若存在数轴上 $x$ 右侧的连续子段 $[x+1,r]$ 满足 $num[x+1\sim r]!=0$，且该连续子段长度不大于 $10$,则应在答案中剔除该子段的贡献，即 $ans[r-x]$ 减 $1$。
+ $x$ 插入后必定形成新的连续子段（长度记为 $i$ ），若 $i\le10$，则应产生贡献，即 $ans[i]$ 加 $1$。

删除数字与添加数字的思路相似，较为简单因此不多赘述。

+ 时间复杂度：$O(m\sqrt n)$，常数略大，但 $30s$ 的时限又弥补了这一点。

---

### 优化：

本题值域很大，维护一个长度为 $2\times10^9$ 的数轴显然不现实，因此还需要离散化，然后就做完了。

---


附上本人添加注释后的赛时代码，~~码风幽凉，请多见谅~~。
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
int t,n,m;
int a[1000001]；
int b[1000001],tot;  //离散化数组及其长度
int len;  //块长
int num[1000001],ans[11];  //维护数轴上每个数的个数及此时的答案
int s[1000001][10];  //最终输出的答案
struct note  //经典莫队
{
    int id,l,r;
    bool operator<(const note &x)const{
        if(l/len != x.l/len) return l<x.l;
        return (l/len)&1?r<x.r:r>x.r;
    }
}q[1000001];
void add(int k)  //添加一个数k
{
    if(!num[k])  //若k原先不在数轴上
    {
        int l=k,r=k;
        while(num[l-1] && b[l-1]==b[l]-1 && k-l<=10) l--;
        if(l!=k && k-l<=10) ans[k-l]--;
        while(num[r+1] && b[r+1]==b[r]+1 && r-k<=10) r++;
        if(r!=k && r-k<=10) ans[r-k]--;
        if(r-l+1<=10) ans[r-l+1]++;
    }
    num[k]++;
}
void del(int k)  //删除一个数k
{
    num[k]--;
    if(!num[k])  //若k删除后不在数轴上
    {
        int l=k,r=k;
        while(num[l-1] && b[l-1]==b[l]-1 && k-l<=10) l--;
        if(l!=k && k-l<=10) ans[k-l]++;
        while(num[r+1] && b[r+1]==b[r]+1 && r-k<=10) r++;
        if(r!=k && r-k<=10) ans[r-k]++;
        if(r-l+1<=10) ans[r-l+1]--;
    }
}
signed main()
{
    cin.tie(0)->sync_with_stdio(0);
    cin>>t;b[0]=-100;
    while(t--)
    {
        //多测请务必清空，不然爽吃罚时
        memset(num,0,sizeof(num));
        memset(ans,0,sizeof(ans));
        memset(b,0,sizeof(b));
        cin>>n>>m;len=sqrt(m);  //块长这样定未必最优，图省事可以这样写
        for(int i=1;i<=n;i++) cin>>a[i]；
        //离散化
        for(int i=1;i<=n;i++) b[i]=a[i];
        sort(b+1,b+n+1);
        tot=unique(b+1,b+n+1)-(b+1);
        for(int i=1;i<=n;i++) a[i]=lower_bound(b+1,b+tot+1,a[i])-b;
        //莫队
        for(int i=1;i<=m;i++) cin>>q[i].l>>q[i].r,q[i].id=i;
        sort(q+1,q+m+1);
        for(int i=1,l=1,r=0;i<=m;i++)
        {
    		while(l>q[i].l) add(a[--l]);
	    	while(r<q[i].r) add(a[++r]);
	        while(l<q[i].l) del(a[l++]);
		    while(r>q[i].r) del(a[r--]);
            for(int j=1;j<=10;j++) s[q[i].id][j]=ans[j];
        }
        for(int i=1;i<=m;i++)
        {
            for(int j=1;j<=10;j++) cout<<s[i][j]%10;
            cout<<'\n';
        }
    }
}
```
