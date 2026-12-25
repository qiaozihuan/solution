首先，我们注意到如果让 $a$ 序列的 $[x,i)$ 的区间“出场”后能够成功地把 $a_i$ 出场，那么对于更长的操作区间 $[x-1,i)$ 操作过后，也能保证 $a_i$ 成功出场。即不能使 $a_i$ 成功出场的区间一定是 $[1,i)$ 的一个后缀。

考虑设置 $\text{pre}_i$ 表示操作完 $[x,i)$ 能够使 $i$ 成功释放的最大 $x$。如果我们求完了所有 $\text{pre}_i$，那么接下来的问题就是经典的二维数点，即求区间 $[l,r]$ 覆盖了多少个形如 $[\text{pre}_i,i]$ 的区间。

那么问题就在于我们如何求 $\text{pre}_i$。有一种思路就是，若 $a_i$ 有直接通向 $1$ 号节点的边，那么显然 $\text{pre}_i = i$。否则，就用所有 $a_i$ 的出边来转移 $i$，在 $a_i$ 的所有后继节点中取 $\max$。

然而我们发现了一件事情，那就是 $a_i$ 不一定不重复。如果造了一朵菊花，且每次都操作度数很大的点，上面的算法就寄了。于是我们考虑对度数进行根号分治。取 $B = \sqrt{n}$，对于度数 $\le B$ 的 $a_i$，直接按照上面的方法枚举出边进行暴力转移。对于度数 $>B$ 的 $a_i$，我们就不处理他们，而是依靠它度数较少的后继节点倒着转移。我们在处理小度数节点时，可以去找它的前驱，然后再直接转移即可。

复杂度是 $O(n \sqrt{n} + n \log n)$ 的，可以通过。代码如下：

```cpp
#include<bits/stdc++.h>
#define int long long
#define endl '\n'
#define N 200006
using namespace std;
int n,m,k,q,a[N],d[N],B,pre[N],pre2[N],now[N],ok[N],ans[N],tree[N],c,lst[N];
vector<int> G[N],Gr[N];
vector<pair<int,int> > Seg[N];
inline int read()
{
    int ret=0,f=1;char ch=getchar();
    while((ch<'0'||ch>'9')&&ch!='-')ch=getchar();
    if(ch=='-')f=-1,ch=getchar();
    while(ch>='0'&&ch<='9')ret=(ret<<3)+(ret<<1)+(ch^48),ch=getchar();
    return ret*f;
}
inline void write(int k)
{
    if(k<0)putchar('-'),k*=-1;
    int nnum[20],tp=0;
    while(k)nnum[++tp]=k%10,k/=10;
    if(!tp)nnum[++tp]=0;
    for(int i=tp;i;i--)putchar(nnum[i]^48);
}
inline void update(int p,int x){while(p<=k)tree[p]+=x,p+=p&-p;}
inline int query(int p)
{
    int ret=0;
    while(p)ret+=tree[p],p-=p&-p;
    return ret;
}
main()
{
    read();
    n=read(),m=read(),k=read(),q=read(),B=pow(n,0.5);
    for(int i=1,u,v;i<=m;i++)
    {
        u=read(),v=read();
        G[u].push_back(v),d[u]++,ok[u]|=(v==1);
    }
    for(int i=1;i<=n;i++)if(d[i]>B)
        for(int v:G[i])Gr[v].push_back(i);
    for(int i=1;i<=k;i++)a[i]=read();
    for(int i=1;i<=k;i++)
    {
        if(ok[a[i]])pre[i]=i;
        else if(d[a[i]]<=B)
            for(int v:G[a[i]])pre[i]=max(pre[i],now[v]);
        else pre[i]=pre2[a[i]];
        now[a[i]]=pre[i];
        for(int v:Gr[a[i]])pre2[v]=max(pre2[v],pre[i]);
    }
    for(int i=1,l,r;i<=q;i++)l=read(),r=read(),Seg[r].push_back({l,i});
    for(int i=1;i<=k;i++)
    {
        if(lst[a[i]])update(pre[lst[a[i]]],-1),c--;
        if(pre[i])update(pre[i],1),c++,lst[a[i]]=i;
        for(auto s:Seg[i])
        {
            int l=s.first,r=i,id=s.second;
            ans[id]=n-1-c+query(l-1);
        }
    }
    for(int i=1;i<=q;i++)write(ans[i]),putchar('\n');
    return 0;
}
```
