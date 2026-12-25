17:40 开始做，22:15 调过了，令人感动。说实话真挺好奇场上过了几个人（

要求在剩的球最少时杯子最小，那这两个东西应该是放在一起转移的。设 $g_{l,r}$ 表示管子里只剩 $[l,r]$ 的球，最少剩的球数 / 最小的杯子大小。

对于当前区间，如果考虑从两端取出数和外面的栈合并，发现栈是没法用 dp 维护的。我们只能使用向内考虑配对的思路。换句话说我们只考虑 $[l,r]$ 区间本身的结果，不考虑原来栈里已有的东西。

这里以先从左边取为例。

如果这个球最后也没有被消掉，从 $g_{l+1,r}$ 转移。  
否则枚举跟 $l$ 配对的球 $i$，满足 $col_i=col_l$。那么想让他们匹配，我们要做的事情是先取 $l$，再消掉 $i$ 左边或右边的所有数，取出 $i$。

分类讨论 $i$ 最后从哪边被取出。

- 从左取出，那么 $[l+1,i-1]$ 这段区间要全消掉。如果它不能自己消干净，也可以用 $[j,r]$ 来辅助。枚举 $j$，则答案为 将 $[l+1,i-1]$ 和 $[j,r]$ 一起消除的答案 和 $g_{i+1,j-1}$ 取 $\max$。

设 $f_{a,b,c,d}$ 表示把 $[a,b]$ 和 $[c,d]$ 一起恰好完全消除需要最小的杯子大小。

- 从右取出，那么 $[i+1,r]$ 这段要全消掉。同样枚举 $j$，答案从 $f_{l+1,j,i+1,r}$ 和 $g_{j+1,i-1}$ 转移。

先取右边同理。

---

转移完了 $g$，但是我们还没转移 $f$。  
同样地，分类讨论先取 $a$ 还是先取 $d$，再讨论与它配对的在哪段区间，从左边还是右边取。

状态数 $O(n^4)$，转移 $O(n^2)$。跑不过。

发现如果 $f$ 里面有任意一种颜色出现了奇数次，一定是消不掉的，可以在记搜里直接剪枝，用异或的性质判断即可（类似 P1469）。  
同时因为转移限制了很多同色，有效的状态数很少，官方题解说常数大概是 $\frac{1}{720}$，可以通过。

写的时候注意一下各种边界问题。

```cpp
#include<bits/stdc++.h>
#define il inline
using namespace std;
il long long read()
{
    long long xr=0,F=1; char cr;
    while(cr=getchar(),cr<'0'||cr>'9') if(cr=='-') F=-1;
    while(cr>='0'&&cr<='9')
        xr=(xr<<3)+(xr<<1)+(cr^48),cr=getchar();
    return xr*F;
}
const int N=55,inf=1e9;
int n,cl[N],val[N],hsh[N];
struct node
{
    int mn,cnt;
    friend node operator +(const node &x,const node &y) {return {x.mn+y.mn,x.cnt+y.cnt};}
    friend bool operator <(const node &x,const node &y)
    {
        if(x.mn==y.mn) return x.cnt<y.cnt;
        else return x.mn<y.mn;
    }
}G[N][N];
int F[N][N][N][N];
il int Max(int a,int b,int c=0) {return max(a,max(b,c));}
int f(int a,int b,int c,int d)
{
    if(a>b&&c>d) return 1;
    if(hsh[b]^hsh[a-1]^hsh[d]^hsh[c-1]) return inf;
    if(a>b) a=1,b=0; if(c>d) c=1,d=0;
    if(F[a][b][c][d]!=-1) return F[a][b][c][d];
    int res=inf;
    for(int i=a;i<=b;i++) 
    {
        if(cl[a]==cl[i]&&i!=a) for(int j=c;j<=d+1;j++) res=min(res,Max(f(a+1,i-1,j,d)+1,f(i+1,b,c,j-1)));
        if(cl[d]==cl[i]&&c<=d) for(int j=c;j<=d;j++) res=min(res,Max(f(a,i-1,j,d-1)+1,f(i+1,b,c,j-1)));
    }
    for(int i=c;i<=d;i++)
    {
        if(cl[a]==cl[i]&&a<=b) for(int j=a;j<=b;j++) res=min(res,Max(f(a+1,j,i+1,d)+1,f(j+1,b,c,i-1)));
        if(cl[d]==cl[i]&&i!=d) for(int j=a-1;j<=b;j++) res=min(res,Max(f(a,j,i+1,d-1)+1,f(j+1,b,c,i-1)));
    }
    return F[a][b][c][d]=res;
}
node g(int l,int r)
{
    if(G[l][r].mn!=-1) return G[l][r];
    if(l>r) return {0,0}; if(l==r) return {1,1};
    node res=min(g(l+1,r)+(node){1,1},g(l,r-1)+(node){1,1});
    for(int i=l-1;i<=r;i++)
    {
        for(int j=l;j<=r+1;j++)
        {
            if(i==j) continue;
            if(i>j)
            {
                if(i>l&&cl[i]==cl[l]&&f(l+1,j,i+1,r)<inf) 
                    res=min(res,{g(j+1,i-1).mn,max(g(j+1,i-1).cnt,f(l+1,j,i+1,r)+1)});
                if(j<r&&cl[j]==cl[r]&&f(l,j-1,i,r-1)<inf) 
                    res=min(res,{g(j+1,i-1).mn,max(g(j+1,i-1).cnt,f(l,j-1,i,r-1)+1)});
            }
            else
            {
                if(i>l&&cl[i]==cl[l]&&f(l+1,i-1,j,r)<inf) 
                    res=min(res,{g(i+1,j-1).mn,max(g(i+1,j-1).cnt,f(l+1,i-1,j,r)+1)});
                if(j<r&&cl[j]==cl[r]&&f(l,i,j+1,r-1)<inf) 
                    res=min(res,{g(i+1,j-1).mn,max(g(i+1,j-1).cnt,f(l,i,j+1,r-1)+1)});
            }
        }
    }
    return G[l][r]=res;
}
int main()
{
    n=read();
    for(int i=1;i<=n;i++) cl[i]=read(),val[cl[i]]=rand();
    for(int i=1;i<=n;i++) hsh[i]=hsh[i-1]^val[cl[i]];
    memset(F,-1,sizeof(F)),memset(G,-1,sizeof(G));
    node ans=g(1,n);
    printf("%d %d\n",ans.mn,ans.cnt);
    return 0;
}
```

附本人调题过程中拍挂过的所有数据：

```cpp
2
1 1

3
1 2 1

3
1 2 2

4
2 1 1 2

4
1 2 1 2

5
1 2 3 4 5

5
2 3 3 1 1

5
3 3 1 2 2

6
3 1 2 1 2 3
```

祝各位都能写完一遍过（
