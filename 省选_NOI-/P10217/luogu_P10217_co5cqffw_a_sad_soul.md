世界上有种痛是你会写但是 CE 的痛。


首先条件有 x 和 y ， 为了讨论方便我们仅讲一个 x 就行了，y 的条件同理可得 。

### 1.符号规定

- $sum[p]$ 表示的是数组 x 的前缀和,即 $sum[p]=\sum\limits_{i=1}^{n}{x_i}$

- $SumX$ 表示的是 x 中所有元素的和 ， 即 $sumX=sum[n]$

分析原式子 ， 把一个循环拆成两个：

$$\large\sum\limits_{i=1}^{m}{x_i^{'}+x_{i \mod m}}=\sum\limits_{i=1}^{m}x_i^{'}+\sum\limits_{i=1}^{m}x_{i\mod n}=x\ \ \ \ \ \ \ \ (1)$$

然后根据 $|x_i^{'}|\le k$ (不讨论 $y$ )得到 $$\large|\frac{1}{m}\sum\limits_{i=1}^{m}x_i^{'}|\le k\ \ \ \ \ (2)$$ 

我们令 $X=\sum\limits_{i=1}^{m}x_i^{'}$ ， 然后变形 (1) 式 ：

$$\large X+\sum\limits_{i=1}^{m}{x_{i\mod n}}=x$$

$$\large\Rightarrow X=x-\sum\limits_{i=1}^{m}x_{i\mod n}\ \ \ \ (3)$$

将 $(2)$ 和 $(3)$ 关联起来 ：


$$\large|\frac{1}{m}(x-\sum\limits_{i=1}^{m}x_{i\mod n})|\le k$$


两边乘 $\large\frac{1}{m}$ 然后移项得：

$$\large|x-\sum\limits_{i=1}^{m}x_{i\mod n}|-mk\le 0$$

令 $m=nt+p$ ,其中 $n\in N,p=1,2,3,...,n-1$

于是上式可以变为

$$\large|x-SumX*t-sum[p]|-(nt+q)k\le 0$$

然后看到 $p$ 的枚举量很小于是我们枚举每个 $p$ ，答案函数就简单地变为一个单峰的关于 $t$ 的函数 。

![](https://cdn.luogu.com.cn/upload/image_hosting/nij8ehgm.png)

如图答案即为最左边小于等于0的点。

我们可以对每个 $p$ 先三分找到最小值再二分更新答案即可。

时间复杂度 $O(nlogn)$。

然后恭喜你 ，最后一个点 T 了。

因为他只给了 500ms ，所以我们要考虑卡常。

考虑到如果当前已经有答案并且已经在当前函数最低点的左边 ， 那么我们仅对其进行二分即可，如果该答案点值大于0 ， 那么直接跳过，原因自证。否则进行一次三分和二分更新。

然鹅，还是有可能被极端数据卡掉(虽然会构造但是就不摆上来了doge) 。 解决办法是随机跑点就行 。

放一个代码（可以被卡掉的）：

```cpp
#include<bits/stdc++.h>
#define MAXN 200005
using namespace std;
__int128 abs(__int128 x)
{
if(x>=0)return x;
return -x;
}
long long read()
{
    long long x=0,f=1;char ch=getchar();
    while(ch<'0'||ch>'9'){if(ch=='-')f=-1;ch=getchar();}
    while(ch>='0'&&ch<='9'){x=(x<<1)+(x<<3)+(ch^48);ch=getchar();}
    return x*f;
}
long long n,k,x,y;
long long X[MAXN],Y[MAXN];
__int128 GetSum(__int128 q,__int128 t)
{
    __int128 a=x-X[q];
    __int128 b=y-Y[q];
    __int128 mult=k*(q+n*t);
    return abs(a-X[n]*t)+abs(b-Y[n]*t)-mult;
}
void write(__int128 x)
{
    if(x<0)putchar('-'),x=-x;
    if(x>=10)write(x/10);
    putchar('0'+x%10);
}
long long getMinnPos(long long q)
{
    long long l=0,r=1e12,mid;
    while(l+2<r)
    {
        mid=(l+r)>>1;
        if(GetSum(q,mid)>GetSum(q,mid+1))l=mid;
        else r=mid;  
        //write(GetSum(q,mid));putchar(' ');
        //write(GetSum(q,mid+1));putchar('\n');
    }
    long long re=-1;
    for(long long i=r+2;i>=max(l-2,0*1ll);--i)
    {
        if(GetSum(q,i)<=0)re=i;
    }
    return re;
}
long long getans(long long q,long long r)
{
    long long mid,re=r,l=0;
    while(l+2<r)
    {
        mid=(l+r)>>1;
        if(GetSum(q,mid)>0)l=mid+1;
        else re=mid,r=mid-1;
    }
    for(long long i=r+2;i>=max(l-2,0*1ll);--i)
    {
        if(GetSum(q,i)<=0)re=min(i*1ll,re);
    }
    return re;
}
int main()
{
    //freopen("wind.in","r",stdin);
    //freopen("wind.out","w",stdout);
    int T=read();
    while (T--)
    {
        n=read(),k=read(),x=read(),y=read();
        X[0]=Y[0]=0;
        for(int i=1;i<=n;++i)
        {
            X[i]=read()+X[i-1];
            Y[i]=read()+Y[i-1];
        }
        if(x==0&&y==0)
        {
            printf("0\n");continue;
        }
        bool sus=0;
        long long ans=1e17;
        long long T=-1;
        for(int i=1;i<=n;++i)
        {	if(T==-1){
            long long t=getMinnPos(i);
            if(t==-1)continue;
            ans=min(i+n*t,ans);
            sus=1;
            ans=min(ans,getans(i,t+5)*n+i);
            T=ans;
        	continue;
			}
        	if(GetSum(i,ans)>GetSum(i,ans+1)&&GetSum(i,ans)>0)continue;
        	else if(GetSum(i,ans)>GetSum(i,ans+1)&&GetSum(i,ans)<=0)ans=min(ans,getans(i,ans+5)*n+i);
        	else 
        	{
        	long long t=getMinnPos(i);
            if(t==-1)continue;
            ans=min(i+n*t,ans);
            sus=1;
            ans=min(ans,getans(i,t+5)*n+i);
            T=ans;
        	continue;	
			}
		}
        if(sus==1)printf("%lld\n",ans);
        else printf("-1\n");
    }
    
    return 0;
}

```


最后 ， 如果你用了 `__int128` 的话请务必重载 `abs` ,不然就会像我一样提交后吃 CE 然后暴毙（哭）。
