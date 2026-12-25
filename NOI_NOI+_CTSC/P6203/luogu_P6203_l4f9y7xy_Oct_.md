### [题目传送门](https://www.luogu.com.cn/problem/P6203)

## 题目大意
给定两个长度为 $N$ 的序列，要给这两个序列的数连线。连线只能在两个序列之间进行，且连线不能交叉，每个数最多只能选一次。连线从左到右进行，每次连线收益为这两个数的乘积。对于两个序列，都有：每段连续的没被选中的数的和的平方为损失。

## 解题思路
1. $O(n^4)$：

$f_{i,j}$ 代表 $a$ 序列前 $i$ 个数，$b$ 序列前 $j$ 个数中 $i,j$ 必选所得到的最优收益。

2. $O(n^3)$：

可以发现对于 $k+1$ 到 $i$ 以及 $l+1$ 到 $j$ 这两段数之间可以**再连线**，而且答案不会更劣。

于是有 $k=i-1$ 或者 $l=j-1$。

$$f_{i,j}=a_i \times b_j+ \max (f_{k,j-1}-(suma_{i-1}-suma_k)^2,f_{i-1,l}-(sumb_{j-1}-sumb_l)^2)$$

3. $O(n^2)$：

事实上以上的方程是可以用**斜率优化**的。只不过是同时依赖于两个斜率优化方程而已。于是，对于每个 $i,j$ 开一个单调队列，维护即可。

**提示：**打斜率优化的时候一定要注意等号，而且最好从凸包的角度来理解，来实现，比较不容易出错。

## 参考代码：
```cpp
#include<bits/stdc++.h>
#define ya(k)   (sb[k]*sb[k]-f[i-1][k])
#define xa(k)   (sb[k])
#define yb(k)   (sa[k]*sa[k]-f[k][j-1])
#define xb(k)   (sa[k])
using namespace std;
typedef long long ll;
int n;
ll a[1010],b[1010],qa[1010][1010],qb[1010][1010],sa[1010],sb[1010],ha[1010],hb[1010],ta[1010],tb[1010];
ll f[1010][1010],sum;
int main()
{
    scanf("%d",&n);
    int i,j;
    for(i=1;i<=n;i++)    
		scanf("%lld",&a[i]),sa[i]=sa[i-1]+a[i];
    for(i=1;i<=n;i++)    
		scanf("%lld",&b[i]),sb[i]=sb[i-1]+b[i];
    for(i=1;i<=n;i++)    
		ha[i]=hb[i]=1,f[0][i]=-sb[i]*sb[i],f[i][0]=-sa[i]*sa[i];
    sum=-1,sum<<=60;
    for(i=1;i<=n;i++)
    {
        for(j=1;j<=n;j++)
        {
            f[i][j]=-sa[i-1]*sa[i-1]-sb[j-1]*sb[j-1]+a[i]*b[j];
            while(ha[i]<ta[i]&&(ya(qa[ha[i]+1][i])-ya(qa[ha[i]][i]))<=(xa(qa[ha[i]+1][i])-xa(qa[ha[i]][i]))*2*sb[j-1])    
				ha[i]++;
            if(i>1)  
				f[i][j]=max(f[i][j],f[i-1][qa[ha[i]][i]]+a[i]*b[j]-(sb[j-1]-sb[qa[ha[i]][i]])*(sb[j-1]-sb[qa[ha[i]][i]]));
            while(ha[i]<ta[i]&&(ya(qa[ta[i]][i])-ya(qa[ta[i]-1][i]))*(xa(j)-xa(qa[ta[i]][i]))>=(ya(j)-ya(qa[ta[i]][i]))*(xa(qa[ta[i]][i])-xa(qa[ta[i]-1][i])))    
				ta[i]--;
            qa[++ta[i]][i]=j;
            while(hb[j]<tb[j]&&(yb(qb[hb[j]+1][j])-yb(qb[hb[j]][j]))<=(xb(qb[hb[j]+1][j])-xb(qb[hb[j]][j]))*2*sa[i-1])    
				hb[j]++;
            if(j>1)  
				f[i][j]=max(f[i][j],f[qb[hb[j]][j]][j-1]+a[i]*b[j]-(sa[i-1]-sa[qb[hb[j]][j]])*(sa[i-1]-sa[qb[hb[j]][j]]));
            while(hb[j]<tb[j]&&(yb(qb[tb[j]][j])-yb(qb[tb[j]-1][j]))*(xb(i)-xb(qb[tb[j]][j]))>=(yb(i)-yb(qb[tb[j]][j]))*(xb(qb[tb[j]][j])-xb(qb[tb[j]-1][j])))    
				tb[j]--;
            qb[++tb[j]][j]=i;
            sum=max(sum,f[i][j]-(sa[n]-sa[i])*(sa[n]-sa[i])-(sb[n]-sb[j])*(sb[n]-sb[j]));
        }
    }
    printf("%lld",sum);
    return 0;
}
```
参考自[这里](https://www.cnblogs.com/lazycal/p/3262707.html)和[这里](https://www.cnblogs.com/CQzhangyu/p/6406053.html)，[博客](https://www.luogu.com.cn/blog/Sky-Dream128512/solution-p6203)食用更佳！！！
