# 洛谷 P10350
## Sol 
并查集维护一顿就好了。  
## 思路  
我们首先划定两种区域：**一般区**和**一定有（电脑）区**。  
分别考虑三种操作：  
### 加操作  
`+ u v`   
直接在 $u,v$ 之间连边。   
如果有环则把连通块所有点都丢到“一定有”区。  
### 减操作  
`- u `   
如果 $u$ 在"一定有区"，则单独把 $u$ 挪回到一般区；   
如果 $u$ 在"一般区"，则把 $u$ 从联通块内移出去。  
注意到并查集的删除不好维护，于是考虑**新建一个点**来管辖 $u$ 这个人，  
之前管辖 $u$ 的点作废就好。  
### 查询  
`? u `   
如果 $u$ 在"一定有区"，则 $u$ 一定有电脑；  
如果 $u$ 在"一般区"且是孤立点，则一定没有电脑；  
如果 $u$ 在"一般区"且不是孤立点，则不确定有没有电脑。  
## 实现  
实现上更为简单，  
具体地，先弄一个朴素启发式合并并查集，维护连通块大小和是否有环即可。  
```cpp
#include<bits/stdc++.h>
using std::cin;using std::cout;using std::cerr;using std::ios;using std::endl;
const int N = 1e6+6;
int n,be[N+N],siz[N+N],fa[N+N],gx[N+N],qcnt,idx;
int Find(int x) {return fa[x]==x ? x : fa[x]=Find(fa[x]);}
void Union(int x,int y)
{
    x=Find(x),y=Find(y);
    if(siz[x]<siz[y]) std::swap(x,y);
    fa[y]=x;
    siz[x]+=siz[y];
    be[x]|=be[y];
}
int main()
{
    ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
    // freopen(".in","r",stdin);
    // freopen(".out","w",stdout);
    cin>>n>>qcnt; idx=n;
    for(int i=1;i<=n;i++) gx[i]=i;
    for(int i=1;i<=n+qcnt;i++) fa[i]=i;
    for(int i=1;i<=n+qcnt;i++) siz[i]=1;
    while(qcnt--)
    {
        char ch[2]; cin>>ch;
        if(ch[0]=='+')
        {
            int x,y; cin>>x>>y;
            x=gx[x],y=gx[y];
            if(Find(x)==Find(y)) be[Find(x)]=1;
            else Union(x,y);
        }
        else if(ch[0]=='-') 
        {
            int who,x; cin>>who; x=gx[who];
            siz[Find(x)]--;
            gx[who]=++idx;
        }
        else 
        {
            int x; cin>>x; x=gx[x];
            if(be[Find(x)]) cout<<1;
            else if(siz[Find(x)]==1) cout<<0;
            else cout<<'?';
        }
    }
    return 0;
}
```
