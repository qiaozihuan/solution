## 做法

直接考虑二分答案```check(x)```不好处理，且单调性有待考虑。将每次```check(x)```的意义改为，使得最后剩下人的能力 $\ge x$ 是否可能。（这个 trick 与[幸运数字](https://www.luogu.com.cn/problem/P11830)的二分做法的转化一致）

这样单调性是显然了。接下来考虑验证 $x$ 是否合法。

认为每次操作是向队列最后加一个人。原先三个人位置保持不变，考虑范围往后移一组而已。于是定义。

>$dp_i$ 表示队列第 $i$ 个人能力 $\ge x$，最少需要的 $\ge x$ 人数。

初始化 $dp_i(i\le n)$，如果 $i$ 位置没有人固定在这那么 $dp_i=1$；如果有人固定且固定的人满足能力 $\ge x$，那么 $dp_i=0$。否则 $dp_i=\inf$。

然后维护一个```queue```模拟这个选择过程。取出开头三个 $x,y,z$，新增一个的代价为 $x+y+z-\max\{x,y,z\}$。

最后会剩下一个值。再统计一下可以自由编排的 $a_i\ge x$ 数量。看看是否满足 $dp_{lst}\le \sum_{i\notin P}[a_i\ge x]$。

## 代码
::::success[Accepted code]
```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int N=1e5+10;
const int inf=11451499991;
int n,m,f[N],a[N];
int md(int x,int y,int z)//取较小两者之和 
{
	return x+y+z-max(x,max(y,z));
}
bool check(int x)
{
	int cnt=0;//可以支配的满足要求人数 
	for(int i=m+1;i<=n;i++)if(a[i]>=x)cnt++;
	queue<int>q;
	for(int i=1;i<=n;i++)
	{
		if(!f[i])q.push(1);
		else if(f[i]>=x)q.push(0);
		else q.push(inf);
	}
	while(q.size()>1)
	{
		int x=q.front();q.pop();int y=q.front();q.pop();int z=q.front();q.pop();
		int cnt=md(x,y,z);
		if(cnt>inf)cnt=inf;
		q.push(cnt);
	}
	return q.front()<=cnt;
}
signed main()
{
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
	cin>>n>>m;
	for(int i=1;i<=m;i++)
	{
		int x,y;cin>>a[i]>>y;
		f[y]=a[i];
	}
	for(int i=m+1;i<=n;i++)cin>>a[i];
	int mx=0;for(int i=1;i<=n;i++)mx=max(mx,a[i]);
	int l=0,r=mx,res=0;
	while(l<=r)
	{
		int mid=(l+r)/2;
		if(check(mid))
		{
			l=mid+1;
			res=mid;
		}
		else r=mid-1;
	}
	cout<<res<<"\n";
    return 0;
}
````
::::
