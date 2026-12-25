观察一下即可发现，每次冒泡排序都会使一个数前面比它大的数的个数减一，那么一个序列的冒泡排序扫描趟数即为 $\max \limits_{i=1}^{n} f_i=\sum \limits_{j=1}^{j=i}[a[j]>a[i]]$ 。

考虑这个式子不好直接维护，于是我们可以去观察一下性质。

观察一下发现： $a_i=a_j$ 且 $i<j$ 时， $f_i \leq f_j$ ； $a_i > a_j$ 且 $i<j$ 时， $f_i \leq f_j$ 。

第一条式子给我们的启发就是：对于同一个 $a_i$ 我们只用维护它最后的出现位置即可。

第二条式子给了我们一个放缩的机会，这里先不解释，往下看你就懂了。

我们设 $g_i=s_i-(n-i)$ ，其中 $s_i$ 为整个序列中比 $a_i$ 大的元素个数。

如果 $i$ 后面没有比 $a_i$ 大的，那么这条式子就与 $f_i$ 等价；那如果有呢？

如果有就满足 $g_i < f_i \leq f_j$ ，也就是说它不影响正确答案的取值。

这就是放缩的精妙之处，利用 $max$ 的性质，将一个难以维护的式子换成一个简单的式子，虽然不保证每个值都是准确的，但保证了最终答案的正确性。

对于 $g_i$ 用值域线段树维护即可，懒标记用标记永久化处理，每个颜色最后的出现位置用 $set$ 维护即可。

最终时间复杂度为 $\mathcal O(n \log n)$ 。

代码实现

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=1e6+10;
int n,m,a[N],b[N],t[N<<2],lz[N<<2],tot=0;
set<int> s[N];
struct node
{
    int pos,val;
}q[N];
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
void update(int root,int L,int R,int l,int r,int val)
{
    if(L>=l&&R<=r)
    {
        t[root]+=val;
        lz[root]+=val;
        return ;
    }
    if(R<l||L>r)
        return ;
    int mid=(L+R)>>1;
    update(root<<1,L,mid,l,r,val);
    update(root<<1|1,mid+1,R,l,r,val);
    t[root]=max(t[root<<1],t[root<<1|1])+lz[root];
}
void add(int val,int pos)
{
    if(!s[val].empty())
        update(1,1,tot,val,val,-(*s[val].rbegin()));
    if(val>1)
        update(1,1,tot,1,val-1,1);
    s[val].insert(pos);
    update(1,1,tot,val,val,*s[val].rbegin());
}
void del(int val,int pos)
{
    update(1,1,tot,val,val,-(*s[val].rbegin()));
    if(val>1)
        update(1,1,tot,1,val-1,-1);
    s[val].erase(pos);
    if(!s[val].empty())
        update(1,1,tot,val,val,*s[val].rbegin());
}
int main()
{
    n=read(),m=read();
    for(int i=1;i<=n;++i)
        a[i]=read(),b[++tot]=a[i];
    for(int i=1;i<=m;++i)
        q[i]=(node){read()+1,read()},b[++tot]=q[i].val;
    sort(b+1,b+tot+1);
    tot=unique(b+1,b+tot+1)-b-1;
    for(int i=1;i<=n;++i)
        a[i]=lower_bound(b+1,b+tot+1,a[i])-b;
    for(int i=1;i<=m;++i)
        q[i].val=lower_bound(b+1,b+tot+1,q[i].val)-b;
    for(int i=1;i<=n;++i)
        add(a[i],i);
    for(int i=1;i<=m;++i)
    {
        del(a[q[i].pos],q[i].pos);
        a[q[i].pos]=q[i].val;
        add(a[q[i].pos],q[i].pos);
        printf("%d\n",t[1]-n);
    }
    return 0;
}
```
