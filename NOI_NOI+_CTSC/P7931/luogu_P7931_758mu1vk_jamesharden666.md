## T5
我们可以画一个平面直角坐标系，将每个点用 $(i,a_i)$ 表示，可以发现，每个上升子序列由 $x,y$ 单调递增的若干个点对组成，于是我们考虑预处理出每个点在其构成的答案中的位置，也就是分层。推了几个小数据就可以发现，第 $j$ 层集合由所有满足 $LIS_i=j$ 的 $i$ 组成。这里 $LIS_i$ 可以用二分、树状数组或线段树算出来，分层后就可以用贪心构造。

![](https://cdn.luogu.com.cn/upload/image_hosting/c49ewcyc.png)

时间复杂度为 $\mathcal O(n \log n)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
int n,a[1000000+10],f[1000000+10],maxn=0,tot=INT_MAX,fans=0;
vector<int> son[1000000+10],s;
vector<vector<int> > ans;
struct tree
{
    int l,r,v;
}t[8000000+10];
int read()
{
    int s=0,w=1;
    char ch=getchar();
    while(ch<'0'||ch>'9')
    {
        if(ch=='-')
            w=-1;
        ch=getchar();
    }
    while(ch>='0'&&ch<='9')
        s=s*10+(ch-'0'),ch=getchar();
    return s*w;
}
void build(int root,int l,int r)
{
    t[root].l=l;
    t[root].r=r;
    if(l==r)
    {
        t[root].v=0;
        return ;
    }
    int mid=(l+r)>>1;
    build(root*2,l,mid);
    build(root*2+1,mid+1,r);
}
void add(int root,int l,int r,int pos,int val)
{
    if(l==r)
    {
        t[root].v=val;
        return ;
    }
    int mid=(l+r)>>1;
    if(pos<=mid)
        add(root*2,l,mid,pos,val);
    else
        add(root*2+1,mid+1,r,pos,val);
    t[root].v=max(t[root*2].v,t[root*2+1].v);
}
int ask(int root,int l,int r)
{
    if(t[root].l>=l&&t[root].r<=r)
        return t[root].v;
    if(t[root].r<l||t[root].l>r)
        return 0;
    int s=0;
    if(t[root*2].r>=l)
        s=max(s,ask(root*2,l,r));
    if(t[root*2+1].l<=r)
        s=max(s,ask(root*2+1,l,r));
    return s;
}
void work()
{
    while(1)
    {
        if(s.empty())
        {
            if(son[1].empty())
                break;
            else
                s.push_back(son[1].back()),son[1].pop_back();
        }
        else if(s.size()==maxn)
            ans.push_back(s),s.clear();
        else
        {
            int k=s.size()+1,now=s.back();
            while(!son[k].empty()&&now>son[k].back())
                son[k].pop_back();
            if(son[k].empty()||a[now]>a[son[k].back()])
                s.pop_back();
            else
                s.push_back(son[k].back()),son[k].pop_back();
        }
    }
}
int main()
{
    n=read();
    for(int i=1;i<=n;++i)
        a[i]=read();
    build(1,1,n);
    for(int i=1;i<=n;++i)
    {
        f[i]=ask(1,1,a[i]-1)+1;
        add(1,1,n,a[i],f[i]);
    }
    for(int i=1;i<=n;++i)
    {
        fans=max(fans,f[i]);
        son[f[i]].push_back(i);
        maxn=max(maxn,f[i]);
    }  
    for(int i=1;i<=maxn;++i)
        reverse(son[i].begin(),son[i].end());
    work(); 
    printf("%d %d\n",ans.size(),fans);
    int l=ans.size();
    for(int i=0;i<l;++i)
    {
        for(auto v:ans[i])
            printf("%d ",v);
        printf("\n");
    }
    return 0;   
}
```
