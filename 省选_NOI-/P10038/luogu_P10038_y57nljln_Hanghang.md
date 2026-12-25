好题！讲讲我自己场上的思路历程把。

首先把 $n\le 6$ 的部分分拿了。

手玩 $n=7,8,9,10$ 大概找到了些规律

>当前局面的最大值影响左右方向的断点，左边一定向左走，右边一定向右走
>
>每次一定是一坨点向一个方向移动，一个点向另一个方向移动。

 $n=8$ 得情况大概的贪心过程：

```cpp
a b c d e f g h -> 0 b c d e f g 0 #
b 0 0 c d e f g -> 0 0 0 c d e f 0 #
0 0 c d e 0 0 f -> 0 0 c d e 0 0 0 #
0 c 0 0 d e 0 0 -> 0 c 0 0 d e 0 0
c 0 0 0 0 d e 0 -> 0 0 0 0 0 d e 0 #
0 0 0 0 d 0 0 e -> 0 0 0 0 d 0 0 0
```

具体而言就是当遇到 ```#``` 局面（只有左右两侧有连续段 $0$ ），整体向 $0$ 多的那个方向移动，剩下一个往另一个方向移动。

要达成这一目标将剩下的这一个设置为当前局面最大值即可。

代码比较好写：（模拟每次遇到 `#` 局面左右两边零的个数即可）

```cpp
#include<bits/stdc++.h>
using namespace std;

typedef long long ll;
const int N=1e6+3;
int n,a[N]; 
int main()
{
	cin>>n;a[n]=2;a[1]=1;
	int x=n,l=2,r=n-1,kl=1,kr=1;
	while(x>2)
	{
		if(kl<=kr)a[l]=x,l++,kr-=kl,kl=kl*2+1;
		else a[r]=x,r--,kl-=kr,kr=kr*2+1;
		x--;
	}
	for(int i=1;i<=n;i++)cout<<a[i]<<" ";
}
```

本以为直接过了，结果一看只有 `35` 分，看到除了 $n=12$ 其他小的点都过了，比较奇怪。

没办法，只有打个暴力先看看情况：

```cpp
#include<bits/stdc++.h>
using namespace std;

typedef long long ll;
const int N=1e6+3;
int n,ans,a[N],b[N],k[N];
bool Chk()
{
	int mk=0;
	for(int i=2;i<n;i++)mk+=a[i]>0;
	return mk>=2; 
}
int Ans()
{
	int cnt=0;
	for(int i=1;i<=n;i++)a[i]=b[i];
	while(Chk())
	{
		a[1]=a[n]=0;int mx=0,z=0,fl=0;cnt++;
		for(int i=1;i<=n;i++)if(a[i]>a[mx])mx=i;
		for(int i=1;i<=n;i++)if(i!=mx)z=max(z,a[i]);
		for(int i=1;i<mx;i++)if(a[i]==z)fl=1;
		if(fl)
		{
			for(int i=1;i<mx-1;i++)a[i]=a[i+1];
			for(int i=n;i>mx;i--)a[i]=a[i-1];
			a[mx]=a[mx-1]=0;
		}
		else
		{
			for(int i=1;i<mx;i++)a[i]=a[i+1];
			for(int i=n;i>mx+1;i--)a[i]=a[i-1];
			a[mx]=a[mx+1]=0;
		}
	}
	return cnt;
}
int main()
{
	cin>>n;b[n]=2;b[1]=1;
	for(int i=2;i<n;i++)b[i]=i+1;
	while(1)
	{
		int x=Ans();
		if(x>ans)
		{
			ans=x;
			for(int i=1;i<=n;i++)k[i]=b[i];
		}
		if(!next_permutation(b+2,b+n))break;
	}
	cout<<ans<<endl;
	for(int i=1;i<=n;i++)cout<<k[i]<<" ";
}
```

$n=12$ 的时候答案是

```cpp
1 12 10 8 6 5 7 9 4 11 3 2
```

模拟过程：

