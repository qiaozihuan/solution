首先转化一下题意：保留最多的未修改位置使之符合条件。我们把要修改的位置称为「空位」。

- **观察：** 如果 $s_1,s_2\ (s_1,s_2\le 10^8)$ 之间有两个空位，必然存在一组符合条件的解。

  **证明**：令第一个空位与 $s_1$ 的和为 $a^2$，第二个空位与 $s_2$ 的和为 $b^2$，则需要满足 $a^2-s_1+b^2-s_2=c^2$。设 $s_1+s_2=k$，整理一下式子：$a^2+b^2-c^2=k$。

  利用平方差公式：$a^2+(b+c)(b-c)=k$。不妨钦定 $c=b+1$，有 $a^2=2b+k+1$。

  如果不考虑 $a^2\ge s_1,b^2\ge s_2$ 的限制，容易构造一组解。设 $\lim=3\times 10^4$，对 $k$ 进行分类讨论：

  - $k$ 为奇数时，$a=\lim$，$b=\dfrac{\lim^2-k-1}{2}$，容易发现 $a^2,b^2$ 均不超过 $10^{18}$ 且大于 $10^8$，显然符合要求。
  - $k$ 为偶数时，$a=\lim+1$，$b=\dfrac{(\lim+1)^2-k-1}{2}$。

- **推论：** 如果 $s_1,s_2\ (s_1,s_2\le 10^8)$ 之间的空位个数 $\ge 2$，必然存在一组符合条件的解。

  **证明：** 往 $s_1$ 的后面循环填 $10^8-s_1$ 和 $s_1$，直到剩下两个空位即可。

接下来考虑空位数量 $<2$ 的情况。没有空位的情况很好判断。只剩下空位数 $=1$ 的情况了。

不妨令 $s_1\ge s_2$。还是一样，列出方程 $a^2-s_1=b^2-s_2$，因为这个空位的值需要同时满足两个条件。类似地，$a^2-b^2=(a+b)(a-b)=s_1-s_2$。分类讨论：

- $s_1-s_2$ 为奇数时：令 $a=b+1$，那么有 $b=\dfrac{s_1-s_2-1}{2}$。
- 否则，因为 $a+b,a-b$ 同奇偶，有解仅当 $s_1-s_2$ 为 $4$ 的倍数。令 $a=b+2$，那么有 $b=\dfrac{s_1-s_2}{2}-1$。
- 注意判断 $a^2\ge s_1$ 并且 $b^2\ge s_2$。由于我们在有解判断的过程中顺便还最大化了 $a,b$，所以如果这组解不满足的话，就没有其它解能够满足了。

引理讲完了，现在就需要运用到题目上。设 $f_i$ 为区间 $[1,i]$ 中且 $i$ 被保留时，至多保留多少个数。转移则枚举上一个被保留的位置 $j$，如果 $i,j$ 之间有合法的填空方式则有 $f_i\gets f_j+1$。朴素实现是 $O(n^2)$ 的，但根据之前的观察，对于 $j<i-2$ 时仅需要统计 $\max f_j$ 即可。

时间复杂度 $O(n)$，构造只需要从转移数组倒推就行了。

```cpp
#include<bits/stdc++.h>
#define int long long
#define For(i,a,b) for(int i=(a);i<=(b);++i)
#define Rof(i,a,b) for(int i=(a);i>=(b);--i)
using namespace std;
const int Maxn=1e6,inf=3e4;

inline int read()
{
    int x=0,f=1;
    char ch=getchar();
    while(ch<'0' || ch>'9')
    {
        if(ch=='-') f=-1;
        ch=getchar();
    }
    while(ch>='0' && ch<='9')
    {
        x=x*10+ch-'0';
        ch=getchar();
    }
    return x*f;
}

int n,a[Maxn+5],f[Maxn+5],g[Maxn+5],ans[Maxn+5];
unordered_map<int,int> mp;

inline int sqr(int x) {return x*x;}
inline int Get1(int s1,int s2)
{
    int k=abs(s1-s2); if(s1<s2) swap(s1,s2);
    if(k==0) return sqr(inf)-s1;
    if(k%4==1 || k%4==3) return sqr(k/2)-s2;
    else if(k%4==0) return sqr(k/4+1)-s1;
    else return -1;
}
inline int Get(int s1,int s2)
{
    int k=Get1(s1,s2);
    if(k<0) return -1; else return k;
}
inline int Find(int s1,int s2)
{
    if(mp.find(s1+s2)==mp.end()) return -1;
    else return mp[s1+s2];
}
inline void Solve(int s1,int s2,int &t1,int &t2)
{
    int k=s1+s2;
    if(k&1) t1=sqr(inf)-s1,t2=sqr((sqr(inf)-k-1)/2)-s2;
    else t1=sqr(inf+1)-s1,t2=sqr((sqr(inf+1)-k-1)/2)-s2;
}

signed main()
{
    n=read();
    For(i,1,n) a[i]=read(),ans[i]=a[i];
    For(i,0,inf) mp[i*i]=i;
    f[1]=1,f[2]=(Find(a[1],a[2])!=-1?2:1);
    for(int i=3,j=0,p=0;i<=n;++i)
    {
        if(i>=3 && f[i-3]>=j) j=f[i-3],p=i-3;
        f[i]=j+1,g[i]=p;
        if(Find(a[i-1],a[i])!=-1 && f[i-1]+1>=f[i])
            f[i]=f[i-1]+1,g[i]=i-1;
        if(Get(a[i-2],a[i])!=-1 && f[i-2]+1>=f[i])
            f[i]=f[i-2]+1,g[i]=i-2;
    }
    int all=f[n],p=n;
    if(f[n-1]>all) p=n-1,all=f[n-1];
    if(f[n-2]>all) p=n-2,all=f[n-2];
    cout<<n-all<<endl;
    if(p==n-1) ans[n]=sqr(inf)-a[n-1];
    if(p==n-2) ans[n-1]=sqr(inf)-a[n-2],ans[n]=sqr(inf)-ans[n-1];
    for(int i=p;i;i=p)
    {
        p=g[i];
        if(i==1) break;
        if(i==2)
        {
            if(Find(a[1],a[2])==-1) ans[1]=sqr(inf)-a[2];
            break;
        }
        if(p==i-1) continue;
        if(p==i-2) {ans[i-1]=Get(a[i-2],a[i]); continue;}
        For(j,p+1,i-3) ans[j]=sqr(10000)-ans[j-1];
        Solve(ans[i-3],ans[i],ans[i-2],ans[i-1]);
    }
    For(i,1,n) assert(ans[i]>=0);
    For(i,1,n) printf("%lld ",ans[i]);
    printf("\n");
    return 0;
}
```
