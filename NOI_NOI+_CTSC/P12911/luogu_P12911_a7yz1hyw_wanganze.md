## 背景
随机化算法过了。我用的基于时间的种子看上去很难被 Hack。

前置知识：[P14952 过河卒](https://www.luogu.com.cn/problem/P14952)。~~从这题过来的。~~

你问我为什么一道紫题的题解背景是黑的？

因为这题要求很松，$n$ 只需要小于等于 $100$，可以构造。那题不能构造，只能随机化做。
## 分析
虽然这题松很多可以直接构造，但是随机化做法依然可以通过。

取 $n=34$ ，此时全 $1$ 棋盘有 $7219428434016265740$ 种方案，大约是 $7\times 10^{18}$，比 $k$ 大半个数量级，因为解的方案很多，随机化即可。

下面是随机调整算法做法：

每次先生成一个全 $1$ 的矩阵，然后随便扰动几个防止重复调整。

然后不停的调整，dp 算出把每个位置变成 $0$ 后的方案数，选择和 $k$ 最接近的但是大于等于 $k$ 的一个修改，然后继续调整直到没法大于 $k$ 或者成功了。

如果没法大于 $k$ 就直接重新生成全 $1$ 的矩阵。重复生成若干次就找到解了。
## 实现
```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long LL;
const int N = 50;
int a[N][N],n;
LL f[N][N],g[N][N],h[N][N];
LL calc()
{
	memset(f,0,sizeof f);
	if(!a[1][1] || !a[n][n]) return -1;
	f[1][1] = 1;
	for(int i = 1; i <= n; i ++)
		for(int j = 1; j <= n; j ++)
			if((i != 1 || j != 1) && a[i][j]) f[i][j] = f[i - 1][j] * a[i - 1][j] + f[i][j - 1] * a[i][j - 1];
	return f[n][n];
}
void get_h()
{
	memset(g,0,sizeof g);
	memset(h,0,sizeof h);
	if(!a[1][1] || !a[n][n])
	{
		memset(f,-1,sizeof f);
		return;
	}
	g[n][n] = 1;
	for(int i = n; i >= 1; i --)
		for(int j = n; j >= 1; j --)
			if((i != n || j != n) && a[i][j]) g[i][j] = g[i + 1][j] * a[i + 1][j] + g[i][j + 1] * a[i][j + 1];
	for(int i = 1; i <= n; i ++)
		for(int j = 1; j <= n; j ++)
			if(a[i][j]) h[i][j] = f[n][n] - f[i][j] * g[i][j];
}
int main()
{
	ios::sync_with_stdio(false);
	cin.tie(0);
	mt19937 rd(chrono::steady_clock::now().time_since_epoch().count());
	LL x;
	cin>>x;
	n = 34;
	for(int i = 1; i <= n; i ++)
		for(int j = 1; j <= n; j ++) a[i][j] = 1;
	int pos = 0,flag = 0;
	cout<<n<<'\n';
	while(calc() != x)
	{
		if(calc() == x)
		{
			for(int i = 1; i <= n; i ++,cout<<'\n')
				for(int j = 1; j <= n; j ++)
					if(a[i][j]) cout<<".";
					else cout<<"#";
			flag = 1;
			break;
		}
		get_h();
		h[0][0] = calc();
		int mini = 0,minj = 0;
		for(int i = 1; i <= n; i ++)
			for(int j = 1; j <= n; j ++)
				if(h[i][j] >= x && h[i][j] < h[mini][minj]) mini = i,minj = j;
		if(flag) break;
		if(!mini)
		{
			for(int i = 1; i <= n; i ++)
				for(int j = 1; j <= n; j ++) a[i][j] = 1;
			for(int i = 1; i <= 10; i ++)
			{
				int mini = rd() % n + 1,minj = rd() % n + 1;
				while(mini == 1 && minj == 1 || mini == n && minj == n)	mini = rd() % n + 1,minj = rd() % n + 1;
				a[mini][minj] = 0;
			}
		}
		else a[mini][minj] = 0;
	}
	if(flag) return 0;
	for(int i = 1; i <= n; i ++,cout<<'\n')
		for(int j = 1; j <= n; j ++)
			if(a[i][j]) cout<<".";
			else cout<<"#";
	return 0;
}
```
