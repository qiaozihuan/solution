## 思路

我们定义一次淘汰是多个人抢占了同一个椅子并只留下最近的人。不难发现只有乘法操作可能造成淘汰，而淘汰的充要条件是 $\gcd(n,x)>1$，其中 $n$ 为当前剩余人数。对于不会造成淘汰的操作直接进行模拟（具体做法将在后文提到）；对于会淘汰的操作每次会令 $n\leftarrow\frac n {\gcd(n,x)}$，则 $n$ 至少减半，操作次数不超过 $O(\log n)$，若单次淘汰的维护做到 $O(n)$，则总复杂度为 $O(q+n\log n)$。关于人数每次淘汰的变化情况，具体证明如下：

令 $m$ 为目前所有乘法操作中 $x$ 的乘积（若无乘法操作则有 $m=1$），我们可以归纳证明不管什么情况场上有人的椅子编号除以 $\gcd(m,n)$ 模 $n$ 结果必定构成完全剩余系：首先初始情况下条件符合；若某一次乘法改变了 $\gcd(m,n)$，则在乘法前位于某个椅子 $c$ 的人将位于椅子 $cx\bmod n$，此时由于 $x$ 与 $n$ 不互质，有 $cx\bmod n$ 必定为 $\gcd(x,n)$ 的倍数，且由于淘汰前所有 $c$ 为完全剩余系，故淘汰后除以 $\gcd(x,n)$ 后仍构成完全剩余系，但此时该系的大小需除以 $\gcd(x,n)$，则存活人数即 $n$ 也必然除以 $\gcd(x,n)$，证毕。

## 实现

我们考虑一种巧妙的实现方式（参考官解得到）。令 $e_i$ 表示 $i$ 被哪一位玩家淘汰（若 $e_i=i$ 则该玩家仍存活），每次发生乘法淘汰时可以 $O(n)$ 处理出新的 $e$。对于无淘汰操作，令 $r,m$ 为两个初值分别为 $0,1$ 的变量。对于加法操作，$r\leftarrow r+x$；对于乘法操作，$r\leftarrow rx$，$m\leftarrow mx$。维护完这些后，一名玩家 $t$ 的实时位置可以直接得到为 $m(t+r)$。同理对于一把椅子，可以得到**如果淘汰操作改为让多人共用一把椅子**，椅子上的人可能是谁：设该椅子为 $c$，则人 $t$ 的位置满足 $t=(x-r)\cdot m^{-1}\pmod n$，在我们求出任意一个符合的人 $t$ 后，则淘汰操作剩余的人就是 $e_t$，输出即可。

## 我的代码

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
void exgcd(int a,int b,int &x,int &y)
{
	if(!b)
	{
		x=1;y=0;
		return;
	}
	exgcd(b,a%b,y,x);
	y-=a/b*x;
}
int inv(int b,int mod)
{
	int x,y;
	exgcd(b,mod,x,y);
	return (x%mod+mod)%mod;
}
int eli[500010];
vector<pair<int,int>> ch[500010];
signed main()
{
	int n,r=0,m=1,q;
	cin>>n>>q;
	iota(eli,eli+n,0);
	while(q--)
	{
		char c;
		int x;
		cin>>c>>x;
		if(c=='+')
		{
			(r+=x)%=n;
		}
		else if(c=='*')
		{
			int newr=r*x%n,newm=m*x%n;
			if(gcd(newm,n)!=gcd(m,n))
			{
				for(int i=0;i<n;i++)
				{
					int lst=(i*m+r)%n,nxt=(i*newm+newr)%n;
					int dist=(eli[i]==i?(nxt-lst+n)%n:n+1);
					ch[nxt].push_back({dist,i});
				}
				for(int i=0;i<n;i++) if(ch[i].size())
				{
					int per=min_element(ch[i].begin(),ch[i].end())->second;
					for(auto p:ch[i]) eli[p.second]=per;
					ch[i].clear();
				}
			}
			r=newr;m=newm;
		}
		else
		{
			int g=gcd(m,n);
			if((x-r)%g)
			{
				cout<<-1<<'\n';
				continue;
			}
			int t=((x-r)/g)*inv(m/g,n/g)%n;
			cout<<(eli[(t+n)%n]?eli[(t+n)%n]:n)<<'\n';
		}
	}
}
```

## 参考资料

[官方题解下载（含代码，题解 pdf 和数据）。](https://2023.nwerc.eu/main/solutions.pdf)
