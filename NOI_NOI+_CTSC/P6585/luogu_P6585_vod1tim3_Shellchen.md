好题！

先特判 $n$ 是偶数：选择后手，先手不论选择哪个位置，直接对称过去做同样的操作就行。这个正确性显然，因为可能影响对称策略的边界在于中间两个是相邻的，但是你一定是放相同的显然一定没有问题。

接下来考虑 $n$ 是奇数。**结论是：后手一定必胜。**

考虑游戏结束后的图，可能长这样：（`+` 表示质子，`-` 表示电子，`_` 表示中子，下同，`_` 我可能之后还会称为空位）
```plain
+ + + _ - - - - - _ + + +
- _ + _ - - - - - - - _ +
+ + + + + + + + + + + + +
```
即：若干个由 `+` 或 `-` 组成的段，`+-` 段交替出现，且两段之间有一个空位。

这个正确性也比较显然：`+-` 显然不能挨在一起，而不可能会有两个相邻的空格，或者隔开的两个 `+` 段或两个 `-` 段（因为这种情况都有地方还能放）。

又会发现，有奇数个地方不是空位且不是全部填满的话，则先手胜利，否则后手胜利。

并且，空位数显然等于段数减去 $1$。因此，段数为奇数且不为 $1$ 的话先手胜利，否则后手胜利。

又会发现，段数为奇数的时候，序列两端相同，否则不同。于是又有结论：**两端相同先手胜（除非全部相同），两端不同后手胜。**

于是我们会发现，第 $1,2,n-1,n$ 格显然先动是不优的，因为这会确定一端的种类，对手可以直接确定另一端。因此，**这四格是禁地，谁碰谁输。**

当然还有一种特殊情况：中间已经填满了，轮到后手，此时这四格填成与中间相同，仍然是后手胜利。

再看中间的这 $n-4$ 格，稍微思考可以发现，**这不就是一个 $n-4$ 格的子问题吗？**

我们稍微证一下：

- 假设中间 $n-4$ 格的两端相同。左侧两个地方先手可以采取对称策略，后手能放先手就能放。而中间总共能放奇数个东西。所以先手一定是赢的。
- 两端不同的话是类似的，把对称改成**反向对称**即可。具体的，同样是放在对称的位置，但是放的不是和对面一样的而是和对面相反的东西。
- 特别地，中间全部填满的话，此时轮到后手，设中间为 `+` 则在第一个放 `+` 即可获胜，这样要么填满要么两端不同。

又会发现，如果对手放在外面的这 $4$ 格，你是后手的话反向对称过去就行了。

那么策略就有一部分很明确了。我们暂时假设对手第一步不放最中间，那么这一步反向对称过去。这时，设你走的和对手走的两个位置为『关键位置』。那么之后：

- 如果对手下在两个关键位置中间，因为根据前面的结论，两个关键位置中间一定会总共放偶数次，所以你也在关键位置中间作任意一次合法操作即可。
- 否则，反向对称过去即可。

那如果对手第一步走中间呢？

由对称性，不妨其走的是 `+`。将这个状态记为状态 $1$。这时，设最中间位置为 $m$（懒得打分数了），则走 $m-1$ 设为 `+`。

容易发现，对手这时肯定不会走除了 $m+1$ 和 $m+2$ 之外的位置，且只会放 `+`，因为走其它的话你反向对称过去用上面的方法就赢了。

如果对手走了 $m+1$，则可以把 $m-1,m,m+1$ 缩为一个 `+`（可能有点抽象），就回到状态 $1$ 了。

所以我们假设对手走了 $m+2$。这时你走 $m-2$ 设为 `+`。记你走完后的状态为状态 $2$。

这时，对手有这几种选项：走 $m-3,m+3,m+1$ 中的一个，还是只能 `+`。

- 如果走了 $m+1$，就可以把 $m-2$ 至 $m+2$ 缩为一个 `+`，回到状态 $1$。
- 如果走了 $m-3$ 或 $m+3$，则你走另外一个，将其设为 `+`。此时可以将 $m-2$ 与 $m-3$ 缩为一个 `+`，将 $m+2$ 与 $m+3$ 缩为一个 `+`，回到状态 $2$。

这样一直推下去，由于我们一直在走 `+`，一定会有一个时刻填满，此时就赢了。

代码可能和思路稍有不同，但是总体是对的。
:::success[code]
```
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define fi first
#define se second
#define pii pair<int,int>
#define lowbit(x) ((x)&(-(x)))
#define popc(x) __builtin_popcountll(x)
#define ctz(x) __builtin_ctzll(x)
#define clz(x) __builtin_clzll(x)
#define double long double
#define sqrt(x) sqrtl(x)
#define cbrt(x) cbrtl(x)
#define pow(x,y) powl(x,y)
#define sin(x) sinl(x)
#define cos(x) cosl(x)
#define tan(x) tanl(x)
#define vct basic_string
const int N=5e5+10,mod=998244353;
int clr[N];
signed main()
{
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	int n,tc;
	cin>>n>>tc;
	if(n%2==0)
	{
		cout<<1<<endl;
		int x,y;
		while(cin>>x>>y) cout<<n+1-x<<' '<<y<<endl;
		return 0;
	}
	cout<<1<<endl;
	int rs=0;
	int x,y;
	cin>>x>>y;
	rs++;
	if(x==(n+1)/2)
	{
		cout<<x-1<<' '<<y<<endl;
		rs++;
		clr[x]=clr[x-1]=y;
		int tl=x-1;
		while(1)
		{
			if(!(cin>>x>>y)) return 0;
			rs++;
			if(rs==n) return 0;
			clr[x]=y;
			tl=min(tl,x);
			if(clr[n+1-x])
			{
				cout<<tl-1<<' '<<y<<endl,clr[tl-1]=y,tl--,rs++;
				continue;
			}
			if(clr[n-x]==y||clr[n+2-x]==y) cout<<n+1-x<<' '<<y<<endl,clr[n+1-x]=y,tl=min(tl,n+1-x),rs++;
			else
			{
				cout<<n+1-x<<' '<<-y<<endl,clr[n+1-x]=-y,rs++;
				break;
			}
		}
		int l=x,r=n+1-x;
		while(cin>>x>>y)
		{
			if(x<l||x>r) cout<<n+1-x<<' '<<-y<<endl;
			else
			{
				clr[x]=y;
				for(int i=l;i<=r;i++) if(!clr[i])
				{
					if(clr[i-1]!=-1&&clr[i+1]!=-1)
					{
						cout<<i<<' '<<1<<endl,clr[i]=1;
						break;
					}
					if(clr[i-1]!=1&&clr[i+1]!=1)
					{
						cout<<i<<' '<<-1<<endl,clr[i]=-1;
						break;
					}
				}
			}
		}
		return 0;
	}
	cout<<n+1-x<<' '<<-y<<endl;
	clr[x]=y,clr[n+1-x]=-y;
	int l=x,r=n+1-x;
	while(cin>>x>>y)
	{
		if(x<l||x>r) cout<<n+1-x<<' '<<-y<<endl;
		else
		{
			clr[x]=y;
			for(int i=l;i<=r;i++) if(!clr[i])
			{
				if(clr[i-1]!=-1&&clr[i+1]!=-1)
				{
					cout<<i<<' '<<1<<endl,clr[i]=1;
					break;
				}
				if(clr[i-1]!=1&&clr[i+1]!=1)
				{
					cout<<i<<' '<<-1<<endl,clr[i]=-1;
					break;
				}
			}
		}
	}
	return 0;
}
```
:::
