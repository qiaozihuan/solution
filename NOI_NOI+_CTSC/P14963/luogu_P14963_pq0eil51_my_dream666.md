## 前言

[题目传送门](https://www.luogu.com.cn/problem/P14963)。

感谢出题人的这道题，使我多积累一个 trick，并引发我的一系列思考。

不足或补充欢迎大家指出。

## 思路

注意到只要满足 $a_i=a_{i+1}$，那么这两个数就可以消去或增加。

所以对于一组询问 $l,r$，我们只要将 $a_l$ 到 $a_r$ 相邻相同的尽可能消去，$b$ 的操作同理。比较 $a,b$ 消去后的序列，如果相同，输出 `Yes`。

由此我们得到 $30$ 分的代码：

:::info[code]
```cpp
#include<cstdio>
#include<vector>
using namespace std;
const int N=5e5+10;

int a[N],b[N];
vector <int> c,d;

void read()
{
    return ;
}

template <typename T,typename ...Args>
void read(T &x,Args &...args)
{
    x=0;
    char ch=getchar();
    while(ch<'0'||ch>'9') ch=getchar();
    while(ch>='0'&&ch<='9')
    {
        x=x*10+ch-'0';
        ch=getchar();
    }
    read(args...);
}

bool check()
{
    for(int i=0;i<c.size();i++)
    {
        if(c[i]!=d[i]) return false;
    }
    return true;
}

int main()
{
    int n,m,opt,l1,r1,l2,r2,x,y;
    read(n,m);
    for(int i=1;i<=n;i++) read(a[i]);
    for(int i=1;i<=n;i++) read(b[i]);
    for(int i=1;i<=m;i++)
    {
        read(opt);
        if(opt==1)
        {
            read(l1,r1,l2,r2);
            c.clear();  d.clear();
            c.push_back(-1);  d.push_back(-1);
            for(int j=l1;j<=r1;j++)
            {
                if(a[j]==c.back()) c.pop_back();
                else c.push_back(a[j]);
            }
            for(int j=l2;j<=r2;j++)
            {
                if(b[j]==d.back()) d.pop_back();
                else d.push_back(b[j]);
            }
            if(c.size()==d.size())
            {
                if(check()) puts("Yes");
                else puts("No");
            }
            else puts("No");
        }
        else if(opt==2)
        {
            read(x,y);
            a[x]=y;
        }
        else
        {
            read(x,y);
            b[x]=y;
        }
    }
    return 0;
}
```
:::

我又对其进行了分块处理，虽然按理来说时间复杂度仍然是 $\mathcal O(n^2)$，但是实际能得 $45$ 分，然后我就止步与此了。

:::info[分块 code]
```cpp
#include<cstdio>
#include<vector>
using namespace std;
const int N=5e5+1000;
const int B=700;

int a[N],b[N],aa[B+20][B+20],bb[B+20][B+20],len[2][N];
vector <int> c,d;

void read()
{
    return ;
}

template <typename T,typename ...Args>
void read(T &x,Args &...args)
{
    x=0;
    char ch=getchar();
    while(ch<'0'||ch>'9') ch=getchar();
    while(ch>='0'&&ch<='9')
    {
        x=x*10+ch-'0';
        ch=getchar();
    }
    read(args...);
}

bool check()
{
    for(int i=0;i<c.size();i++)
    {
        if(c[i]!=d[i]) return false;
    }
    return true;
}

void solve(int L,int R,vector <int> &e,int (*f)[B+20],int *g,int opt)
{
    int l=(L+B-1)/B,r=(R+B-1)/B,ll,rr;
    if(l==r)
    {
        for(int i=L;i<=R;i++)
        {
            if(g[i]==e.back()) e.pop_back();
            else e.push_back(g[i]);
        }
    }
    else
    {
        rr=l*B;
        for(int i=L;i<=rr;i++)
        {
            if(g[i]==e.back()) e.pop_back();
            else e.push_back(g[i]);
        }
        for(int i=l+1;i<r;i++)
        {
            ll=(i-1)*B+1;  rr=i*B;
            for(int j=1;j<=len[opt][i];j++)
            {
                if(f[i][j]==e.back()) e.pop_back();
                else e.push_back(f[i][j]);
            }
        }
        ll=(r-1)*B+1;
        for(int i=ll;i<=R;i++)
        {
            if(g[i]==e.back()) e.pop_back();
            else e.push_back(g[i]);
        }
    }
}

void update(int x,int y,int *f,int (*g)[B+20],int opt)
{
    f[x]=y;
    int cnt=(x+B-1)/B,l,r;
    l=(cnt-1)*B+1;  r=cnt*B;
    len[opt][cnt]=0;
    for(int i=l;i<=r;i++)
    {
        if(len[opt][cnt]&&f[i]==g[cnt][len[opt][cnt]]) len[opt][cnt]--;
        else g[cnt][++len[opt][cnt]]=f[i];
    }
}

int main()
{
    int n,m,opt,l1,r1,l2,r2,x,y;
    read(n,m);
    for(int i=1;i<=n;i++) read(a[i]);
    for(int i=1;i<=n;i++) read(b[i]);
    int l,r,cnt;
    cnt=(n/B)+1;
    for(int i=1;i<=cnt;i++)
    {
        l=(i-1)*B+1;  r=i*B;
        for(int j=l;j<=r;j++)
        {
            if(len[0][i]&&a[j]==aa[i][len[0][i]]) len[0][i]--;
            else aa[i][++len[0][i]]=a[j];
        }
    }
    for(int i=1;i<=cnt;i++)
    {
        l=(i-1)*B+1;  r=i*B;
        for(int j=l;j<=r;j++)
        {
            if(len[1][i]&&b[j]==bb[i][len[1][i]]) len[1][i]--;
            else bb[i][++len[1][i]]=b[j];
        }
    }
    for(int i=1;i<=m;i++)
    {
        read(opt);
        if(opt==1)
        {
            read(l1,r1,l2,r2);
            c.clear();  d.clear();
            c.push_back(-1);  d.push_back(-1);
            solve(l1,r1,c,aa,a,0);
            solve(l2,r2,d,bb,b,1);
            if(c.size()==d.size())
            {
                if(check()) puts("Yes");
                else puts("No");
            }
            else puts("No");
        }
        else if(opt==2)
        {
            read(x,y);
            update(x,y,a,aa,0);
        }
        else
        {
            read(x,y);
            update(x,y,b,bb,1);
        }
    }
    return 0;
}
```
:::

## 正解

发现我们的操作只是需要消去相邻相同的数，所以我们立刻想到了异或 hash，但是显然不仅仅如此。

例如 $a_i=a_j,i<j$，但是 $a_i$ 到 $a_j$ 中的数不能全部消除，我们普通异或也会将其抵消。

所以我们要有一种满足：

- 自身操作自身等于单位元
- 不满足交换律的操作。

对于不满足交换律，我们可以想到熟悉的矩阵。至于第一个条件，就是我们构造矩阵的方向。

所以定义一个 $2\times 2$ 的矩阵：

$$
\begin{pmatrix}
a,b\\
c,d
\end{pmatrix}
$$

矩阵的单位元当然是：

$$
\begin{pmatrix}
1,0\\
0,1
\end{pmatrix}
$$

所以有：

$$
\begin{pmatrix}
a,b\\
c,d
\end{pmatrix}
\times
\begin{pmatrix}
a,b\\
c,d
\end{pmatrix}
=
\begin{pmatrix}
1,0\\
0,1
\end{pmatrix}
$$


展开可得：

$$
\left\{
    \begin{align}
    a^2+bc=1\qquad\\
    ab+bd=0\qquad\\
    ac+cd=0\qquad\\
    bc+d^2=1\qquad
    \end{align}
\right.
$$

不妨令 $a,b,c,d$ 均不为 $0$。

对于 $(2)$：$b\times(a+d)=0$，$(3)$ 同理。

可得 $a=-d$，发现同时满足 $(1),(4)$ 能推导出的式子。

然后考虑 $b,c$。

由 $(1)$，$bc=1-a^2=(1-a)\times(1+a)$，不妨就令 $b=1-a,c=1+a$。

所以我们用 $a$ 来作为变量，可以构造矩阵：

$$
\begin{pmatrix}
a,1-a^2\\
1,-a
\end{pmatrix}
$$

:::info[补充]
对于上面的推导，是令 $a,b,c,d$ 均不为 $0$。

但是如果 $a=d$，那么由 $(2),(3)$，$b=c=0$。

又由 $(1),(4)$，可以得出 $a=d=1$ 或 $a=d=-1$。

这样所有值都确定了，相当于构造了个寂寞。所以上面只写令其均不为 $0$。

也可以这样构造：

$$
\begin{pmatrix}
a,\frac{1-a^2}{b}\\
b,-a
\end{pmatrix}
$$

$a,b$ 都是随机数。但这样需要逆元之类的，较为复杂，没有上面的方法跑得快。
:::

**综上 $a=-d$ 是必须的，至于 $b,c$ 的选择，只需要满足 $bc=1-a^2$ 即可。**（但这并不意味着可以随便构造，详情见折叠框）

:::warning[格外注意]
我之前给出一种构造方案：

$$
\begin{pmatrix}
a,1-a\\
1+a,-a
\end{pmatrix}
$$

但被这组数据 hack 了：

```
3 1
1 2 3
3 2 1
1 1 3 1 3
```

分析了一下，原因如下，可以尝试展开：

$$
\begin{aligned}
  &\begin{pmatrix}
  a,1-a\\
  1+a,-a
  \end{pmatrix}
  \times
  \begin{pmatrix}
  b,1-b\\
  1+b,-b
  \end{pmatrix}\\
  =&
  \begin{pmatrix}
  1-a+b,a-b\\
  b-a,1+a-b
  \end{pmatrix}
\end{aligned}
$$

令 $t=a-b$，容易发现得到的是：

$$
\begin{pmatrix}
1-t,t\\
-t,1+t
\end{pmatrix}
$$

这个我们构造的式子出奇的相似，实际上就是左右两列互换了。

再乘一次可得，令 $u=t+c$：

$$
\begin{pmatrix}
u,1-u\\
1+u,-u
\end{pmatrix}
$$

现在就和构造的式子完全一样！

因此我们发现了一个惊人的性质，令 $t=\sum_{i=1}^n(-1)^{i-1}a_i$。

- $n$ 为奇数，得到的结果为：

  $$
  \begin{pmatrix}
  t,1-t\\
  1+t,-t
  \end{pmatrix}
  $$

- $n$ 为偶数，得到的结果为：

  $$
  \begin{pmatrix}
  1-t,t\\
  -t,1+t
  \end{pmatrix}
  $$

这完全不符合我们想要的操作，得到的矩阵是与 $n$ 的奇偶性以及 $t$ 相关的。

我浅浅分析了一下原因，是因为构造的矩阵太特殊了（非常美观），具有一些特别的性质。

而上面的构造方法，展开后发现有 $2$ 次项和 $3$ 次项，较为复杂，因此不会出错。
:::

这样我们就得出了最终做法，先用随机数给 $a$ 弄个权值，再用上面的方法对每个数构造矩阵，写个线段树维护区间矩阵乘积，单点修改，区间查询，最后每次查询看所得的矩阵是否相等就行了。

代码实现我用的自然溢出，跑得挺快的，目前还在第一页。

:::info[code]
```cpp
#include<cstdio>
#include<random>
#include<algorithm>
# define gc() (p1==p2&&(p2=(p1=buffer)+fread(buffer,1,1<<20,stdin),p1==p2)?EOF:*p1++)
using namespace std;
typedef unsigned int UI;
const int N=5e5+10;
const int MAXN=5e5;

char buffer[1<<20],*p1,*p2;
UI a[N],b[N],tmp[2][2],ans[2][2][2],X[N];
struct heyiwei
{
    struct segnote
    {
        UI g[2][2];
        void cheng(UI (*x)[2],UI (*y)[2])  //维护线段树节点的 push_up
        {
            g[0][0]=x[0][0]*y[0][0]+x[0][1]*y[1][0];
            g[0][1]=x[0][0]*y[0][1]+x[0][1]*y[1][1];
            g[1][0]=x[1][0]*y[0][0]+x[1][1]*y[1][0];
            g[1][1]=x[1][0]*y[0][1]+x[1][1]*y[1][1];
        }
        void cal(UI (*x)[2]) //查询用的矩阵乘法
        {
            tmp[0][0]=x[0][0];  tmp[0][1]=x[0][1];
            tmp[1][0]=x[1][0];  tmp[1][1]=x[1][1];
            x[0][0]=g[0][0]*tmp[0][0]+g[0][1]*tmp[1][0];
            x[0][1]=g[0][0]*tmp[0][1]+g[0][1]*tmp[1][1];
            x[1][0]=g[1][0]*tmp[0][0]+g[1][1]*tmp[1][0];
            x[1][1]=g[1][0]*tmp[0][1]+g[1][1]*tmp[1][1];
        }
    }segtree[N<<2];
    void build_tree(int x,int left,int right,UI *c)
    {
        if(left==right)
        {
            segtree[x].g[0][0]=c[left];  segtree[x].g[0][1]=1-c[left];
            segtree[x].g[1][0]=1+c[left]; segtree[x].g[1][1]=-c[left];
            return ;
        }
        int mid=(left+right)>>1;
        build_tree(x<<1,left,mid,c);
        build_tree(x<<1|1,mid+1,right,c);
        segtree[x].cheng(segtree[x<<1].g,segtree[x<<1|1].g);
    }

    void update(int x,int pos,int k,int l,int r)
    {
        if(l==r)
        {
            segtree[x].g[0][0]=k;  segtree[x].g[0][1]=1-k;
            segtree[x].g[1][0]=1+k; segtree[x].g[1][1]=-k;
            return ;
        }
        int mid=(l+r)>>1;
        if(pos<=mid) update(x<<1,pos,k,l,mid);
        else update(x<<1|1,pos,k,mid+1,r);
        segtree[x].cheng(segtree[x<<1].g,segtree[x<<1|1].g);
    }

    void query(int x,int left,int right,int opt,int l,int r)
    {
        if(left<=l&&r<=right)
        {
            segtree[x].cal(ans[opt]);
            return ;
        }
        int mid=(l+r)>>1;
        // 注意乘的顺序，我是每次右乘，故先算右边。具体因人而异
        if(right>mid) query(x<<1|1,left,right,opt,mid+1,r);
        if(left<=mid) query(x<<1,left,right,opt,l,mid);
    }
}A,B;

void read()
{
    return ;
}

template <typename T,typename ...Args>
void read(T &x,Args &...args)
{
    x=0;
    char ch=gc();
    while(ch<'0'||ch>'9') ch=gc();
    while(ch>='0'&&ch<='9')
    {
        x=x*10+ch-'0';
        ch=gc();
    }
    read(args...);
}

void init()// 随机数 异或 hash
{
    random_device r;
    mt19937 d(r());
    uniform_int_distribution <int> rnd(1,2000000000);
    for(int i=0;i<=MAXN;i++) X[i]=rnd(d);
}

bool check()
{
    if(ans[0][0][0]==ans[1][0][0]&&ans[0][0][1]==ans[1][0][1]&&ans[0][1][0]==ans[1][1][0]&&ans[0][1][1]==ans[1][1][1]) return true;
    return false;
}

int main()
{
    init();
    int n,m,l1,r1,l2,r2,x,y,opt;
    read(n,m);
    for(int i=1;i<=n;i++) read(a[i]),a[i]=X[a[i]];
    for(int i=1;i<=n;i++) read(b[i]),b[i]=X[b[i]];
    A.build_tree(1,1,n,a);
    B.build_tree(1,1,n,b);
    for(int i=1;i<=m;i++)
    {
        read(opt);
        if(opt==1)
        {
            read(l1,r1,l2,r2);
            ans[0][0][0]=ans[1][0][0]=ans[0][1][1]=ans[1][1][1]=1;
            ans[0][0][1]=ans[1][0][1]=ans[0][1][0]=ans[1][1][0]=0;
            A.query(1,l1,r1,0,1,n);
            B.query(1,l2,r2,1,1,n);
            if(check()) puts("Yes");
            else puts("No");
        }
        else if(opt==2)
        {
            read(x,y);
            y=X[y];
            A.update(1,x,y,1,n);
        }
        else
        {
            read(x,y);
            y=X[y];
            B.update(1,x,y,1,n);
        }
    }
    return 0;
}
```
:::

## 深入探究

自己 yy 了一种位运算的矩阵乘法，但仍然因为构造太特殊被 hack 了。想看的可以来 [这里](https://www.luogu.com.cn/article/hsnmub1p)，就不占用篇幅了。

### 非矩阵运算

至于非矩阵运算，我就简单提一句：

$(a,b)\otimes(c,d)=(ac,ad+b)$，单位元是 $(1,0)$，构造方法是 $(-1,a)$，这样也许较为常见。

:::warning[此方法也已被 hack]
源于这个[工单](https://www.luogu.com.cn/ticket/GEKB045918)。原因与上面的错误构造类似，都是因为线性运算，导致拥有一些性质。可以自己算一下。

hach 数据：

```
14 1
0 2 0 2 1 2 1 0 2 0 2 1 2 1
520 520 0 0 0 0 0 0 0 0 0 0 0 0
1 1 14 1 2
```

也可以看原题的题解说明，[D 题最后一页](https://qoj.ac/download.php?type=attachments&id=1244&r=1)。
:::

我在这方面的研究不深，~~其实也是我懒了~~，有时间再补充一下吧。

## 后记

笔者能力有限，难免会有错误，欢迎大家指出。

另外欢迎大家探索新的、好用的、快的构造方式（例如非矩阵运算的位运算）。可以写在评论区里，也可以私信我。我有时间会加在 [这里](https://www.luogu.com.cn/article/hsnmub1p) 的。

感谢 @[DYYqwq](luogu://user/719978) 指出了我原来构造方式错误的本质。（当时一直咕着）

感谢 @[NanakoCodamorTulip](luogu://user/803885) 发了个工单，使我不得不提上日程并深度思考，让我发现了构造的特殊性。

感谢 @[Wxb2010](luogu://user/1415227) 和我探究了错误的原因以及给出了修正方案。
