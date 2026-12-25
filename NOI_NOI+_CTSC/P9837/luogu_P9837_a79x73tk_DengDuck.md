这题的正解吧，比较人类智慧，第一点就是要求第一列的数字互不相同，考虑直接第 $i$ 行的第一个数字是 $i$ 即可。

我们考虑所有的数对，其差分类之后，差为 $1$ 的数对有 $n-1$ 个，差为 $2$ 的数对有 $n-2$ 个，如此类推。

然后我们发现，这个东西可以和两个东西对应，我们利用相邻两项的差的绝对值表示：

- 第一种，第 $i$ 行差为 $ i,i,i,\cdots$，原理是第 $i$ 行有 $i-1$ 个数对，差 $i$ 的数对也有 $i-1$ 个。
- 第二种，每行第 $i$ 列和 第 $i+1$ 列差为 $ i$，原理是第 $i$ 列与第 $i-1$ 列之间也有 $i-1$ 个数对。

第一种不现实，如果只是不断 $+i$ 那么显然不够长，如果是 $-i$ 和 $+i$ 都有那一定有重复的数对。

那我们考虑构造第二种数列，那么显然其实每一行的差为 $1,2,3,4,5,\cdots$，如果是 $x,x+1,x+3,x+5$ 那肯定不行，因为不够长，所以一定是 $x,x+1,x-1,x+2,x-2$ 这种，然后如果某一项取值不在 $[1,n]$ 中你就弹掉就可以了，经代码检验这样够长，就是说你对于 $[1,n]$ 的开头跑完恰好生成长度为 $[1,n]$ 的长度的数列，数学证法不会。

然后你就直接跑，然后排序数列就行了。

我的做法和樱雪喵一样，但是实现就直接弄了，大概比较好懂 ~~（和长）~~，希望可以帮到大家。

```cpp
#include<bits/stdc++.h>
#define LL long long
#define LF long double
#define pLL pair<LL,LL>
#define pb push_back
//#define fir first
//#define sec second
using namespace std;
//const LL inf;
const LL N=4005;
//const LL M;
//const LL mod;
//const LF eps;
//const LL P;
LL n,k;
vector<LL>v[N];
int main()
{
	cin>>n>>k;
	for(int i=1;i<=n;i++)
	{
		LL k=1;
		v[i].pb(i);
		while(i+k<=n)
		{
			v[i].push_back(i+k);
			if(k>=i)break;
			v[i].push_back(i-k);
			k++;
		}
	}
	sort(v+1,v+n+1,[](vector<LL>a,vector<LL>b){return a.size()<b.size();});
	for(int i=1;i<=n;i++)
	{
		for(LL j:v[i])cout<<j<<' ';
		cout<<endl;
	}
	return 0;
}
//RP++
```
