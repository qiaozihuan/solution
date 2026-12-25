# 题解：P2624 [HNOI2008] 明明的烦恼

想起来简单，~~高精度是真恶心~~，就当练习高精度了吧。

这题明显的：[prufer](https://oi-wiki.org/graph/prufer/)，前置要了解一下。

## 解题思路

运用树的 prufer 编码的性质：

 - 树的 prufer 编码的实现：不断删除树中度数为 1 的最小序号的点，并输出与其相连的节点的序号直至树中只有两个节点。
 - 通过观察不难发现：任意一颗 $n$ 个节点的树都可以用长度为 $n-2$ 的 prufer 编码表示；度为 $m$ 的节点的序号在编码中恰好出现 $m-1$ 次。
 - 如何将编码还原为一颗树：从 prufer 编码的最前端开始扫描节点，设该节点序号为 $u$，寻找不在 prufer 编码的最小序号且没有被标记的节点 $v$，连接 $uv$ 并标记 $v$，将 $u$ 从 prufer 编码中删除，扫描下一节点。

这道题就需要将树转换为 prufer 编码。  
下面是具体的推导过程：

令 $n$ 为树的节点数，$d_i$ 为 $i$ 节点的度数，$m$ 为无限制度数的节点数，$tot$ 为度数总和，也就是：

$$tot=\sum^n_{i=1}d_i-1$$

- 所以要求在 $n-2$ 大小的数组中插入 $tot$ 各序号，共有 $C_{n-2}^{tot}$ 种插法。
- 在 $tot$ 各序号排列中插入第一个节点的方法有 $C_{tot}^{d_1-1}$ 种插法。
- 插入第二个节点有 $C_{tot-(d_1-1)}^{d_2-1}$ 种插法
- 以此类推 $\cdots$。

另外还有 $m$ 个节点没有度数限制，所以他们可以任意分配在剩余的 $n-2-tot$ 的空间中，方法总数为：
$$m^{n-2-tot}$$

好的，如果你看到这里了，那么正片开始！

根据乘法原理可知：

$$ans=C_{n-1}^{tot}\times C_{tot}^{d_1-1}\times C_{tot-(d_1-1)}^{d_2-1}\times \cdots \times C_{d_n-1}^{d_n-1}\times m^{n-2-tot}$$

$$\Leftrightarrow \frac{(n-2)!}{(n-2-tot)! tot!}\times \frac{tot!}{(d_1-1)!(tot-d_1+1)!}\times\cdots \frac{(d_n-1)!}{(d_n-1)!0!}\times m^{n-2-tot}$$


不难发现可以约分，于是就得到了：

$$\Leftrightarrow\frac{(n-2)!\times m^{n-2-tot}}{(n-2-tot)!\times (d_1-1)! \times (d_2-1)!\times \cdots\times(d_n-1)!}$$

然后就要高精度了，~~我嫌麻烦~~，显而易见的排列组合一定是整数，所以直接质因数分解，在加起来即可。

于是便诞生了两大写法。

## 代码

先放第一种暴力分解的写法。

```cpp
#include<iostream>
#include<cstring>
#include<string.h>
#include<algorithm>
#include<cmath>
#include<vector>
using namespace std；

int n,nolimit=0,tot=0,ans[10005]={0};

vector<int> prime;

typedef struct{
       int h[400];
       void Init(){memset(h,0,sizeof(h));}

       void mul(int x){
            for(int i=0;i<prime.size();++i)
            while(x%prime[i]==0)
            {h[i]++;x/=prime[i];}
            }
       void div(int x){
            for(int i=0;i<prime.size();++i)
            while(x%prime[i]==0)
            {h[i]--;x/=prime[i];}
            }

       }typenum;typenum sum;

bool Isprime(int x){
     int i;
     for(i=2;i<=sqrt(x);++i)
     if(x%i==0) return 0;
     return 1;
     }

void Makeprime(){
     for(int i=2;i<=n;++i)
     if(Isprime(i)) prime.push_back(i);
     return ;
     }

void Init(){
     cin>>n；
     Makeprime();
   //  for(int i=0;i<prime.size();++i)
   //  cout<<prime[i]<<"  ";cout<<endl;
     sum.Init();
   //  for(int i=0;i<400;++i)
   //  cout<<sum.h[i]<<"  ";
     int d;
     for(int i=1;i<=n;++i)
     {
       cin>>d;

       for(int i=1;i<d;++i)
       sum.div(i);
       if(d==-1)nolimit++;///注意
       else tot+=d-1;//注意
             }
     }

void Work(){
     if(tot>n-2||(tot!=n-2&&nolimit==0)) {cout<<0<<endl;return ；}

     for(int i=1;i<=n-2;++i)
     sum.mul(i)；

     for(int i=1;i<=n-2-tot;++i)
     sum.div(i);

     for(int i=1;i<=n-2-tot;++i)
     sum.mul(nolimit);

     ans[0]=1;
     for(int i=0;i<prime.size();++i)
     while(sum.h[i]>0)
     {
       sum.h[i]--;
       for(int j=0;j<10000;++j)
       ans[j]*=prime[i];

       for(int j=0;j<10000;++j)
       if(ans[j]>9)
       {ans[j+1]+=ans[j]/10;ans[j]%=10;}
                   }

     int i=10000;
     while(ans[i]==0) i--;
     while(i>=0) cout<<ans[i--];
     cout<<endl;
     }

int main()
{
    Init()；
    Work()；
    return 0;
}
```


第二种写法就稍微优化了一点关于质因数分解的部分，稍微提一嘴：

若 $p$ 为质数，则 $n!$ 可分解为一个数 $p^x$，其中：

$$x=\lfloor\frac{n}{p}\rfloor+\lfloor\frac{n}{p^2}\rfloor+\cdots+\lfloor\frac{n}{p^t}\rfloor$$

并且 $p^t<n$。

所以可以得到 $n!=p_1^{x_1}\times p_2^{x_2}\times\cdots\times p_m^{x_m}(p_m<n)$

上第二版代码。

```cpp
#include<iostream>
#include<cstdio>
#include<cstring>
#include<string.h>
#include<cstdlib>
#include<cmath>
#include<fstream>
using namespace std;
//ifstream cin("cin.in");

int n,m=0,tot=0,fenmu[1005]={0},fenzi[1005]={0},prime[1005]={0};
int ans[10005]={0};

void Fenjie(int zz,int a[]){
     int sum;
     for(int i=2;i<=zz;++i)
     if(prime[i])
     {
       sum=i;
       while(sum<=zz)
       {a[i]+=zz/sum;sum*=i;}
             }
     return ;
     }

void Buildprime(){
     int i,j;
     for(i=2;i<=1000;++i)
     {
       for(j=2;j<=sqrt(i);++j)
       if(i%j==0) break;
       if(j>sqrt(i)) prime[i]=1;//,cout<<i<<"  ";
             }//cout<<endl;
     }

int main()
{
    cin>>n;

    Buildprime();

    for(int i=1;i<=n;++i)
    {
      int d;
      cin>>d;
      if(d==-1) {m++;continue;}
      if(d>1) Fenjie(d-1,fenmu);
      tot+=d-1;
            }

    Fenjie(n-2-tot,fenmu);
    Fenjie(n-2,fenzi);

    for(int i=1;i<=1000;++i)
    fenzi[i]-=fenmu[i];

    ans[0]=1;

    for(int i=1;i<=1000;++i)
    while(fenzi[i]>0)
    {
      fenzi[i]--;
      for(int j=0;j<=10000;++j)
      ans[j]*=i;
      for(int j=0;j<=10000;++j)
      if(ans[j]>9)
      {ans[j+1]+=ans[j]/10;ans[j]%=10;}
                     }

    if(m>0)
    for(int i=1;i<=n-2-tot;++i)
    {
      for(int j=0;j<=10000;++j)
      ans[j]*=m;
      for(int j=0;j<=10000;++j)
      if(ans[j]>9)
      {
        ans[j+1]+=ans[j]/10;
        ans[j]%=10;
              }
            }

    if(tot>n-2||(tot<n-2&&m==0)) {cout<<0<<endl;return 0;}

    int i=10000;
    while(ans[i]==0) i--;
   // if(i<=0) cout<<ans[0];
    while(i>=0) cout<<ans[i--];
    cout<<endl;

   
    return 0;

    }
```


完结撒花，感谢 cy 姐姐的支持。
