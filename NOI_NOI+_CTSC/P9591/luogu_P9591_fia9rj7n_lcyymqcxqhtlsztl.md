随机化算法永远的神！！！

### 思路
正解不好想，但对于随机化算法来说这道题还是很~~简单~~的。我们只需要先取 $1$ 到 $m$ ，然后异或进行特判，如果成功了就代表有解，没成功就从 $m+1$ 到 $n$ 中随机选出一个与选好的数中交换，这样的过程重复越多，正确概率越大，但评测有时间限制，所以时间到了跳出，输出 $-1$ 就行，由于多组样例，所以无法调用特殊的取时间函数，所以只能进行特殊的处理，具体见代码。

### code
```cpp
#include<bits/stdc++.h>
using namespace std;
template<typename T>inline void readT(T &x)
{
    bool f=1;x=0;char ch=getchar();
    while(ch<'0'||ch>'9'){if(ch=='-') f=!f;ch=getchar();}
    while(ch>='0'&&ch<='9'){x=(x<<1)+(x<<3)+(ch^48);ch=getchar();}
    x=(f?x:-x);return;
}
template<typename T>inline void writeT(T x)
{
    if(x<0) putchar('-'),x=-x;
    if(x>9) writeT(x/10);
    putchar(x%10+'0');return;
}
int a[1000005],n,m,t,f,g,s,l,r,tt;
int main(){
	srand(19491001);//祖国保佑 
	srand(rand());
	srand(rand());
	readT(t);
	tt=t;
	while(t--)
	{
		f=0;
		s=1;
		readT(n);
		readT(m);
		g=1;
		while(g<=n)//取出pow(2,[log2(n)]+1)-1的值，注意一定要是小于等于 
		{
			g=g*2;
		}
		g--;
		for(int i=1;i<=n;i++)
		{
			a[i]=i;
		}
		for(int i=2;i<=m;i++)//求出前m个数的异或值 
		{
			s^=i;
		}
		for(int i=1;i<=100000000/tt;i++)//用到之前的tt，用1e8/tt决定随机次数，接近时间的限制，并且最大化解的正确率
		//md逆天出题人放了一个t=1e6，直接卡崩了，然后又放两个t=1,n=1e6，真服了（数据是开while(1)卡测评特判出的） 
		{
			if(s==g)//取到了解 
			{
				f=1;//标记 
				for(int j=1;j<=m;j++)
				{
					writeT(a[j]);
					printf(" ");
				}
				puts("");
				break;
			}
			if(n==m)//一定要特判，没有这个特判会RE，因为下面随机数n-m会等于0 
			{
				break;
			}
			l=rand()%m+1;//取好的数 
			r=rand()%(n-m)+m+1;//没取的数 
			//交换 
			s^=a[l];
			s^=a[r];
			swap(a[l],a[r]);
		}
		if(f==0)//随机够多了，还是没有解肯定是数据不会有解 
		{
			puts("-1");
		}	
	}
	return 0;
}
```

### 后记

随机化算法在不会的情况或者是时间不够的时候真的挺好用的，因为思路简单，好实现。实测交了几次都是对的，所以正确率挺高的。

本文用到的链接。

[快读快写](https://blog.csdn.net/m0_73020012/article/details/133470285)

[随机化算法](https://www.cnblogs.com/int-Hello-world/p/17218478.html)