```cpp
1 12 10 8 6 5 7 9 4 11 3 2 -> 0 12 10 8 6 5 7 9 4 11 3 0
12 0 0 10 8 6 5 7 9 4 11 3 -> 0 0 0 10 8 6 5 7 9 4 11 0
0 0 10 8 6 5 7 9 4 0 0 11  -> 0 0 10 8 6 5 7 9 4 0 0 0
0 10 0 0 8 6 5 7 9 4 0 0   -> 0 10 0 0 8 6 5 7 9 4 0 0
10 0 0 0 0 8 6 5 7 9 4 0   -> 0 0 0 0 0 8 6 5 7 9 4 0
0 0 0 0 8 6 5 7 0 0 9 4    -> 0 0 0 0 8 6 5 7 0 0 9 0
0 0 0 8 6 5 7 0 0 0 0 9    -> 0 0 0 8 6 5 7 0 0 0 0 0
...
```

看到这里应该就发现了问题，它会向右同时走了俩数并非我们观察的只会走一个。

这时我就明白贪心大抵是没了前途。

注意到其实 `#` 局面是非常好设计 `dp` 的，那就直接大力设 $f_{x,y}$ 表示 `#` 局面左边还剩下 $x$ 个 $0$，右边还剩 $y$ 个 $0$ 此时还能走多少秒。

注意到最大值直接影响全局走向，那直接枚举最大值位置以及最大值本身的走向，大力记忆化搜索即可。（转移方程跟一开始的贪心类似，只是加了个最大值位置）

现在要求方案，注意到最大值走向由次大值在左侧还是右侧直接有关（与次大值位置相反），一种比较好的方案是在最大值走的方向上放最小的几个数，找位置的时候跟求 $f$ 数组类似再写个记忆化搜索即可。

复杂度 $O(n^3)$。

```cpp
#include<bits/stdc++.h>
using namespace std;

typedef long long ll;
const int N=103;
int n,st,ed,kl,kr,a[N],f[N][N],g[N][N],h[N][N];
int Dfs(int x,int y)
{
	if(x+y>=n-1)return 0;
	if(f[x][y]!=-1)return f[x][y];
	int res=0,pos=0,op=0;
	for(int i=1,z;i<n-x-y&&i+x-1<=y;i++)
		if((z=i+x-1+Dfs(i+x+i+x-1,y-(i+x-1)))>res)res=z,pos=i,op=0;
	for(int i=1,z;i<n-x-y&&i+y-1<=x;i++)
	    if((z=i+y-1+Dfs(x-(i+y-1),i+y+i+y-1))>res)res=z,pos=i,op=1; 
	g[x][y]=pos;h[x][y]=op;return f[x][y]=res;
}
void Out(int x,int y)
{
	if(x+y>=n-1)return;
	if(!h[x][y])
	{
		a[kl+g[x][y]-1]=ed--;
		for(int i=g[x][y]-1;i>0;i--)a[kl+i-1]=st++;
		kl+=g[x][y];
		Out(g[x][y]+x+g[x][y]+x-1,y-(g[x][y]+x-1));
	}
	else
	{
		a[kr-g[x][y]+1]=ed--;
		for(int i=g[x][y]-1;i>0;i--)a[kr-i+1]=st++;
		kr-=g[x][y];
		Out(x-(g[x][y]+y-1),g[x][y]+y+g[x][y]+y-1);
	}
}
int main()
{
	cin>>n;memset(f,-1,sizeof(f));
	if(n<=6)
	{
		for(int i=1;i<=n;i++)cout<<i<<" ";
		return 0;
	}
	a[n]=2;a[1]=1;st=3;ed=n;kl=2;kr=n-1;
	Dfs(1,1);Out(1,1);
	for(int i=1;i<=n;i++)if(!a[i])a[i]=ed--;
	for(int i=1;i<=n;i++)cout<<a[i]<<" ";
}
```

后记：出题组说我的代码是 $O(n^2)$ 的？不懂，但是感觉复杂度确实会比普通区间 dp 稍微优秀一点。（希望出题组能解答一下）

std 在写啥呀，不是很能看懂，感觉有点麻烦了。
