## 题目大意

给你 $n$ 个坐标在 $i\times L$ 处，高度为 $h_i$ 的建筑。

给你 $q$ 次询问，每次给你一个 $x$，问你在 $x$ 处的高度最少是多少才能让每个建筑的顶端向该点连线都不穿过其他建筑。

相差不超过 $10^{-6}$ 算对。$n,q\le 3\times 10^5$。值域 $[-10^9,10^9]$。

## 思路

感觉这题还是比较简单的，这里给出一个不用动脑子的做法。

首先看完这题，应该立刻想到一个关于这种“不被遮挡视线”的题目的经典结论。

> 对于位置 $x$，满足条件的高度应大于所有的 $(i\times L,h_i)$ 连向 $((i+1)\times L,h_{i+1})$ 的直线在 $x$ 处的取值（除了把 $x$ 夹在中间的相邻的两个数所形成的直线）。

这个结论比较显然。

证明考虑原本应该要满足在不跨过 $x$ 的情况下，高度应大于任意两个点形成的线段在 $x$ 处的取值，再分析一下就能发现相邻的两个数所形成的限制是最紧的。

然后就变成了平面加直线，查某个位置 $x$ 所对应的直线取值的最大值。

直接无脑上动态开点李超线段树。

由于不能跨过 $x$，先离线处理。然后对于左边扫一遍加直线，再清空然后再重新在右边扫一遍加直线，每次扫到询问处就查询并存下答案，把两次的答案存起来取 $\max$ 然后就做完了。

时间复杂度 $O(n\log^2 n)$，但跑的飞快。

## 一些细节

这题用李超线段树存斜率的时候不能直接使用 `long double`，会爆精度。

然后你发现斜率形如 $\frac a L$，你把 $a$ 存下来，要用的时候最后再除以 $L$ 即可。

## Code

```cpp
#include<bits/stdc++.h>
#define cl -1000000000ll
#define cr 1000000000ll
using namespace std;
long long n,l,q,cnt,h[300005],num,ans1,rt,k[300005];
long double ans;
struct node{
    long long k;
    long long b;
}p[300005];
struct seg{
    long long l,r,val;
}d[300005*32*2];
long double ansss[300005];
vector<long long>w[300005];
void read(long long &x)
{
    int w=1;
    x=0;
    char ch=getchar();
    while(ch<'0' || ch>'9')
    {
        if(ch=='-') w=-1;
        ch=getchar();
    }
    while(ch>='0' && ch<='9')
    {
        x=(x<<3)+(x<<1)+ch-48;
        ch=getchar();
    }
    x*=w;
}
void write(long long x)
{
    if(x<0) {putchar('-');x=-x;}
    long long sta[100],top=0;
    do
    {
        sta[top++]=x%10;
        x/=10;
    }while(x);
    while(top--) putchar(sta[top]+48);
    putchar('\n');
}
long double calc(long long a,long long b) {return p[a].b+(long double)(p[a].k*b)/l;}//最后再将分母部分除去
long long cmp(long double x, long double y)
{
    if(abs(x-y)<=1e-12) return 0;
    if(x>y) return 1;
    else return -1;
}
void add(long long kk,long long b)
{
    cnt++;

    p[cnt].k=kk;//不直接存斜率，存分子部分
    p[cnt].b=b;
}
void upd(long long &o,long long l,long long r,long long u)
{
    if(!o) o=++num;
    long long &v=d[o].val,mid=l+((r-l)>>1);
    long long bmid=cmp(calc(u,mid),calc(v,mid));
    if(bmid==1 ||(!bmid && u<v)) swap(u,v);
    long long bl=cmp(calc(u,l),calc(v, l)),br=cmp(calc(u,r),calc(v,r));
    if(bl==1||(!bl&&u<v)) upd(d[o].l,l,mid,u);
    if(br==1||(!br&&u<v)) upd(d[o].r,mid+1,r,u);
}
void update(long long &o,long long l,long long r,long long l1,long long r1,long long u)
{
    if(!o) o=++num;
    if(l1<=l && r<=r1)
    {
        upd(o,l,r,u);
        return ;
    }
    long long mid=l+((r-l)>>1);
    if(l1<=mid) update(d[o].l,l,mid,l1,r1,u);
    if(r1>mid) update(d[o].r,mid+1,r,l1,r1,u);
}
void query(long long o,long long l,long long r,long long u)
{
    if(!o) return ;
    if(r<u||u<l){ans=ans1=0;return ;}
    long long mid=l+((r-l)>>1);
    long double res=calc(d[o].val,u);
    if(l==r)
    {
        ans=res;ans1=d[o].val;
    }
    else
    {
        long double anss=res;
        long long anss1=d[o].val;
        query(d[o].l,l,mid,u);
        if(cmp(ans,anss)==-1);
        else if(cmp(ans,anss)==1)
        {
            anss=ans;anss1=ans1;
        }
        else
        {
            if(ans1<anss1)
            {
                anss=ans;anss1=ans1;
            }
        }
        query(d[o].r,mid+1,r,u);
        if(cmp(ans,anss)==-1);
        else if(cmp(ans,anss)==1)
        {
            anss=ans;anss1=ans1;
        }
        else
        {
            if(ans1<anss1)
            {
                anss=ans;anss1=ans1;
            }
        }
        ans=anss;ans1=anss1;
    }

}
int main()
{
    read(n);read(l);read(q);
    for(int i=1;i<=n;i++) read(h[i]);
    for(int i=1;i<=q;i++)
    {
        read(k[i]);
        w[min(n,max(0ll,k[i]/l))].push_back(i);
    }
    for(int i=1;i<n;i++)//左边扫一遍
    {
        add(h[i+1]-h[i],h[i]-(h[i+1]-h[i])*i);
        update(rt,cl,cr,cl,cr,cnt);
        for(int v:w[i+1])
        {
            ans=ans1=0;
            query(rt,cl,cr,k[v]);
            ansss[v]=max(ansss[v],ans);
        }
    }
    for(int i=1;i<=num;i++)d[i]={0,0,0};
    num=0;cnt=0;rt=0;
    for(int i=n-1;i>=1;i--)//右边扫一遍
    {
        add(h[i+1]-h[i],h[i]-(h[i+1]-h[i])*i);
        update(rt,cl,cr,cl,cr,cnt);
        for(int v:w[i-1])
        {
            ans=ans1=0;
            query(rt,cl,cr,k[v]);
            ansss[v]=max(ansss[v],ans);
        }
    }
    for(int i=1;i<=q;i++) printf("%.10Lf\n",ansss[i]);
    return 0;
}
```
