首先可以证明对于所有 $k\ge i$，使 $i$ 取到最大值的位置 $j$ 是不变的，也就是每个值由另外一个位置转移过来，那么另外一个位置在无论 $n$ 取多少的时候都是不变的。

那么只需要枚举这个数的所有因数就可以得到这个数是从哪个位置转移过来的。

观察数据范围发现我们多半不能在线处理询问，而是要预处理出所有答案，于是考虑从 $i$ 到 $i+1$ 答案会增大多少。首先会增大 $i+1$ 此时的值，对于其他的数，一个数 $x$ 是从一条链 $a_1\rightarrow a_2\rightarrow ...\rightarrow a_n$ 转移过来的，那么显然 $x$ 的增加量就是 $a$ 数组中为 $i+1$ 因数的数的个数，开一个桶记录因数有某一个数时的增加量即可。

注意预处理因数常数巨大，赛时时限 1s 需要一些手法才能通过，不过时限开大后以下代码就可以通过了。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N = 2e6+1;
long long cnt[N],ans[N],mx[N],cc[N];
int *p[N],siz[N],pos[N];
signed main()
{
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	int st=clock();
	for(int i=2;i<N;i++)
		for(int j=i+i;j<N;j+=i)
			siz[j]++;
	for(int i=1;i<N;i++)p[i]=new int[siz[i]],siz[i]=0;
	cerr<<(double)(clock()-st)/CLOCKS_PER_SEC<<'\n';
	for(int i=2;i<N;i++)
		for(int j=i+i;j<N;j+=i)
			p[j][siz[j]++]=i;
	cerr<<(double)(clock()-st)/CLOCKS_PER_SEC<<'\n';
	pos[1]=1;
	mx[1]=1;
	cc[1]=1;
	ans[0]=-1;
	int tmp;
	for(int i=1;i<N;i++)
	{
		for(int e=0,j;e<siz[i];e++)
		{
			j=p[i][e];
			if(cc[j]*(i/j-1)+mx[j]+1>mx[i])mx[i]=cc[j]*(i/j-1)+mx[j]+1,pos[i]=j;	
		}
		if(2>mx[i])mx[i]=2,pos[i]=1;
		tmp=i;
		ans[i]=ans[i-1]+mx[i];
		ans[i]+=cnt[1];
		for(int e=0,j;e<siz[i];e++)
		{
			j=p[i][e];
			ans[i]+=cnt[j];
		}
		while(pos[tmp]!=1)cnt[pos[tmp]]++,cc[i]+=i/pos[tmp],tmp=pos[tmp];
		if(i!=1)cnt[pos[tmp]]++,cc[i]+=i;
	}
	cerr<<(double)(clock()-st)/CLOCKS_PER_SEC<<'\n';
	int t,n;
	cin>>t;
	while(t--)cin>>n,cout<<ans[n]<<'\n';
}
```
